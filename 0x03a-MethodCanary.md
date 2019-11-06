# MethodCanary

## Install

Use the following configuration to install

```java
GodEye.instance().install(GodEyeConfig.defaultConfigBuilder().withMethodCanaryConfig(new GodEyeConfig.MethodCanaryConfig(int maxMethodCountSingleThreadByCost, long lowCostMethodThresholdMillis)).build());
```

or

```xml
<methodCanary maxMethodCountSingleThreadByCost="300" lowCostMethodThresholdMillis="10"/>
```

- maxMethodCountSingleThreadByCost: the maximum number of methods displayed by a single thread, sorted by method time consumption, 300 by default
- lowCostMethodThresholdMillis: the lowest threshold value of method time consumption. Methods consumption below the threshold value will not displayed. The default value is 10ms

## Production and consumption of data

Click the start button to start recording on debug monitor dashboard, and click the end button to end recording and output the time-consuming of the methods (as follows), and use the following methods to observe the output:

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

methodsRecordInfo records every method's cost time on all threads

## DebugMonitor Dashboard

On the dashboard, click start, operate app, then click end to view the time consumption of methods

![android_god_eye_method_canary_dashboard](https://github.com/Kyson/AndroidGodEye/blob/master/ART/android_god_eye_method_canary_dashboard.png)

## Advantages over Android studio CPU profiler

- MethodCanary only records the time-consuming of the methods you care about (by configuring MethodCanary.js), while Android studio CPU profiler records all the methods include Android framework's
- MethodCanary is very fast, there is almost no delay start and end, while Android studio CPU profiler usually needs a long analysis time
- MethodCanary supports the time-consuming method tree of presentation methods, including time-consuming and proportion

## Instructions of MethodCanary.js

`MethodCanary.js` is placed in the root directory of your project, An example of the file content is as follows:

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

The meaning of the above example is: all methods start with the class name of `cn/hikyson/methodcanary` need to be inserted, but the method names include `cn/hikyson/methodcanary/sample/R$` or `cn/hikyson/methodcanary/sample/BuildConfig` need to be excluded

### Attentions

1. The names and parameters of these methods in the file cannot be modified: `function isExclude(classInfo,methodInfo)` and `function isInclude(classInfo,methodInfo)`
2. The return values of these methods must be bool type, the `isExclude` method returns false by default, and the `isInclude` method returns true by default
3. The parameter `classInfo` has the following fields: `int access`,`String name`,`String superName`,`String[] interfaces`
4. The parameter `methodInfo` has the following fields: `int access`,`String name`,`String desc`
5. Write `MethodCanary.js` file in JavaScript language

---

## 安装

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

## 数据的生产与消费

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

## Debug监控面板

dashboard上点击开始，操作app，点击结束，查看方法耗时情况

![android_god_eye_method_canary_dashboard](https://github.com/Kyson/AndroidGodEye/blob/master/ART/android_god_eye_method_canary_dashboard.png)

## 和Android studio CPU profiler相比的优势

- MethodCanary只会记录你关心的方法耗时（通过配置MethodCanary.js），而Android Studio cpu profiler记录了所有方法
- MethodCanary速度很快，点击开始和结束查看几乎没有延时，而Android Studio cpu profiler通常需要有较长的分析时间
- MethodCanary支持展示方法的耗时方法树，包含了耗时时间和耗时所占用的比重

## MethodCanary.js文件的说明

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

### 特别注意

1. 不能修改文件中这两个方法的名称和参数:`function isExclude(classInfo,methodInfo)` and `function isInclude(classInfo,methodInfo)`
2. 这两个方法的返回值必须是bool类型，`isExclude`方法默认返回false，`isInclude`默认返回true
3. 参数`classInfo`有如下字段可以使用: `int access`,`String name`,`String superName`,`String[] interfaces`
4. 参数`methodInfo`有如下字段可以使用: `int access`,`String name`,`String desc`
5. 使用javascript语言编写`MethodCanary.js`文件
