# Startup

## 安装

使用如下配置进行安装

```java
GodEye.instance().install(GodEyeConfig.defaultConfigBuilder().withStartupConfig(new GodEyeConfig.StartupConfig()).build());
```

或者

```xml
<startup />
```

> AndroidGodEye 3.0开始启动模块也需要安装

## 数据生产与消费

启动数据需要自行生产，在App完全启动之后调用

```java
StartupInfo startupInfo = new StartupInfo(StartupInfo.StartUpType.COLD, homeEndTime - mApplicationStartTime)
GodEyeHelper.onAppStartEnd(startupInfo);
```

使用如下方式监听启动模块输出的数据：

```java
try {
            GodEye.instance().observeModule(GodEye.ModuleName.STARTUP, new Consumer<StartupInfo>() {
                @Override
                public void accept(StartupInfo startupInfo) throws Exception {
                }
            });
        } catch (UninstallException e) {
            e.printStackTrace();
        }
```

在启动结束之后进行输出，startupInfo记录了启动的耗时，是否冷热启动等等

## DebugMonitor Dashboard

![android_god_eye_dashboard2](https://github.com/Kyson/AndroidGodEye/raw/master/ART/android_god_eye_dashboard2.png)
