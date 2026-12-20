The middleware features a decoupled architecture using Policy-Based Design, allowing developers to seamlessly integrate custom platform implementations. 

The primary advantage of this architecture is that you do not need to modify the middleware's core source code. You can simply inject your macOS-specific implementation (utilizing backends like `hidapi` and `IOKit`) during the application startup.

## 1. Implementation via Hardware Policy

Low-level hardware communication is abstracted through a Template-Policy system. To add macOS support, you create a C++ struct in your project that implements the required hardware methods (`Read`, `Write`, `Detect`, etc.) specifically tailored for Mac.

Below is an example policy structure based on a macOS implementation:

```.ini
; add macos platform .uproject
"Plugins": [
	{
		"Name": "GamepadMiddleware",
		"Enabled": true,
		"SupportedTargetPlatforms": [
			"Mac"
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

// Include hidapi header (e.g., <hidapi/hidapi.h>) and ensure FDeviceContext / INVALID_PLATFORM_HANDLE are declared.

namespace MacPlatformPolicy
{
	struct FMacHardware
	{
		FMacHardware() = default;

		void Detect(std::vector<FDeviceContext>& Devices)
		{
			Devices.clear();

			// Enumerate all Sony HID devices; product_id == 0 matches all PIDs for VID 0x054C.
			hid_device_info* EnumHead = hid_enumerate(0x054C, 0x0);
			for (hid_device_info* Cur = EnumHead; Cur != nullptr; Cur = Cur->next)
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
				if (std::strstr(Context.Path, "Bluetooth") != nullptr ||
				    std::strstr(Context.Path, "BT_") != nullptr)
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
				hid_free_enumeration(EnumHead);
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

			hid_device* DeviceHandle = static_cast<hid_device*>(Context->Handle);
			int BytesRead = 0;

			if (Context->ConnectionType == EDSDeviceConnection::Bluetooth &&
			    Context->DeviceType == EDSDeviceType::DualShock4)
			{
				// DS4 over Bluetooth uses a larger extended input report buffer.
				constexpr size_t InputReportLength = 547;
				BytesRead = hid_read(DeviceHandle, Context->BufferDS4, InputReportLength);
			}
			else
			{
				const size_t InputBufferSize =
					(Context->ConnectionType == EDSDeviceConnection::Bluetooth) ? 78 : 64;
				BytesRead = hid_read(DeviceHandle, Context->Buffer, InputBufferSize);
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

			hid_device* DeviceHandle = static_cast<hid_device*>(Context->Handle);
			const size_t InReportLength =
				(Context->DeviceType == EDSDeviceType::DualShock4) ? 32 : 74;
			const size_t OutputReportLength =
				(Context->ConnectionType == EDSDeviceConnection::Bluetooth) ? 78 : InReportLength;

			const int BytesWritten = hid_write(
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

			hid_device* DeviceHandle = hid_open_path(DeviceContext->Path);
			if (!DeviceHandle)
			{
				return false;
			}

			// Keep reads non-blocking so the engine tick loop does not stall.
			hid_set_nonblocking(DeviceHandle, 1);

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
				hid_device* DeviceHandle = static_cast<hid_device*>(Context->Handle);
				hid_close(DeviceHandle);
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

			hid_device* DeviceHandle = static_cast<hid_device*>(Context->Handle);
			constexpr size_t BufferSize = sizeof(Context->BufferHapitcs);
			const int BytesWritten = hid_write(DeviceHandle, Context->BufferHapitcs, BufferSize);
			if (BytesWritten < 0)
			{
				UE_LOG(LogDualSense, Warning, TEXT("Failed to write macOS Bluetooth audio haptic report."));
			}
		}

		void ConfigureFeatures(FDeviceContext* Context)
		{
			if (!Context || Context->Handle == INVALID_PLATFORM_HANDLE || !Context->Handle)
			{
				return;
			}

			hid_device* DeviceHandle = static_cast<hid_device*>(Context->Handle);

			using namespace FGamepadSensors;
			FGamepadCalibration Calibration;

			if (Context->DeviceType == EDSDeviceType::DualShock4)
			{
				if (Context->ConnectionType == EDSDeviceConnection::Usb)
				{
					unsigned char FeatureBuffer[37] = {0};
					FeatureBuffer[0] = 0x02;
					if (hid_get_feature_report(DeviceHandle, FeatureBuffer, sizeof(FeatureBuffer)) < 0)
					{
						return;
					}

					DualShockCalibrationSensors(FeatureBuffer, Calibration);
				}
				else
				{
					unsigned char FeatureBuffer[41] = {0};
					FeatureBuffer[0] = 0x05;
					if (hid_get_feature_report(DeviceHandle, FeatureBuffer, sizeof(FeatureBuffer)) < 0)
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
				if (hid_get_feature_report(DeviceHandle, FeatureBuffer, sizeof(FeatureBuffer)) < 0)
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

Instead of modifying a singleton inside the middleware, you "inject" your custom macOS hardware platform during your Game Module's startup. This ensures your project-specific logic takes precedence over the default HID implementation.

Example Implementation in your Game Module (`MyProject.cpp`):

```cpp
#include "MyProject.h"
#include "Modules/ModuleManager.h"
#include "Implementations/Platforms/Others/GamepadHardwareBridge.h"
#include "Platforms/MacPlatformPolicy.h"
#include <memory>

class FMyProject : public FDefaultGameModuleImpl {
public:
    virtual bool IsGameModule() const override { return true; }

    virtual void StartupModule() override {
        // Injecting the custom macOS hardware platform into the middleware Bridge
        auto CustomPlatform = std::make_unique<MacPlatformPolicy::FMacHardware>();
        FGamepadHardwareBridge::InjectHardwarePlatform(std::move(CustomPlatform));
        
        UE_LOG(LogTemp, Log, TEXT("MyProject Game Module: Custom macOS Hardware Policy Injected."));
    }
};

IMPLEMENT_PRIMARY_GAME_MODULE(FMyProject, MyProject, "MyProject");
```

## 3. Build Configuration

Ensure your project's `Build.cs` includes the middleware module, enables C++20 support, and securely links any macOS-specific frameworks (like `IOKit` or `CoreFoundation`) required by your hardware libraries (e.g., `hidapi`).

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

        // Isolate macOS specific dependencies
        if (Target.Platform == UnrealTargetPlatform.Mac)
        {
            // Add your custom SDK libraries and macOS frameworks here
            // PublicSystemIncludePaths.Add("/opt/homebrew/include");
            // PublicAdditionalLibraries.Add("/opt/homebrew/lib/libhidapi.dylib");
            PublicFrameworks.AddRange(new string[] { "IOKit", "CoreFoundation" });
        }
    }
}
```

***
<p align="center">
  <a href="https://github.com/valotogames/Unreal-Dualsense-Pro-Docs/wiki">Back to the home</a>
</p>