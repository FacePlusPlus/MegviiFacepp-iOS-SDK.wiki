# iOS_人脸检测_联网授权V3版_运行Demo

## SDK简介
这个SDK是用来检测图片和视频流里面的人脸，并获取人脸关键点关键点坐标。

## 运行Demo

### 准备工作

* 注册官方账号：<https://console.faceplusplus.com.cn/register>
* 创建APIKey：<https://console.faceplusplus.com.cn/app/apikey/create>
  
APIKey有试用版和正式版:

* 体验SDK请创建创建试用的APIKey
* 正式上线请创建正式的APIKey, 正式APIKey使用前需要先购买次数包[点击购买](https://www.faceplusplus.com.cn/purchase-licenses-v3/)

![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/15105671813361.jpg)
      
创建APIKey完成,可以在[点击这里](https://console.faceplusplus.com.cn/app/apikey/list)查看已创建的APIKey

![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/15114311083482.jpg)

* 复制APIKey和APISecret
   
   * 点击查看按钮
     ![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/15280832365248.jpg)

  * 点击复制按钮
    ![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/15280832845740.jpg)

### 下载SDK
    
* SDK下载地址：<https://console.faceplusplus.com.cn/service/auth3/intro>

  ![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/15281654428654.jpg) 

### 配置相关文件
* 打开`FaceppDemo` 下的 `FaceppDemo.xcworkspace` 工程文件,<font color=red size=4>注意别打开错了</font>
![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/15114318154198.jpg)


* 填写APIKey和APISecret

    打开`MGNetAccount.h`文件,如果没有请手动创建，并添加内容如下:
  
  ```
    #define MG_LICENSE_KEY       @"xxxxx"  //填写你的APIKey
    #define MG_LICENSE_SECRET    @"xxxxx"  //填写你的APISecret
  ```
* 配置授权时长
  打开`MGFaceLicenseHandle.m`文件,修改第62行的`apiDuration`参数, <font color=red>试用APIKey只能填写 1, 正式的APIKey只能填写365</font>,填写错误则不会授权成功
  ![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/15281675890224.jpg)

    
### 编译运行
请使用<font color=red size=4>真机</font>编译运行，不支持模拟器运行。运行成功后效果如下:

![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/15253155454338.jpg)


***

## 常见问题

### 授权逻辑和次数计算规则

调用人脸检测前,请确保联网授权成功,联网授权代码:

```
        [MGFaceLicenseHandle licenseForNetwokrFinish:^(bool License, NSDate *sdkDate) {
            if (!License) {
                NSLog(@"联网授权失败 ！！！");
            } else {
                NSLog(@"联网授权成功");
            }
        }];
```

* 授权成功后本地会做缓存处理,再次调用该接口,内部先判断本地缓存是否在有效期内,如果在有效期内,则不会再次发起联网请求,如果不在有效期内,则会发起联网授权请求,成功后缓存在本地

* 计算次数的标准是,是否发起了联网授权的请求,通过上面代码调用授权,用户无需关心内部具体逻辑,在有效期内不会重复发起联网授权请求,也就不会重复计算次数

* 删除App后重装会重新发起联网授权请求,计算次数

### 如何收费和购买

* 试用APIKey
  
  试用APIKey每天可以免费发起<font color=red size=4>5次</font>联网授权请求,如果在不删除App的情况,您每天可以授权5台设备体验试用,超过5次后会报`DAILY_QUOTA_EXCEEDED`错误
  
* 正式APIKey
  价格和购买链接 <https://www.faceplusplus.com.cn/purchase-licenses-v3/>
  
  ![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/15281703512457.jpg)


### 试用APIKey如何转为正式的APIKey

1. 提前购买好次数包
 
2. 在项目中使用正式的APIKey

3. 项目中授权有效期填写为365天

### 重新创建试用APIKey是否可以继续试用

不可以继续试用,如果想继续体验可以等到明天,或者转为正式的APIKey并购买次数

### 购买的次数包是否可以跨平台使用

不可以的,比如您购买时选择的是iOS平台,那么只能在iOS平台上使用,在Android平台上则不能授权成功.如果需要在多个平台使用,建议每个平台都购买一定的次数包

## 常见的报错信息以及解决办法

### 编译报错信息如下：

![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/15281798857421.jpg)

原因及解决方案:

SDK不支持模拟器运行，请用真机调试运行

### 报错信息: AUTHENTICATION_ERROR

原因及解决方案:

APIKey或者APISecret不正确，请按照下图方式拷贝：

  ![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/14966338280725.jpg)

 ![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/14966420888751.jpg)

### 报错信息: LICENSE_NOT_FOUND

原因及解决方案:

授权日期没有填写正确,试用APIKey只能填写`1`,正式APIKey只能填写`365`

![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/15281675890224.jpg)

### 报错信息: INSUFFICIENT_BALANCE

原因及解决方案:
当前账户的次数包已经用完了,建议购买次数包之后继续使用,购买链接如下,注意平台<iOS & Andriod>的选择: <https://www.faceplusplus.com.cn/purchase-licenses-v3/>

### 报错信息: DAILY_QUOTA_EXCEEDED

原因及解决方案:

报错原因：试用的apikey每天只有5次授权，您已经超过5次授权了

解决方案: 如果想继续体验可以等到明天,或者转为正式的APIKey并购买次数

### 其他错误信息:

其他联网授权错误信息可以参考文档 <https://console.faceplusplus.com.cn/documents/23729623>
  
## 获取技术支持   

如果集成中有任何问题，请提交工单给技术支持<https://www.faceplusplus.com.cn/contact-us/#tech_support>

