> [!WARNING]
> 
>- **This repository has been archived and migrated to [opendckit/ims-dc-sdk](https://github.com/opendckit/ims-dc-sdk).**
> 
> - **Status:** This repository is now read-only and will no longer receive updates, releases, or accept new Issues / Pull Requests.
> - **New Home:** All active development, releases, issues, and contributions have moved to **[https://github.com/opendckit/ims-dc-sdk](https://github.com/opendckit/ims-dc-sdk)**.
> - We have recently rewritten the Git history of this repository to remove large legacy files.
>   If you are an existing contributor and your `git pull` fails or shows massive conflicts, **please do not force merge**.Please back up your local changes and **re-clone the repository**. We apologize for the inconvenience.

![logo.png](https://github.com/GSMATerminals/IMS-DC-SDK-Open-Source/releases/download/media-assets-v1/logo.png)   
Note: This document aims to help developers understand the architectural design of the 5G New Calling Terminal SDK, facilitating rapid secondary development or direct compilation and use based on this project, and guiding the development and debugging of 5G New Calling Application.

## News[2026/10/29] 🔥
- Support Root Application ( The Root Application is loaded in compliance with international standards (e.g., 3GPP, GSMA) to present the IMS Data Channel Application list. )
  <div align="center"><img src="https://github.com/GSMATerminals/IMS-DC-SDK-Open-Source/releases/download/media-assets-v1/Bootstrap.gif" alt="Description" width="200"/></div> 
  
- Access DCLab (New! A DC environment fully equivalent to the IMS commercial network for IMS Data Channel Application and AS development, testing, and service experience.)
  <div align="center"><img src="https://github.com/GSMATerminals/IMS-DC-SDK-Open-Source/releases/download/media-assets-v1/dclab.gif" alt="Description" width="400"/></div>  
  
- Adapt to foldable-screen and wide-screen terminals
<div align="center"><img src="https://github.com/GSMATerminals/IMS-DC-SDK-Open-Source/releases/download/media-assets-v1/foldable.png" alt="Description" width="400"/></div> 

# 5G New Calling Terminal SDK
- 5G New Calling adds a data channel (i.e., IMS Data Channel) on top of the IMS audio and video channels, integrating AR, AI, and other technologies to enable interactive information exchange during calls.

- The 5G New Calling Terminal SDK (hereinafter referred to as the SDK) is developed by the China Telecom Research Institute. After a call is established, the chip and the network negotiate the establishment of the IMS Data Channel. The terminal encapsulates the call logic for the IMS Data Channel and provides it to the SDK via AIDL interfaces ([Android Interface Definition Language](https://developer.android.google.cn/develop/background-work/services/aidl)). The SDK serves as the runtime environment for the 5G New Calling Application (hereinafter referred to as IMS Data Channel Application) and provides a unified interface for IMS Data Channel Application to call, enabling them to operate the IMS Data Channel and other terminal capability interfaces.

- The following are three IMS Data Channel Application service demonstrations for 5G New Calling. We hope that through vivid and engaging presentations, you can quickly gain a comprehensive understanding of the complete business capabilities of 5G New Calling.
  
  - **Doodle Together(Left:Sender Right:Receiver)**
  
    <div align="center"><img src="https://github.com/GSMATerminals/IMS-DC-SDK-Open-Source/releases/download/media-assets-v1/DoodleTogether-Initiator.gif" alt="Description" width="200" /> <img src="https://github.com/GSMATerminals/IMS-DC-SDK-Open-Source/releases/download/media-assets-v1/DoodleTogether-Receiver.gif" alt="Description" width="200" /></div> 
  
    **Doodle Together** supports features such as scribbling with brushes, sending emojis, and displaying special effects. It also allows users to adjust the brush type, thickness, and color according to their preferences. This application effectively enhances the interactive experience between call participants, making communication more intuitive and understanding more precise.
  
  - **File Sharing(Left:Sender Right:Receiver)**
  
    <div align="center"><img src="https://github.com/GSMATerminals/IMS-DC-SDK-Open-Source/releases/download/media-assets-v1/YiShare-Initiator.gif" alt="Description" width="200" /> <img src="https://github.com/GSMATerminals/IMS-DC-SDK-Open-Source/releases/download/media-assets-v1/YiShare-Receiver.gif" alt="Description" width="200" /></div> 
  
    **File Sharing** enables two parties in 5G New Calling to share real-time information such as locations and files without switching applications, streamlining both conversation and information exchange in one seamless experience.
  
  - **Customer Service Line**
  
     <div align="center"><img src="https://github.com/GSMATerminals/IMS-DC-SDK-Open-Source/releases/download/media-assets-v1/10000.gif" alt="Description" width="250" /></div> 
  
    **Custom Service Line** is a toB application exclusively designed for the 5G New Calling DC service. Compared with the traditional 10000 service, which only supports voice prompts and keypad operations in a single interactive mode, the 5G New Calling **Custom Service Line** leverages a visual UI interface to enable touch-screen interaction, significantly enhancing operational flexibility and service accessibility for users.


## I. Features

While complying with international standards such as 3GPP and GSMA, the SDK also implements the following features：

- Closely associated with call state, manages the lifecycle of IMS Data Channel Root Application and DC Application, providing a stable runtime environment;

- Isolated storage space for IMS Data Channel Application, ensuring data security;

- Provides interfaces for IMS Data Channel Application to operate the IMS Data Channel and other terminal capabilities;

- Sign and authenticate the IMS Data Channel Application package;  

- Supports running multiple IMS Data Channel Application simultaneously;

- Supports opening and using IMS Data Channel Application after a call is established;

- Supports different operators and terminal manufacturers implementing extended capability interfaces, introducing their respective private features via AAR packages;

- Supports IMS Data Channel caching when a IMS Data Channel Application is closed during a call, avoiding re-creation of the IMS Data Channel when the IMS Data Channel Application is reopened;

- Manages sensitive JS APIs (related to permissions, data privacy, etc.) through a license verification mechanism;

- Supports simulated calls and loading local IMS Data Channel Application packages for offline debugging;  

- Access DCLab to provide developers with a DC business development and debugging environment that is fully aligned with the live network interface capabilities.

## II. Architecture Design
![SDK架构.png](https://github.com/GSMATerminals/IMS-DC-SDK-Open-Source/releases/download/media-assets-v1/SDK.png)

- Inherits InCallService: The SDK obtains call information by inheriting InCallService (https://developer.android.google.cn/reference/android/telecom/InCallService), closely associating with call state. It starts running when a call is established and releases resources when the call ends. Refer to SDK code: [core/src/main/java/com/ct/ertclib/dc/core/service/InCallServiceImpl.kt](core/src/main/java/com/ct/ertclib/dc/core/service/InCallServiceImpl.kt).  

- TS.71 IDL Interfaces: Interfaces between the SDK and the terminal. The SDK uses these interfaces to obtain the IMS Data Channel Application list, download IMS Data Channel Application packages, create IMS Data Channels and send/receive data as instructed by the IMS Data Channel Application. Refer to SDK code: [core/src/main/aidl/com/newcalllib/datachannel/V1_0](core/src/main/aidl/com/newcalllib/datachannel/V1_0).  

- Extended Capability Interfaces: To promote the unification of the 5G New Calling Terminal SDK (i.e., only one SDK runs on a terminal) while meeting the needs of operators to provide unique features for their platform's IMS Data Channel Applications, the SDK designs extended capability interfaces. This allows different operators and terminal manufacturers to introduce their respective private features via AAR packages for IMS Data Channel Applications to call.

    1) Definition of extended capability interfaces, refer to SDK code: [base/src/main/java/com/ct/ertclib/dc/base/port/ec/IEC.kt](base/src/main/java/com/ct/ertclib/dc/base/port/ec/IEC.kt);    

    2) Logic for the SDK to integrate and manage extended capabilities, refer to SDK code: [core/src/main/java/com/ct/ertclib/dc/core/manager/common/ExpandingCapacityManager.kt](core/src/main/java/com/ct/ertclib/dc/core/manager/common/ExpandingCapacityManager.kt);    

    3) Example implementation of extended capabilities by a terminal manufacturer, refer to SDK code: [oemec/src/main/java/com/ct/oemec/OemEC.kt](oemec/src/main/java/com/ct/oemec/OemEC.kt).    

- JS API Interfaces: Interfaces between IMS Data Channel Applications and the SDK, implemented using the DSBridge framework (https://github.com/wendux/DSBridge-Android). IMS Data Channel Applications use these interfaces to operate the IMS Data Channel and other terminal capabilities (including the aforementioned extended capabilities). Refer to SDK code: [core/src/main/java/com/ct/ertclib/dc/core/miniapp/bridge/JSApi.kt](core/src/main/java/com/ct/ertclib/dc/core/miniapp/bridge/JSApi.kt).  

## III. Project Structure
NewCall  
├── app/ IMS Data Channel Application list display related  
├── base/ Basic common classes, not directly referenced by other modules, referenced after being compiled into an aar  
│ ├── data/ Data structures  
│ └── port/ Interfaces  
├── build-logic/ Contains project build-related files  
├── core/ Core logic code  
│ ├── aidl/ AIDL interfaces for DC, screen sharing, extended capabilities, etc.  
│ └── core/  
│ ├── common/ Common utilities  
│ ├── constants/ Constant configurations  
│ ├── data/ Data structures  
│ ├── dispatcher/ JS API and IMS Data Channel Application service event dispatching  
│ ├── factory/ Dispatcher factory  
│ ├── manager/ Various managers  
│ ├── miniapp/ IMS Data Channel Application (management, UI, DC, etc.) related  
│ ├── picker/ Image selection  
│ ├── port/ Various interfaces  
│ ├── service/ IMS Data Channel Application, call, and other services  
│ ├── ui/ Other UI besides the IMS Data Channel Application space and IMS Data Channel Applications themselves  
│ ├── usecase/ JS API and IMS Data Channel Application service event handling  
│ └── utils/ Utility classes  
├── libs/ Third-party library files  
├── miniapp/ IMS Data Channel Application development related  
│ ├── webrtcDC/ Implements interfaces defined by GSMA TS.66 based on the SDK, can compile the webrtcDC.js library for IMS Data Channel Application integration  
│ └── demo/ IMS Data Channel Application examples  
├── oemec/ Terminal manufacturer extended capabilities  
├── script/ Build scripts  
└── testing/ Local simulation testing related  

## IV. Technology Stack
- Programming Languages: Kotlin, Java, JS

- Architecture Pattern: MVVM

- Asynchronous Processing: Coroutines + Flow

- Database: Room

- UI Framework: Jetpack Compose / XML Layouts

## V. Development Environment
- JDK Version 17

- Gradle Version 8.1

- Android SDK Version compileSdk-34, minSdk-26

- Recommended Development Tool: AndroidStudio

## VI. Quick Start(Build & Release)
- Configuration:
  
   1、DC capability permission declaration: Some terminal manufacturers apply permission control to the chip's DC capability. Integrators must declare the corresponding permissions in the app's AndroidManifest.xml according to the specific requirements of the target terminal manufacturer; otherwise, DC-related API calls may be rejected by the system.

   2、Default implementation of license verification and package signature verification: The license verification (`verifyLicense`) and IMS DC Application package signature verification (`verifyMiniAppPkg`, `verifyMiniAppFolder`) in `LicenseManager.kt` return `true` by default (i.e., pass by default). To enable them, you need to implement the specific algorithms for these two functions yourself, including license generation and verification, and application package signing and signature verification logic.
   
- Packaging: Currently configured for four distribution channels: Normal (Floating Ball entry version), Dialer (Dialer entry version), Local (Local debugging version, for local debugging only), Lab (Integrated DCLab for debugging and business experience)
  
   ```bash
   ./gradlew assembleRelease
   ```
   
- Release:

  Terminal manufacturers must comply with the [5G New Calling SDK Terminal Adaptation Specification](./document/5G%20New%20Calling%20SDK%20Terminal%20Adaptation%20Specification.docx) to adapt their terminals so that all SDK functions run properly on them, and must integrate the SDK as a system default application and push it together with the system to adapted user terminals.
  When a user is on a call, if the terminal integrates the Normal version, the 5G New Calling icon will appear as a floating ball on the native call interface; clicking the icon opens the 5G New Calling IMS D  Application space. If the terminal integrates the Dialer version, it must implement the functionality in accordance with the [5G New Calling SDK Terminal Adaptation Specification](./document/5G%20New%20Calling%20SDK%20Terminal%20Adaptation%20Specification.docx) by adding a fixed entry button on the native call interface; clicking the button opens the IMS DC Application space.

>[**:star2:If you encounter any issues during terminal integration and adaptation, please feel free to contact us. We will provide comprehensive technical support!**](#x-contact)


## VII. IMS Data Channel Application Development & Debugging
- IMS DC Application development: Developers must develop IMS DC Application in accordance with web standards such as HTML5, CSS3, and ES6, as well as the [IMS DC Application Development Document](./miniappdevelop/IMS%20DC%20Application%20Development%20Document.docx). [jssdktest.vue](./miniappdevelop/jssdktest.vue) is sample application code, and [jssdk.js](./miniappdevelop/jssdk.js) is the plug-in that must be integrated for IMS DC Application development.
- Local IMS DC Application debugging: Use the Local (local debugging version) SDK. It does not depend on the IMS Data Channel network environment and does not require terminal adaptation, so application can be debugged on ordinary Android terminals. Install the Local version SDK on the phone in the same way as a normal APK, push the application zip package to the phone's sdcard, and then launch the "DCLocal" app from the phone's home screen to configure and debug the application.
- DCLab Integration Testing: To begin, contact our team to deploy the IMS Data Channel Application and AS on DCLab. An experience number will be allocated by DCLab. Please install the Lab-version SDK APK onto your device via the standard APK installation process. Once installed, launch the "DCLab" app from the home screen to place test calls and explore the functionalities.

## VIII. License
This project is licensed under the [Apache 2.0 License](https://www.apache.org/licenses/LICENSE-2.0.txt).

## IX. FAQ

### Who should use the code from this open-source project?

After obtaining the code, terminal manufacturers or operators shall carry out compilation and integration in accordance with the above ["VI. Quick Start"](#vi-quick-startbuild--release).

### **What can operators do?**

- Provide a network environment that supports DC, deploy IMS DC Application, and test services using OEM terminals integrated with the SDK.
- In the absence of a DC network and adapted terminals, the Local version of the SDK can be compiled directly to experience IMS DC Application.

### How to experience IMS Data Channel Application using the Local version SDK?

1. **Download Files:** Download the **local_release APK** and **IMS DC Application `.zip` package** from the [open-source website](https://github.com/GSMATerminals/IMS-DC-SDK-Open-Source/releases/tag/release-26.2.0).

2. **Prepare and Install:** Copy the **IMS DC Application `.zip` package** to the phone's SD card directory and install **APK** on your mobile device.

3. **Network Setup:** Connect two phones to the same Local Area Network (LAN); this can be achieved using a mobile/WiFi hotspot.

4. **Enable Features:** Find and open the **"DCLocal"** app on the home screen. 

5. **Configure MiniApp:**

- Tap the **Config** button (top-right) to enter the **MiniApp Repository**.

- Tap **Create** (top-right) to enter the **Edit MiniApp** page.
- Tap **PLEASE CHOOSE MINIAPP PACKAGE** and choose the `.zip` file from Step 2.
- Fill in the required information(refer to the image below) and tap **SAVE**. (Note: This step simulates the process of deploying a IMS DC Application over a network).
<div align="center"><img src="https://github.com/GSMATerminals/IMS-DC-SDK-Open-Source/releases/download/media-assets-v1/Edit-MiniApp.jpg" alt="Edit-MiniApp" width="200" /></div>

**Establish Connection:**

- On the **Server side:** Select "Server" in the repository page. Once the IP address appears, tap **start**.
- On the **Client side:** Select "Client," enter the IP address displayed on the server device, and tap **Start**.
- Both devices should then return to the **Local debug** page.

**Experience the Feature:** Tap **SIMULATE CALL**. Floating ball will appear. Once the "call" is connected, tap the **floating ball** to display the MiniApp list. Open a MiniApp to experience interactive features like real-time doodling.

### How to use the Lab version SDK?
1. **Download Files:** Download the **lab_release APK** from the open-source website and install them on your phone. Ensure the phone has internet access.

2. **Get number:** Contact us to obtain the QR code for the experience number.

3. **Start App:** Find the "DCLab" app on your phone's home screen, open it, and scan the QR code.

4. **Dial:** Dial the experience number to use the existing DC services available on DCLab.

5. **Deploy:** Alternatively, you can also contact us to deploy IMS DC Application and business AS on DCLab for debugging and testing purposes.

##   X. Contact
xuq17@chinatelecom.cn

pengc23@chinatelecom.cn
