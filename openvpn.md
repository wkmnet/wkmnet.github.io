# OpenVPN客户端使用指南

* > 支持操作系统windows、Linux、MacOS
* > 证书示例：*.ovpn

## windows使用OpenVPN客户端连接服务器

### windows下载客户端

* [下载客户端](./static/openvpn/openvpn-install-2.4.4-I601.exe)
* [官方地址](https://openvpn.net/community/)

### windows安装OpenVPN客户端

* > 双击安装程序，操作系统UAC警告提示选择“是”

![](./static/openvpn/images/openvpn_01.png)
![](./static/openvpn/images/openvpn_02.png)

* > 然后选择“安装”

![](./static/openvpn/images/openvpn_03.png)

* > 如果安装过程中提示安装网络适配器，请选择“安装”，否则OpenVPN将无法正常工作，安装完毕后点击“完成”。

![](./static/openvpn/images/openvpn_04.png)
![](./static/openvpn/images/openvpn_05.png)

* > 点击“完成”，完成程序安装

![](./static/openvpn/images/openvpn_06.png)

### windows使用OpenVPN客户端

* > 双击“OpenVPN GUI”快捷方式，运行OpenVPN程序

![](./static/openvpn/images/openvpn_07.png)

* > 右键点击任务栏中的OpenVPN图标，选择相应的配置文件进行连接（导入ovpn证书生成配置）。

![](./static/openvpn/images/openvpn_08.png)

* > 点击对应配置连接成功如下提示信息，至此完成，可以正常使用vpn了

![](./static/openvpn/images/openvpn_09.png)


## MacOS使用Tunnelblick客户端连接服务器

* > Tunnelblick 是 macOS 上的一款免费、开源的 OpenVPN 图形化客户端‌，基于 GNU GPL v2 协议分发，适合不熟悉命令行的用户通过界面管理 VPN 连接。

### MacOS下载Tunnelblick客户端

* [下载客户端](./static/openvpn/Tunnelblick_10.0.3_build_6610.dmg)
* [github地址](https://github.com/Tunnelblick/Tunnelblick/)

### MacOS安装Tunnelblick客户端

* > 双击“Tunnelblick_10.0.3_build_6610.dmg”安装文件

![](./static/openvpn/images/tunnelblick_01.png)

* > 去掉勾选✅的自动更新

![](./static/openvpn/images/tunnelblick_02.png)

* > 启动软件

![](./static/openvpn/images/tunnelblick_03.png)

* > 查看使用说明

![](./static/openvpn/images/tunnelblick_04.png)
![](./static/openvpn/images/tunnelblick_05.png)

* > 打开Tunnelblick的VPN详情页面

![](./static/openvpn/images/tunnelblick_06.png)


* > 找到自己的OpenVPN配置文件，ovpn或者conf后缀文件；新增加OpenVPN配置文件

![](./static/openvpn/images/tunnelblick_07.png)

* > 完成OpenVPN配置

![](./static/openvpn/images/tunnelblick_08.png)

* > 通过OpenVPN配置连接VPN服务器

![](./static/openvpn/images/tunnelblick_09.png)

* > 忽略警告⚠️信息

![](./static/openvpn/images/tunnelblick_10.png)

* > 成功连接

![](./static/openvpn/images/tunnelblick_11.png)

## Linux方式简单(略)

## 参考文章

* > [文章一](https://xmuli.blog.csdn.net/article/details/104497829)
* > [文章二](https://cloud.tencent.com/developer/article/2012865)
* > [文章三](https://xwb.neu.edu.cn/10185/listm.htm)