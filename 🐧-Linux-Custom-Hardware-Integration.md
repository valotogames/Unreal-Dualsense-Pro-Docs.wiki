
The middleware features a decoupled architecture using Policy-Based Design, allowing developers to seamlessly integrate custom platform implementations.

The primary advantage of this architecture is that you do not need to modify the middleware's core source code. You can simply inject your Linux-specific implementation during the application startup.

**Important Note for Linux:** Unreal Engine natively utilizes the **SDL2** library for hardware abstraction up to Engine version 5.7. Starting from version 5.8, it has been updated to use **SDL3**. Your implementation should reflect the specific SDL version your engine target uses.

## 1. Implementation via Hardware Policy

Low-level hardware communication is abstracted through a Template-Policy system. To add Linux support, you create a C++ struct in your project that implements the required hardware methods (`Read`, `Write`, `Detect`, etc.) utilizing the SDL HIDAPI wrapper (`SDL_hidapi.h`).

Below is an example policy structure based on a Linux/SDL implementation:
```.ini
; add linux platform .uproject
"Plugins": [
	{
		"Name": "GamepadMiddleware",
		"Enabled": true,
		"SupportedTargetPlatforms": [
			"Linux"
		]
	}
]
```

```cpp
#pragma once

#include "CoreMinimal.h"
#include "GCore/Types/Structs/Config/GamepadCalibration.h"
#include "GImplementations/Utils/GamepadSensors.h"
#include "Helpers/DualSenseLog.h"
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <cstring>
#include <vector>

// Include SDL hidapi header (e.g., <SDL3/SDL_hidapi.h> or <SDL2/SDL_hidapi.h>) and ensure FDeviceContext / INVALID_PLATFORM_HANDLE are declared.

namespace LinuxPlatformPolicy
{
	struct FLinuxHardware
	{
		FLinuxHardware() = default;

		void Detect(std::vector<FDeviceContext>& Devices)
		{
			Devices.clear();

			// Enumerate all Sony HID devices; product_id == 0 matches all PIDs for VID 0x054C.
			SDL_hid_device_info* EnumHead = SDL_hid_enumerate(0x054C, 0x0);
			for (SDL_hid_device_info* Cur = EnumHead; Cur != nullptr; Cur = Cur->next)
			{
				EDSDeviceType Type = EDSDeviceType::NotFound;
				switch (Cur->product_id)
				{
					case 0x05C4:
					case 0x09CC:
						Type = EDSDeviceType::DualShock4;
						break;
					case 0x0CE6:
						Type = EDSDeviceType::DualSense;
						break;
					case 0x0DF2:
						Type = EDSDeviceType::DualSenseEdge;
						break;
					default:
						Type = EDSDeviceType::NotFound;
						break;
				}

				if (Type == EDSDeviceType::NotFound || !Cur->path)
				{
					continue;
				}

				FDeviceContext Context = {};
				Context.Handle = INVALID_PLATFORM_HANDLE;
				Context.DeviceType = Type;
				Context.IsConnected = true;

				std::snprintf(Context.Path, sizeof(Context.Path), "%s", Cur->path);

				// Detect Bluetooth transport from path heuristics when bus metadata is unavailable.
				if (std::strstr(Context.Path, "bluetooth") != nullptr ||
				    std::strstr(Context.Path, "Bluetooth") != nullptr)
				{
					Context.ConnectionType = EDSDeviceConnection::Bluetooth;
				}
				else
				{
					Context.ConnectionType = EDSDeviceConnection::Usb;
				}

				Devices.push_back(Context);
			}

			if (EnumHead)
			{
				SDL_hid_free_enumeration(EnumHead);
			}
		}

		void Read(FDeviceContext* Context)
		{
			if (!Context)
			{
				return;
			}

			if (Context->Handle == INVALID_PLATFORM_HANDLE || !Context->Handle)
			{
				Context->IsConnected = false;
				return;
			}

			if (!Context->IsConnected)
			{
				return;
			}

			SDL_hid_device* DeviceHandle = static_cast<SDL_hid_device*>(Context->Handle);
			int BytesRead = 0;

			if (Context->ConnectionType == EDSDeviceConnection::Bluetooth &&
			    Context->DeviceType == EDSDeviceType::DualShock4)
			{
				// DS4 over Bluetooth uses a larger extended input report buffer.
				constexpr size_t InputReportLength = 547;
				BytesRead = SDL_hid_read(DeviceHandle, Context->BufferDS4, InputReportLength);
			}
			else
			{
				const size_t InputBufferSize =
					(Context->ConnectionType == EDSDeviceConnection::Bluetooth) ? 78 : 64;
				BytesRead = SDL_hid_read(DeviceHandle, Context->Buffer, InputBufferSize);
			}

			if (BytesRead < 0)
			{
				Context->IsConnected = false;
			}
		}

		void Write(FDeviceContext* Context)
		{
			if (!Context)
			{
				return;
			}

			if (Context->Handle == INVALID_PLATFORM_HANDLE || !Context->Handle)
			{
				Context->IsConnected = false;
				return;
			}

			SDL_hid_device* DeviceHandle = static_cast<SDL_hid_device*>(Context->Handle);
			const size_t InReportLength =
				(Context->DeviceType == EDSDeviceType::DualShock4) ? 32 : 74;
			const size_t OutputReportLength =
				(Context->ConnectionType == EDSDeviceConnection::Bluetooth) ? 78 : InReportLength;

			const int BytesWritten = SDL_hid_write(
				DeviceHandle,
				Context->GetRawOutputBuffer(),
				OutputReportLength);

			if (BytesWritten < 0)
			{
				Context->IsConnected = false;
			}
		}

		bool CreateHandle(FDeviceContext* DeviceContext)
		{
			if (!DeviceContext || DeviceContext->Path[0] == '\0')
			{
				return false;
			}

			SDL_hid_device* DeviceHandle = SDL_hid_open_path(DeviceContext->Path);
			if (!DeviceHandle)
			{
				return false;
			}

			// Keep reads non-blocking so the engine tick loop does not stall.
			SDL_hid_set_nonblocking(DeviceHandle, 1);

			DeviceContext->Handle = DeviceHandle;
			DeviceContext->IsConnected = true;
			ConfigureFeatures(DeviceContext);
			return true;
		}

		void InvalidateHandle(FDeviceContext* Context)
		{
			if (!Context)
			{
				return;
			}

			if (Context->Handle != INVALID_PLATFORM_HANDLE && Context->Handle != nullptr)
			{
				SDL_hid_device* DeviceHandle = static_cast<SDL_hid_device*>(Context->Handle);
				SDL_hid_close(DeviceHandle);
				Context->Handle = INVALID_PLATFORM_HANDLE;
				Context->IsConnected = false;

				unsigned char* RawOutput = Context->GetRawOutputBuffer();
				std::memset(RawOutput, 0, 78);
				std::memset(Context->Buffer, 0, 78);
				std::memset(Context->BufferDS4, 0, 547);
				std::memset(Context->BufferHapitcs, 0, 398);
				std::memset(Context->Path, 0, 260);
			}
		}

		void ProcessAudioHaptic(FDeviceContext* Context)
		{
			if (!Context || Context->Handle == INVALID_PLATFORM_HANDLE || !Context->Handle)
			{
				return;
			}

			if (Context->ConnectionType != EDSDeviceConnection::Bluetooth)
			{
				return;
			}

			SDL_hid_device* DeviceHandle = static_cast<SDL_hid_device*>(Context->Handle);
			constexpr size_t BufferSize = sizeof(Context->BufferHapitcs);
			const int BytesWritten = SDL_hid_write(DeviceHandle, Context->BufferHapitcs, BufferSize);
			if (BytesWritten < 0)
			{
				UE_LOG(LogDualSense, Warning, TEXT("Failed to write Linux Bluetooth audio haptic report."));
			}
		}

		void ConfigureFeatures(FDeviceContext* Context)
		{
			if (!Context || Context->Handle == INVALID_PLATFORM_HANDLE || !Context->Handle)
			{
				return;
			}

			SDL_hid_device* DeviceHandle = static_cast<SDL_hid_device*>(Context->Handle);

			using namespace FGamepadSensors;
			FGamepadCalibration Calibration;

			if (Context->DeviceType == EDSDeviceType::DualShock4)
			{
				if (Context->ConnectionType == EDSDeviceConnection::Usb)
				{
					unsigned char FeatureBuffer[37] = {0};
					FeatureBuffer[0] = 0x02;
					if (SDL_hid_get_feature_report(DeviceHandle, FeatureBuffer, sizeof(FeatureBuffer)) < 0)
					{
						return;
					}

					DualShockCalibrationSensors(FeatureBuffer, Calibration);
				}
				else
				{
					unsigned char FeatureBuffer[41] = {0};
					FeatureBuffer[0] = 0x05;
					if (SDL_hid_get_feature_report(DeviceHandle, FeatureBuffer, sizeof(FeatureBuffer)) < 0)
					{
						return;
					}

					DualShockCalibrationSensors(FeatureBuffer, Calibration);
				}

				Context->Calibration = Calibration;
			}
			else
			{
				unsigned char FeatureBuffer[41] = {0};
				FeatureBuffer[0] = 0x05;
				if (SDL_hid_get_feature_report(DeviceHandle, FeatureBuffer, sizeof(FeatureBuffer)) < 0)
				{
					return;
				}

				DualSenseCalibrationSensors(FeatureBuffer, Calibration);
				Context->Calibration = Calibration;
			}
		}
	};
}
```

## 2. Injection via Game Module

Instead of modifying a singleton inside the middleware, you "inject" your custom Linux hardware platform during your Game Module's startup. This ensures your project-specific logic takes precedence over the default implementation.

Example Implementation in your Game Module (`MyProject.cpp`):

```cpp
#include "MyProject.h"
#include "Modules/ModuleManager.h"
#include "Implementations/Platforms/Others/GamepadHardwareBridge.h"
#include "Platforms/LinuxPlatformPolicy.h"
#include <memory>

class FMyProject : public FDefaultGameModuleImpl {
public:
    virtual bool IsGameModule() const override { return true; }

    virtual void StartupModule() override {
        // Injecting the custom Linux hardware platform into the middleware Bridge
        auto CustomPlatform = std::make_unique<LinuxPlatformPolicy::FLinuxHardware>();
        FGamepadHardwareBridge::InjectHardwarePlatform(std::move(CustomPlatform));
        
        UE_LOG(LogTemp, Log, TEXT("MyProject Game Module: Custom Linux Hardware Policy Injected."));
    }
};

IMPLEMENT_PRIMARY_GAME_MODULE(FMyProject, MyProject, "MyProject");
```

## 3. Build Configuration

Ensure your project's `Build.cs` includes the middleware module, enables C++20 support, and securely links the appropriate SDL frameworks required by the engine version you are targeting.

```csharp
public class MyProject : ModuleRules
{
    public MyProject(ReadOnlyTargetRules Target) : base(Target)
    {
        PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs;
        
        // Required for Concepts and Policy-Based architecture
        CppStandard = CppStandardVersion.Cpp20;

        PublicDependencyModuleNames.AddRange(new string[] { 
            "Core", 
            "CoreUObject", 
            "Engine", 
            "InputCore",
            "GamepadMiddleware" // middleware module
        });

        // Isolate Linux specific dependencies
        if (Target.Platform == UnrealTargetPlatform.Linux)
        {
            // Note: Use "SDL2" for UE <= 5.7, or "SDL3" for UE >= 5.8
            // Add your custom SDK libraries and Linux frameworks here
            // PublicDependencyModuleNames.Add("SDL2");
        }
    }
}
```

***
<p align="center">
  <a href="https://github.com/valotogames/Unreal-Dualsense-Pro-Docs/wiki">Back to the home</a>
</p>