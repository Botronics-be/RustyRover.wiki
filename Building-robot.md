Before beginning assembly, ensure you have gathered all of the following components listed in the BOM.

## Motors

First solder the motor pins as shown in the photos below: 

<img src="https://github.com/Botronics-be/RustyRover/blob/main/.wiki/img/rustbot_mounting/48e3da9b-389f-4fbf-9d98-8dbe998bf03a.jpeg?raw=true" 
     width="400" 
     style="transform:rotate(90deg);">
<img src="https://github.com/Botronics-be/RustyRover/blob/main/.wiki/img/rustbot_mounting/c08d68ee-d37e-4b33-8f20-a45f731180bc.jpeg" 
     width="400" 
     style="transform:rotate(90deg);">

### 🔌 Power Supply Connection

Next, you need to prepare the USB power lead to connect your power bank to the motor driver.

1. **Prepare the USB Cable** Strip a standard USB cable to reveal the **Red (Positive)** and **Black (Negative)** wires. You can safely snip off the green and white data wires as they are not needed for power.

2. **Tin the Wires** For a reliable connection, lightly solder (tin) the exposed ends of the red and black wires. This prevents fraying and ensures a solid contact inside the screw terminals.

3. **Connect to the Motor Driver** * Insert the **Red wire** into the terminal marked **+** (Positive voltage).
   * Insert the **Black wire** into the terminal marked **-** (Ground/GND).
   * Tighten the terminal screws firmly to ensure the wires remain secure during robot movement.

4. **Secure the Board** Once the wiring is complete, mount the driver board to the chassis using **M2 screws**.

> [!WARNING]
> **Polarity Check:** Double-check that Red is in `+` and Black is in `-`. Reversing these can permanently damage your motor driver and your Raspberry Pi.

<img src="https://github.com/Botronics-be/RustyRover/blob/main/.wiki/img/rustbot_mounting/09d126e3-185e-48c8-9fc9-45cb60149348.jpeg" 
     width="400" 
     style="transform:rotate(90deg);">
<img src="https://github.com/Botronics-be/RustyRover/blob/main/.wiki/img/rustbot_mounting/cd70977a-22ae-478a-9025-cdf8ae6d8919.jpeg" 
     width="400" 
     style="transform:rotate(90deg);">

## Wheels

Next step will be to mount the caster wheel using M2 screws again. Motors can be mounted using  **TO DO**

<img src="https://github.com/Botronics-be/RustyRover/blob/main/.wiki/img/rustbot_mounting/5ae3a3ed-1933-49aa-aa11-fff2a2825a82.jpeg" 
     width="400" 
     style="transform:rotate(90deg);">
<img src="https://github.com/Botronics-be/RustyRover/blob/main/.wiki/img/rustbot_mounting/5fedf3f4-c578-4cdf-afd2-c155002af818.jpeg" 
     width="400" 
     style="transform:rotate(90deg);">

Motors can be mounted using the appropriate screws. (** TO DO WHICH SCREW **)

<img src="https://github.com/Botronics-be/RustyRover/blob/main/.wiki/img/rustbot_mounting/ba225ebd-7c57-4770-9037-b305f8fbf749.jpeg" 
     width="400" 
     style="transform:rotate(90deg);">
<img src="https://github.com/Botronics-be/RustyRover/blob/main/.wiki/img/rustbot_mounting/557df409-f983-47a4-80e4-2c36dcfd46d7.jpeg" 
     width="400" 
     style="transform:rotate(90deg);">

Tires are directly mounted on the shaft of the motors, you can use **TODO** screws:

<img src="https://github.com/Botronics-be/RustyRover/blob/main/.wiki/img/rustbot_mounting/8b01ea1a-3e70-41cc-afd1-488433bd9673.jpeg" 
     width="400" 
     style="transform:rotate(90deg);">


## Wiring

Connect the motor driver to your Raspberry Pi using the pinout below. 

> [!TIP]
> **Motor Direction:** If your robot moves backward or turns the wrong way during testing, simply swap the two wires of the affected motor at the screw terminals to reverse its direction.

### Logic Pinout
| Signal | Color | Connection |
| :--- | :--- | :--- |
| **VCC** | Purple | 3.3V Power |
| **GND** | White | Ground |
| **SCL** | Brown | I2C Clock |
| **SDA** | Blue | I2C Data |

### Wiring Reference Images
<img src="https://github.com/Botronics-be/RustyRover/blob/main/.wiki/img/rustbot_mounting/5b7e96c7-3008-4f57-b573-3533ecd1e2ab.jpeg?raw=true" width="400" style="transform:rotate(90deg);">

<img src="https://github.com/Botronics-be/RustyRover/blob/main/.wiki/img/rustbot_mounting/98680f7a-64af-4daf-b20c-c335da568923.jpeg?raw=true" width="400" style="transform:rotate(90deg);">
The Raspberry can now be mounted on the upper part using M2 screws. Additionnal the wiring to the motor driver can be done (following the color convention described above):

<img src="https://github.com/Botronics-be/RustyRover/blob/main/.wiki/img/rustbot_mounting/49828aff-6e17-4e9f-acef-44f1c3ebb38a.jpeg" 
     width="400" 
     style="transform:rotate(90deg);">
<img src="https://github.com/Botronics-be/RustyRover/blob/main/.wiki/img/rustbot_mounting/4ae35aba-dc82-4967-8eec-0e51218050b8.jpeg" 
     width="400" 
     style="transform:rotate(90deg);">

FINAL STEP !!! You can now mount the camera and the camera mount using M2 screws. Wire everything by making sure first that the driver shares its GND with raspberry's GND (white cable): 


<img src="https://github.com/Botronics-be/RustyRover/blob/main/.wiki/img/rustbot_mounting/Image_20260130_170734_695.jpeg" 
     width="800" 
     style="transform:rotate(90deg);">






