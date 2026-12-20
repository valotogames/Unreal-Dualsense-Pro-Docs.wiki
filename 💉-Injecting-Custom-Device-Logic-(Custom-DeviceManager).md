You can extend `GCDevice::DeviceManager` directly in your game module to customize input handling, touch gestures, motion filtering, haptics, or device property events without modifying the middleware source. Because `DeviceManager` already implements Unreal Engine's `IInputDevice` and `IHapticDevice` interfaces, your subclass inherits native integration with Force Feedback, Haptic Feedback Effects, Enhanced Input, and device properties out of the box—you only override the virtual methods you need to change.

> [!IMPORTANT]
> **Critical Hooks When Overriding `Tick` or `SetDeviceProperty`**
> - **`Tick(float DeltaTime)`:** If you override `Tick`, keep calling `Registry->PushQueueUpdateInput(PluginSettings::PollInterval)` on your poll interval (and `DiscoverDevices` where platform-specific polling is required, such as `PLATFORM_WASM`). Skipping `PushQueueUpdateInput` stalls queued input updates.
> - **`SetDeviceProperty(int32 ControllerId, const FInputDeviceProperty* Property)`:** Handle `Request_Device_Update` (triggered by engine/OS device-change notifications such as `WM_DEVICECHANGE`) and call `FDeviceRegistry::Get()->DiscoverDevices(2.f)` so newly connected or swapped controllers are detected promptly.

## Overridable `DeviceManager` Surface

- **Lifecycle & Frame Loop:** `Tick`, `SendControllerEvents`, `SetMessageHandler`, `Exec`
- **Native Feedback & Capabilities (`IInputDevice` / `IHapticDevice`):** `SupportsForceFeedback`, `SetChannelValues`, `SetChannelValue`, `SetDeviceProperty`, `SetLightColor`, `ResetLightColor`, `SetHapticFeedbackValues`, `GetHapticFrequencyRange`, `GetHapticAmplitudeScale`, `GetHapticDevice`, `IsGamepadAttached`
- **Device Mapping & Events:** `OnUserLoginChangedEvent`, `OnBeforeMapInputDeviceToUser`, `OnBeforeDisconnectDevice`, `CheckEvents`, `CheckButtonInput`
- **Sensors & Touch:** `SensorsImpl`, `TouchpadImpl` (plus `mutable` per-device state maps such as `DeviceTouchStates`, `DeviceButtons`, `FilterSensors`, `PSButtonHoldTimes`, `VibrationChanges`)

### Custom implementation example:

```.ini
"Plugins": [
	{
		"Name": "GamepadMiddleware",
		"Enabled": true,
		"SupportedTargetPlatforms": [
			"Win64"
		]
	}
]
```

1. Create your custom class inheriting from `DeviceManager`:

```cpp
#include "DeviceManager.h"
#include "Modules/ModuleManager.h"
#include "GamepadMiddleware.h"

using namespace GCDevice;

class FMyCustomDeviceManager : public DeviceManager
{
public:
    using DeviceManager::DeviceManager;

    /** 
     * Map to track the previous frame's touch state per DeviceID.
     * Marked as 'mutable' so it can be updated within const methods.
     */
    mutable TMap<int32, bool> DeviceTouchStates;

    virtual void Tick(float DeltaTime) override
	{
		const FDeviceRegistry* Registry = FDeviceRegistry::Get();
		if (!Registry)
		{
			return;
		}

		PollAccumulator += DeltaTime;
		if (PollAccumulator >= PluginSettings::PollInterval)
		{
			PollAccumulator = 0.f;
			// Required to flush queued input updates into the manager pipeline.
			Registry->PushQueueUpdateInput(PluginSettings::PollInterval);
		}
	}

	virtual void SetDeviceProperty(int32 ControllerId, const FInputDeviceProperty* Property) override
	{
		if (!Property)
		{
			return;
		}

		static const FName RequestDeviceUpdateName(TEXT("Request_Device_Update"));
		if (Property->Name == RequestDeviceUpdateName)
		{
			if (FDeviceRegistry* Registry = FDeviceRegistry::Get())
			{
				Registry->DiscoverDevices(2.f);
			}
			return;
		}
	}

    // --- Touchpad implementation ---
    virtual void TouchpadImpl(FInputContext& FrameInput, const FPlatformUserId UserId,
                              const FInputDeviceId InputDeviceId, float DeltaTime) const override
    {
        FDeviceRegistry* Registry = FDeviceRegistry::Get();
        if (!Registry)
        {
            return;
        }

        auto LibraryInstance = Registry->GetLibraryInstance(InputDeviceId);
        if (!LibraryInstance)
        {
            return;
        }

        auto TouchLibraryInstance = LibraryInstance->GetIGamepadTouch();
        if (!TouchLibraryInstance)
        {
            return;
        }

        // --- 1. Touch Handling ---
        if (TouchLibraryInstance->IsEnabledTouch() && !TouchLibraryInstance->IsEnabledGesture())
        {
            // --- 1. Your implementation touchpad (Unreal Message Handler) ---
            MessageHandler.Get().OnTouchStarted(nullptr, FVector2D(FrameInput.TouchPosition.X, FrameInput.TouchPosition.Y), 1.f, 0, UserId, InputDeviceId);
        }

        // --- 2. Gesture Mapping (Two-Finger Zoom) ---
        if (TouchLibraryInstance->IsEnabledGesture() && PluginSettings::GestureEvent == EGamepadGestureEvent::Zoom)
        {
            // Handle Zoom gesture logic
        }
    }

    // --- Gyroscope, Accel, Tilt ---
    virtual void SensorsImpl(FInputContext& FrameInput, const FPlatformUserId UserId, 
                            const FInputDeviceId InputDeviceId, float DeltaTime) const override
    {
        FDeviceRegistry* Registry = FDeviceRegistry::Get();
        if (!Registry)
        {
            return;
        }

        auto LibraryInstance = Registry->GetLibraryInstance(InputDeviceId);
        if (!LibraryInstance)
        {
            return;
        }

        auto SensorLibraryInstance = LibraryInstance->GetIGamepadSensors();
        if (!SensorLibraryInstance)
        {
            return;
        }

        if (!SensorLibraryInstance->IsEnabledMotionSensor())
        {
            return;
        }

        // Your logic processing the sensor data and sending it to Unreal's message handler
        // Example:
        // FQuat UnrealTilt = ...;
        // FQuat UnrealGyro = ...;
        // FVector UnrealAccel = ...;
        // MessageHandler.Get().OnMotionDetected(UnrealTilt, UnrealGyro, RawSensorQuat.GetUpVector(), UnrealAccel, UserId, InputDeviceId);
    }
};

```

2. Register your custom factory in your Game Module:
```cpp
class FMyProject : public FDefaultGameModuleImpl {
public:
    virtual bool IsGameModule() const override { return true; }

    virtual void StartupModule() override {
        FGamepadMiddlewareModule::SetCustomInputDeviceFactory([](const TSharedRef<FGenericApplicationMessageHandler>& InHandler)
        {
            UE_LOG(LogTemp, Log, TEXT("MyProject Game Module: Init FMyCustomDeviceManager."));
            return MakeShared<FMyCustomDeviceManager>(InHandler);
        });
    }
};

IMPLEMENT_PRIMARY_GAME_MODULE( FMyProject, MyProject, "MyProject" );
```


3. Build Configuration
   Ensure your project's Build.cs includes the middleware module and enables C++20 support:
```csharp
public class MyProject : ModuleRules
{
    public MyProject(ReadOnlyTargetRules Target) : base(Target)
    {
        PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs;
        
        // Required for Concepts and Policy-Based architecture
        CppStandard = CppStandardVersion.Cpp20;

        PublicDependencyModuleNames.AddRange(new string[] {
            ...
            "GamepadMiddleware"
        });
    }
}
```

***
<p align="center">
  <a href="https://github.com/valotogames/Unreal-Dualsense-Pro-Docs/wiki">Back to the home</a>
</p>
