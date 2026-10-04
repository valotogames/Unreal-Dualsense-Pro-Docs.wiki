<div align="center">
<img width="900"  alt="DualSense Controller" src="https://github.com/user-attachments/assets/658838d2-b19f-477e-a57c-ce038557f449" />
</div>

<h1 align="center">Middleware Unreal-Dualsense-Pro Documentation</h1>
<p align="center">
Your complete guide to integrating DualSense™ and DualShock®4 immersive features into your Unreal Engine projects.</p>
<p align="center">
 A detailed document with real-world application projects will be available soon.
</p>

## 🚀 Getting Started

> [!IMPORTANT]
> [[⚠ Breaking Changes: Core Module Rename (v3.1.0 & v2.7.0)]]

### Quick Installation

Go to the official page on the Unreal Engine Marketplace (FAB): **[Middleware v3.1.0 - FAB](https://www.fab.com/listings/d0836635-91a8-42cb-a78f-d34456cc042c)**

Access is not automated by FAB. You must fill out our [Access Form](https://forms.gle/vvCwZrnkHgMpshc48) with your GitHub username and the Order ID from your FAB purchase receipt. Once verified, you will receive an invitation to the private repository **Unreal-Dualsense-Pro**.

### Input Configuration

To enable hardware recognition for PlayStation controllers, include the following hardware device definitions in your configuration:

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

```

## 🎓 Tutorials
* [[⌨️🎮 Unreal Engine 5: Common UI & Enhanced Input Setup Guide]]: This guide explains how to configure Unreal Engine 5's Common UI alongside the Enhanced Input system to achieve real-time controller hot-swapping and dynamic input icon updates.

* [[🎯 Tutorial: Basic Gyro Aim Implementation]]: Learn how to translate raw gyroscope sensor data into high-precision camera controls.

* [💣 Triggers tutorial, download project](https://drive.google.com/file/d/1Ypu6ruRzrUQni4K5WQ8aMXIc-ocVIDFh/view?usp=sharing)

## 🛠️ Workflow: Live Haptic Prototyping (Console to Blueprint)
This complete workflow is detailed in the following guides:

* **[[💥 Managing Custom Triggers with Data Tables]]:** Learn to store and use your effects in Blueprints.

* **[[🎮 DualSense Trigger Effects: Console Commands & HEX Reference]]:** Learn to find and test effects using the console.

## 🧩 Extending Middleware

* **[[💉 Injecting Custom Device Logic (Custom DeviceManager)]]** 

* **[[🕹️ Extending for Other Platforms (e.g., PlayStation)]]** 

***
<p align="center">
  <a href="https://github.com/valotogames/Unreal-Dualsense-Pro-Docs">Back to the Main Repository</a>
</p>


