1. Download Project SDK source code
---

```shell
git clone https://github.com/FacePlusPlus/MegviiFacepp-iOS-SDK.git
```

Note: if you are not using the latest version, please find corresponding version in [tags](https://github.com/FacePlusPlus/MegviiFacepp-iOS-SDK/tags).

2. Download Face++ Face SDK
---

Please create an account on [Face++ website](https://www.faceplusplus.com/), and download iOS SDK (Online Licensing version) from the console. (For Offline Licensing version, please contact our sales: business@faceplusplus.com)

![Download Face++ Face SDK](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_001.png)

Note: in the SDK downloaded from Face++ webiste, a compiled static library has already been included. You can skip the steps below, and refer to [Deploy a Demo](https://github.com/FacePlusPlus/MegviiFacepp-iOS-SDK/wiki/%E8%BF%90%E8%A1%8C%E4%B8%80%E4%B8%AA-Demo) for how to use this SDK to build a simple app with face detection features.

3. Import Static Library
---

* Open `MegviiFacepp-iOS-SDK/MGFacepp.xcworkspace` project file;
* Unzip the SDK downloaded from Face++ website, copy `libMegviiFacepp-0.3.4.a` and `megviifacepp_0_3_4_model` (we use SDK version 0.3.4 here as an example) to `MegviiFacepp-iOS-SDK/MGFacepp/MegviiFacepp_C_SDK/`;
* Copy all the files in `MegviiFacepp-iOS-SDK/MGFacepp/MegviiFacepp_C_SDK/` to `MGFacepp` project;
* Set project files, choose `TARGETS > MGFacepp > Build Phases > Copy bundle`, add `megviifacepp_0_3_4_model`, and then in `MGFacepp > Build Setting`, search for `Current Project Version`, change it as the SDK version (such as 0.3.4);

![Face++ configure](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_006.png)

![Face++ configure](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_002.png)

* Open `MGFaceppCommon.h`, change the value of `KMGFACEMODELNAME` as the name of the model;

![Face++ configure](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_003.png)

* Choose `MGFaceppSDKTest project (this project is a simple test demo)> MGFaceppSDKTest > General > Linked Frameworks Libraries`, add `libMGFacepp-0.3.4.a` (we use SDK version 0.3.4 here as an example). Add corresponding megviifacepp_0_3_4_model (we use SDK version 0.3.4 here as an example);

![Face++ configure](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_004.png)

* Choose `scheme > SDKTest`, run test, you will see the following result in the console:

![SDKTest run](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_005.png)

* This output indicates that test run successfully. (For Online Licensing SDK users, you have to compile Licensing Manager SDK before you can use Face++ facial recognition. Please continue to complete the following steps, and then turn to [Licensing Manager SDK guide](https://github.com/FacePlusPlus/MegviiLicMgr-iOS-SDK/wiki/%E7%AE%80%E4%BB%8B) for how to compile Licensing Manager SDK)

4. Export Static Library
---

You have tested our SDK on your device, now you can export SDK in order to integrate it into your projects.

* Choose `scheme > SDKTest\_release`, choose to run on device. Then libMGFacepp-0.3.4.a will be generated, which is the compiled Objective-C SDK;
* Navigate to the enclosing folder of libMGFacepp-0.3.4.a. All the files in this folder (including the header file, model) are the static library we exported.

![Face++ export library](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/img_008.png)

5. Next Step
---

* After compiling a static library, you can refer to [Deploy a Demo](https://github.com/FacePlusPlus/MegviiFacepp-iOS-SDK/wiki/%E8%BF%90%E8%A1%8C%E4%B8%80%E4%B8%AA-Demo) for how to use this SDK to build a simple app with face detection features.