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
GodEye.instance().install(GodEyeConfig.defaultConfigBuilder().withLeakConfig(new GodEyeConfig.LeakConfig(true)).build());
```

或者

```xml
<leakCanary debug="true" />
```

配置的`debug`表示是否需要在debug环境下使用，如果是true，会分析泄漏的所有信息，如果是false，那么不会dump内存信息，只会获取页面是否泄漏，没有详细泄漏信息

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

leakMemoryInfo会在泄漏信息分析完成之后进行输出，由于分析内存泄漏非常消耗cpu和内存，所以在生产环境下使用需要设置配置中的debug为false，或者不安装此模块

## DebugMonitor Dashboard

![android_god_eye_leak](ART/android_god_eye_leak.gif)
