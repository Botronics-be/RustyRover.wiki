# 🧒 I have some basic knowledge

Welcome to the **Intermediate** tutorial! 🎓

If you are here, you likely have your Raspberry Pi set up with Ubuntu and Pixi, and you are ready to understand how **RustyRover** is actually put together. You aren't just flashing SD cards anymore—you are ready to look under the hood. 🔧

---

## 🏗️ Project Architecture

Unlike a standard ROS 2 project where everything might live in one folder, **RustyRover** is split into **three specific workspaces** to handle the Rust dependencies and the remote control cleanly.

Here is the high-level map of the repository:

### 1. `rclrs_install_ws` 🦀 (The Foundation)
**"The Client Library Workspace"**
* **Purpose:** Since `rclrs` (the Rust client for ROS 2) is not yet included in standard ROS 2 distributions (like Humble or Jazzy) via `apt install`, we must build it from source.
* **What's inside:** The source code for the `rclrs` library itself.
* **Why it matters:** This workspace provides the core Rust libraries that the robot code needs. You typically build this once and then source it so other workspaces can find `rclrs`.

### 2. `rusty_rover_ws` 🤖 (The Robot Brain)
**"The Main Robot Workspace"**
* **Purpose:** This is where the actual code for the RustyRover lives.
* **Location:** Runs on the **Raspberry Pi**.
* **What's inside:**
    * Drivers for the motors.
    * The spinner action server.
    * Camera service nodes.
    * Launch files.
* **Dependency:** This workspace **depends on** `rclrs_install_ws`. You cannot build this if the foundation isn't sourced!

### 3. `ratatui_teleoperator` 🐀 (The Remote)
**"The Control Center"**
* **Purpose:** A standalone Rust application that runs on your **Laptop**, not the robot.
* **Technology:** Uses **Ratatui** for the TUI (Terminal User Interface) and **BlueR** for Bluetooth communication.
* **Dependency:** This is largely independent of ROS 2, as it communicates via Bluetooth to the Pi (which then translates commands to ROS 2).

---

## 🧚 Understanding Pixi

You might have noticed the `pixi.toml` files. We use **Pixi** to manage our development environment.

In a traditional ROS setup, you rely on global installations (`/opt/ros/...`). In RustyRover, Pixi creates a contained environment with all the necessary dependencies (compilers, tools, libraries) installed locally.

**The Workflow:**
Whenever you work on this project, you must ensure you are inside the Pixi environment:

```bash
cd RustyRover
pixi shell