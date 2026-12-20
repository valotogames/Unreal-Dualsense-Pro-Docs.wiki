<p align="center">
  <a href="https://www.youtube.com/@rafaelvaloto26" target="_blank" rel="noopener noreferrer">
     <img width="100%" alt="Gemini_Generated_Image_nr41wqnr41wqnr41" src="https://github.com/user-attachments/assets/5a32c630-86a0-4347-af70-b0c0c4d793a4" />


<img width="10%" alt="2x1_As_CopyGemini_Generated_Image_c71b4ecdb7d1c64e" src="https://github.com/user-attachments/assets/e21c9f00-8870-489d-90a8-a6b52a687cee" />

  </a>
</p>

<h1 align="center">Documentation</h1>
<p align="center">
Your complete guide to integrating DualSense™ and DualShock®4 immersive features into your Unreal Engine projects.</p>
<p align="center">
  <a target="_blank" href="https://discord.gg/6x5NQMqTK" style="text-decoration: none; font-size: 16px;">
    <img src="https://img.icons8.com/color/48/000000/discord-logo.png" alt="Discord" width="24" height="24" style="vertical-align: middle; margin-right: 8px;"/>
    <b>Join our Discord server!</b>
  </a>
</p>

<p align="center">
<a target="_blank" href="https://www.fab.com/listings/d0836635-91a8-42cb-a78f-d34456cc042c">
Go to the official page on the Unreal Engine Marketplace</a>
</p>

<p align="center"> 📦 Engine Compatibility: 5.2 through 5.9 </p>

---

### 🚀 Quick Start Project: Real-Time Triggers & Force Feedback

Get hands-on in under 60 seconds. Download our pre-configured interactive testbed designed to let you feel Adaptive Triggers live-tuning, native Unreal Force Feedback curves, and controller hot-swapping directly in the Editor (PIE) without writing code or restarting the engine.

- 🎯 **Real-Time Trigger Prototyping:** Switch between Automatic Gun, Machine, and Resistance modes and tweak stiffness/frequencies live while holding the controller.
- ⚙️ **Native Curve-Based Vibration:** Experience standard `UForceFeedbackEffect` curves and direct motor vibration integrated into Unreal Engine's native systems.
- 💡 **Dynamic Lightbar Color:** Change and trigger DualSense™ and DualShock®4 RGB LEDs dynamically on game events.
- 🔌 **Seamless Hot-Swapping:** Disconnect and reconnect DualSense or DualShock 4 controllers mid-game with zero crashes or editor freezes.

📥 **[Download the Quick Starter Project (.zip)](https://drive.google.com/file/d/1rJAei4FxjmwSmKY2sDgh00zI42VWvw8r/view?usp=drive_link)**

🎓 **[Tutorial Quick Start Project - Follow along with the tutorial](https://github.com/valotogames/Unreal-Dualsense-Pro-Docs/wiki/%F0%9F%8E%93-Tutorial-Quick-Start-Project)**

---

### ⌨️🎮 CommonUI & Enhanced Input Example Project

- 🎮 Automatic Device & Icon Swapping: Dynamically updates HUD and UI action icons in real time when switching between PS5 (DualSense), PS4 (DualShock 4), Xbox, and Keyboard/Mouse.

- 🧭 HUD & Menu Widget Ready: Built on a Platformer template with an interactive Player HUD, using the exact same CommonUI architecture applicable to Menu Widgets and focus navigation.

- 🎛️ Enhanced Input Integration: Runs alongside Unreal Engine's standard Input Mapping Contexts without hijacking XInput or conflicting with other connected devices.

📥 **[Download the CommonUI Example Project (.zip)](https://drive.google.com/file/d/109lAUyw8JOIwYF0VNh0B7aQbg21zIhtF/view?usp=drive_link)**

🎓 **[Tutorial Unreal Engine 5: Common UI & Enhanced Input Setup Guide](https://github.com/valotogames/Unreal-Dualsense-Pro-Docs/wiki/%E2%8C%A8%EF%B8%8F%F0%9F%8E%AE-Unreal-Engine-5%3A-Common-UI-%26-Enhanced-Input-Setup-Guide)**

---

### 🌐 HTML5 / WebAssembly (UE 5.9) — WebHID

Run PlayStation® controllers natively in the browser using **Unreal Engine 5.9** (`wasm64` + `-pthread`) and the **WebHID API** (`navigator.hid`).

- 🔌 **Zero-Friction Browser Bridge:** Request WebHID permissions directly from Blueprint (`Request WebHID Permission`) on `BeginPlay` or from a UI button.
- ⚡ **Multi-Threaded `wasm64`:** Connects browser HID input/output reports directly to `GamepadCore` with low-latency shared memory.

🎓 **[Tutorial: HTML5 / WebAssembly (UE 5.9) — WebHID Quick Start](https://github.com/valotogames/Unreal-Dualsense-Pro-Docs/wiki/%F0%9F%8C%90-HTML5---WebAssembly-%28UE-5.9%29-%E2%80%94-WebHID-Quick-Start)**

---

### 🎮 Advanced Example Project (Unreal Engine 5.8)

Get started quickly with our comprehensive example project designed specifically for Unreal Engine 5.8. This project provides fully implemented, production-ready examples for advanced PlayStation controller integration.

* 👆 Touchpad: Precise absolute coordinate tracking, zoom gestures events.
* 🔊 Audio: Sound routing specifically directed to the controller's built-in speaker.
* 📳 Haptics: Advanced, high-fidelity haptic feedback for the DualSense.
* 🧭 Gyroscope & Motion: Motion tracking integration for camera control, steering, or precision aiming.
* 🔫 Adaptive Triggers: Weapon recoil for DualSense.

📥 **[Download the UE 5.8 Example Project (.zip)](https://drive.google.com/file/d/1OUxrr16t-mME3Ag3yEj7mxB4a0Xhsi4_/view?usp=drive_link)**

🎓 **[Tutorial Dynamic Sound Submix Registration for Audio Haptics (DualSense / DualSense Edge)](https://github.com/valotogames/Unreal-Dualsense-Pro-Docs/wiki/%F0%9F%8E%B5-Audio-%26-Audio-Haptics)** 

## 🕹️ Input Settings

To enable hardware recognition for PlayStation controllers, include the following hardware device definitions in your configuration `DefaultInput.ini`

```.ini
; Windows platform
[InputPlatformSettings_Windows InputPlatformSettings] 
+HardwareDevices=(InputClassName="GCDevice::DeviceManager",HardwareDeviceIdentifier="DualSense",PrimaryDeviceType=Gamepad,SupportedFeaturesMask=260)
+HardwareDevices=(InputClassName="GCDevice::DeviceManager",HardwareDeviceIdentifier="DualSenseEdge",PrimaryDeviceType=Gamepad,SupportedFeaturesMask=260)
+HardwareDevices=(InputClassName="GCDevice::DeviceManager",HardwareDeviceIdentifier="DualShock4",PrimaryDeviceType=Gamepad,SupportedFeaturesMask=260)

; Linux platform
[InputPlatformSettings_Linux InputPlatformSettings]
+HardwareDevices=(InputClassName="GCDevice::DeviceManager",HardwareDeviceIdentifier="DualSense",PrimaryDeviceType=Gamepad,SupportedFeaturesMask=260)
+HardwareDevices=(InputClassName="GCDevice::DeviceManager",HardwareDeviceIdentifier="DualSenseEdge",PrimaryDeviceType=Gamepad,SupportedFeaturesMask=260)
+HardwareDevices=(InputClassName="GCDevice::DeviceManager",HardwareDeviceIdentifier="DualShock4",PrimaryDeviceType=Gamepad,SupportedFeaturesMask=260)

; Mac platform
[InputPlatformSettings_Mac InputPlatformSettings]
+HardwareDevices=(InputClassName="GCDevice::DeviceManager",HardwareDeviceIdentifier="DualSense",PrimaryDeviceType=Gamepad,SupportedFeaturesMask=260)
+HardwareDevices=(InputClassName="GCDevice::DeviceManager",HardwareDeviceIdentifier="DualSenseEdge",PrimaryDeviceType=Gamepad,SupportedFeaturesMask=260)
+HardwareDevices=(InputClassName="GCDevice::DeviceManager",HardwareDeviceIdentifier="DualShock4",PrimaryDeviceType=Gamepad,SupportedFeaturesMask=260)

; Web platform UE 5.9
[InputPlatformSettings_Wasm InputPlatformSettings]
+HardwareDevices=(InputClassName="GCDevice::DeviceManager",HardwareDeviceIdentifier="DualSense",PrimaryDeviceType=Gamepad,SupportedFeaturesMask=260)
+HardwareDevices=(InputClassName="GCDevice::DeviceManager",HardwareDeviceIdentifier="DualSenseEdge",PrimaryDeviceType=Gamepad,SupportedFeaturesMask=260)
+HardwareDevices=(InputClassName="GCDevice::DeviceManager",HardwareDeviceIdentifier="DualShock4",PrimaryDeviceType=Gamepad,SupportedFeaturesMask=260)
```

## 🛠️ Live Haptic Prototyping (PIE or Console)

Live Prototyping (PIE)
* **[[🕹️ Live Prototyping in the Editor (PIE)]]:** As you adjust any byte value in the Details panel, feel the trigger instantly adjust its mechanical resistance under your finger in real time.

Console Commands & HEX Reference
* **[[🎮 DualSense Trigger Effects: Console Commands & HEX Reference]]:** Learn to find and test effects using the console.

## 🧩 Extending Middleware 

### 🎮 Inputs

* **[[💉 Injecting Custom Device Logic (Custom DeviceManager)]]** 

### 💻 Platforms

* **[[🐧 Linux Custom Hardware Integration]]**

* **[[🍎 macOS Custom Hardware Integration]]**

* **[[🕹️ Extending for Other Platforms (e.g., PlayStation)]]** 

### 🎵 Audio

* **[[🎵 Custom Audio Policy Integration]]** 


## 🚀 Production Build (Shipping)

To learn how to generate your production license and safely import the binaries to package your final game (Shipping Build) with the Unreal Build Tool (UBT), please read the complete guide:

🔗 **[Read the Full License Generation Guide](https://github.com/valotogames/Unreal-Dualsense-Pro-Docs/wiki/%F0%9F%94%90-License-Generation-%E2%80%94-Controller-Support-v1,-v2-and-v3)**

***
<p align="center">
  <a href="https://github.com/valotogames/Unreal-Dualsense-Pro-Docs">Back to the Main Repository</a>
</p>



