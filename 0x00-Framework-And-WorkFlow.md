# Framework-And-WorkFlow

## Framework Overview

![android_god_eye_framework_2](https://raw.githubusercontent.com/Kyson/AndroidGodEye/master/ART/android_god_eye_framework_2.jpg)

## WorkFlow

AndroidGodEye整体工作流程为

1. Application中初始化
2. Install安装模块
3. Consume消费模块数据(DebugMonitor性能看板也是一种Consumer)
4. Uninstall卸载模块(一般不需要)

The overall workflow of AndroidGodEye is as follows

1. Initialize in application
2. Install modules
3. Consume module data(DebugMonitor dashboard is also a consumer)
4. Uninstall modules(generally no need)

![android_god_eye_flow](https://github.com/Kyson/AndroidGodEye/blob/master/ART/android_god_eye_flow.png)

大部分模块安装之后就会开始生产数据，但是有些模块需要外部生产数据，一般调用`GodEyeHelper`中的相关方法即可

比如页面加载完成的时间点，AndroidGodEye无法自动识别，就需要调用方调用`GodEyeHelper.onPageLoaded(SecondActivity.this);`来告诉AndroidGodEye这个页面加载完成，更多细节参考wiki中各个模块详情

Most modules will start producing datas after installation, but some modules need host app to produce datas. Generally, just call methods in `GodEyeHelper`.

For example, when the page is loaded, AndroidGodEye can't recognize it automatically, so you need to call `GodEyeHelper.onPageLoaded(SecondActivity.this);` to tell AndroidGodEye that the page is loaded. For more details, please refer to the details of each module in the wiki.

## API

AndroidGodEye大部分核心API由`GodEye`单例类提供，`GodEyeHelper`辅助类提供一些额外的帮助方法

Most of the core API of AndroidGodEye is provided by the `GodEye` class, and the `GodEyeHelper` class provides extra methods for assistant

![android_god_eye_entrance_godeye](https://github.com/Kyson/AndroidGodEye/blob/master/ART/android_god_eye_entrance_godeye.png)

![android_god_eye_entrance_godeyehelper](https://github.com/Kyson/AndroidGodEye/blob/master/ART/android_god_eye_entrance_godeyehelper.png)