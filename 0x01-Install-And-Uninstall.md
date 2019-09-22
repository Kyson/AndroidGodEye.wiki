# Install-And-Uninstall

## Install

使用`GodEye.instance().install(GodEyeConfig);`进行安装，install方法重复调用会安装还未安装的模块

`GodEyeConfig`有几种构建方式

1. （一般使用方式）从XML类型assets目录安装`GodEyeConfig.fromAssets("assets path")`
2. 从XML类型的InputStream安装`GodEyeConfig.fromInputStream(InputStream)`
3. 默认配置`GodEyeConfig.defaultConfig()`

XML格式样例:[install.config](https://raw.githubusercontent.com/Kyson/AndroidGodEye/master/android-godeye-sample/src/main/assets/android-godeye-config/install.config)

## Uninstall

会将目前已经安装的模块全部卸载，一般不需要卸载

```java
// 卸载已经安装的所有模块
GodEye.instance().uninstall();
```
