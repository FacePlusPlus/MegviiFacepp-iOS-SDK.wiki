# iOS_人脸关键点检测_联网授权SDK集成流程

### 这个SDK的功能是什么 ?
这个SDK是用来检测图片和视频流里面的人脸，并获取人脸关键点。

### 如何运行Demo

#### 准备工作
* 注册官方账号：<https://console.faceplusplus.com.cn/register>
* 创建APIKey：<https://console.faceplusplus.com.cn/app/apikey/create> 
  
APIKey有正式版和试用版之分，如果是调研SDK建议创建试用的即可。正式上线请用正式的apikey（正式版和试用版的详细区别请看文章末尾）

![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/15105671813361.jpg)
      
创建完成
![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/15114311083482.jpg)

* 下载SDK
    
 * 下载地址一：<https://codeload.github.com/FacePlusPlus/MegviiFacepp-iOS-SDK/zip/0.4.7-onlineauth>
   
 * 下载地址二：<https://console.faceplusplus.com.cn/service/face/intro>
  
![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/14963132043008.jpg)

* 在官网添加项目(Demo)的 bundleID，项目（Demo）里面的bundleID和这个需要保持一致，可以创建多个bundleID。添加地址：<https://console.faceplusplus.com.cn/app/bundle/create>

![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/15114324672972.jpg)

#### 配置相关文件
* 打开`FaceppDemo` 下的 `FaceppDemo.xcworkspace` 工程文件,<font color=red size=4>注意别打开错了</font>
![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/15114318154198.jpg)


* 填写APIKey和APISecret

    打开`MGNetAccount.h`文件,如果没有请自行创建，并添加内容如下:
  
  ```
   #define MG_USE_ONLINE_AUTH 1

    #define MG_LICENSE_KEY       @"xxxxx"  //填写你的APIKey
    #define MG_LICENSE_SECRET    @"xxxxx"  //填写你的APISecret
  
  ```

* 修改项目的bunldeID

确保项目的bunldeID和之前在官网填写的保持一致

![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/15114322964360.jpg)

#### 编译运行
请使用<font color=red size=4>真机</font>编译运行，不支持模拟器运行。

***

### 常见问题&技术支持:

##### 问题一：报错信息如下：
![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/15118534332348.jpg)

```
解决方案：SDK不支持模拟器运行，请用真机调试运行
```
##### 问题二：报错信息如下： 
报错信息：`AUTHENTICATION_ERROR`

```
解决方案：APIKey或者APISecret不正确，请按照下图方式拷贝：
```
  ![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/14966338280725.jpg)

 ![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/14966420888751.jpg)

##### 问题三： 报错信息如下： 
报错信息：`BUNDLE_NOT_EXIST`

```
解决方案：这个报错原因是因为项目（Demo）的bunldeID和官网的不一致或者没有在官网填写bundleID，请按照之前的步骤添加bundleID
```
##### 问题四：报错信息如下： 
报错信息：`DAILY_QUOTA_EXCEEDED`

```
解决方案：这个报错原因是试用的apikey每天只有5次授权，您已经超过5次授权了，请删掉并重新创建一个试用apikey，如何计算一次授权，看本文末尾。
```

##### 其他错误信息:
![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/15117535552946.jpg)

#### 正式APIKey和试用的APIKey的区别

* 试用版apikey免费，仅供测试使用，每天仅可授权5次，每次有效期只能为 1 天，超过5次授权后会报`DAILY_QUOTA_EXCEEDED`错误，解决办法就是删掉试用apikey并重新创建一个试用apikey。
    
* 正式版apikey是付费的，需要先购买次数包然后使用，次数包用完后则联网授权会不成功，正式apikey授权时间365天，代码中的授权时间也要对应，修改如下：
 ![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/15117649604662.jpg)

#### 怎么计算一次授权
所谓一次授权表示调用了授权接口并且调用成功（失败不计算次数），授权成功后，本地会有缓存，则在有效期内（试用版1天，正式版365天）不会再次发起授权请求，删除后重新安装会再次发起联网授权请求，扣除一次授权次数。例如，您用试用的apikey，不删除重装，那么是可以一直试用的。如果删了一次又重新安装，那么计算为2次授权，依然可用。如果你删了5次，第6次安装就会授权失败，解决办法就是删掉试用apikey并重新创建一个试用apikey。

#### 如何收费
* 试用版：每天可以免费授权5次
* 正式版：使用正式版请提前购买好授权次数包[点击->购买人脸关键点SDK](https://www.faceplusplus.com.cn/purchase-licenses/)
  
#### 技术支持
```
如果集成中有任何问题，请加群获取技术支持，群号：533372565 如果群满请在https://www.faceplusplus.com.cn/最底部获取最新群号

```

