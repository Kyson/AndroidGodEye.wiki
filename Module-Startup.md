# 配置安装

启动模块不需要安装

在App完全启动之后调用

```
Startup startup = GodEye.instance().getModule(GodEye.ModuleName.STARTUP);
startup.produce(new StartupInfo(StartupInfo.StartUpType.COLD, homeEndTime - mApplicationStartTime));
```

# Dashboard效果

![android_god_eye_dashboard2](https://github.com/Kyson/AndroidGodEye/raw/master/ART/android_god_eye_dashboard2.png)