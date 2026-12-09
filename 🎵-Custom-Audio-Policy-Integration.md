# Custom Audio Policy Integration

The middleware decouples controller hardware communication from audio-haptic output using **Policy-Based Design**.

> [!NOTE]
> **Windows Default:** On Windows, the plugin already includes a fully implemented **WASAPI** audio policy and registry out-of-the-box. You only need this guide to target other platforms (such as **CoreAudio** on macOS, **ALSA** on Linux, or console SDKs) or to replace the default Windows backend without modifying the middleware's core source code.

---

## Architecture Overview

```text
Unreal Submix Samples ──▶ Audio Registry (IAudioDevice) ──▶ Per-Controller Policy ──▶ Platform Audio Endpoint
```

Hardware discovery and audio output are separated into two distinct components:

| Component | Interface / Template | Responsibility |
| :--- | :--- | :--- |
| **Audio Policy** | `FPlatformAudioPolicy` | Opens, configures, writes PCM samples to, and closes **one** controller's native audio endpoint. |
| **Audio Registry** | `GCAudio::IAudioDevice` | Maps controller device paths to policy instances and routes incoming submix buffers to the right controller. |


---

## 1. Implement the Audio Policy

Create `PlatformAudioPolicy.h` in your project. The type aliases and public methods below define the minimal contract required by the middleware's `TAudioDeviceRegistry` wrapper. Internal endpoint initialization and low-level stream setup remain encapsulated inside the policy.

```cpp
#pragma once

#include "GCore/Types/Structs/Context/DeviceContext.h"
#include <cstddef>
#include <mutex>
#include <string>
#include <vector>

struct FPlatformAudioPolicy
{
public:
    using Policy = FPlatformAudioPolicy;

    using DevicePathType = std::string;
    using AudioDeviceType = void*; // Replace with your native stream/client handle type (e.g., IAudioClient*)
    using AudioDeviceIdType = std::string; // Platform audio endpoint identifier (e.g., std::wstring on Windows)
    using ContextType = FDeviceContext;

    // Send-only path: Unreal provides samples from the submix; this policy only writes to the output endpoint.
    using AudioRingBufferType = std::vector<float>;
    using AudioFrameCountType = int;

    int NumChannels = 4;
    int SampleRate = 48000;
    bool bInitialized = false;
    bool bRingBufferInitialized = false;
    bool bAudioStarted = false;

    DevicePathType DevicePath;
    AudioDeviceIdType DeviceId;
    AudioRingBufferType RingBuffer;
    std::mutex WriteMutex;

    FPlatformAudioPolicy() = default;

    ~FPlatformAudioPolicy()
    {
        Close();
    }

    // Stops the audio stream and releases all native handles/buffers. Must be safe to call multiple times.
    void Close()
    {
        std::lock_guard<std::mutex> Lock(WriteMutex);

        // TODO: Stop the native stream, release endpoint/client handles, and reset state flags.
        RingBuffer.clear();
        DeviceId.clear();
        DevicePath.clear();
        bInitialized = false;
        bRingBufferInitialized = false;
        bAudioStarted = false;
    }

    [[nodiscard]] bool IsValid() const
    {
        return bInitialized && bRingBufferInitialized;
    }

    bool InitializeAudioContainer(const ContextType* Context)
    {
        if (!Context || Context->Path.empty())
        {
            return false;
        }

        DevicePath = Context->Path;

        // TODO:
        // 1. Match DevicePath to the physical controller's platform audio endpoint ID
        //    (e.g., via HID/Audio Container ID on Windows, or CoreAudio/ALSA device association).
        // 2. If no matching endpoint is found, return false.
        // 3. Open the endpoint, negotiate SampleRate/NumChannels, allocate buffers, and start the stream.
        // 4. On failure, call Close() and return false.
        // 5. On success, store DeviceId, set bRingBufferInitialized = true and bInitialized = true, and return true.
        return false;
    }

    bool WriteHapticData(const std::vector<float>& InterleavedData)
    {
        if (!IsValid() || NumChannels <= 0 ||
            InterleavedData.size() % static_cast<std::size_t>(NumChannels) != 0)
        {
            return false;
        }

        const AudioFrameCountType FramesToWrite =
            static_cast<AudioFrameCountType>(InterleavedData.size() / NumChannels);
        if (FramesToWrite == 0)
        {
            return true;
        }

        if (RingBuffer.size() < InterleavedData.size())
        {
            RingBuffer.resize(InterleavedData.size());
        }

        // Example (4-channel layout where channels 2 and 3 target the haptic actuators):
        auto* OutputBuffer = RingBuffer.data();
        for (int i = 0; i < FramesToWrite; ++i)
        {
            const AudioFrameCountType BaseIndex = i * NumChannels;
            OutputBuffer[BaseIndex + 2] = InterleavedData[BaseIndex + 2];
            OutputBuffer[BaseIndex + 3] = InterleavedData[BaseIndex + 3];
        }

        {
            std::lock_guard<std::mutex> Lock(WriteMutex);
            // TODO: Write OutputBuffer (FramesToWrite frames) to the native audio endpoint.
            // Handle buffer padding / partial writes and return false on device error.
            return false;
        }
    }
};
```

### Policy Lifecycle & Execution Flow

Each policy instance manages the native audio stream for **a single USB-connected controller**. Unlike hardware discovery, the audio endpoint is not opened immediately upon controller connection—it is initialized when your game registers a haptics submix via **`USonyGamepadHapticsProxy::RegisterSubmixForDevice`**:

```text
RegisterSubmixForDevice(ControllerId, Submix)
    │
    ├─▶ 1. Unreal Audio Mixer routed away from DualSense (keeps endpoint free)
    ├─▶ 2. IAudioDevice::InitializeAudioContainer(Context) ──▶ Opens native stream
    ├─▶ 3. FAudioHapticsListener registered on Submix ──────▶ Streams PCM frames to WriteHapticData()
    │
Controller Disconnected ──▶ IAudioDevice::UnregisterAudioDevice(Path) ──▶ Close()
```

#### Method Reference

* **`InitializeAudioContainer(Context)` — Endpoint Discovery & Stream Setup**
  Triggered when `RegisterSubmixForDevice()` is called for a USB controller (after the Unreal Audio Mixer is routed to a non-DualSense output device so the controller's audio endpoint remains free). Uses `Context->Path` to locate the matching physical audio endpoint, negotiates the stream format, starts playback, and sets `bInitialized` and `bRingBufferInitialized` to `true`.
  * *Device Matching:* A controller's HID path and its OS audio endpoint ID are distinct identifiers (for example, the Windows WASAPI policy matches them via **Container ID**). Use your platform's equivalent hardware association mechanism.
  * *Encapsulation:* Keep low-level endpoint opening (`InitializeWithDeviceId`, native client setup, etc.) private inside the policy so `TAudioDeviceRegistry` interacts only with this entry point.

* **`IsValid()` — Readiness Guard**
  Returns `true` only when both the native audio stream (`bInitialized`) and internal staging buffer (`bRingBufferInitialized`) are ready. The registry checks this flag before forwarding submix buffers.

* **`WriteHapticData(InterleavedData)` — Channel Mapping & Output**
  Called continuously by `FAudioHapticsListener` as PCM samples arrive from the registered Unreal `USoundSubmix`. Samples are 32-bit floats interleaved per frame:
  ```text
  Frame 1: [Ch 0, Ch 1, Ch 2, Ch 3]
  Frame 2: [Ch 0, Ch 1, Ch 2, Ch 3]
  ```
  * *Channel Routing:* Verify your target endpoint's speaker/actuator channel layout before writing so haptic waveforms are not routed to audible speaker channels. (On Windows WASAPI, haptic actuators are mapped to channels **2 and 3** of a 4-channel layout).
  * *Buffer Management:* Check available frames/padding on the native endpoint, handle partial writes without blocking the audio thread, and return `false` on device failure.

* **`Close()` & Destructor — Thread-Safe Cleanup**
  Invoked when the controller disconnects and `UnregisterAudioDevice(Path)` erases the policy from the registry. Acquires `WriteMutex`, stops the stream, releases native handles/buffers (including partial allocations from failed initializations), and resets all state flags. Must be idempotent (safe to call multiple times).

> [!NOTE]
> The Unreal submix listener already delivers pre-formatted **48 kHz / 4-channel** float buffers ready for output.

---

## 2. Implement the Audio Registry

Create `PlatformAudioRegistry.h`. The registry instantiates one policy per connected controller path, filters unsupported transports (defaulting to **USB**, matching the Windows reference), and destroys the policy upon disconnection.

```cpp
#pragma once

#include "GCore/Templates/TAudioDeviceRegistry.h"
#include "Helpers/DualSenseLog.h"
#include "PlatformAudioPolicy.h"
#include <memory>
#include <string>
#include <unordered_map>
#include <vector>

class FPlatformAudioRegistry : public GCAudio::IAudioDevice
{
public:
    void InitializeAudioContainer(FDeviceContext* Context) override
    {
        if (!Context || Context->Path.empty())
        {
            UE_LOG(LogDualSense, Error, TEXT("Invalid controller context or path"));
            return;
        }
        if (DevicePolicies.find(Context->Path) != DevicePolicies.end())
        {
            UE_LOG(LogDualSense, Warning, TEXT("Audio policy already registered"));
            return;
        }

        auto Policy = std::make_shared<GamepadCore::TAudioDeviceRegistry<FPlatformAudioPolicy>>();
        if (!Policy->InitializeAudioContainer(Context))
        {
            UE_LOG(LogDualSense, Warning, TEXT("Could not initialize controller audio endpoint"));
            return;
        }

        DevicePolicies.emplace(Context->Path, Policy);
    }

    void ProcessAudioHaptic(FDeviceContext* Context, const std::vector<float>& AudioData) override
    {
        // Change the ConnectionType check only if your platform supports wireless audio-haptics
        if (!Context || AudioData.empty() || Context->ConnectionType != EDSDeviceConnection::Usb)
        {
            return;
        }

        const auto It = DevicePolicies.find(Context->Path);
        if (It == DevicePolicies.end() || !It->second || !It->second->IsValid())
        {
            return;
        }

        // Calling Policy.WriteHapticData directly allows checking the boolean return value
        if (!It->second->Policy.WriteHapticData(AudioData))
        {
            UE_LOG(LogDualSense, Warning, TEXT("Failed to write controller haptic audio"));
        }
    }

    void UnregisterAudioDevice(std::string Path) override
    {
        // Erasing the shared_ptr destroys the policy and invokes Close()
        DevicePolicies.erase(Path);
    }

private:
    std::unordered_map<std::string,
        std::shared_ptr<GamepadCore::TAudioDeviceRegistry<FPlatformAudioPolicy>>> DevicePolicies;
};
```

---

## 3. Inject the Registry at Startup

Register both your custom hardware implementation (`IPlatformHardware`) and your custom audio registry (`IAudioDevice`) during your Game Module's `StartupModule()` phase using the two-argument overload of `FGamepadHardwareBridge::InjectHardwarePlatform`.
```cpp
#include "YourProject.h"
#include "Modules/ModuleManager.h"
#include "Implementations/Platforms/Others/GamepadHardwareBridge.h"
#include "Platforms/YourPlatformPolicy.h"
#include "Platforms/PlatformAudioRegistry.h"
#include <memory>

class FYourProject : public FDefaultGameModuleImpl
{
public:
    void StartupModule() override
    {
        // Replace YourPlatformPolicy::FYourHardware with your IPlatformHardware implementation
        auto CustomPlatform = std::make_unique<YourPlatformPolicy::FYourHardware>();
        auto CustomAudio = std::make_unique<FPlatformAudioRegistry>();

        FGamepadHardwareBridge::InjectHardwarePlatform(std::move(CustomPlatform), std::move(CustomAudio));
    }
};

IMPLEMENT_PRIMARY_GAME_MODULE(FYourProject, YourProject, "YourProject");
```

### Next Steps
1. Configure your project's `.Build.cs` to link the required OS audio frameworks/libraries for your target platform.
2. Set up the Unreal Engine Haptics Submix as detailed in the [Audio & Audio Haptics Tutorial](https://github.com/valotogames/Unreal-Dualsense-Pro-Docs/wiki/%F0%9F%8E%B5-Audio-%26-Audio-Haptics).
3. Validate hot-plug behavior on physical hardware: **connect → register submix → stream haptics → disconnect → reconnect**.

---

<p align="center">
  <a href="https://github.com/valotogames/Unreal-Dualsense-Pro-Docs/wiki">⬅ Back to Wiki Home</a>
</p>