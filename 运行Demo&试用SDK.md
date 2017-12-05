如果使用中有任何问题，欢迎加入QQ群：`511492580`

备注: 试用版每天仅能授权5次,每次授权时间为24小时,每台设备授权成功后当天无需重复授权,超出5次后新设备将不能授权.卸载后重新安装属于重新授权,计算授权次数.

### 从Github下载demo

* 下载地址: <https://github.com/FacePlusPlus/MegviiFacepp-iOS-SDK/tree/master>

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

### 注意事项:

* 必须真机测试,模拟器会报错
* 必须填写申请的 API Key 和 secret，否则无法正常检测人脸
* 必须将bundleId更新为 API Key绑定的bundleId

### 常见问题:
####  0.5.2 版本问题
  使用视频流却检测无法检测人脸信息
  
  * 解决方案如下:
  ![](https://github.com/FacePlusPlus/Document-Resource/raw/master/MegviiFacepp/img/iOS_OnlineAuth_CN/14919893808914/14948362590842.jpg)

可选模式如下: 
    * MGFppDetectionModeDetect, // 检测图片
    * MGFppDetectionModeTrackingFast, // 检测视频流
    * MGFppDetectionModeTrackingRobust, // 检测视频流
    * MGFppDetectionModeTrackRect, // 检测视频流，只出人脸框
    
