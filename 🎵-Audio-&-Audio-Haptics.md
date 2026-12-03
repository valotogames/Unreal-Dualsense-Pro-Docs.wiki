# Tutorial: Dynamic Sound Submix Registration for Audio Haptics (DualSense / DualSense Edge)

This guide documents the setup and lifecycle management for dynamic audio haptics submix registration in Unreal Engine using Blueprints and C++. It covers listening for device connection states, validating hardware identifiers, and properly registering/unregistering submix audio devices to prevent resource and memory leaks.

---

## Architecture Overview

Managing audio-driven haptics requires tracking physical connection states (USB/Bluetooth) through the engine's subsystems. The process executes as follows:

```
[BeginPlay]
     │
     ▼
[Bind to GameInstance::OnInputDeviceConnectionChange]
     │
     ▼
[Event Callback] ──► Query HardwareDeviceIdentifier (via InputDeviceSubsystem)
     │
     ├─► [State == Connected]    ──► Validate DualSense / Edge? ──► RegisterSubmixForDevice
     └─► [State != Connected]    ──► Validate DualSense / Edge? ──► UnregisterSubmixForDevice
```

---

## Step-by-Step Blueprint Implementation

### 1. Bind to Connection State Delegate (`BeginPlay`)
Initialize the device monitor as soon as the relevant actor or player controller enters the scene:
1. In the `ReceiveBeginPlay` event, retrieve the current instance via **Get Game Instance**.
2. Drag from the `GameInstance` reference and bind to the **On Input Device Connection Change** delegate using an **Assign Delegate** node (or custom event binder).
3. The generated custom event exposes three critical parameters:
   * `NewConnectionState` (`EInputDeviceConnectionState`)
   * `PlatformUserId` (`FPlatformUserId`)
   * `InputDeviceId` (`FInputDeviceId`)

### 2. Query and Validate Hardware Identity
Audio submix haptic proxies should only be registered for supported hardware (e.g., PS5 DualSense controllers) to avoid runtime errors on generic input devices:
1. Retrieve the **Input Device Subsystem** using **Get Engine Subsystem**.
2. Call **Get Input Device Hardware Identifier**, passing the `InputDeviceId` struct received from the callback.
3. Break the returned `FHardwareDeviceIdentifier` struct to expose the `HardwareDeviceIdentifier` (`FName`) pin.
4. Compare the identifier name against supported models:
   * `DualSense`
   * `DualSenseEdge`
5. Combine the equality checks using a **Boolean OR** node.

### 3. Handle Device Connection (`RegisterSubmixForDevice`)
When a verified controller connects:
1. Check the condition: `NewConnectionState == EInputDeviceConnectionState::Connected`.
2. Connect the execution pin to a branch driven by the hardware validation boolean:
   * If `True`, retrieve the target player index using **Get Player Controller ID** (passing `Self` if implemented inside a `PlayerController`).
   * Invoke the proxy method:
     ```text
     SonyGamepadHapticsProxy::RegisterSubmixForDevice(ControllerId, Submix)
     ```
   * Assign the dedicated audio submix asset (e.g., `/Game/BodyRun/Audio/Sounds/Mixers/SM_Haptics`).

### 4. Handle Disconnection & Teardown (`UnregisterSubmixForDevice`)
When the controller is disconnected, powered down, or loses connection:
1. From the connection check branch's `False` / `Else` path, confirm the disconnected device was a valid DualSense model.
2. Retrieve the respective `ControllerId`.
3. Call the proxy unregistration function to detach the audio listener and clear allocated buffers:
   ```text
   SonyGamepadHapticsProxy::UnregisterSubmixForDevice(ControllerId)
   ```

<img width="3100" alt="Register_Unregister_Submix" src="https://github.com/user-attachments/assets/7f175d66-f3d8-4e2a-96bd-4a61870fa629" />
<img width="1328" alt="EndPlay_Unregister_Submix" src="https://github.com/user-attachments/assets/59c3b330-b6c4-48c5-90b7-7263823e19b3" />

---

## Native C++ Equivalent

To avoid Blueprint overhead or centralize audio management in native code, implement the equivalent pattern inside a `PlayerController` or custom Actor Component:

### Header (`MyPlayerController.h`)
```cpp
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/PlayerController.h"
#include "GenericPlatform/GenericPlatformInputDeviceMapper.h"
#include "MyPlayerController.generated.h"

class USoundSubmix;

UCLASS()
class YOURGAME_API AMyPlayerController : public APlayerController
{
    GENERATED_BODY()

protected:
    virtual void BeginPlay() override;
    virtual void EndPlay(const EEndPlayReason::Type EndPlayReason) override;

    UPROPERTY(EditDefaultsOnly, Category = "Audio|Haptics")
    TObjectPtr<USoundSubmix> HapticsSubmix;

    UFUNCTION()
    void HandleDeviceConnectionChange(EInputDeviceConnectionState NewState, FPlatformUserId PlatformUserId, FInputDeviceId InputDeviceId);
};
```

### Source (`MyPlayerController.cpp`)
```cpp
#include "MyPlayerController.h"
#include "Kismet/GameplayStatics.h"
#include "GameFramework/InputDeviceSubsystem.h"
#include "SonyGamepadHapticsProxy.h" // Ensure Sony Gamepad Middleware plugin is included

void AMyPlayerController::BeginPlay()
{
    Super::BeginPlay();

    if (UGameInstance* GI = GetGameInstance())
    {
        GI->OnInputDeviceConnectionChange.AddDynamic(this, &AMyPlayerController::HandleDeviceConnectionChange);
    }
}

void AMyPlayerController::HandleDeviceConnectionChange(EInputDeviceConnectionState NewState, FPlatformUserId PlatformUserId, FInputDeviceId InputDeviceId)
{
    UInputDeviceSubsystem* DeviceSubsystem = UInputDeviceSubsystem::Get();
    if (!DeviceSubsystem)
    {
        return;
    }

    const FHardwareDeviceIdentifier DeviceInfo = DeviceSubsystem->GetInputDeviceHardwareIdentifier(InputDeviceId);
    const bool bIsSupportedDualSense = (DeviceInfo.HardwareDeviceIdentifier == FName("DualSense") || 
                                       DeviceInfo.HardwareDeviceIdentifier == FName("DualSenseEdge"));

    if (!bIsSupportedDualSense)
    {
        return;
    }

    const int32 ControllerId = UGameplayStatics::GetPlayerControllerID(this);

    if (NewState == EInputDeviceConnectionState::Connected)
    {
        if (HapticsSubmix)
        {
            USonyGamepadHapticsProxy::RegisterSubmixForDevice(ControllerId, HapticsSubmix);
        }
    }
    else
    {
        USonyGamepadHapticsProxy::UnregisterSubmixForDevice(ControllerId);
    }
}

void AMyPlayerController::EndPlay(const EEndPlayReason::Type EndPlayReason)
{
    // Clean up submix listeners on level transition or destruction
    const int32 ControllerId = UGameplayStatics::GetPlayerControllerID(this);
    USonyGamepadHapticsProxy::UnregisterSubmixForDevice(ControllerId);

    Super::EndPlay(EndPlayReason);
}
```

***
<p align="center">
  <a href="https://github.com/valotogames/Unreal-Dualsense-Pro-Docs/wiki">Back to the home</a>
</p>