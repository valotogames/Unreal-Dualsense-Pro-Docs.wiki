## 🔐 License Generation — Controller Support v1, v2 and v3

Privacy Notice: Our DRM system is designed to protect both our intellectual property and your privacy. No personal data, hardware identifiers, or telemetry are collected or stored in your final compiled game (Shipping Build). Please read our full [Privacy Policy for DRM](https://gist.github.com/rafaelvaloto/cd037afbdcb69d179439d11d2edb4572) before generating your license.

This custom DRM implementation fully complies with the [Fab EULA requirements](https://www.fab.com/eula).

The Middleware unreal dualsense is strictly distributed under a seat-based licensing model to protect the intellectual property of the architecture. To package your final game (Production Build), you must generate a specific license through our dedicated panel.


### Step 1: Access the Licensing Panel
Go to the official licensing panel: [https://license-panel.rafael-valoto.workers.dev/](https://license-panel.rafael-valoto.workers.dev/)

<img width="1100" height="670" alt="License-Panel" src="https://github.com/user-attachments/assets/5e5ae8de-3f5a-4a9c-b68a-3401862891c8" />

### Step 2: Request the License & One-Time Order Verification

Enter your required project details into the panel. You will need your **Fab Order ID**.

> [!IMPORTANT]
> ℹ️ **One-Time Account Activation:**  
> Because Fab does not currently provide an automated order verification API for creators, first-time Order IDs undergo a **one-time manual confirmation** to securely link your commercial seat. 
> - This review is performed **only once** per purchase order (typically approved within 2–12 hours).
> - You can provide your email in the panel to receive an automatic notification as soon as your order is verified.
> - **Once approved, all future binary generations and project updates are 100% automated, instantaneous, and run directly via our GitHub Actions pipeline.**
>
> Why is an email address requested in the licensing panel?
> 
> Purpose: It is used solely to notify you once your Fab Order ID has been verified, or to contact you directly if there is an issue or typo with your 
> order details.
> 
> Privacy Guarantee: Your email is never shared, sold, or transferred to third parties, and it is never added to marketing lists or promotional 
> newsletters. It is strictly reserved for transactional communication between support and your studio.

<img width="421" height="185" alt="request-for-approval-of-order-ID" src="https://github.com/user-attachments/assets/f100c3b7-c3ca-4edb-bc45-d16787eb6577" />


### Step 3: Download Production Binaries
Wait a few minutes while the system compiles your exclusive `GamepadCore` libraries. Once the build finishes, download the generated `.zip` files containing the production binaries for your target platforms. 

<img width="420" height="371" alt="download-production-files" src="https://github.com/user-attachments/assets/28982552-329f-4946-aca9-9462845c18f9" />

### Step 4: Import Files into Unreal Engine
Extract the downloaded binaries into your project's plugin directory. `Project Settings > Plugins > Gamepad Middleware`

<img width="1515" height="307" alt="Import-Download-Files" src="https://github.com/user-attachments/assets/a39bb0a1-b930-472f-95dc-0f09840d867a" />

After these steps, you can safely package your final game using the Unreal Build Tool (UBT). The compiled core will silently validate the project name internally, ensuring compatibility with professional CI/CD server farms while protecting the middleware's source code.


***
<p align="center">
  <a href="https://github.com/valotogames/Unreal-Dualsense-Pro-Docs/wiki">Back to the home</a>
</p>