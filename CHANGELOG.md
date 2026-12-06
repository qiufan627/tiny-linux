# 更新日志

**v0.11**

增加了ifupdown-ng用于网络管理
>由于缺乏运行库，所以采用了静态编译。

在编译完成后手动配置了回环设备，并且使用eth0自动获取IP

除了ifupdown，此版本增加了apk包管理器支持，且已经安装了alpinelinux的公钥，且拥有了根证书，因此可以正常使用https访问互联网

>当前系统安装了以下软件包
>- file
>- apline-keys
>- ca-certificates-boundle