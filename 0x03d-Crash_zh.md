# Crash

## 额外依赖

AndroidGodEye的Crash收集模块使用了开源项目[xCrash](https://github.com/iqiyi/xCrash)，所以你需要在项目中添加依赖，否则Crash模块会安装失败（当然如果你不需要Crash收集功能的话可以忽略这个失败信息）

```groovy
implementation project(':android-godeye-toolboxes:android-godeye-xcrash')
```

> 支持Java和Native崩溃

## 安装

使用如下配置进行安装

```java
GodEye.instance().install(GodEyeConfig.defaultConfigBuilder().withCrashConfig(new GodEyeConfig.CrashConfig(false)).build());
```

或者

```xml
<crash immediate="false"/>
```

配置的immediate表示是否需要将Crash立即输出，如果为true，那么一旦发生Crash将会立即输出，如果为false，那么一般情况下会在崩溃之后的下一个安装crash模块之后立刻输出，但是，如果崩溃文件在内部保存的时候发生异常的特殊情况下也会在Crash之后立即输出

## 数据生产与消费

使用如下方式监听模块输出的数据：

```java
try {
           GodEye.instance().observeModule(GodEye.ModuleName.CRASH, (List<CrashInfo> crashInfos) -> {
                });
        } catch (UninstallException e) {
            e.printStackTrace();
        }
```

输出时机如上文所述，maps中保存了crash信息的列表，map的每个字段的key值见TombstoneParser类

## DebugMonitor Dashboard

![android_god_eye_crash_summary](https://github.com/Kyson/AndroidGodEye/raw/master/ART/android_god_eye_crash_summary.png)

![android_god_eye_crash_detail](https://github.com/Kyson/AndroidGodEye/raw/master/ART/android_god_eye_crash_detail.png)
