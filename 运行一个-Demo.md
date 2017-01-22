1. 下载 Demo 源码
---

如果你还没有下载过源码，可以运行以下命令下载 Demo 源码。

```shell
git clone https://github.com/FacePlusPlus/MegviiFacepp-iOS-SDK.git
```

2. 添加人脸 SDK 的静态库
---

* 打开 `FaceppDemo/FaceppDemo.xcworkspace` 项目文件；
* 将已经[打包好的人脸 SDK 的静态库](https://github.com/FacePlusPlus/MegviiFacepp-iOS-SDK/wiki/%E5%BC%80%E5%A7%8B%E4%BD%BF%E7%94%A8)（包括头文件、模型、静态库）拷贝到 `FaceppDemo/FaceppDemo/MGFaceppSDK/` 目录下，并添加至项目中；(_注：在官网下载的 SDK 包中也包含了已经编译好的**人脸 SDK 的静态库**，你也可以选择直接使_)

![Face++ 项目配置](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_010.png)

3. 配置授权管理
---

* 添加授权管理 SDK
    * 【对于联网授权的 SDK】将编译打包好的[联网授权管理 SDK](https://github.com/FacePlusPlus/MegviiLicMgr-iOS-SDK)的静态库（包括头文件、模型、静态库）拷贝到 `FaceppDemo/MGBaseKit/MegviiLicMgr-iOS-SDK` 目录下，并添加至项目中；(_注：在官网下载的 SDK 包中也包含了已经编译好的**联网授权管理 SDK**，你也可以选择直接使_)
    * 【对于非联网授权的 SDK】在 Xcode 中需将 `MGBaseKit` 工程下 `MegviiLicMgr-iOS-SDK/libMGLicMgrSDK-0.2.0.a` 文件从项目中删除；

* 将 `FaceppDemo` 项目下的 `MGNetAccount_example.h` 文件重命名为 `MGNetAccount.h`
    * 【对于联网授权的 SDK】 需要将 api_key 和 api_secret 填写到 `#define` 的字符串中；（api_key 和 api_secret 是 Face++ 云服务的服务使用凭证，可以在 [Face++ 网站的控制台](https://console.faceplusplus.com.cn/dashboard)中申请获得，你也可以[查看教程](https://console.faceplusplus.com.cn/documents/5671789)学习如何申请 api_key 和 api_secret）；
    * 【对于非联网授权的 SDK】 需要将 `#define MG_USE_ONLIE_AUTH 1` 修改为 `#define MG_USE_ONLINE_AUTH 0`；
    * 在完成上述修改后，将 `#error ...` 这一行删掉，以保证可以正常编译；

![Face++ 项目配置](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_011.png)

4. 配置 Bundle ID
---

将项目中的 bundle-id，修改为与你在官网上设置的相同。如果你不会在官网上配置 bundle-id，可以[查看教程](https://console.faceplusplus.com.cn/documents/5671789)。

![配置 Bundle ID](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_012.jpg)

5. 配置 Xcode 开发者证书
---

根据你使用的 Xcode 版本，将开发者证书添加到项目中。

6. 运行 Demo
---

至此 Demo 项目已经配置完成，接下来只需真机运行就可以看到效果了。

![运行 Demo](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_013.png)

7. 下一步
---

恭喜你已经完成了入门教程，接下来你可以进一步学习 [Face++ iOS SDK 的 API](https://github.com/FacePlusPlus/MegviiFacepp-iOS-SDK/wiki/Facepp-iOS-API) 接口，更好的使用我们提供的人脸算法来进行开发，为你的 APP 添加智能的 AI。