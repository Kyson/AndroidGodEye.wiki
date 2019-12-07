# 应用磁盘占用

## 安装

使用如下配置进行安装

```java
GodEye.instance().install(GodEyeConfig.defaultConfigBuilder().withAppSizeConfig(new GodEyeConfig.AppSizeConfig(0)).build());
```

或者

```xml
<appSize delayMillis="0"/>
```

`delayMillis`用于表示获取appSize信息的延时时间

## 数据生产与消费

使用如下方式监听模块输出的数据：

```java
try {
        GodEye.instance().observeModule(GodEye.ModuleName.APP_SIZE, new Consumer<AppSizeInfo>() {
                @Override
                public void accept(AppSizeInfo appSizeInfo) throws Exception {
                }
            });
        } catch (UninstallException e) {
            e.printStackTrace();
        }
```

在安装之后延时`delayMillis`毫秒后进行回调

## DebugMonitor Dashboard

![android_god_eye_appsize](ART/android_god_eye_appsize.png)