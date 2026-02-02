# 🔧 RustyRover — Hardware Dependencies

This page walks you through installing the **hardware drivers and system dependencies** required to use the **camera** on your Raspberry Pi for the RustyRover project.

We’ll make sure your OS, permissions, and ROS 2 packages are all correctly configured.

---

## 🧰 Install Required System & ROS 2 Packages

Open a terminal on your Raspberry Pi and install the camera and video tools:

```bash
sudo apt install libraspberrypi-bin v4l-utils ros-kilted-v4l2-camera
sudo apt install ros-kilted-image-transport-plugins
```
### 📦 What these packages do:

libraspberrypi-bin → Provides Raspberry Pi camera utilities

v4l-utils → Tools for managing Video4Linux devices

ros-kilted-v4l2-camera → ROS 2 driver node for V4L2-compatible cameras

ros-kilted-image-transport-plugins → Enables compressed and other image transport formats in ROS 2

## 👥 Add Your User to the Video Group
Your user needs permission to access camera devices.

Check your current groups
```bash
groups
```
If you do not see video in the list, add yourself:

```bash
sudo usermod -aG video $USER
```
⚠️ Important: Log out and back in (or reboot) for this change to take effect.

## 🎛 Enable Raspberry Pi Interfaces
We need to enable some hardware interfaces using raspi-config.

```bash
sudo raspi-config
```
Navigate through the menu:
```bash
3 Interface Options
 ├── I1 Legacy Camera → Enable
 ├── I4 SPI           → Enable
 └── I5 I2C           → Enable
```
After enabling these, exit and reboot your Raspberry Pi.

## 📷 Verify the Camera is Detected
After rebooting, check that the camera is properly recognized:

```bash
vcgencmd get_camera
```
You should see:

```bash
supported=1 detected=1
```
supported=1 → Camera support is enabled in the system

detected=1 → A camera is physically detected

If detected=0, double-check:

- The ribbon cable orientation

- That the camera is firmly connected

- That the legacy camera option is enabled

## ▶️ Start the ROS 2 Camera Node
Once the camera is detected, you can start the ROS 2 driver node:

```bash
ros2 run v4l2_camera v4l2_camera_node
```
This node will publish camera images to ROS 2 topics that other RustyRover components can subscribe to.

## ✅ Next Steps
Now that your camera is working:

You can test image topics using ROS 2 tools (ros2 topic list, ros2 topic echo to check the validity of the data etc.)

Continue with the RustyRover tutorials to connect the camera to services and actions

Your robot can see now: nice work!