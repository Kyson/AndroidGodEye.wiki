# MethodCanary

## Install

使用如下配置进行安装

```java
GodEye.instance().install(GodEyeConfig.defaultConfigBuilder().withMethodCanaryConfig(new GodEyeConfig.MethodCanaryConfig(int maxMethodCountSingleThreadByCost, long lowCostMethodThresholdMillis)).build());
```

或者

```xml
<methodCanary maxMethodCountSingleThreadByCost="300" lowCostMethodThresholdMillis="10"/>
```

- maxMethodCountSingleThreadByCost:：单个线程最多显示的方法数，按照方法耗时排序，默认300个
- lowCostMethodThresholdMillis：方法耗时最低阈值，低于阈值的方法不显示，默认10ms

Use the following configuration to install

```java
GodEye.instance().install(GodEyeConfig.defaultConfigBuilder().withMethodCanaryConfig(new GodEyeConfig.MethodCanaryConfig(int maxMethodCountSingleThreadByCost, long lowCostMethodThresholdMillis)).build());
```

or

```xml
<methodCanary maxMethodCountSingleThreadByCost="300" lowCostMethodThresholdMillis="10"/>
```

-maxMethodCountSingleThreadByCost: the maximum number of methods displayed by a single thread, sorted by method time consumption, 300 by default
-lowCostMethodThresholdMillis: the lowest threshold value of method time consumption. Methods consumption below the threshold value will not displayed. The default value is 10ms

## Production and consumption of data

DebugMonitor Dashboard上点击开始按钮开始记录，点击结束按钮结束记录并输出方法耗时记录（如下文），使用如下方式监听输出内容：

```java
 try {
                GodEye.instance().observeModule(GodEye.ModuleName.METHOD_CANARY, new Consumer<MethodsRecordInfo>() {
                    @Override
                    public void accept(MethodsRecordInfo methodsRecordInfo) throws Exception {
                    }
                });
            } catch (UninstallException e) {
                e.printStackTrace();
            }
```

methodsRecordInfo记录了从开始记录到结束记录的时间和所有线程上执行方法的耗时记录

## DebugMonitor Dashboard

dashboard上点击开始，操作app，点击结束，查看方法耗时情况

![android_god_eye_method_canary_dashboard](https://github.com/Kyson/AndroidGodEye/blob/master/ART/android_god_eye_method_canary_dashboard.png)

## Advantages over Android studio CPU profiler

- MethodCanary只会记录你关心的方法耗时（通过配置MethodCanary.js），而Android Studio cpu profiler记录了所有方法
- MethodCanary速度很快，点击开始和结束查看几乎没有延时，而Android Studio cpu profiler通常需要有较长的分析时间
- MethodCanary支持展示方法的耗时方法树，包含了耗时时间和耗时所占用的比重

## Instructions of MethodCanary.js

`MethodCanary.js`放置在项目的根目录下，文件内容的样例如下:

```java
function isExclude(classInfo,methodInfo){
    if(
    classInfo.name.startsWith('cn/hikyson/methodcanary/sample/R$')
    || classInfo.name === 'cn/hikyson/methodcanary/sample/BuildConfig'){
        return true
    }
    return false
}

function isInclude(classInfo,methodInfo){
    return classInfo.name.startsWith('cn/hikyson/methodcanary')
}
```

上述样例的含义是：所有类名为`cn/hikyson/methodcanary`开头的方法都需要插桩，但是需要把类名为`cn/hikyson/methodcanary/sample/R$`开头或者`cn/hikyson/methodcanary/sample/BuildConfig`开头的方法排除掉

### Attentions

1. 不能修改文件中这两个方法的名称和参数:`function isExclude(classInfo,methodInfo)` and `function isInclude(classInfo,methodInfo)`
2. 这两个方法的返回值必须是bool类型，`isExclude`方法默认返回false，`isInclude`默认返回true
3. 参数`classInfo`有如下字段可以使用: `int access`,`String name`,`String superName`,`String[] interfaces`
4. 参数`methodInfo`有如下字段可以使用: `int access`,`String name`,`String desc`
5. 使用javascript语言编写`MethodCanary.js`文件
