## How to run the Demo

### Step One: download SDK and uncompress
* Trial version:

Note: there are only 5 licenses per day for trial version, the licensed time is 24 hours, which means you cannot get license for more devices after the fifth device. Uninstall and reinstall is considered a new license, which will be counted.

![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_EN/14968245379235/14968254851266.jpg)

* The uncompressed SDK directory would be like

![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_EN/14968245379235/14968277494227.jpg)

Note that the version for the two files above (for example, here we have <font color=red size=4>version 0.4.7</font>). We will need them on the next step.

### Step Two: download demo on Github
* Download: <https://github.com/FacePlusPlus/MegviiFacepp-iOS-SDK/tree/0.4.7-onlineauth>

* Choose the corresponding version, and the filename extension is a branch of <font color=red size=4>onlineauth</font>, the version here is the same as the one in the first step.
![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_EN/14968245379235/14968278354423.jpg)

* Download codes

![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_EN/14968245379235/14968278864996.jpg)


### Acquire appkey and appsecret
* Create `APIKey` and `APISecret`

![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_EN/14968245379235/14968284922163.jpg)


* Bind bundleID, this bundleID has to be identical to the bundleID in the demo or in your projects.

![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_EN/14968245379235/14968285790293.jpg)


* How to copy `APIkey` and `APIsecret`

![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_EN/14968245379235/14968288274352.jpg)

![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_EN/14968245379235/14968288578594.jpg)


###Step Three: configure files
* Open file `FaceppDemo.xcworkspace`  under  `FaceppDemo`, <font color=red size=4>be careful don’t open the wrong one.</font>
![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_EN/14968245379235/14969068066438.jpg)

* Create file `MGNetAccount.h`, and add the following contents:

```
#define MG_USE_ONLINE_AUTH 1

#define MG_LICENSE_KEY       @"xxxxx"  //your APIkey
#define MG_LICENSE_SECRET    @"xxxxx"  //your APIsecret
```

* Delete `libMGFacepp-0.4.7.a` and `megviifacepp_0_4_7_model` which is in red, and drag these two files you got from <font color=red size=4>step one</font> to the corresponding directory.

* Note that whether the two files <font color=red size=4>libMGFacepp-0.4.7.a and megviifacepp_0_4_7_model have identical directory and filename to the ones on the screenshot below, </font> if not, you will not be able to build success.

![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_EN/14968245379235/14969069036850.jpg)

![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_EN/14919893808914/14932003037644.jpg)

* Delete the file `libMGLicMgrSDK-0.3.0.a` , and drag the files you got from step one to the corresponding directory.
![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_EN/14968245379235/14969077248119.jpg)


* That’s all for the configuration

 ![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_EN/14963100854673/14966322211256.jpg)

* Get Started!

If have any problem please contact us by sending email to support-mc@megvii.com