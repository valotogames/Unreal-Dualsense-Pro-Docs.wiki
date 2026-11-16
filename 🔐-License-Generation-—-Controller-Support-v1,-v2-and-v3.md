
## 🔐 Production Build & DRM Notice
To protect the intellectual property of this middleware and enforce our seat-based licensing model, the final game compilation (Shipping Build) now features an integrated DRM (Digital Rights Management) solution created entirely by the seller [valoto.games](https://valoto.games/).

Pricing: Generating a license for the final build incurs no additional costs for commercial license holders. However, users who acquired the free version of the plugin will need to purchase a commercial license to unlock final build generation.

This custom DRM implementation fully complies with the [Fab EULA requirements](https://www.fab.com/eula).

## 🔐 License Panel

### Step 1: Access the Licensing Panel
Go to the official licensing panel: [https://license-panel.rafael-valoto.workers.dev/](https://license-panel.rafael-valoto.workers.dev/)

<img width="1100" height="670" alt="License-Panel" src="https://github.com/user-attachments/assets/5e5ae8de-3f5a-4a9c-b68a-3401862891c8" />

### Step 2: Request the License
Enter your required project details into the panel. You will need your Fab Order ID. Once submitted, our GitHub Actions pipeline will dynamically inject a cryptographic watermark with your Unreal Engine Project Name directly into the C++ binaries during compilation.

<img width="421" height="185" alt="request-for-approval-of-order-ID" src="https://github.com/user-attachments/assets/f100c3b7-c3ca-4edb-bc45-d16787eb6577" />

### Step 3: Download Production Binaries
Wait a few minutes while the system compiles your exclusive `GamepadCore` libraries. Once the build finishes, download the generated `.zip` files containing the production binaries for your target platforms. 

<img width="420" height="371" alt="download-production-files" src="https://github.com/user-attachments/assets/28982552-329f-4946-aca9-9462845c18f9" />

### Step 4: Import Files into Unreal Engine
Extract the downloaded binaries into your project's plugin directory.

<img width="1515" height="307" alt="Import-Download-Files" src="https://github.com/user-attachments/assets/a39bb0a1-b930-472f-95dc-0f09840d867a" />

### Step 5: Configure the Input Settings
Open your Unreal Engine project and add the generated License Key and the local paths to the downloaded production zip files into your configuration file.

```ini
[GamepadMiddleware]
Gamepad_LicenseKey=Your License Key

[/Script/GamepadMiddlewareEditor.GamepadMiddlewareEditorSettings]
LicenseKey=Your License Key
FreeBSDZip=(FilePath="C:/Users/UseName/Downloads/GamepadCore-freebsd-x64-prod.zip")
WindowsZip=(FilePath="C:/Users/UseName/Downloads/GamepadCore-windows-x64-dev.zip")
LinuxZip=(FilePath="C:/Users/UseName/Downloads/GamepadCore-linux-x64-dev.zip")
```

After these steps, you can safely package your final game using the Unreal Build Tool (UBT). The compiled core will silently validate the project name internally, ensuring compatibility with professional CI/CD server farms while protecting the middleware's source code.