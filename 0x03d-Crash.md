# Crash

> 目前只支持Java崩溃

## 安装

使用如下配置进行安装

```java
GodEye.instance().install(GodEyeConfig.defaultConfigBuilder().withCrashConfig(new GodEyeConfig.CrashConfig(new CrashFileProvider())).build());
```

或者

```xml
<crash crashProvider="cn.hikyson.godeye.core.internal.modules.crash.CrashFileProvider"/>
```

配置的CrashProvider用于保存和恢复Crash记录，默认使用AndroidGodEye中的CrashFileProvider，可以自定义CrashProvider，实现CrashProvider接口即可

## 数据生产与消费

使用如下方式监听启动模块输出的数据：

```java
try {
            GodEye.instance().observeModule(GodEye.ModuleName.CRASH, new Consumer<List<CrashInfo>>() {
                @Override
                public void accept(List<CrashInfo> crashInfos) throws Exception {
                }
            });
        } catch (UninstallException e) {
            e.printStackTrace();
        }
```

崩溃数据会在每次崩溃之后的下一次安装之后进行输出，crashInfos为CrashProvider中restoreCrash方法返回的Crash信息列表，默认是CrashFileProvider保存的之前的崩溃记录，按照崩溃时间从最新到最早（最新的崩溃记录在第一个）

## DebugMonitor Dashboard

![android_god_eye_crash_summary](https://github.com/Kyson/AndroidGodEye/raw/master/ART/android_god_eye_crash_summary.png)

![android_god_eye_crash_detail](https://github.com/Kyson/AndroidGodEye/raw/master/ART/android_god_eye_crash_detail.png)
