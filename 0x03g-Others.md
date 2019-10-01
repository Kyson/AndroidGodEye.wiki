# Cpu
public static final String CPU = "CPU";
        public static final String BATTERY = "BATTERY";
        public static final String FPS = "FPS";
        public static final String HEAP = "HEAP";
        public static final String PSS = "PSS";
        public static final String RAM = "RAM";
        public static final String TRAFFIC = "TRAFFIC";
        public static final String THREAD = "THREAD";


## 安装

使用如下配置进行安装

```java
GodEye.instance().install(GodEyeConfig.defaultConfigBuilder().withCpuConfig(new GodEyeConfig.CpuConfig(2000, 2000)).build());
```

或者

```xml
<cpu intervalMillis="2000" sampleMillis="2000"/>
```

intervalMillis表示每隔多久获取一次cpu数据，sampleMillis表示cpu数据的采样间隔

## 数据生产与消费

使用如下方式监听模块输出的数据：

```java
try {
            GodEye.instance().observeModule(GodEye.ModuleName.CPU, new Consumer<CpuInfo>() {
                @Override
                public void accept(CpuInfo cpuInfo) throws Exception {
                }
            });
        } catch (UninstallException e) {
            e.printStackTrace();
        }
```

回调会每隔intervalMillis时间输出一次

## DebugMonitor Dashboard

![android_god_eye_leak](https://github.com/Kyson/AndroidGodEye/raw/master/ART/android_god_eye_leak.gif)
