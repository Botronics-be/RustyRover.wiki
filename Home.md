<img src="https://github.com/Botronics-be/RustyRover/blob/main/.wiki/img/banner.png"/>

# Introduction

:wave: Welcome to the RustyRover wiki! :crab: :turtle:

Would you like to build your first diff drive rover running mainly built in Rust _(yeah we were not able to build it solely in rust ...)_. It aims at exploring the [rclrs](https://github.com/ros2-rust/ros2_rust/tree/main) Rust Ros2 client library together with the [Pixi](https://pixi.prefix.dev/latest/) package management system. It is a great starting point to start learning rust or dive in how you can build ROS2 project with rust. We made sure to explore all the main tools you wait from a ROS2 client : 

* __Service client/server__: For the camera snapshot.
* __Action client/server__: For the spinner.
* __publisher/subscriber__: pretty much everywhere
* __Logging__: pretty much everywhere


This repository is divided in three separate folders, each having a different purpose.

### Ratatui remote control

Using the [Ratatui](https://ratatui.rs/) tool, it implements a TUI (Terminal User Interface) on top of a [BlueR](https://github.com/bluez/bluer) BLE (Bluetooth Low Energy) client. Click [here](https://github.com/Botronics-be/RustyRover/wiki/Ratatui-TUI-tutorial) to see the tutorial on how to use the TUI and [here](https://github.com/Botronics-be/RustyRover/wiki/Ratatui-technical-explanation) for a technical explanation.

### rclrs installation workspace

Considering that (as of January 2026) rclrs isn't deployed in any ROS2 Distro, the less tedious way to install the client is to build it in its own workspace, and then source it the main rover workspace.

### Rusty rover source workspace

This folder contains all the source code to run the RustyRover robot. This is, of course, the central workspace of this repository.

# Building and trying out the project

### Prerequisites

:gear: [Hardware setup](https://github.com/Botronics-be/RustyRover/wiki/Rusty-Hardware)

:gear: [Installing rclrs](https://github.com/Botronics-be/RustyRover/wiki/Installing-rclrs)

### Workspaces
