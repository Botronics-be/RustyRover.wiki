# :fire: :muscle: Pros

So, there you are, you're already a ROS2 pro, alright ? You just came here to learn a bit about ros2-rust ? Ok ... No problem, let's show you how to create every basic tools you need to create nodes in ros2-rust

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

To create a subscriber do :

```rust
    let data = Arc::new(Mutex::new(String::new()));

    let data_for_subscriber = data.clone();
        
    let _status_subscriber = node.create_subscription::<String, _>(
        "/topic_name",
        move |msg: String| {
            // This callback runs on the ROS thread
            if let Ok(mut guard) = data_for_subscriber.lock() {
                *guard = msg.data;
            }
        }
    )?;
```

## :phone: Service client/server

**TODO**

## Action server/client

Let's take the classic Fibonacci example from the ros2 doc. 

### Action Server

First create your node and the action server calling the action server handler.

```rust
fn main() -> Result<(), Error> {
    let context = Context::default_from_env()?;
    let mut executor = context.create_basic_executor();

    let node = executor.create_node("action_server")?;
    log_info!(node.logger(), "Action server node starting ...");

    let action_node = node.clone();
    let _action = node.create_action_server(
    &"action_name",
    move |handle| {
        fibonacci_action(action_node.clone(), handle)
    }).unwrap();

    executor.spin(SpinOptions::default()).first_error()?;
    Ok(())
}
```

Then, let's implement this fibonacci_action handler, first let's check that the goal is well formatted:

```rust
async fn fibonacci_action(node: Node, handle: RequestedGoal<Fibonacci>) -> TerminatedGoal {
    let goal_order = handle.goal().order;
    log_info!(node.logger(), "Received goal with order: {} from client", goal_order);

    if goal_order < 0 {
        log_error!(node.logger(), "Rejecting goal, can't compute Fibonacci sequence of negative number");
        return handle.reject(); 
    }
    ...
```

If it is ok, then let's initialize our result and the feedback sequence, notify the acceptance of the goal and start the execution of the action.

```rust
    ...
    let mut result = Fibonacci_Result::default();
    let mut sequence = Vec::new();

    let executing = match handle.accept().begin() {
        BeginAcceptedGoal::Execute(executing) => executing,
        BeginAcceptedGoal::Cancel(cancelling) => {
            return cancelling.cancelled_with(result);
        }
    };
    ...
```

We will use two threads for this action. The first one is the one actually executing the process, the second one is giving the feedback and listening for cancel request from the client. In order to join the two, we instanciate an `unbounded_channel()`, basically a stream of data.

```rust
    ...
    let (sender, mut receiver) = unbounded_channel();

    // Execution thread computing the actual Fibonacci sequence
    std::thread::spawn(move || {
        let mut previous = 0;
        let mut current = 1;

        for _ in 0..goal_order {
            if let Err(_) = sender.send(current) {
                return;
            }

            let next = previous + current;
            previous = current;
            current = next;
            std::thread::sleep(Duration::from_secs(1));
        }
    });

    // Consuming the successive results comming from the execution thread
    loop {
        match executing.unless_cancel_requested(receiver.recv()).await {
            Ok(Some(next)) => {
                // Still executing, push the current result as feedback
                sequence.push(next);
                executing.publish_feedback(Fibonacci_Feedback {
                    sequence: sequence.clone(),
                });
            }
            Ok(None) => {
                // The end of the sequence is reached, return result
                log_info!(node.logger(), "Sequence end reached, action succeeded");
                result.sequence = sequence;
                return executing.succeeded_with(result);
            }
            Err(_) => {
                // Cancel received, end the current execution
                log_warn!(node.logger(), "Goal cancelled");
                let cancelling = executing.begin_cancelling();
                result.sequence = sequence;
                return cancelling.cancelled_with(result);
            }
        }
    }
}
```

And that's it for the action server

### Action client

If you're a real pro, this should be easy to understand :stuck_out_tongue_closed_eyes: 

```rust
fn main() -> Result<(), Error> {
    let context = Context::default_from_env()?;
    let mut executor = context.create_basic_executor();

    let node = executor.create_node("action_client")?;
    log_info!(node.logger(), "Action client node starting ...");

    let client = node
        .create_action_client::<Fibonacci>(&"action_name")
        .unwrap();

    log_info!(node.logger(), "Wait for action server ..."); // Completly arbitrary
    std::thread::sleep(Duration::from_secs(1));

    let request = client.request_goal(Fibonacci_Goal { order: 10 });

    let promise = executor.commands().run(async move {
        let mut goal_client_stream = request.await.unwrap().stream();
        while let Some(event) = goal_client_stream.next().await {
            match event {
                GoalEvent::Feedback(feedback) => {
                    log_info!(node.logger(), "Received feedback: {}", feedback.sequence.last().unwrap());
                }
                GoalEvent::Result((status, result)) => {
                    match status {
                        GoalStatusCode::Succeeded =>{log_info!(node.logger(), "Goal succeeded, complete result {:?}", result.sequence)}
                        GoalStatusCode::Cancelled =>{log_info!(node.logger(), "Goal canceled before end, result {:?}", result.sequence)}
                        _ => {},
                    }
                    
                    return;
                }
                _ => {},
            }
        }
    });

    executor.spin(SpinOptions::default().until_promise_resolved(promise));
    Ok(())
}
```
