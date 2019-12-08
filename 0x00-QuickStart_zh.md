# 快速开始

## STEP1 依赖引入

在需要的Module的`build.gradle`中添加

```groovy
dependencies {
    // 核心模块，必须依赖
    implementation 'cn.hikyson.godeye:godeye-core:VERSION_NAME'
    // Debug包配置Debug看板
    debugImplementation 'cn.hikyson.godeye:godeye-monitor:VERSION_NAME'
    // Release包不需要监控看板
    releaseImplementation 'cn.hikyson.godeye:godeye-monitor-no-op:VERSION_NAME'
    // 额外依赖，如果项目使用OkHttp作为网络请求可以用这个库完成网络监控
    implementation 'cn.hikyson.godeye:godeye-okhttp:VERSION_NAME'
    // 额外依赖，添加此依赖可以完成Crash监控，如果不依赖则无法监控Crash（安装了也不会生效）
    implementation 'cn.hikyson.godeye:godeye-xcrash:VERSION_NAME'
}
```

> VERSION_NAME参考 [Github release](https://github.com/Kyson/AndroidGodEye/releases)

### [可选] 支持MethodCanary（方法耗时检测功能）

在Root Project的`build.gradle`中添加

```groovy
buildscript {
    repositories {
        jcenter()
    }
    dependencies {
        classpath "cn.hikyson.methodcanary:plugin:PLUGIN_VERSION_NAME"
    }
}
```

> PLUGIN_VERSION_NAME参考 [MethodCanary github release](https://github.com/Kyson/MethodCanary/releases)

在Application Module Project（`'com.android.application'`）的`build.gradle`中添加

```groovy
apply plugin: 'cn.hikyson.methodcanary.plugin'
```

在项目根目录下新建js文件：`MethodCanary.js`用于配置MethodCanary的插桩逻辑，内容样例如下：

```javascript
/**
    classInfo
        {int access
         String name
         String superName
         String[] interfaces}

     methodInfo
         {int access
         String name
         String desc}
**/
function isExclude(classInfo,methodInfo){
    return false
}

function isInclude(classInfo,methodInfo){
    return classInfo.name.startsWith('cn/hikyson/godeyedemo'))
}
```

[如何配置MethodCanary.js](0x03a-MethodCanary_zh.md)

## STEP2 初始化并安装所需模块

Application中初始化:

```java
GodEye.instance().init(this);
```

模块安装，GodEye类是AndroidGodEye的核心类，所有模块由它提供。

使用`GodEye.instance().install(GodEyeConfig);`进行安装，建议在Application onCreate中：

```java
if (ProcessUtils.isMainProcess(this)) {//install in main process
    GodEye.instance().install(GodEyeConfig.fromAssets("assets path"));
}
```

install方法可以重复调用，每次调用会安装还未安装的模块

`GodEyeConfig`有几种构建方式

1. （一般使用方式）从XML类型assets目录安装`GodEyeConfig.fromAssets("assets path")`
2. 从XML类型的InputStream安装`GodEyeConfig.fromInputStream(InputStream)`
3. 默认配置`GodEyeConfig.defaultConfig()`

XML样例:[install.config](https://raw.githubusercontent.com/Kyson/AndroidGodEye/master/android-godeye-sample/src/main/assets/android-godeye-config/install.config)

### [可选] 卸载

Uninstall方法会将目前已经安装的模块全部卸载，一般不需要调用

```java
// 卸载已经安装的所有模块
GodEye.instance().uninstall();
```

## STEP3 安装性能可视化面板

GodEyeMonitor类是AndroidGodEye的性能可视化面板的主要类，用来开始或者停止性能可视化面板的监控。

开启性能可视化面板：

```java
GodEyeMonitor.work(context)
```

### [可选] 关闭面板

```java
GodEyeMonitor.shutDown()
```

usb连上你的手机，接下来可以开始运行你的项目了！

[生产环境使用AndroidGodEye](0x02b-Apply-AndroidGodEye-for-Release_zh.md)

## STEP4 安装IDE插件

在AndroidStudio中安装AndroidGodEye插件，在AndroidStudio plugin中直接搜索AndroidGodEye即可，安装完之后会在工具栏中出现AndroidGodEye的icon，点击即可在浏览器中打开性能监控面板。

![https://github.com/Kyson/AndroidGodEye/blob/master/ART/android-godeye-plugin-position.png](https://github.com/Kyson/AndroidGodEye/blob/master/ART/android-godeye-plugin-position.png)

[不安装插件，也可以使用脚本方式打开](0x02a-DebugMonitor_zh.md)

[端口冲突修改端口](0x02a-DebugMonitor_zh.md)

完成，你现在可以在Debug看板中看到你的App的性能了
