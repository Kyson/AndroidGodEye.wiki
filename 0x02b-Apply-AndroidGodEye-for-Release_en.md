# Apply AndroidGodEye For Release

You may want to use AndroidGodEye to monitor the real user's app performance in the production environment. Generally, you can call the `observeModule` method to consume datas and report to the server in the callback:

```java
        try {
            GodEye.instance().observeModule(GodEye.ModuleName.HEAP, new Consumer<HeapInfo>() {
                @Override
                public void accept(HeapInfo heapInfo) throws Exception {
                    // You can upload datas to server
                    Log.d("AndroidGodEye",String.valueOf(heapInfo));
                }
            });
        } catch (UninstallException e) {
            e.printStackTrace();
        }
```

Because some modules have some impact on performance, you need to pay special attention to the following points if you use AndroidGodEye in a production environment:

|Module Name|Desc|Can apply for release|Note|
|-----------|----|----------------------|---|
|CPU|Cpu info of device and app|Yes|Reporting every period of time is meaningless for data statistics, but it can be used for troubleshooting of single user|
|BATTERY|Battery info|Yes|-|
|FPS|Fps info|Not recommend|Will be slight impact on the performance, Use SM module if you want to detect the jamming|
|LEAK|Detect memory leak|Yes|In the module configuration of leakdetector (leakmemory), please set `debug` to false and `debugNotification` to false, so that it only detect the leak event but not the leaked GC root path and other details, which can be used for production statistics|
|HEAP|Heap memory|Yes|Reporting every period of time is meaningless for data statistics, but it can be used for troubleshooting of single user|
|PSS|Pss|Yes|Reporting every period of time is meaningless for data statistics, but it can be used for troubleshooting of single user|
|RAM|Ram|Yes|Reporting every period of time is meaningless for data statistics, but it can be used for troubleshooting of single user|
|NETWORK|Network info|Yes|-|
|SM|Detect jamming|Yes|Note that you must set `debugNotify` to `false` in the module configuration, and pay attention to set the threshold to prevent too many reports from impacting performance|
|STARTUP|Startup metric|Yes|-|
|TRAFFIC|Traffic of device and app|Yes|-|
|CRASH|Detect java、native crash and ANR|Yes|-|
|THREAD|Thread dump of app|Yes|Reporting every period of time is meaningless for data statistics, but it can be used for troubleshooting of single user|
|PAGELOAD|Page(Activity and Fragment) lifecycle and load time metric|Yes|-|
|METHOD_CANARY|Methods time cost metric|No|Please do not `apply plugin: 'cn.hikyson.methodcanary.plugin'` in `build.gradle` of Application Module Project(`'com.android.application'`)|
|APP_SIZE|App size of apk code、storage and cache|Yes|-|
|VIEW_CANARY|Detect complex layout hierarchy and overdraw|Not recommend|Will be slight impact on the performance|
|IMAGE_CANARY|Detect unreasonable memory use of image|Yes|-|
