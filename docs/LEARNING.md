# Learning notes: ros2_empty_vector_param_test

A minimal reproduction, built to chase one ROS 2 papercut: a node declares a `std::vector<std::string>` parameter, the YAML file sets it to `[]`, and the launch goes through Nav2's `RewrittenYaml`. Launching fails instead of giving the node an empty list.
[WHY.md](../WHY.md) proposes the fix: a new `PARAMETER_EMPTY_ARRAY` parameter type in `rcl_interfaces` and `rclcpp`, following ros2/rclcpp#1955.
After reading this you understand how ROS 2 parameters are typed, why an empty YAML list has no type, and what the proposed change would touch.

## How a parameter value travels

```mermaid
flowchart LR
  Y["config/params.yaml<br/>test_vector: []"] --> RY["RewrittenYaml (launch)<br/>PyYAML load → rewrite → dump"]
  RY --> TMP["temp YAML file<br/>wrapped under the namespace"]
  TMP --> RCL["rcl_yaml_param_parser (C)<br/>type of an array = type of its 1st element"]
  RCL --> MAP["rclcpp parameter_map_from<br/>C struct → ParameterValue"]
  MAP --> N["Node::declare_parameter<br/>string[] default {}"]
  RCL -. "[] → no element, no type, no value" .-> X(["exception at startup"])
```

## Concept map

- **Declaring a typed parameter**: `declare_parameter("test_vector", std::vector<std::string>{})`, then `as_string_array()`, [`src/vector_param_node.cpp` L13-15](../empty_vector_param_test/src/vector_param_node.cpp#L13-L15).
- **Parameter file format**: `<node>: ros__parameters: {name: value}`, [`config/params.yaml`](../empty_vector_param_test/config/params.yaml).
- **Launch substitutions**: `LaunchConfiguration`, `DeclareLaunchArgument`, and a custom `Substitution` that rewrites a YAML file at launch time, [`launch/vector_param_test.launch.py`](../empty_vector_param_test/launch/vector_param_test.launch.py).
- **`RewrittenYaml`**: a copy of Nav2's helper (the 2019 Intel header is kept), [L40-252](../empty_vector_param_test/launch/vector_param_test.launch.py#L40-L252).
- **The proposed fix**: [WHY.md](../WHY.md), and the pinned `rclcpp`, `rcl_interfaces` (Erwin's fork) and `test_interface_files` submodules ([`.gitmodules`](../.gitmodules)).
- **Reproducible environment**: `ros:rolling` image plus `colcon build`, [`docker/Dockerfile`](../docker/Dockerfile).

## Flashcards

<details>
<summary><b>Q:</b> Which types can a ROS 2 parameter have?</summary>

**A:** `rcl_interfaces/msg/ParameterType` lists: NOT_SET, BOOL, INTEGER, DOUBLE, STRING, BYTE_ARRAY, BOOL_ARRAY, INTEGER_ARRAY, DOUBLE_ARRAY, STRING_ARRAY.
There is no "array of unknown type". That gap is exactly what WHY.md proposes to fill with `PARAMETER_EMPTY_ARRAY`.
</details>

<details>
<summary><b>Q:</b> Why can C++ declare an empty string array without trouble, but YAML can't express one?</summary>

**A:** In C++ the type comes from the template: `std::vector<std::string>{}` is a STRING_ARRAY even with zero elements ([L13](../empty_vector_param_test/src/vector_param_node.cpp#L13)).
YAML has no element types. `[]` is just "a sequence", so whoever reads it has to guess the type from the contents, and there are none.
</details>

<details>
<summary><b>Q:</b> How does rcl's YAML parser choose the type of an array?</summary>

**A:** From its **first element**. At `SEQUENCE_START` the sequence type is reset to unknown, the first scalar sets it, and every later element must match (`"Sequence should be of same type..."`).
That is why `[1, 2.5]` is rejected while `[1.0, 2.5]` is a DOUBLE_ARRAY.
With `[]` there is no first element, so no type is set and no value is stored for the parameter.
</details>

<details>
<summary><b>Q:</b> So what exactly fails with <code>test_vector: []</code>?</summary>

**A:** From reading the upstream sources (not run here): the parameter name is recorded but has no value, and `rclcpp::parameter_map_from` throws an `InvalidParameterValueException` (its message says the rcl parameter structure contains no value) while the node is constructed.
The launch error says nothing about types, which is what makes this papercut confusing.
Run `docker-compose -f docker/docker-compose.yml up --build` to see the exact message on your machine.
</details>

<details>
<summary><b>Q:</b> Is <code>RewrittenYaml</code> the culprit?</summary>

**A:** Not directly. It loads the file with PyYAML (`[]` becomes a Python `[]`), applies the rewrites and dumps `test_vector: []` back out ([L97-111](../empty_vector_param_test/launch/vector_param_test.launch.py#L97-L111)). The failure happens later, in rcl.
One quirk: `pathify` lists every leaf path, but an empty list has no leaves, so `...ros__parameters.test_vector` never shows up as a path ([L230-232](../empty_vector_param_test/launch/vector_param_test.launch.py#L230-L232)). A full-path rewrite aimed at it would be treated as a new key.
</details>

<details>
<summary><b>Q:</b> The README shows <code>test_vector: [""]</code>, the file has <code>[]</code>. Which is which?</summary>

**A:** `[""]` is the usual workaround: one empty string is enough to type the array as STRING_ARRAY, so the node starts. But the node sees **size 1**, not 0, and has to filter out `""`.
`[]` in `config/params.yaml` is the case that fails. The README snippet is out of date.
</details>

<details>
<summary><b>Q:</b> What does <code>root_key=namespace</code> do to the YAML, and why must it match the node's namespace?</summary>

**A:** `RewrittenYaml` wraps the whole document under that key, giving `test_namespace: vector_param_node: ros__parameters: ...`.
rcl reads nested keys as the node's namespace path, `/test_namespace/vector_param_node`. If that does not match the node's real fully qualified name, the parameters are silently ignored.
</details>

<details>
<summary><b>Q:</b> The namespace has two defaults, <code>"ns"</code> and <code>"test_namespace"</code>. Which one wins?</summary>

**A:** `LaunchConfiguration("namespace", default="ns")` only applies if nothing sets the value. `DeclareLaunchArgument("namespace", default_value="test_namespace")` runs first and sets it, so the node lives in `/test_namespace`.
`ns` is effectively dead. Also, the configuration holding `test_param` is called `"node_name"` ([L272-273](../empty_vector_param_test/launch/vector_param_test.launch.py#L272-L273)). Rename it so `node_name:=...` does what it says.
</details>

<details>
<summary><b>Q:</b> What does <code>convert_types=True</code> do to a <code>test_param</code> value of <code>007</code>?</summary>

**A:** `convert` tries `int` (or `float` if there is a dot) before falling back to a string ([L237-252](../empty_vector_param_test/launch/vector_param_test.launch.py#L237-L252)), so `"007"` becomes the integer 7.
The node declared `test_param` as a string, so the override has the wrong type and startup fails with a type error. Type conversion at the text level is lossy.
</details>

<details>
<summary><b>Q:</b> WHY.md asks to keep a parameter's type when it is set to an empty array. Why does that matter?</summary>

**A:** Once declared as STRING_ARRAY, setting it to "empty array" should mean "empty STRING_ARRAY", not "change type".
By default ROS 2 rejects type changes on declared parameters (unless `dynamic_typing` is set in the descriptor), so an untyped empty value would be refused even though it is obviously meant as a string array.
</details>

<details>
<summary><b>Q:</b> Why does the fix touch four places (<code>rcl_interfaces</code>, <code>rcl</code>, <code>rclcpp</code>, CLI tools) and not just one?</summary>

**A:** The parameter type is part of the **wire format** (`ParameterType.msg`, used by the parameter services), the YAML parser lives in `rcl`, the C++ value type in `rclcpp`, and `ros2 param` prints and parses values.
A new type that is missing from any of them would be dropped or rejected at that boundary.
That is why the repo builds `rclcpp` and `rcl_interfaces` (Erwin's fork) from submodules in one workspace. `rcl` is not pinned yet.
</details>

<details>
<summary><b>Q:</b> Interview: design trade-off. Why not just treat <code>[]</code> as an empty STRING_ARRAY?</summary>

**A:** Because the parser can't know. For a node that declared an INTEGER_ARRAY, an empty STRING_ARRAY would be a type error.
The options: an explicit "empty, type unknown" value that adopts the declared type (WHY.md's approach), a type hint in the file itself (for example a YAML tag on the sequence), or making the declaration the only source of truth.
A good answer names who knows the type (the declaring node) and moves the decision there.
</details>

<details>
<summary><b>Q:</b> Interview: how do you write a good minimal reproduction for an upstream bug?</summary>

**A:** One node, one parameter, one config file, one command (`docker-compose up`), the exact upstream versions pinned (here, submodules plus `ros:rolling`), and a written explanation of expected vs actual behaviour (WHY.md).
Strip everything that is not needed to trigger the bug. This repo is a good template.
</details>

## Try it yourself

1. **Reproduce it**: run the Docker setup with `[]`, then with `[""]`, and compare the logs.
   <details><summary>Hint</summary><code>docker-compose -f docker/docker-compose.yml up --build</code>. Edit <code>config/params.yaml</code> between runs. The node logs "Vector parameter size".</details>
2. **Skip `RewrittenYaml`**: pass the YAML file straight to `Node(parameters=[params])`. Does it still fail?
   <details><summary>Hint</summary>If it does, that confirms the failure is in rcl/rclcpp, not in the launch helper.</details>
3. **Fix the launch file names**: rename `node_name` to `test_param` and remove the unused `"ns"` default.
   <details><summary>Hint</summary>Declare it with <code>DeclareLaunchArgument</code> too. Then <code>ros2 launch empty_vector_param_test vector_param_test.launch.py test_param:=hello</code> should log "Test param: hello".</details>
4. **Write the failing test first**: in the pinned `rcl` sources, add a YAML fixture with `[]` and a gtest that states the behaviour WHY.md wants.
   <details><summary>Hint</summary>Copy the shape of the existing fixtures in <code>rcl_yaml_param_parser/test/</code> (for example <code>no_value1.yaml</code> and its test).</details>
5. **Sketch the type rule** from WHY.md in `rclcpp`: when an incoming value is "empty array", keep the declared array type.
   <details><summary>Hint</summary>Look at where declared parameters are compared with overrides in <code>node_parameters.cpp</code>.</details>

## Go deeper

- ROS 2 docs, [About parameters](https://docs.ros.org/en/rolling/Concepts/Basic/About-Parameters.html), and [Using parameters in a class (C++)](https://docs.ros.org/en/rolling/Tutorials/Beginner-Client-Libraries/Using-Parameters-In-A-Class-CPP.html).
- ROS 2 docs, [Managing large projects](https://docs.ros.org/en/rolling/Tutorials/Intermediate/Launch/Using-ROS2-Launch-For-Large-Projects.html), for launch arguments and parameter files.
- [ros2/rclcpp#1955](https://github.com/ros2/rclcpp/issues/1955), the proposal WHY.md follows.
- [ros2/rcl `rcl_yaml_param_parser`](https://github.com/ros2/rcl/tree/rolling/rcl_yaml_param_parser), `src/parse.c`, for how YAML becomes typed parameters.
- [Nav2 `nav2_common`](https://github.com/ros-navigation/navigation2/tree/main/nav2_common), where `RewrittenYaml` comes from.
- [YAML 1.2 spec](https://yaml.org/spec/1.2.2/), for flow sequences and tags.
