# 1.概述

CC视频Android 短视频整合了摄像头滤镜、录制、合并等功能，方便用户开发短视频功能，目前支持android4.3以上的版本。

## 1.1 功能特性
|           功能                             | 描述       |
| :--------------------------------------- | :------- |
| 录制  | 支持录制视频 |
| 滤镜  | 支持为视频添加滤镜 |
| 合并  | 支持合并视频 |
| 上传  | 支持上传视频 |


## 1.2 阅读对象

本文档为技术文档，需要阅读者：
* 具备基本的Android开发能力
* 准备接入短视频SDK功能
* 对CC点播产品使用方法有基础的了解，[使用帮助地址](http://doc.bokecc.com/vod/nav/)。

# 2.开发准备

* Android Studio : Android 开发IDE
* Android SDK : Android 官方SDK

# 3.快速集成

1. 复制assets文件夹的内容到工程的assets里
2. app的builde.gradle设置minSdkVersion=18
3. 配置gradle的dependencies，增加compile ‘com.googlecode.mp4parser:isoparser:1.1.22’
4. 导入magicfilter库
5. 参考demo，整合滤镜、录制、合并、上传功能

# 4.功能使用

CC视频短视频demo请参考提供的demo内容，里面可配置的部分请自行配置。

第三方库：

1. com.seu.magicfilter.filter.helper.MagicFilterType //这个类是目前已有的滤镜
2. com.seu.magicfilter.encoder.MediaVideoEncoder.prepare() //设置录制视频的参数

# 5.API查询
