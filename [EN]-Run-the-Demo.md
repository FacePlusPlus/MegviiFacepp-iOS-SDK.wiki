## How to run the Demo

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


* That’s all for the configuration

 ![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_EN/14963100854673/14966322211256.jpg)

* Get Started!

If have any problem please contact us by sending email to support-mc@megvii.com