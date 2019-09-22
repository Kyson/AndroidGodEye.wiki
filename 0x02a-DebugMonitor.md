# DebugMonitor

Debug Monitor实际上也是一种Consumer，它消费AndroidGodEye SDK产生的数据并通过websocket和http传输到浏览器前端看板

DebugMonitor的流程大致为：`GodEyeMonitor.work开启server -> open dashboard开启client -> GodEyeMonitor.shutdown（一般并不需要shutdown）`

调用`GodEyeMonitor.work(Context context)`来启动DebugMonitor server

## API

![android_god_eye_entrance_godeyemonitor.png](https://github.com/Kyson/AndroidGodEye/blob/master/ART/android_god_eye_entrance_godeyemonitor.png)

## DebugMonitor Dashboard

打开Dashboard的有几种方式：

1. （推荐）Android Studio Plugin，在Android Studio的插件管理中搜索`AndroidGodEye`安装即可，或者下载[android-godeye-idea-plugin.jar](https://github.com/Kyson/AndroidGodEye/blob/master/android-godeye-idea-plugin/android-godeye-idea-plugin.jar)进行本地安装
2. windows使用bash脚本：[AndroidGodEye_plugin.bat](https://github.com/Kyson/AndroidGodEye/blob/master/android-godeye-idea-plugin/AndroidGodEye_plugin.bat)
3. unix使用sh脚本：[AndroidGodEye_plugin.sh](https://github.com/Kyson/AndroidGodEye/blob/master/android-godeye-idea-plugin/AndroidGodEye_plugin.sh)

## Change Port

调用`GodEyeMonitor.work(Context context)`来启动DebugMonitor的时候端口默认为5390，如果产生冲突的话可以修改，在项目启动GodEyeMonitor的时候调用`GodEyeMonitor.work(Context context, int port)`来指定端口，然后如果你使用Android Studio Plugin来打开dashboard的话需要在项目根目录的`gradle.properties`中添加`ANDROID_GODEYE_MONITOR_PORT=5390`，插件会读取这个配置，如果使用的是windows或者unix脚本方式打开dashboard的话，在命令行询问端口的时候输入修改后的端口即可