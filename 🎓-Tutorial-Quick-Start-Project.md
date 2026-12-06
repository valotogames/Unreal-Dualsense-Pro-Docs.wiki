Learn how to configure native Unreal Engine Force Feedback curves, customize controller lightbar colors, and fine-tune DualSense™ Adaptive Trigger effects in real time directly inside the Unreal Editor without writing code or recompiling Blueprints.

📥 **[Download the Quick Starter Project (.zip)](https://drive.google.com/file/d/1rJAei4FxjmwSmKY2sDgh00zI42VWvw8r/view?usp=drive_link)**

<a target="_blank" href="https://www.rapidtables.com/convert/number/hex-to-decimal.html?x=fb">Open this link in a new tab to convert decimals from 0 to 255 to hexadecimal.</a>

---

## 📁 1. Project Structure & Core Assets

In your project Content Browser, all necessary logic and assets are isolated inside `Content/ThirdPerson/Blueprints`:

* **`BP_ThirdPersonCharacter`**: Handles player character movement, animation, and physical mesh interaction.
* **`BP_ThirdPersonGameMode`**: Defines default game rules and assigns the custom player controller.
* **`BP_ThirdPersonPlayerController`**: The central controller exposing real-time properties for live trigger manipulation and haptic testing.
* **`FF_Player`**: Native Unreal Engine `Force Feedback Effect` asset containing vibration curves and lightbar device properties.

---

## ⚙️ 2. Configuring Native Force Feedback & Lightbar (`FF_Player`)

The plugin integrates seamlessly with Unreal Engine's native haptics pipeline (`UForceFeedbackEffect`), allowing full control over motor curves and LED hardware.

### Step 2.1: Base Vibration Curves
1. Open the **`FF_Player`** asset from the Content Browser.
2. In the **Details** panel under **Info**, set the overall **Duration** (e.g., `8.0` seconds).
3. Under **Force Feedback Effect > Channel Details**:
   * Add an element to the array (`Index [0]`).
   * Enable the target motors: **Affects Left Large**, **Affects Left Small**, **Affects Right Large**, and **Affects Right Small**.
   * Adjust the curve graph to shape vibration intensity over time (0.0 to 1.0).

### Step 2.2: Per-Device Overrides (DualShock®4 Support)
To customize vibration intensity specifically for older hardware:
1. Under **Per Device Overrides**, add a new map element.
2. Set the key to **`DualShock4`**.
3. Configure custom **Channel Details** with a dedicated amplitude curve (e.g., scaling the peak intensity to `0.12`) to match the vibration response of the DualShock 4 motor architecture.

### Step 2.3: Dynamic Lightbar Color
1. Under **Device Properties**, add an element to the array.
2. Select **`Device Color (Static)`**.
3. Choose the target RGB color for the controller's LED lightbar (compatible with both DualSense™ and DualShock®4).

---

## 🕹️ 3. Live Prototyping in the Editor (PIE)

Test and tune effects while holding the physical controller without stopping gameplay.

### Step 3.1: Entering Play In Editor (PIE)
1. Click **Play** (`Alt + P`) in the main Unreal Engine toolbar.
2. Eject from the character (`F8`) or click on the **Outliner** window.
3. In the **Outliner**, search for and select **`BP_ThirdPersonPlayerController0`**.

### Step 3.2: Real-Time Adaptive Triggers (`Triggers` Category)
In the **Details** panel on the right, locate the **`Dual Sense`** section:

1. **Effect:** Select your desired trigger profile from the dropdown:
   * `Off`: Disables resistance.
   * `Continuous`: Constant baseline resistance.
   * `Automatic Gun`: Simulates automatic weapon recoil, cycle frequency, and kickback.
   * `Machine`: Simulates mechanical or vehicle vibration.
   * `Custom`: Allows granular, 11-byte low-level control.
2. **Byte Fine-Tuning:**
   * **Byte 1 & Byte 2 (`Value: 255.0`):** Define the starting position and primary resistance threshold.
   * **Byte 6 (`Value: 255.0`):** Sets the peak recoil force when the trigger breaks past the threshold.
   * **Byte 9 (`Value: 7.0`):** Governs cycle frequency and mechanical repetition timing.
   
> 💡 *As you adjust any byte value in the Details panel, feel the trigger instantly adjust its mechanical resistance under your finger in real time.*

### Step 3.3: Vibration Mode & Hardware Stiffness (`Report` Category)
* **Vibration Mode:** Switch between `Default` (standard rumble) and advanced audio haptic routing.
* **Rumble Stiffness:** Dynamically scale global motor amplitude (e.g., `Off (100%)`, `50%`, `Muted`).
* **Trigger Stiffness:** Adjust global adaptive trigger motor strength without altering byte values.

### Step 3.4: Triggering Force Feedback Tests
* Under **Force Feedback Tests**, toggle the **`Play Force Feedback`** checkbox.
* The engine will immediately play the **`FF_Player`** asset, firing both the configured curve vibration and setting the LED lightbar color.

---

<img width="1440" alt="Live-Prototype" src="https://github.com/user-attachments/assets/e28ed961-2b34-4cfe-b5ff-9b87e6b9a766" />

---


## 🔌 4. Seamless Hot-Swapping

You can disconnect the USB cable or power off Bluetooth at any time during this live test:
* **Automatic Detection:** The middleware captures native engine connection events and transfers runtime input state automatically.
* **Zero Crashes:** Hot-swapping between a black DualSense, a white DualSense, or a DualShock 4 requires no editor restart, ensuring continuous gameplay testing.

***
<p align="center">
  <a href="https://github.com/valotogames/Unreal-Dualsense-Pro-Docs/wiki">Back to the home</a>
</p>