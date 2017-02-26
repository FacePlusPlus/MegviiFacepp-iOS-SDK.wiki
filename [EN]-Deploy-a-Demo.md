1. Download Demo Source Code
---

```shell
git clone https://github.com/FacePlusPlus/MegviiFacepp-iOS-SDK.git
```

2. Import Face SDK Static Library
---

* Open `FaceppDemo/FaceppDemo.xcworkspace` project file;
* Copy the [compiled Face SDK static library](https://github.com/FacePlusPlus/MegviiFacepp-iOS-SDK/wiki/%E5%BC%80%E5%A7%8B%E4%BD%BF%E7%94%A8) (including header file, model, static library) to `FaceppDemo/FaceppDemo/MGFaceppSDK/`, and add into the project; (The SDK downloaded from Face++ website contains compiled **Face SDK static library**, which you can directly use)

![Face++ configure](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_010.png)

3. Set License Configuration
---

* Add Online Licensing Manager SDK
    * [Online Licensing version SDK] Copy compiled [Online Licensing Manager SDK](https://github.com/FacePlusPlus/MegviiLicMgr-iOS-SDK) static library (including header file, model, static library) to `FaceppDemo/MGBaseKit/MegviiLicMgr-iOS-SDK` folder, and add into project: (The SDK downloaded from Face++ website contains compiled **Online Licensing Manager SDK aar file**, which you can directly use)

    * [Offline Licensing version SDK] Delete `MegviiLicMgr-iOS-SDK/libMGLicMgrSDK-0.2.0.a` from `MGBaseKit` project in Xcode;

* Rename the `MGNetAccount_example.h` in `FaceppDemo` project as `MGNetAccount.h`
    * [Online Licensing version SDK] Add your api_key and api_secret into `#define` string (api_key and api_secret are credentials to use Face++ cloud services, which can be accessed in [Face++ Console](https://console.faceplusplus.com/dashboard); Check the [tutorial](https://console.faceplusplus.com/documents/5671789) to learn about how to get api_key and api_secret);
    * [Offline Licensing version SDK] Change `#define MG_USE_ONLIE_AUTH 1` to `#define MG_USE_ONLINE_AUTH 0`;
    * Delete the line `#error ...`, so that it can be compiled properly;

![Face++ configure](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_011.png)

4. Set Bundle ID (ApplicationID)
---

Set the bundle-id in this project as the one you submit in Face++ Console. For how to set bundle-id in Face++ Console, check the [tutorial](https://console.faceplusplus.com/documents/5671789);

![Set Bundle ID](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_012.jpg)

5. Set Xcode Developer Certificates
---

Add developer certificates into project based on your Xcode version.

6. Run Demo App
---

You have set the demo project properly, now you can run demo app on your device.

![Face++ Demo run](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_013.png)

7. Next Step
---

Congratulations! You've finished this tutorial. You can refer to [Face++ iOS SDK API](https://github.com/FacePlusPlus/MegviiFacepp-iOS-SDK/wiki/Facepp-iOS-API), to learn more about how to use Face++ algorithms to power your applications.