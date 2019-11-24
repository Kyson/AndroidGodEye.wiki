# Pageload

## Install

Use the following configuration to install

```java
GodEye.instance().install(GodEyeConfig.defaultConfigBuilder().withPageloadConfig(new GodEyeConfig.PageloadConfig(new DefaultPageInfoProvider())).build());
```

or

```xml
<pageload pageInfoProvider="cn.hikyson.godeye.core.internal.modules.pageload.DefaultPageInfoProvider"/>
```

The `pageInfoProvider` is used to provide page information. Class `DefaultPageInfoProvider` will be used by default. You can customize the `pageInfoProvider` by implementing the `PageInfoProvider` interface, informations provided here will be used in callback information of pagelifecycleeventinfo.pageinfo.extrainfo.

## Production and consumption of data

Use the following methods to observe the output:

```java
try {
            GodEye.instance().observeModule(GodEye.ModuleName.PAGELOAD, new Consumer<PageLifecycleEventInfo>() {
                @Override
                public void accept(PageLifecycleEventInfo pageLifecycleEventInfo) throws Exception {
                }
            });
        } catch (UninstallException e) {
            e.printStackTrace();
        }
```

回调会在Activity或者Fragment的任意生命周期或者页面的加载、绘制等等节点回调

由于AndroidGodEye无法自动识别页面完全加载，所以页面完全加载的时机由调用方调用`GodEyeHelper.onPageLoaded(Activity.this);`来告诉AndroidGodEye这个页面加载完成，其他的生命周期和页面的绘制时间由AndroidGodEye自动识别并生产数据

The callback will be called in any lifecycle of activity or fragment include fully loaded and draw end.

Because AndroidGodEye can't automatically recognize that the page is fully loaded, so you must call `GodEyeHelper.onPageLoaded(Activity.this);` to tell AndroidGodEye that the page is loaded, other lifecycle events and page draw event are automatically recognized and produced by AndroidGodEye.

## DebugMonitor Dashboard

![android_god_eye_pageload](https://github.com/Kyson/AndroidGodEye/raw/master/ART/android_god_eye_pageload.gif)
