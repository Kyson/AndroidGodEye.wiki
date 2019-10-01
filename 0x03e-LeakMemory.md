# LeakMemory

## 安装

使用如下配置进行安装

```java
GodEye.instance().install(GodEyeConfig.defaultConfigBuilder().withLeakConfig(new GodEyeConfig.LeakConfig(true, true, new DefaultLeakRefInfoProvider())).build());
```

或者

```xml
<leakMemory debug="true" debugNotification="true" leakRefInfoProvider="cn.hikyson.godeye.core.internal.modules.leakdetector.DefaultLeakRefInfoProvider"/>
```

配置的leakRefInfoProvider用于提供泄漏的页面信息，默认使用AndroidGodEye中的DefaultLeakRefInfoProvider，可以自定义leakRefInfoProvider，实现LeakRefInfoProvider接口即可，这里提供的信息会带入后续的回调leakMemoryInfo中

## 数据生产与消费

使用如下方式监听模块输出的数据：

```java
try {
            GodEye.instance().observeModule(GodEye.ModuleName.LEAK, new Consumer<LeakQueue.LeakMemoryInfo>() {
                @Override
                public void accept(LeakQueue.LeakMemoryInfo leakMemoryInfo) throws Exception {
                }
            });
        } catch (UninstallException e) {
            e.printStackTrace();
        }
```

leakMemoryInfo会在每次检测到泄漏之后进行输出，但是！需要注意的是，因为泄漏的检测非常耗时，所以会分成多个步骤，leakMemoryInfo.status保存了当前泄露检测的进度，进度的状态如下，只有STATUS_DONE才是检测完全结束了：

```java
@Retention(RetentionPolicy.SOURCE)
        @IntDef({Status.STATUS_INVALID, Status.STATUS_DETECT, Status.STATUS_START, Status.STATUS_PROGRESS, Status.STATUS_RETRY, Status.STATUS_DONE})
        public @interface Status {
            public static final int STATUS_INVALID = -1;
            public static final int STATUS_DETECT = 0;
            public static final int STATUS_START = 1;
            public static final int STATUS_PROGRESS = 2;
            public static final int STATUS_RETRY = 3;
            public static final int STATUS_DONE = 4;
        }
```

由于分析内存泄漏非常消耗cpu和内存，所以在生产环境下使用需要设置配置中的debug和debugNotification为false，这样生产环境的步骤只会有STATUS_DONE，而且回调中的leakMemoryInfo也不会有分析的gc root等信息

## DebugMonitor Dashboard

![android_god_eye_leak](https://github.com/Kyson/AndroidGodEye/raw/master/ART/android_god_eye_leak.gif)
