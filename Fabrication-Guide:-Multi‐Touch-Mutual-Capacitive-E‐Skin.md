# Fabrication Guide: Multi-Touch Mutual Capacitive E-Skin

This guide outlines the fabrication protocol for creating a flexible, multi-touch electronic skin suitable for robotic applications. The design relies on a mutual capacitance grid structure formed by orthogonal copper wires.

## 1. Materials and Tools Required

To replicate this sensor, you will need the following materials:

* **Electrodes:** Insulated Copper Wire (AWG 24). Chosen for flexibility and conductivity.
* **Substrate/Base:** Thin flexible plastic sheet combined with **Polyester Fiber Foam**. The foam provides a compliant structure, which is critical for conformability and force response.
* **Dielectric/Adhesion:** Standard PVC electric tape. Acts as both a mechanical fixative and a dielectric insulator between the electrode layers.
* **Alignment Tool:** A wooden cardboard jig with pre-drilled guide holes (8 mm spacing) to ensure precise wire alignment.
* **Connectivity:** Dupont female connectors (2.54 mm pitch) for interfacing with the microcontroller.


---

## 2. Fabrication Procedure

### Step 1: Alignment Jig Preparation
The first critical step is preparing the alignment jig to ensure the sensor grid's geometry is precise.
* Use a wooden cardboard sheet as the sacrificial base.
* Drill guide holes at fixed intervals (8 mm pitch) along the edges. These holes serve as anchors to keep wires straight and taut during construction.

![Alignment Jig Preparation - Copy](https://github.com/user-attachments/assets/8ddf0664-0a44-4f35-a140-c96c847ff163)


### Step 2: Base Layer Integration
Create the structural foundation for the sensor.
* Place a **thin, flexible plastic sheet** directly onto the wooden jig.
* *Note:* The polyester foam is **not** applied yet; it will be inserted later to act as the compressibility layer.

![Base Layer Integration - Copy](https://github.com/user-attachments/assets/136cb1fb-4f27-4a70-beb7-44378a3d74a8)


### Step 3: First Electrode Layer (Tx)
Install the **Transmit (Tx)** electrodes, which generate the electric field.
* **Weaving:** Thread AWG 24 copper wire through the horizontal guide holes.
* **Tensioning:** Tighten the wires to ensure they remain parallel.
* **Fixation:** Apply a layer of **PVC electric tape** over the wires. This secures them to the base and acts as a dielectric spacer for the next layer.

<img width="787" height="322" alt="first layer" src="https://github.com/user-attachments/assets/d76581e4-67df-4989-a234-19cccba7249d" />


### Step 4: Second Electrode Layer (Rx)
Install the **Receive (Rx)** electrodes to complete the cross-bar array.
* **Weaving:** Thread copper wire through the vertical guide holes, running orthogonal (perpendicular) to the Tx layer.
* **Grid Formation:** The intersection of Tx and Rx wires creates the capacitive sensing points. The PVC tape from the previous step ensures they do not electrically short.

<img width="777" height="305" alt="second layer" src="https://github.com/user-attachments/assets/5c2928dd-770d-4d11-86eb-f677364f5296" />


### Step 5: Encapsulation and Release
Secure the grid and prepare the sensor for removal.
* **Final Fixation:** Apply a final layer of PVC electric tape over the Rx wires to encapsulate the entire grid.
* **Release:** Carefully cut the wires at the edges of the guide holes to free the sensor grid from the wooden jig.
* **Termination:** Strip the insulation from the exposed wire ends and crimp them to **Dupont female connectors** (2.54 mm). This allows for modular connection to the MCU.

<img width="751" height="300" alt="step 5" src="https://github.com/user-attachments/assets/94eeb81a-b5fb-4bc3-afac-0550597fa694" />


### Step 6: Attaching the Foam Layer
Integrate the compressibility layer to enable pressure sensitivity.
* Insert the **polyester fiber foam** layer beneath the flexible plastic sheet.
* **Function:** The foam acts as a deformable cushion, allowing the sensor to adapt to the contact shape. Under load, the contact area expands, enabling the software to estimate interaction intensity through spatial signal integration.

![foam - Copy](https://github.com/user-attachments/assets/ef44ff74-2efa-40ac-b825-b2e1fd7578ec)


### Step 7: System Integration
The sensor is now ready for data acquisition.
* Connect the Dupont connectors to the **FT5316DME / FT5x06 Microcontroller Unit (MCU)**.
* The MCU reads raw capacitance data and transmits it to an **Arduino** via I2C/Serial.
* The Arduino relays the data to the **Processing environment** for visualization.

---
*Based on the Unipd Robotics Thesis Fabrication Protocol.*
