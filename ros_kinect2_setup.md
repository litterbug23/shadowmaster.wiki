# Ubuntu+ROS 安装和调试kinect
## 安装Kinect驱动
   Kinect目前有1.0版本和2.0版本的驱动，两个版本分别使用不同版本的驱动。Kinect1.0 使用libfreenect ， Kinect2.0使用libfreenect2.
   具体安装参考下面的安装中文资料。
   
## ROS Kinect 连接驱动
   
   ROS 下kinect驱动主要是提供ROS从Kinect读取数据的节点和服务。
   资料 https://github.com/ros-drivers/openni2_camera

## 调试Kinect
###  Linux直接连接Kinect测试

###  ROS 连接Kinect测试
   
## Linux 不能连接 Kinect 问题汇总
 首先检查Usb接口是否有Kinect设备，一般在Usb接口会显示Kinect或OpenNI的提示， 使用如下命令查询：
```bash
$ lsusb
Bus 001 Device 002: ID 8087:8000 Intel Corp. 
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 003 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 002 Device 004: ID 093a:2521 Pixart Imaging, Inc. Optical Mouse
Bus 002 Device 002: ID 05e3:0606 Genesys Logic, Inc. USB 2.0 Hub / D-Link DUB-H4 USB 2.0 Hub
Bus 002 Device 007: ID 1d27:0601 ASUS 
```

 详细问题资料：https://blog.csdn.net/billbliss/article/details/56489674

#参考资料
* Kinect2.0驱动 https://github.com/OpenKinect/libfreenect2/blob/master/README.md#linux
* 安装中文资料1 https://blog.csdn.net/lvxobrkszd/article/details/75142503
* 安装中文资料2 https://blog.csdn.net/zizi7/article/details/53190168
* 安装中文资料3 https://www.ncnynl.com/archives/201703/1439.html

#后记
* OpenNI 与 libfreenect 关系 https://stackoverflow.com/questions/19181332/libfreenect-vs-openni
```
Libfreenect is mainly a driver which exposes the Kinect device's features: - depth stream - IR stream - color(RGB) stream - motor control - LED control - accelerometer

It does not provide any advanced processing features like scene segmentation, skeleton tracking, etc.

On the other hand, OpenNI allows generic access to Kinect's feature (mainly the image streams), but also provides rich processing features such as: - scene segmentation - skeleton tracking - hand detection and tracking - gesture recognition - user interface elements etc. but no low level controls to device features like motor/LED/accelerometer.

As opposed to libfreenect which AFAIK works only with the Kinect sensor, OpenNI works with Kinect but with other sensors as well like Asus Xtion Pro, Carmine, etc.

You've mentioned the Kinect SDK. It's good to bare in mind the are multiple Kinect sensors: - Kinect for Xbox - Kinect for Windows The Kinect for Windows sensor for example allows a close mode and has a longer range. I don't know how the skeleton tracking differs. Also, there is a MS Kinect-OpenNI bridge bridge project and OpenNI2 works plays nice with Kinect
```