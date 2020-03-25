# LeakMemory

## 额外依赖

AndroidGodEye依赖LeakCanary来提供内存泄漏分析服务，请添加如下依赖

```groovy
    implementation 'cn.hikyson.godeye:godeye-leakcanary:VERSION_NAME'
```

> 这个库和LeakCanary有冲突，如果你的项目已经在使用LeakCanary，那么不要依赖此库，否则会影响你现有的LeakCanary

## 安装

使用如下配置进行安装

```java
GodEye.instance().install(GodEyeConfig.defaultConfigBuilder().withLeakConfig(new GodEyeConfig.LeakConfig()).build());
```

或者

```xml
<leakCanary />
```

## 数据生产与消费

使用如下方式监听模块输出的数据：

```java
try {
            GodEye.instance().observeModule(GodEye.ModuleName.LEAK_CANARY, new Consumer<LeakInfo>() {
                @Override
                public void accept(LeakInfo leakInfo) throws Exception {
                }
            });
        } catch (UninstallException e) {
            e.printStackTrace();
        }
```

`leakInfo`会在泄漏信息分析完成之后进行输出

## DebugMonitor Dashboard

![android_god_eye_leak](ART/android_god_eye_leak.gif)
