# 配置安装

网络模块不需要安装（没有Install方法）

AndroidGodEye的`android-godeye-toolbox`模块中提供了OkHttp的接入方式，只需要给App的OkHttpClient设置AndroidGodEye的拦截器和事件监听即可：

```
OkNetworkCollectorFactory okNetworkCollectorFactory = new OkNetworkCollectorFactory(GodEye.instance().<Network>getModule(GodEye.ModuleName.NETWORK));
OkHttpClient zygote = new OkHttpClient.Builder().eventListenerFactory(okNetworkCollectorFactory).addNetworkInterceptor(okNetworkCollectorFactory.createInterceptor()).build();
```

# Dashboard效果

提供了网络是否成功、耗时、请求报文、返回报文和一些其他信息（比如连接的ip等等）

![android_god_eye_network](https://github.com/Kyson/AndroidGodEye/raw/master/ART/android_god_eye_network.gif)


