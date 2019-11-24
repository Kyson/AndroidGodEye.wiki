# Crash

## Extra dependencies

AndroidGodEye's crash collection module depends on the open source project [xCrash](https://github.com/iqiyi/xCrash), so you need to add the dependency in your project, otherwise the crash module will fail to install (if you don't need the crash collection function, you can ignore this failure information and remove this dependency)

```groovy
implementation project(':android-godeye-toolboxes:android-godeye-xcrash')
```

> Support Java and native crash

## Install

Use the following configuration to install

```java
GodEye.instance().install(GodEyeConfig.defaultConfigBuilder().withCrashConfig(new GodEyeConfig.CrashConfig(false)).build());
```

or

```xml
<crash immediate="false"/>
```

'Immediate' indicates whether to output crash immediately. If it is true, the crash will be output immediately in case of crash. If it is false, the crash will be output when crash module be installed next time. However, if the crash file is saved failed, it will be output immediately after crash regardless of 'immediate' configuration.

## Production and consumption of data

use the following methods to observe the output:

```java
try {
           GodEye.instance().observeModule(GodEye.ModuleName.CRASH, (List<CrashInfo> crashInfos) -> {
                });
        } catch (UninstallException e) {
            e.printStackTrace();
        }
```

## DebugMonitor Dashboard

![android_god_eye_crash_summary](https://github.com/Kyson/AndroidGodEye/raw/master/ART/android_god_eye_crash_summary.png)

![android_god_eye_crash_detail](https://github.com/Kyson/AndroidGodEye/raw/master/ART/android_god_eye_crash_detail.png)
