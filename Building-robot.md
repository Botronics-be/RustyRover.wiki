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

## 🏎️ Wheels & Motors

The final mechanical step is to assemble the drivetrain. This involves mounting the front caster wheel for balance and the DC motors for propulsion.

### 1. Caster Wheel
Secure the front caster wheel to the underside of the chassis. 
* **Hardware:** Use 4x **M2 screws**.
* **Tip:** Ensure the caster rotates freely 360° after tightening.

<img src="https://github.com/Botronics-be/RustyRover/blob/main/.wiki/img/rustbot_mounting/5ae3a3ed-1933-49aa-aa11-fff2a2825a82.jpeg?raw=true" width="400" style="transform:rotate(90deg);">
<img src="https://github.com/Botronics-be/RustyRover/blob/main/.wiki/img/rustbot_mounting/5fedf3f4-c578-4cdf-afd2-c155002af818.jpeg?raw=true" width="400" style="transform:rotate(90deg);">

---

### 2. Motor Installation
Mount the two DC gear motors to the rear of the chassis.
* **Hardware:** Use **M3 x 25mm** (confirm size) screws and nuts.
* **Alignment:** Ensure the motor shafts are perfectly horizontal to prevent the robot from "limping."

<img src="https://github.com/Botronics-be/RustyRover/blob/main/.wiki/img/rustbot_mounting/ba225ebd-7c57-4770-9037-b305f8fbf749.jpeg?raw=true" width="400" style="transform:rotate(90deg);">
<img src="https://github.com/Botronics-be/RustyRover/blob/main/.wiki/img/rustbot_mounting/557df409-f983-47a4-80e4-2c36dcfd46d7.jpeg?raw=true" width="400" style="transform:rotate(90deg);">

---

### 3. Tires
The tires press-fit directly onto the flat-sided (D-shaft) motor axles. 
* **Hardware:** Secure the wheels using a single **M2** (confirm size) screw into the center of the shaft to prevent them from slipping off during operation.

<img src="https://github.com/Botronics-be/RustyRover/blob/main/.wiki/img/rustbot_mounting/8b01ea1a-3e70-41cc-afd1-488433bd9673.jpeg?raw=true" width="400" style="transform:rotate(90deg);">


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


## 🧠 Raspberry Pi & Logic Integration

With the drivetrain complete, you can now mount the "brain" of the rover and finalize the logic wiring.

### 1. Mounting the Raspberry Pi
Secure the Raspberry Pi to the upper chassis plate.
* **Hardware:** Use 4x **M2 screws**.
* **Wiring:** Connect the logic wires from the motor driver to the Pi's GPIO pins following the color convention established in the [Logic & Motor Wiring](#-logic--motor-wiring) section.

<img src="https://github.com/Botronics-be/RustyRover/blob/main/.wiki/img/rustbot_mounting/49828aff-6e17-4e9f-acef-44f1c3ebb38a.jpeg?raw=true" width="400" style="transform:rotate(90deg);">
<img src="https://github.com/Botronics-be/RustyRover/blob/main/.wiki/img/rustbot_mounting/4ae35aba-dc82-4967-8eec-0e51218050b8.jpeg?raw=true" width="400" style="transform:rotate(90deg);">

---

## 📸 Final Assembly: Camera & Common Ground

The final step is to give your rover "eyes" and ensure all electrical systems share a reference point.

### 1. Camera Installation
Mount the camera module into the 3D-printed camera mount using **M2 screws**. Secure the mount to the front of the chassis.

### 2. The "Common Ground" Check
Before powering on, verify your ground connection.
* **Crucial:** Ensure the motor driver shares a **Common Ground** with the Raspberry Pi.
* **Connection:** The **White cable (GND)** must be securely connected between the driver and a GND pin on the Raspberry Pi. Without this, I2C communication will fail.

<img src="https://github.com/Botronics-be/RustyRover/blob/main/.wiki/img/rustbot_mounting/Image_20260130_170734_695.jpeg?raw=true" width="800" style="transform:rotate(90deg);">

---

## 🎉 Assembly Complete!
Your **RustyRover** is now mechanically and electrically assembled. 

**Next Step:** Head over to the **[Software Setup](link-to-your-page)** page to configure the I2C interface and run your first motor test!






