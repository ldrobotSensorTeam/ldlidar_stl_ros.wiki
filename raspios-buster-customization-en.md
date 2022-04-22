# LDROBOT Raspberry Pi Custom Mirror User Manual

> ***version:*** v1.0          ***date:*** 2022-03-24       ***author:*** LdrobotSensorTeam

# 1. Introduction to mirroring

## 1.1. Mirror composition
- raspberrypi raspbian OS version:     2020-08-20-raspios-buster-armhf
- ROS environment version：ROS melodic 
- LDROBOT LiDAR LD06/LD19 ROS Package 

## 1.2. hardware support
- raspberrypi 3B+ SBC 、raspberrypi 4B SBC
- SD card with a capacity greater than or equal to 16GB

# 2. Mirror usage

## 2.1. Download image file

- download link 1：https://pan.baidu.com/s/1fvTfXBbWC9E5XNNUY5aJhw    extraction code：`ky8a`
- download link 2: https://drive.google.com/file/d/1ylMTFGRZ9cRcy3Njvf10cxDo4Wy3tfCB/view?usp=sharing
- The image file name is 2022-03-24-raspios-buster-armhf-ldrobot-customization.img.xz

## 2.1. Write the image file to SD card and run the system
- Write through the Win32DiskImager tool, insert it into the Raspberry Pi card slot after successful writing, and power on the system

## 2.2. System login related information

- ***username:***      `pi`
- ***hostname:***      `raspberrypi`
- ***passward:***       `pi`

## 2.3.  Running the lidar node

- **step1:** Make sure the lidar device is connected to the raspberrypi SBC, and open a terminal via the shortcut `Ctrl+Alt+T`
- **step2:**  Retrieve the port device file corresponding to the radar device through `ls -l /dev`, give executable permission, and then modify the lanuch file parameters. Take the port file corresponding to the lidar device as `/dev/ttyUSB0` as an example
```bash
  $ sudo chmod 777 /dev/ttyUSB0
```
- - **step2.1:** If the product is LDROBOT LiDAR LD06, modify the `port_name` parameter in the `ld06.launch` file to `/dev/ttyUSB0`
  ```bash
  $ nano ~/ldlidar_ros_ws/src/ldlidar_stl_ros/launch/ld06.launch
   ```
![example](https://user-images.githubusercontent.com/66579525/159856384-371edb59-662f-42fd-b834-d287dedb448e.png)

- - **step2.2:** If the product is LDROBOT LiDAR LD19, modify the `port_name` parameter value `/dev/ttyUSB0` in the `ld19.launch` file
  ```bash
  $ nano ~/ldlidar_ros_ws/src/ldlidar_stl_ros/launch/ld19.launch
  ```
![example1](https://user-images.githubusercontent.com/66579525/159856396-4bc02bcf-2d7c-4958-b1d0-afbaedacf829.png)

- **step3:**  Start the lidar node with roslaunch

- - **step3.1:**  If the product is LDROBOT LiDAR LD06, run the following command in the terminal:
  ```bash
    $ roslaunch ldlidar_stl_ros ld06.launch
  ```
- - **step3.2:** If the product is LDROBOT LiDAR LD19, run the following command in the terminal:
  ```bash
    $ roslaunch ldlidar_stl_ros ld19.launch
  ```

- **step4:**  Rviz tool to view lidar cloud images

Refer to the document [《LDRobot_LD06 Raspberry Pi Raspbian User manual_v2.9.pdf》](https://github.com/ldrobotSensorTeam/ldlidar_stl_ros/releases/download/v2.2.6/LDRobot_LD06.Raspberry.Pi.Raspbian.User.manual_v2.9.pdf), note: The Topic name of LD19 in laserScan in rviz needs to be changed to "/LiDAR/LD19"



