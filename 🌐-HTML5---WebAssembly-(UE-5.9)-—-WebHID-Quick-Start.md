Starting with **Unreal Engine 5.9**, the middleware includes experimental support for **WebAssembly (`wasm64` + `-pthread`)** using the browser's native **WebHID API** (`navigator.hid`).

Unlike desktop platforms where controllers are detected automatically at the OS level, web browsers require an explicit **WebHID permission request** to access connected PlayStation® controllers (DualSense™, DualSense Edge™, and DualShock®4).

> [!TIP]
> **New to Web/WASM on Unreal Engine 5.9?**
> Before configuring the controller, make sure your project is properly set up to build and run on the Web by following Epic Games' official guide:
> [Unreal Engine — Getting Started with UE 5.9 on the Web (WASM)](https://dev.epicgames.com/community/learning/tutorials/k8z03/unreal-engine-getting-started-with-ue-5-9-on-the-web-wasm)

---

## Blueprint Setup

In your **PlayerController** (or **Character**) Blueprint, simply add the following flow on **Event BeginPlay**:

```text
Event BeginPlay  ──▶  Request WebHID Permission
```

```text
Begin Object Class=/Script/BlueprintGraph.K2Node_CallFunction Name="K2Node_CallFunction_7" ExportPath="/Script/BlueprintGraph.K2Node_CallFunction'/Game/ThirdPerson/Blueprints/BP_ThirdPersonPlayerController.BP_ThirdPersonPlayerController:EventGraph.K2Node_CallFunction_7'"
   FunctionReference=(MemberParent="/Script/CoreUObject.Class'/Script/GamepadMiddleware.SonyGamepadSettingsProxy'",MemberName="RequestWebHIDPermission")
   NodePosX=-1200
   NodePosY=-352
   NodeGuid=5CFD41264BED6F7565EF939BC323FAA4
   CustomProperties Pin (PinId=24B6F13A4F7CC8F53949558306C622FF,PinName="execute",PinToolTip="\nExec",PinType.PinCategory="exec",PinType.PinSubCategory="",PinType.PinSubCategoryObject=None,PinType.PinSubCategoryMemberReference=(),PinType.PinValueType=(),PinType.ContainerType=None,PinType.bIsReference=False,PinType.bIsConst=False,PinType.bIsWeakPointer=False,PinType.bIsUObjectWrapper=False,PinType.bSerializeAsSinglePrecisionFloat=False,LinkedTo=(K2Node_CallFunction_6 AB9694F14D1788BA357B13BF75B6D477,),PersistentGuid=00000000000000000000000000000000,bHidden=False,bNotConnectable=False,bDefaultValueIsReadOnly=False,bDefaultValueIsIgnored=False,bAdvancedView=False,bOrphanedPin=False,)
   CustomProperties Pin (PinId=148620B54BDF63471EE4E993AA5E287E,PinName="then",PinToolTip="\nExec",Direction="EGPD_Output",PinType.PinCategory="exec",PinType.PinSubCategory="",PinType.PinSubCategoryObject=None,PinType.PinSubCategoryMemberReference=(),PinType.PinValueType=(),PinType.ContainerType=None,PinType.bIsReference=False,PinType.bIsConst=False,PinType.bIsWeakPointer=False,PinType.bIsUObjectWrapper=False,PinType.bSerializeAsSinglePrecisionFloat=False,LinkedTo=(K2Node_IfThenElse_0 944FD1CE4BEBD35ECFA617A244E0D8A5,),PersistentGuid=00000000000000000000000000000000,bHidden=False,bNotConnectable=False,bDefaultValueIsReadOnly=False,bDefaultValueIsIgnored=False,bAdvancedView=False,bOrphanedPin=False,)
   CustomProperties Pin (PinId=DE15E0134FFBAB53874F6C9CC515B156,PinName="self",PinFriendlyName=NSLOCTEXT("K2Node", "Target", "Target"),PinToolTip="Target\nSony Gamepad Settings Proxy Object Reference",PinType.PinCategory="object",PinType.PinSubCategory="",PinType.PinSubCategoryObject="/Script/CoreUObject.Class'/Script/GamepadMiddleware.SonyGamepadSettingsProxy'",PinType.PinSubCategoryMemberReference=(),PinType.PinValueType=(),PinType.ContainerType=None,PinType.bIsReference=False,PinType.bIsConst=False,PinType.bIsWeakPointer=False,PinType.bIsUObjectWrapper=False,PinType.bSerializeAsSinglePrecisionFloat=False,DefaultObject="/Script/GamepadMiddleware.Default__SonyGamepadSettingsProxy",PersistentGuid=00000000000000000000000000000000,bHidden=True,bNotConnectable=False,bDefaultValueIsReadOnly=False,bDefaultValueIsIgnored=False,bAdvancedView=False,bOrphanedPin=False,)
End Object

```
<img width="1398" height="689" alt="RequestWebHIDPermission" src="https://github.com/user-attachments/assets/c7d0dc3d-8472-4e12-85e7-59a2b62addce" />

### Step-by-Step

1. Open your **PlayerController** or **Character** Blueprint.
2. Locate the **Event BeginPlay** node.
3. Add a **`Delay Until Next Tick`** node right after `BeginPlay`.
4. Add the **`Request WebHID Permission`** node and connect it to the `Completed` execution pin.
5. Compile and save your Blueprint.

---
## Running the WASM Build

1. In the Unreal Editor, open the **Platforms** menu and go to **Project Launcher** (or select your target browser launch profile).
2. Switch the launch target to **Local Browser** or your preferred Chromium-based browser (such as **Chrome**).
3. Click **Launch** to compile and package the build.
4. Once the browser opens, look for the notification on the left side and click it to connect a gamepad via WebHID.

***
<p align="center">
  <a href="https://github.com/valotogames/Unreal-Dualsense-Pro-Docs/wiki">Back to the home</a>
</p>

