<img src="https://github.com/Botronics-be/RustyRover/blob/main/.wiki/gif/crab.gif" width="400"/>

The remote controller is a TUI, so you need to have access to a terminal to be able to use it. We only tested it on a bash terminal, so the stability on other terminal instances is not guarantied.

# Interface

As said before the controller is basically an interface built on top of a BLE client, sending the commands to the BLE server. this is the main UI interface:

<img src="https://github.com/Botronics-be/RustyRover/blob/main/.wiki/img/TUI.png" width="1200"/>

It is separated in three parts:

* ### The current robot status:

On the top left corner, the current status of the robot and the command being sent:

* **Linear command**: The linear command being sent over bluetooth to the server. It is then converted to the linear x velocity command in the ROS2 Twist message.
* **Angular command**: The angular command being sent over bluetooth to the server. It is then converted to the angular z velocity command in the ROS2 Twist message.
* **Bluetooth status**: the status of the bluetooth connection to the server
* **Robot State**: the move state of the robot. Can be _Idle_, _Teleoperating_ or _Spinning_ following the actual movement of the robot.

* ### The list of available commands

* Use the **arrows** to teleoperate the rover :robot: 
* Use the **spacebar** to stop the robot :stop_sign: 
* Use the **S** key to send a spin command :arrow_right_hook:
* Use the **P** key to take a snapshot :camera: 
* Use the **C** key to connect to the bluetooth server :calling: (this may take a minute) (don't hesitate to use an app like NRF connect to see if the server is up and running)
* Use the **Q** key to exit the controller :stop_button: 