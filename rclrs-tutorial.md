# :fire: :muscle: Pros

So you're already a ROS2 pro, alright ? You just came here to learn a bit about ros2-rust ? Ok ... No problem, let's show you how to create every basic tools you need to create nodes in ros2-rust

> [!WARNING]
> This is not the official documentation, check [here](https://github.com/ros2-rust/ros2_rust/blob/main/docs/writing-your-first-rclrs-node.md) for basic ros2 rust tutorials. More examples, supported by the creators of rclrs, are available [here](https://github.com/ros2-rust/examples)

## :brain: What you'll learn

1) How to create a ros2-rust package
2) How to create a node
3) How to create a publisher/subscriber
4) How to create a service
5) How to create an action

## :package: Creating a ros2-rust package

Easy as can be, once you've installed [ros2-rust](https://github.com/Botronics-be/RustyRover/wiki/Installing-rclrs), you will need some dependencies to be able to build ros2-rust packages. Add `colcon-cargo` and `colcon-ros-cargo`:

```rust
[dependencies]
***
rust = "*"
***
[pypi-dependencies]
colcon-cargo = { git = "https://github.com/colcon/colcon-cargo.git" }
colcon-ros-cargo = { git = "https://github.com/colcon/colcon-ros-cargo.git" }
```

Then change directory to your source folder and create the package using cargo:
```bash
cd src
cargo new ${ROS2RUST_PACKAGE_NAME}
```

Then add the `rclrs` dependency to the created `cargo.toml` file :

```bash
rclrs = "*" 
```

If you want to build the package using colcon, create a `package.xml` file and write:

```xml
<package format="3">
  <name>${ROS2RUST_PACKAGE_NAME}</name>
  <version>0.0.0</version>
  <description>TODO: Package description</description>
  <maintainer email="user@todo.todo">user</maintainer>
  <license>TODO: License declaration</license>

  <depend>rclrs</depend>

  <export>
    <build_type>ament_cargo</build_type>
  </export>
</package>
```

## :robot: Creating a ros2 rust node

> [!WARNING]
> This might not be the best way to do it, but that's the one we use

Add these to your main function:

```rust
    let context = Context::default_from_env()?;
    let mut executor = context.create_basic_executor();
    let node = executor.create_node("my_node_name")?;
    log_info!(node.logger(), "My node starting ...");
```

What we advise, as ros2 rust isn't an OOP language, is to create a structure with a `Arc<Mutex<>>` reference to your node. This will allow you to create a code that is as close as can be to an OOP structured ros2 node. This may not be the most efficient nor performant way to do it though:

```rust
struct myNode {
    node: Node,
    my_attribute: String,
    my_publisher: Publisher<String>,
}

impl RosBridge {
    fn new(node: &Node) -> Result<Self, RclrsError> {
        Ok(Self {
            node: node.clone(),
            my_publisher: node.create_publisher::<String>("topic_name")?,
            status: "STATUS".to_string(),
        })
    }
```

:exclamation: Don't forget to add every pub/sub and other clients to the structure, or they will be directly distroyed by rust.

## :envelope: Create a publisher/subscriber

As the creation was covered in the previous section, just use 

```rust
self.node.my_publisher.publish(String {data: "Hi".to_string()});
```