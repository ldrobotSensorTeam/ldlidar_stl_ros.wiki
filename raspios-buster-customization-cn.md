# 乐动机器人树莓派定制镜像用户手册

> ***version:*** v1.1         ***date:*** 2022-06-28       ***author:*** LdrobotSensorTeam

# 1. 镜像简介

## 1.1. 镜像组成:
- raspberrypi raspbian OS 版本:     2020-08-20-raspios-buster-armhf
- ROS环境版本：ROS melodic
- LDROBOT LiDAR LD06/LD19 ROS Package 

## 1.2. 硬件支持：
- raspberrypi 3B+ SBC 、raspberrypi 4B SBC
- SD卡，容量大于或等于 16GB

# 2. 镜像使用

## 2.1. 下载镜像文件

- 下载链接1：https://pan.baidu.com/s/1fvTfXBbWC9E5XNNUY5aJhw   提取码：ky8a
- 下载链接2: https://drive.google.com/file/d/1ylMTFGRZ9cRcy3Njvf10cxDo4Wy3tfCB/view?usp=sharing
- 镜像文件名为:  2022-03-24-raspios-buster-armhf-ldrobot-customization.img.xz

## 2.1. 镜像文件写入SD卡
- 通过Win32DiskImager工具写入，写入成功后插入树莓派卡槽，并通电运行镜像系统

## 2.2. 系统登录相关信息

- ***username:***      `pi`
- ***hostname:***      `raspberrypi`
- ***passward:***       `pi`

## 2.3.  运行激光雷达节点

- **step1:**  确保激光雷达设备已连接raspberrypi SBC,并通过快捷键`Ctrl+Alt+T`打开一个终端
- **step2:**  通过'ls -l /dev'检索雷达设备对应的端口设备文件，并给予可执行权限，然后修改lanuch文件参数。以你的设备对应的端口文件是"/dev/ttyUSB0"为例。
```bash
  sudo chmod 777 /dev/ttyUSB0
```
- **注意:** 首次使用镜像，建议更新一下镜像中自带的激光雷达ROS驱动包
```bash
cd ~ && cd ~/ldlidar_ros_ws/src/
```
```bash
rm -rf ldlidar_stl_ros/
```
```bash
git clone  https://github.com/ldrobotSensorTeam/ldlidar_stl_ros.git
```
- - **step2.1:** 若产品为LDROBOT LiDAR LD06 ，则修改`ld06.launch`文件中的`port_name`参数值为`/dev/ttyUSB0`
  ```bash
  nano ~/ldlidar_ros_ws/src/ldlidar_stl_ros/launch/ld06.launch
   ```
![example](https://user-images.githubusercontent.com/66579525/159856384-371edb59-662f-42fd-b834-d287dedb448e.png)

- - **step2.2:** 若产品为LDROBOT LiDAR LD19 ，则修改`ld19.launch`文件中的`port_name`参数值`/dev/ttyUSB0`
  ```bash
  $ nano ~/ldlidar_ros_ws/src/ldlidar_stl_ros/launch/ld19.launch
  ```
![example1](https://user-images.githubusercontent.com/66579525/159856396-4bc02bcf-2d7c-4958-b1d0-afbaedacf829.png)

- **step3:**  使用roslaunch启动激光雷达节点

- - **step3.1:**  若产品为LDROBOT LiDAR  LD06,则在终端中运行如下命令：
- - - 启动雷达节点
  ```bash
  roslaunch ldlidar_stl_ros ld06.launch
  ```
- - - 启动雷达节点并在Rviz上显示激光雷达云图
  ```bash
  roslaunch ldlidar_stl_ros viewer_ld06_kinetic_melodic.launch
  ```
- - **step3.2:** 若产品为LDROBOT LiDAR LD19,则在终端中运行如下命令：
- - - 启动雷达节点
  ```bash
  roslaunch ldlidar_stl_ros ld19.launch
  ```
- - - 启动雷达节点并在Rviz上显示激光雷达云图
  ```bash
  roslaunch ldlidar_stl_ros viewer_ld19_kinetic_melodic.launch
  ```


