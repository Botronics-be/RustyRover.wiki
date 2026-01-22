Rclrs is the Rust :crab: client for ROS2. It should be included in the 2026 release of ROS2 (Lyrical Luth). Since it is not yet the case, we need to build rclrs from its source repository.

:information_source: More info available at the [ros2_rust](https://github.com/ros2-rust/ros2_rust/tree/main) source repo.

## Pixi dependencies install

:exclamation: Make sure you first installed Pixi on your system. If not, follow [these](https://pixi.prefix.dev/latest/installation/) steps :exclamation: 

First, you need to install all the dependencies required to build rclrs. Those dependencies contain:

* The basic **ROS2 Distro**
* **Colcon**, **colcon-cargo** and **colcon-ros-cargo** to be able to build classical and rust ROS2 packages
* **rust-src** and **rust**, which might make sense to build a rust client library
* **vcstool** to import the rclrs repos

In order to install the corresponding environment, use the following commands:

```
cd rclrs_install_ws
pixi install
pixi shell
```

## Cloning the ros2 rust repository

We will build the ros2 rust repository from its source repo (we use the v0.7.0 release) :

```
mkdir src
git clone -b v0.7.0 https://github.com/ros2-rust/ros2_rust.git src/ros2_rust
```

Once cloned, we need to import the required repos for ros2_rust:

```
vcs import src < src/ros2_rust/ros2_rust_kilted.repos
```

## Building ROS2 Rust

Now that everything is setup, we can build the library:

```
pixi run build
```

## Testing the installation

Now that everything is built, one should be able to source our install and use rclrs in our main workspace (ie: rusty_rover_ws). To verifiy this. We can first move into our workspace open a pixi shell and then source the installation of rclrs.

```
exit  #exit pixi shell
cd ../rusty_rover_ws
pixi shell
source ../rclrs_install_ws/install/setup.sh
```
We can now test our installation by running the minimal_publisher & minimal_subscriber nodes coming from the examples_rclrs_minimal_pub_sub package.

```
ros2 run examples_rclrs_minimal_pub_sub minimal_publisher # On a first terminal
ros2 run examples_rclrs_minimal_pub_sub minimal_subscriber # On the 2nd terminal, do not forget to source the /rclrs_install_ws/install/setup.sh folder before !
```