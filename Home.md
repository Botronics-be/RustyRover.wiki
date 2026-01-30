<img src="https://github.com/Botronics-be/RustyRover/blob/main/.wiki/img/banner.png"/>

# Introduction :book: 

:wave: Welcome to the RustyRover wiki! :crab: :turtle:

Would you like to build your first diff drive rover running mainly built in Rust _(yeah we were not able to build it solely in rust ...)_. It aims at exploring the [rclrs](https://github.com/ros2-rust/ros2_rust/tree/main) Rust Ros2 client library together with the [Pixi](https://pixi.prefix.dev/latest/) package management system. It is a great starting point to start learning rust or dive in how you can build ROS2 project with rust. We made sure to explore all the main tools you wait from a ROS2 client : 

* __Service client/server__: For the camera snapshot.
* __Action client/server__: For the spinner.
* __publisher/subscriber__: pretty much everywhere
* __Logging__: pretty much everywhere

The project is built to be understandable for beginners and still be interesting for more experienced people.
This repository is divided in three separate folders, each having a different purpose.

:exclamation: **Disclaimer**: as of right now, none of the contributor of this repo is experienced with rust programming, don't take those nodes as a masterpiece, but take it as it is, and feel free to contribute if you found better ways to build rclrs code :exclamation: 

* ### Ratatui remote control :rat: 

Using the [Ratatui](https://ratatui.rs/) tool, it implements a TUI (Terminal User Interface) on top of a [BlueR](https://github.com/bluez/bluer) BLE (Bluetooth Low Energy) client. Click [here](https://github.com/Botronics-be/RustyRover/wiki/Ratatui-TUI-tutorial) to see the tutorial on how to use the TUI and [here](https://github.com/Botronics-be/RustyRover/wiki/Ratatui-technical-explanation) for a technical explanation.

* ### rclrs installation workspace :crab: 

Considering that (as of January 2026) rclrs isn't deployed in any ROS2 Distro, the less tedious way to install the client is to build it in its own workspace, and then source it the main rover workspace.

* ### Rusty rover source workspace :robot: 

This folder contains all the source code to run the RustyRover robot. This is, of course, the central workspace of this repository.

# Building and trying out the project

The project can be built using two laptops (one for the remote and one for the simulation) or one laptop and a RustyRover.

* ### Hardware :hammer: 

:gear: [Buying the components](https://github.com/Botronics-be/RustyRover/wiki/Rusty-Hardware)

:gear: [Building your robot](https://github.com/Botronics-be/RustyRover/wiki/Building-robot)

* ### Software :computer: 

:gear: [Installing rclrs](https://github.com/Botronics-be/RustyRover/wiki/Installing-rclrs)

:gear: [Installing the hardware dependencies](https://github.com/Botronics-be/RustyRover/wiki/hardware-dependencies)

:gear: [Organisation and building of rusty rover workspace](https://github.com/Botronics-be/RustyRover/wiki/organisation-and-building-of-rusty-rover-workspace)

# Tutorials :mag:

This tutorial is divided to match your knowledge in robotics and software. The beginner's tutorial will take you through all the steps from the raspberry setup to the installation of Pixi. The intermediate tutorial will show explain how this project is organized and how to extend it. The chad :fire: tutorial will just show how to use the main rclrs tools.

:baby: [I'm a complete beginner](https://github.com/Botronics-be/RustyRover/wiki/beginner-tutorial)

:child: [I have some basic knowledge](https://github.com/Botronics-be/RustyRover/wiki/intermediate-tutorial)

:crown: [I am a chad](https://github.com/Botronics-be/RustyRover/wiki/rclrs-tutorial)
