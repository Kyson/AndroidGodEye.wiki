# Install And Uninstall

## Install

Call `GodEye.instance().install(GodEyeConfig);` method to install. Repeated calls of this method will install modules that have not been installed.

There are several ways to build `GodEyeConfig`

1. (General usage)Install from XML type assets directory:`GodEyeConfig.fromAssets("assets path")`
2. Install from XML type InputStream:`GodEyeConfig.fromInputStream(InputStream)`
3. Default configuration:`GodEyeConfig.defaultConfig()`

XML Sample:[install.config](https://raw.githubusercontent.com/Kyson/AndroidGodEye/master/android-godeye-sample/src/main/assets/android-godeye-config/install.config)

## Uninstall

Uninstall will uninstall all the modules that have been installed at present. Generally, it is not required.

```java
// uninstall all modules installed
GodEye.instance().uninstall();
```
