> [!WARNING]
>
> - **本仓库已归档并迁移至新仓库：[opendckit/ims-dc-sdk](https://github.com/opendckit/ims-dc-sdk)**
>
> - **仓库状态：** 当前仓库已转为只读归档状态，不再进行代码更新、版本发布，也不再受理新的Issue或Pull Request。
> - **新仓库地址：** 后续所有开发维护、版本发布、问题反馈与贡献均已迁移至 **[https://github.com/opendckit/ims-dc-sdk](https://github.com/opendckit/ims-dc-sdk)**。
> - 近期我们清理了仓库中的历史大文件并重写了Git提交历史。
>   如果您是原有的贡献者，在执行`git pull`时遇到报错或大量冲突，**请勿强行合并(force merge)**。
>   请备份您本地的更改，并**重新Clone仓库**。给您带来的不便，敬请谅解。

![logo.png](https://github.com/GSMATerminals/IMS-DC-SDK-Open-Source/releases/download/media-assets-v1/logo.png)   
注：本文旨在帮助开发人员理解5G增强通话终端SDK的架构设计，便于开发人员快速基于本项目进行二次开发或直接编译使用，以及指导5G增强通话小程序的开发调试。

## News[2026/10/29] 🔥
- 支持引导程序 ( 按照3GPP、GSMA等国际标准加载引导程序，用于展示小程序列表 )
  <div align="center"><img src="https://github.com/GSMATerminals/IMS-DC-SDK-Open-Source/releases/download/media-assets-v1/Bootstrap.gif" alt="Description" width="200"/>  
- 接入DCLab ( New! 一个完全对标IMS现网的DC环境，可用于DC小程序和AS的开发测试及业务体验 )  
  <div align="center"><img src="https://github.com/GSMATerminals/IMS-DC-SDK-Open-Source/releases/download/media-assets-v1/dclab.gif" alt="Description" width="400"/>  
- 适配折叠屏、宽屏终端  
  <div align="center"><img src="https://github.com/GSMATerminals/IMS-DC-SDK-Open-Source/releases/download/media-assets-v1/foldable.png" alt="Description" width="400"/> 

# 5G增强通话终端SDK
- 5G增强通话是在IMS音频、视频通道的基础上增加数据通道（即IMS Data Channel）并融入AR、AI等技术，实现在通话时进行交互式信息传递。 

- 5G增强通话终端SDK（下文称SDK）由中国电信研究院开发。通话建立后，芯片与网络会协商IMS Data Channel的建立，终端对IMS Data Channel的调用逻辑进行封装并通过AIDL接口（即Android接口定义语言[Android Interface Definition Language](https://developer.android.google.cn/develop/background-work/services/aidl?hl=zh-cn)）提供给SDK，SDK作为5G增强通话小程序（下文称小程序）的运行载体，将操作IMS Data Channel和终端其他能力接口通过统一的接口提供给小程序调用。

- 以下是三个关于5G增强通话的DC应用业务演示，我们希望通过形象生动的展示，有助于您快速了解5G增强通话完整业务形态。

  - **翼起涂鸦（左：发起方 右：接收方）**

    <div align="center"><img src="https://github.com/GSMATerminals/IMS-DC-SDK-Open-Source/releases/download/media-assets-v1/DoodleTogether-Initiator-CN.gif" alt="Description" width="200"/> <img src="https://github.com/GSMATerminals/IMS-DC-SDK-Open-Source/releases/download/media-assets-v1/DoodleTogether-Receiver-CN.gif" alt="Description" width="200"/></div>
  
  ​    "翼起涂鸦"DC小程序支持画笔涂鸦，发送表情符号和显示特效等功能。它还允许用户根据自己的喜好调整画笔的类型、粗细和颜色。这款应用有效提升通话双方的互动体验，让沟通更直观、理解更精准。
  
  - **翼分享（左：发起方 右：接收方）**
  
    <div align="center"><img src="https://github.com/GSMATerminals/IMS-DC-SDK-Open-Source/releases/download/media-assets-v1/YiShare-Initiator-CN.gif" alt="Description" width="200" /><img src="https://github.com/GSMATerminals/IMS-DC-SDK-Open-Source/releases/download/media-assets-v1/YiShare-Receiver-CN.gif" alt="Description" width="200"/></div>
  
       "翼分享"DC小程序支持通话双方在5G增强通话中，无需切换应用，即可实时互相分享位置、文件等信息，通话与信息交互一步到位。
  
  - **10000号客服小程序**
  
      <div align="center"><img src="https://github.com/GSMATerminals/IMS-DC-SDK-Open-Source/releases/download/media-assets-v1/10000-CN.gif" alt="Description" width="250"/></div>
  
  ​    "10000号客服小程序"是专为5G增强通话DC业务打造的toB应用。相较于传统10000号仅支持语音播报、按键操作的单一交互模式，5G增强通话10000号服务可借助可视化UI界面实现触屏交互，大幅提升用户操作的灵活性与服务使用的便捷性。

## 一、功能特性
SDK在遵循3GPP、GSMA等国际标准的同时，还实现了如下功能特性：  
- 与通话状态紧关联，负责引导程序和业务小程序的生命周期管理，为小程序提供稳定的运行环境；  
- 小程序存储空间隔离，保证数据安全；  
- 对小程序包进行签名认证；
- 为小程序提供操作IMS Data Channel和终端其他能力的接口；  
- 支持多个小程序同时运行；  
- 支持通话后打开使用小程序；  
- 支持不同运营商、终端厂商实现拓展能力接口，以AAR包形式引入各自私有的特色能力；  
- 在通话中关闭小程序时支持IMS Data Channel缓存，避免重新打开小程序时重新创建IMS Data Channel；  
- 支持对权限、数据隐私等敏感的JS API通过license验证机制进行管控；  
- 支持模拟通话、加载本地小程序包进行离线调试；  
- 接入DCLab，为开发者提供完全对标现网接口能力的DC业务开发调试环境。

## 二、架构设计
![SDK架构CN.png](https://github.com/GSMATerminals/IMS-DC-SDK-Open-Source/releases/download/media-assets-v1/SDK-CN.png)   
- 继承InCallService：SDK通过继承InCallService（ https://developer.android.google.cn/reference/android/telecom/InCallService ）获取通话信息，与通话状态紧关联，在通话建立的时候开始运行，在通话结束的时候释放资源，查阅SDK代码：[core/src/main/java/com/ct/ertclib/dc/core/service/InCallServiceImpl.kt](core/src/main/java/com/ct/ertclib/dc/core/service/InCallServiceImpl.kt)。  
- TS.71 IDL接口：SDK与终端之间的接口，SDK通过这些接口获取小程序列表、下载小程序包，根据小程序指示创建IMS Data Channel、接受和发送数据，查阅SDK代码：[core/src/main/aidl/com/newcalllib/datachannel/V1_0](core/src/main/aidl/com/newcalllib/datachannel/V1_0)。  
- 拓展能力接口：为推进5G增强通话终端SDK的统一，即终端上只运行一个SDK，同时满足运营商为各自平台小程序提供特色能力的需求，SDK设计了拓展能力接口，允许不同运营商、终端厂商以AAR包形式引入的各自私有的特色能力，供小程序调用。  
  1）拓展能力接口定义，查阅SDK代码：[base/src/main/java/com/ct/ertclib/dc/base/port/ec/IEC.kt](base/src/main/java/com/ct/ertclib/dc/base/port/ec/IEC.kt)；  
  2）SDK接入和管理拓展能力的逻辑，查阅SDK代码：[core/src/main/java/com/ct/ertclib/dc/core/manager/common/ExpandingCapacityManager.kt](core/src/main/java/com/ct/ertclib/dc/core/manager/common/ExpandingCapacityManager.kt)；  
  3）终端厂商实现拓展能力的示例，查阅SDK代码：[oemec/src/main/java/com/ct/oemec/OemEC.kt](oemec/src/main/java/com/ct/oemec/OemEC.kt)。  
- JS API接口：小程序与SDK之间的接口，使用DSBridge（ https://github.com/wendux/DSBridge-Android ）框架实现，小程序通过这些接口操作IMS Data Channel和终端其他能力（包括上述拓展能力），查阅SDK代码：[core/src/main/java/com/ct/ertclib/dc/core/miniapp/bridge/JSApi.kt](core/src/main/java/com/ct/ertclib/dc/core/miniapp/bridge/JSApi.kt)。

## 三、项目结构 
NewCall  
├── app/小程序列表展示相关  
├── base/基础公共类，其他模块不直接引用，编译成aar后引用  
│   ├── data/数据结构  
│   └── port/接口  
├── build-logic/存放项目构建相关文件    
├── core/核心逻辑代码  
│   ├── aidl/DC、屏幕共享、拓展能力等AIDL接口  
│   └── core/  
│       ├── common/通用工具  
│       ├── constants/常量配置  
│       ├── data/数据结构  
│       ├── dispatcher/js api、小程序服务事件调度  
│       ├── factory/调度器工厂
│       ├── manager/各种管理类  
│       ├── miniapp/小程序(管理、UI、DC等)相关  
│       ├── picker/图片选择  
│       ├── port/各种接口  
│       ├── service/小程序、通话等服务  
│       ├── ui/除小程序空间和小程序本身的其他UI  
│       ├── usecase/js api、小程序服务事件处理  
│       └── utils/工具类   
├── libs/第三方库文件  
├── miniapp/小程序开发相关  
│   ├── webrtcDC/基于SDK实现GSMA TS.66定义的接口，可编译出webrtcDC.js库供小程序集成使用  
│   └── demo/小程序示例  
├── oemec/终端厂商拓展能力  
├── script/编译脚本  
└── testing/本地模拟测试相关  

## 四、技术栈
- 编程语言：Kotlin、java、js  
- 架构模式：MVVM  
- 异步处理：Coroutines + Flow  
- 数据库：Room  
- UI 框架：Jetpack Compose / XML Layouts  

## 五、开发环境
- JDK 版本 17
- Gradle 版本 8.1
- Android SDK 版本 compileSdk-34，minSdk-26
- 推荐开发工具 AndroidStudio

## 六、快速开始（构建发布）

- 配置：  
  1、DC 能力权限声明: 部分终端厂商对芯片DC能力做了权限控制，集成方需根据目标终端厂商的具体要求，在 app 的 AndroidManifest.xml 中声明对应的权限，否则 DC 相关接口调用可能被系统拒绝；  
  2、License 校验与小程序包验签默认实现: LicenseManager.kt 中的 license 校验（verifyLicense）和小程序包验签（verifyMiniAppPkg、verifyMiniAppFolder）默认返回 true（即默认放行）,如需启用，需自行实现这两个功能的具体算法，包括 license 的生成和校验、小程序包的签名和验签逻辑。

- 打包：目前共配置了四个渠道包：Normal(悬浮球入口版本)、Dialer(拨号盘入口版本)、Local(本地调试版本，用于本地调试)、Lab(接入了DCLab，用于调试及体验业务)

   ```bash
   ./gradlew assembleRelease

- 发布：  
  终端厂商需遵循[《5G增强通话商用SDK终端适配规范》](./document/5G增强通话商用SDK终端适配规范.docx)进行适配，以使SDK各功能正常运行在其终端上，并将SDK作为系统默认应用集成，随系统一起推送至经过适配的用户终端。  
  当用户通话时，如果终端集成Normal版本，原生通话界面上会以悬浮球的形式出现5G增强通话图标，点击该图标即可打开5G增强通话小程序空间；如果终端集成Dialer版本，需按照[《5G增强通话商用SDK终端适配规范》](./document/5G增强通话商用SDK终端适配规范.docx)实现，在原生通话界面增加固定入口按钮，点击该按钮即可打开5G增强通话小程序空间。
>[**:star2:终端集成适配中如遇到任何问题，请与我们联系，我们将提供全面的技术支撑！！！**](#十联系方式)

## 七、小程序开发调试
- 小程序开发：开发者需遵循HTML5、CSS3、ES6等web标准及[《IMS DC小程序开发文档》](./miniappdevelop/IMS%20DC小程序开发文档.docx)开发小程序，[jssdktest.vue](./miniappdevelop/jssdktest.vue)为小程序示例代码，[jssdk.js](./miniappdevelop/jssdk.js)为小程序开发需要集成的插件。
- 小程序本地调试：使用Local(本地调试版本)SDK，无需依赖IMS Data Channel的网络环境，无需终端适配，即可在普通Android终端上调试小程序，按照普通apk安装方式将Local版本SDK安装到手机，并将小程序zip包推至手机sdcard中，然后从手机桌面启动“电信增强通话”app，即可配置并调试小程序。  
- DCLab调测：联系我们在DCLab上部署小程序和AS，由DCLab分配体验号码，请按照普通apk安装方式将Lab版本SDK安装到手机，从手机桌面启动“电信增强通话”app，即可拨号体验。

## 八、许可证
本项目采用 [Apache2.0](https://www.apache.org/licenses/LICENSE-2.0.txt) 开源协议。

## 九、常见问题

### 1、谁应该使用该开源项目的代码

终端厂商或运营商获取代码后，按照上述 ["六、快速开始"](#六快速开始构建发布) 进行编译集成。

### 2、运营商可以做什么？

- 提供支持DC的网络环境，部署小程序，使用终端厂商集成SDK后的终端来测试业务。

- 在没有DC网络和适配终端的情况下，可以直接编译Local版本的SDK体验DC小程序。

### 3、如何使用Local版本体验DC小程序？

1、从[开源网站](https://github.com/GSMATerminals/IMS-DC-SDK-Open-Source/releases/tag/release-26.2.0)上下载Local版本apk和小程序包并在手机上安装。

2、将开源项目提供的小程序zip压缩包拷贝到手机SD卡目录下，并安装Local SDK。

3、将两台手机接入同一局域网（可以用手机热点实现）。

4、在手机桌面找到"5G增强通话"APP并打开，点击右上角的设置按钮进入设置页面，在设置页面中点击开启/关闭5G增强通话滑块开启5G增强通话。按照提示授权成功后，点击本地调试入口，进入本地调试页面。

5、点击右上角配置按钮进入小程序仓库页面，再点击右上角新增按钮，进入编辑小程序页面，点击选择小程序安装包，选择第2步的拷贝的zip包，填写小程序相关信息（如下图所示），填好点击保存（注：该步为模拟网络部署小程序的操作）。

<div align="center"><img src="https://github.com/GSMATerminals/IMS-DC-SDK-Open-Source/releases/download/media-assets-v1/Edit-MiniApp.jpg" alt="Edit-MiniApp" width="200" /></div>

6、在小程序仓库页面，一端选择server，待显示IP后点击启动，另一端选择client，填入server端显示的IP，点击启动。两端都回到上一页面，即本地调试页面。

7、点击模拟通话，会出现悬浮球，接通后点击悬浮球展示小程序列表，打开小程序即可体验简单的涂鸦互动。 

### 4、如何使用Lab版本SDK？
1、从[开源网站](https://github.com/GSMATerminals/IMS-DC-SDK-Open-Source/releases/tag/release-26.2.0)上下载Lab版本apk并在手机上安装，手机可上网。

2、联系我们获取体验号码的二维码。

3、在手机桌面找到"5G增强通话"APP并打开，扫描二维码。

4、拨打体验号码，使用DCLab上已有的DC业务。

5、也可联系我们在DCLab上部署DC小程序和业务AS，开展调测体验。

## 十、联系方式
xuq17@chinatelecom.cn

pengc23@chinatelecom.cn
