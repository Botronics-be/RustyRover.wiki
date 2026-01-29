<img src="https://github.com/Botronics-be/RustyRover/blob/main/.wiki/img/banner.png"/>

# Introduction

:wave: Welcome to the RustyRover wiki! :crab: :turtle:

This repository is divided in three separate folders, each having a different purpose:

The repo is divided in three workspaces: 


### Ratatui remote control

Using the [Ratatui](https://ratatui.rs/), it implements a TUI (Terminal User Interface) on top of a [BlueR](https://github.com/bluez/bluer) BLE (Bluetooth Low Energy) client. Click [here](https://github.com/Botronics-be/RustyRover/wiki/Ratatui-TUI-tutorial) to see the tutorial on how to use the TUI and [here](https://github.com/Botronics-be/RustyRover/wiki/Ratatui-technical-explanation) for a technical explanation.

### rclrs installation workspace

Considering that (as of January 2026) rclrs isn't deployed in any ROS2 Distro, the less tedious way to install the client is to build it in its own workspace, and then source it the main rover workspace.

### Rusty rover source workspace

This folder contains all the source code to run the RustyRover robot. This is, of course, the central workspace of this repository.

# Building and trying out the project

### Prerequisites

:gear: [Hardware setup](https://github.com/Botronics-be/RustyRover/wiki/Rusty-Hardware)

:gear: [Installing rclrs](https://github.com/Botronics-be/RustyRover/wiki/Installing-rclrs)

### Workspaces
