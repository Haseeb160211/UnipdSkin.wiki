# Getting Started with UnipdSkin

This guide will walk you through setting up the **UnipdSkin** library, connecting the hardware, and running the visualization software to see your flexible skin in action.

---

## 1. Prerequisites

Before you begin, ensure you have the following installed:

* **[Arduino IDE](https://www.arduino.cc/en/software)** (to program the microcontroller)
* **[Processing 4](https://processing.org/download)** (to run the visualization dashboard)

---

## 2. Hardware Connection

Connect your microcontroller (Arduino) to the [Muca Board](https://muca.cc/shop/muca-breakout-6) (FT5x06 controller) using the I2C bus:

* **VCC** → 3.3V
* **GND** → GND
* **SDA** → SDA Pin (Pin A4 on Arduino UNO)
* **SCL** → SCL Pin (Pin A5 on Arduino UNO)

> **Note:** Use short wires to ensure stable I2C communication at 400kHz.

![WhatsApp Image 2026-01-15 at 1 55 21 AM](https://github.com/user-attachments/assets/702edcd3-d255-4f11-b52b-3a6ff45ed8c5)


---

## 3. Library Installation

1.  Download this repository.
2.  Move the `UnipdSkin` folder into your Arduino libraries directory:
    * **Windows:** `Documents\Arduino\libraries\`
    * **Mac/Linux:** `Documents/Arduino/libraries/`


---

## 4. Upload Firmware (Arduino)

1.  Open Arduino IDE.
2.  Go to **File > Examples > UnipdSkin > UnipdSkin_ComputerVision**.
3.  Select your Board and Port.
4.  Click **Upload**.
5.  **Important:** Close the Arduino Serial Monitor so the port is free for Processing.

---

## 5. Run Visualization (Processing)

1.  Navigate to the `UnipdSkin_ComputerVision_Processing` folder inside the library.
2.  Open **`UnipdSkin_Processing.pde`**.
3.  Install the required libraries in Processing (**Sketch > Import Library > Add Library**):
    * `ControlP5`
    * `OpenCV for Processing`
    * `BlobDetection`
4.  Run the sketch!

---

## 6. Using the Interface

Once the system is running, you will see the **Dashboard**. Here is how to use the controls:


### **Signal Processing**
* **MIN/MAX THRESH:** Adjusts the contrast of the heatmap.
* **CALIBRATE (C):** Recalculates the baseline. *Do not touch the sensor while clicking this!*
* **NOISE GATE:** Filters out low-level static noise to prevent flickering.

### **Visualization Modes**
* **LANCZOS4 vs CUBIC:** Choose "Lanczos4" for smooth, high-quality upscaling or "Cubic" for speed.
* **BINARY VIEW:** Toggles between the raw grayscale heatmap and the black/white threshold view.
* **BLOB THRESH:** Adjusts the sensitivity for detecting a "touch" event.

---

## 7. Results: Multi-Touch Tracking

When **"SHOW BLOBS"** is enabled, the system will identify touch points with green contours and red tracking dots.

* **Green Lines:** The contour of the contact area.
* **Red Dots:** The calculated centroid (x, y) of the touch.