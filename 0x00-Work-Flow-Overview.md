![android_god_eye_flow](https://github.com/Kyson/AndroidGodEye/blob/master/ART/android_god_eye_flow.png)

AndroidGodEye整体工作流程为

1. Application中初始化
2. Install安装模块
3. Consume消费模块数据(DebugMonitor开发性能看板也是一种Consumer)
4. Uninstall卸载模块(一般不需要)

大部分模块安装之后就会开始生产数据，但是有些模块需要接入方生产数据，一般调用`GodEyeHelper`中的相关方法即可

比如页面加载完成的时间点，AndroidGodEye无法自动识别，就需要调用方调用`GodEyeHelper.onPageLoaded(SecondActivity.this);`来告诉AndroidGodEye这个页面加载完成

# 卸载模块

```java
// 卸载已经安装的所有模块
GodEye.instance().uninstall();
```

# Release环境使用AndroidGodEye

```java
        try {
            GodEye.instance().observeModule(GodEye.ModuleName.HEAP, new Consumer<HeapInfo>() {
                @Override
                public void accept(HeapInfo heapInfo) throws Exception {
                    Log.d("AndroidGodEye",String.valueOf(heapInfo));
                }
            });
        } catch (UninstallException e) {
            e.printStackTrace();
        }
```