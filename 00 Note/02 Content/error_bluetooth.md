tag: #Error   
##### 电脑环境

OS:debian 12 
Kernel:6.1.0-18-amd64
WM:i3

##### 问题描述
	蓝牙配对出现报错：
```
faile to connect airbud4 br-connection-profile-unavailable
```
##### 解决方式
```
sudo apt install libspa-0.2-bluetooth
```
##### 原因猜测
```
sudo systemctl status bluetooth
```	
缺乏`libspa-0.2-bluetooth`及依赖包
