# Startup

## Install

Use the following configuration to install

```java
GodEye.instance().install(GodEyeConfig.defaultConfigBuilder().withStartupConfig(new GodEyeConfig.StartupConfig()).build());
```

or

```xml
<startup />
```

> Startup module need to install after AndroidGodEye Version 3.0

## Production and consumption of data

You need to call `GodEyeHelper.onAppStartEnd(startupInfo)` after app startup end:

```java
StartupInfo startupInfo = new StartupInfo(StartupInfo.StartUpType.COLD, homeEndTime - mApplicationStartTime)
GodEyeHelper.onAppStartEnd(startupInfo);
```

use the following methods to observe the output:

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

Callback after the end of startup, startupinfo records the start-up time, whether it is hot or cold startup, etc.

## DebugMonitor Dashboard

![android_god_eye_dashboard2](https://github.com/Kyson/AndroidGodEye/raw/master/ART/android_god_eye_dashboard2.png)
