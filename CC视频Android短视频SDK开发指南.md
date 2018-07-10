# 1. 概述

CC视频Android 短视频整合了摄像头滤镜、录制、合并等功能，方便用户开发短视频功能，目前支持android4.3以上的版本。

## 1.1 功能特性
|           功能                             | 描述       |
| :--------------------------------------- | :------- |
| 拍摄  | 支持短视频拍摄 |
| 摄像头切换  | 支持拍摄过程中切换摄像头 |
| 断点拍摄  | 支持拍摄过程中可暂停 |
| 美颜滤镜  | 支持拍摄加入美颜滤镜 |
| 视频裁剪  | 裁剪视频画面和时长 |


## 1.2 阅读对象

本文档为技术文档，需要阅读者：
* 具备基本的Android开发能力
* 准备接入短视频SDK功能
* 对CC点播产品使用方法有基础的了解，[使用帮助地址](http://doc.bokecc.com/vod/nav/)。

# 2. 开发准备

* Android Studio : Android 开发IDE
* Android SDK : Android 官方SDK

# 3. 快速集成

## 3.1 引入SDK

1. 复制assets文件夹的内容到工程的assets里
2. app的builde.gradle设置minSdkVersion=18
3. 配置gradle的dependencies，增加compile ‘com.googlecode.mp4parser:isoparser:1.1.22’
4. 导入magicfilter库

## 3.2 配置需要的权限

```
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-permission android:name="android.permission.RECORD_AUDIO" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.MOUNT_UNMOUNT_FILESYSTEMS" />
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
    <uses-permission android:name="android.permission.READ_LOGS" />
```

## 3.3 添加相机拍摄布局

```
   <com.seu.magicfilter.widget.MagicCameraView
        android:id="@+id/magic_camera_view"
        android:visibility="invisible"
        android:layout_width="0dp"
        android:layout_height="0dp"
        android:layout_marginLeft="0dp"
        android:layout_marginRight="0dp"
        android:layout_marginTop="0dp"
        app:layout_constraintHorizontal_bias="0.0"
        app:layout_constraintLeft_toLeftOf="parent"
        app:layout_constraintRight_toRightOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        android:layout_marginBottom="0dp"
        app:layout_constraintBottom_toTopOf="@+id/progress_view" />
```

## 3.4 初始化拍摄引擎

```
   private void initMagicEngine() {
        MagicEngine.Builder builder = new MagicEngine.Builder();
        magicEngine = builder.build((MagicCameraView)findViewById(R.id.magic_camera_view));
    }
```

## 3.5 点击按钮开始录制
```
   private void startRecording() {
        recordVideoPath = pathEx + getDateTimeString() + ".mp4";

        File file = new File(pathEx);
        if (!file.exists()) {
            file.mkdirs();
        }

        mediaObject.buildMediaPart(recordVideoPath);

        try {
            mMuxer = new MediaMuxerWrapper(recordVideoPath);
            if (true) {
                //TODO 配置录制文件的大小,此处录制大小需要和camera预览分辨率一致
                new MediaVideoEncoder(mMuxer, mMediaEncoderListener, CAMERA_WIDTH, CAMERA_HEIGHT);
            }

            if (true) {
                new MediaAudioEncoder(mMuxer, mMediaEncoderListener);
            }
            mMuxer.prepare();
            mMuxer.startRecording();
        } catch (final IOException e) {
            Log.i(TAG, "startCapture:", e);
        }
    }
```

# 4. 功能使用

## 4.1 断点回删视频

可以点击删除键删除录制的视频

```
   private void deleteLastVideo() {

        if (mediaObject.getMedaParts().size() < 1) {
            toastSomeThing("请先录制一段视频");
            return;
        }

        if (mMuxer != null) {
            toastSomeThing("录制中，请停止录制后进行删除操作");
            return;
        }

        MediaObject.MediaPart currentPart = mediaObject.getCurrentPart();
        if (currentPart.remove) {
            mediaObject.removePart(currentPart, true);
            resetFinishCaptureView();

        } else {
            currentPart.remove = true;
        }
    }
```

## 4.2 使用滤镜功能

```
private void switchFilterStatus() {
        if (isOpen) {
            filterView.setImageResource(R.drawable.filter_close);
            magicEngine.setFilter(MagicFilterType.NONE);
            isOpen = false;
        } else {
            filterView.setImageResource(R.drawable.filter_open);
            magicEngine.setFilter(MagicFilterType.BEAUTY);
            isOpen = true;
        }
    }
```

## 4.3 切换前后摄像头

```
private void switchCamera() {
        magicEngine.switchCamera();
        flashControlView.setImageResource(R.drawable.light_ic_off);
    }
```

## 4.4 开启与关闭闪光灯

```
private void switchFlash() {
        switch (magicEngine.switchFlash()) {
            case CameraEngine.FLASH_ON:
                flashControlView.setImageResource(R.drawable.light_ic_on);
                break;
            case CameraEngine.FLASH_OFF:
                flashControlView.setImageResource(R.drawable.light_ic_off);
                break;
            default:
                break;
        }
    }
```

## 4.5 视频合并

```
 private void mergeVideo() {
        if (mediaObject.getMedaParts().size() > 1) {
            outName = pathEx + suffix;
            mp4ParserMerge();
        } else {
            outName = mediaObject.getMedaParts().get(0).mediaPath;
            mediaObject.clearAll(false);
            runOnUiThread(new Runnable() {
                @Override
                public void run() {
                    startPreviewActivity();
                }
            });
        }
    }
```

## 4.6 视频裁剪功能
可以裁剪视频画面和时长，首先将ffmpeg拷贝到assets文件夹下，裁剪方法如下：
```
 VideoCutHelper.getInstance().cropVideo(this,
                path, outPut,
                startTime, duration,
                cropWidth, cropHeight,
                x, y, new VideoCutHelper.FFListener() {

                    public void onProgress(Integer progress) {
                        
                    }

                    public void onFinish() {
                        
                    }

                    public void onFail(String msg) {
                        

                    }
                });
```






