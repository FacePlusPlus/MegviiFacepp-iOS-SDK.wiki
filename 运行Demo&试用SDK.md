如果使用中有任何问题，欢迎加入QQ群：`511492580`

### 第一步 : 获取SDK并解压

*  试用版:
  
  备注: 试用版每天仅能授权5次,每次授权时间为24小时,每台设备授权成功后当天无需重复授权,超出5次后新设备将不能授权.卸载后重新安装属于重新授权,计算授权次数.
![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/14963100854673/14963132043008.jpg)

* 正式版
  
  使用正式联网授权版本请提前购买好授权次数[点击购买人脸关键点SDK](https://www.faceplusplus.com.cn/purchase-licenses/)

* SDK解压后目录结构为
 ![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/14963100854673/14963133970524.jpg)

注意上面两个文件的版本号,比如这里的是<font color=red size=4>0.4.7版本</font>,下一步会用到


### 第二步 从Github下载demo

* 下载地址: <https://github.com/FacePlusPlus/MegviiFacepp-iOS-SDK/tree/0.4.7-onlineauth>

* 选择对应的版本,后缀名为<font color=red size=4>onlineauth</font>的分支,版本与**第一步**的版本对应
![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/14963100854673/14963135267182.jpg)

* 下载代码（注意不要下载错了）
![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/14963100854673/14963135695295.jpg)

### 获取apikey 和 apisecret

[点击创建APIKey](https://console.faceplusplus.com.cn/app/apikey/create)

* 创建`APIKey` 和 `APISecret`
![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/14963100854673/14966334479154.jpg)

* 绑定bundleID,这个bundleID 要与你demo或者项目里的bundleID一致,可以创建多个bunleID.
 
[点击创建bundleID](https://console.faceplusplus.com.cn/app/bundle/create)

  ![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/14963100854673/14966335114648.jpg)

* 怎么复制`APIkey` 和 `APIsecret`
  ![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/14963100854673/14966338280725.jpg)

 ![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/14963100854673/14966420888751.jpg)

### 第三步 配置相关文件

* 打开`FaceppDemo` 下的 `FaceppDemo.xcworkspace` 工程文件,<font color=red size=4>注意别打开错了</font>
![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/14919893808914/14920511579675.jpg)

* 创建`MGNetAccount.h`文件,并添加内容如下:
  
  ```
    #define MG_USE_ONLINE_AUTH 1
    #define MG_LICENSE_KEY       @"xxxxx"  //你的appkey,官网注册
    #define MG_LICENSE_SECRET    @"xxxxx"  //你的secret,官网注册

  ```
  
* 删除`libMGFacepp-0.4.7.a` 和 `megviifacepp_0_4_7_model`这两个显示红色的文件,并将<font color=red size=4>第一步</font>获取的这两个文件拖入相应位置.

* 注意这两个文件 <font color=red size=4>libMGFacepp-0.4.7.a 和 megviifacepp_0_4_7_model 文件路径和文件名是否和下面截图一致</font>,如果弄错了会编译不通过

![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/14963100854673/14966313074745.jpg)



![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/14919893808914/14932003037644.jpg)

* 删除 `libMGLicMgrSDK-0.3.0.a`这个文件,并将第一步获取的这个文件拖到相应位置.
 ![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/14963100854673/14966318452117.jpg)

* 整体配置流程如下:
![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/14963100854673/14966326004729.jpg)


* 配置完成是这样
  ![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/14963100854673/14966322211256.jpg)


### 注意事项:

* 必须真机测试,模拟器会报错
*  <font color=red size=4>model文件必须是官网下载的,其他途径的SDK可能不匹配,引起程序崩溃.</font>
* 必须严格按照本文档处理,包括demo的下载地址,SDK的来源,SDK的集成,否则demo无法运行

### 常见问题:
####  0.4.7 版本问题
  使用图片测试可以检测出人脸关键点信息。
  使用视频流却检测无法检测人脸信息
  
  * 解决方案如下:
  ![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/14919893808914/14948362590842.jpg)

可选模式如下(图中用的是MGFppDetectionModeTrackingSmooth): 
    MGFppDetectionModeNormal
    MGFppDetectionModeTracking
    MGFppDetectionModeTrackingSmooth
    
#### 问题一: 报错信息如下:

```
[initWithModel:] 初始化失败，modelData 与 SDK 不匹配！，请检查后重试！errorCode:104
```
* 解决方案: 从github下载的Demo不对,应该选择后缀为`onlineauth`的对应版本.
* 没有注册绑定bundleid


#### 问题二: 报错如下图

![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/14919893808914/14932004841102.jpg)

* 解决方案:

 <font color=red size=4>.a文件</font>拖错了,再看看是这个`libMGFacepp-0.4.x.a`文件


#### 问题三:  控制台报错信息如下:
  
  ```
  FaceppDemo[13531:3601558] [initWithModel:] 初始化失败，无法读取 modelData，请检查！ 
  
  ```
* 解决方案:  拖`megviifacepp_0_4_7_model`这个文件时忘了勾选target了吧,可以删了重新拖进来