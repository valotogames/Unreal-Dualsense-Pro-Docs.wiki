Test and tune effects while holding the physical controller without stopping gameplay.

📥 [Download the Quick Starter Project (.zip)](https://drive.google.com/file/d/1rJAei4FxjmwSmKY2sDgh00zI42VWvw8r/view?usp=drive_link)

[Open this link in a new tab to convert decimals from 0 to 255 to hexadecimal.](https://www.rapidtables.com/convert/number/hex-to-decimal.html?x=fb)

### Step 1: Entering Play In Editor (PIE)
1. Click **Play** (`Alt + P`) in the main Unreal Engine toolbar.
2. Eject from the character (`F8`) or click on the **Outliner** window.
3. In the **Outliner**, search for and select **`BP_ThirdPersonPlayerController0`**.

### Step 2: Real-Time Adaptive Triggers (`Triggers` Category)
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

### Step 3: Vibration Mode & Hardware Stiffness (`Report` Category)
* **Vibration Mode:** Switch between `Default` (standard rumble) and advanced audio haptic routing.
* **Rumble Stiffness:** Dynamically scale global motor amplitude (e.g., `Off (100%)`, `50%`, `Muted`).
* **Trigger Stiffness:** Adjust global adaptive trigger motor strength without altering byte values.

### Step 4: Triggering Force Feedback Tests
* Under **Force Feedback Tests**, toggle the **`Play Force Feedback`** checkbox.
* The engine will immediately play the **`FF_Player`** asset, firing both the configured curve vibration and setting the LED lightbar color.

---

<img width="1440" alt="Live-Prototype" src="https://github.com/user-attachments/assets/e28ed961-2b34-4cfe-b5ff-9b87e6b9a766" />

---


***
<p align="center">
  <a href="https://github.com/valotogames/Unreal-Dualsense-Pro-Docs/wiki">Back to the home</a>
</p>