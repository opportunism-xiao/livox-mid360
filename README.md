# roban livox 雷达配置

## 一.安装 Livox-SDK2

### 1.使用 apt 安装 CMake

```shell
$ sudo apt install cmake
```

### 2.编译安装 Livox-SDK2

```shell
cd ./src/Livox-SDK2/
mkdir build
cd build
cmake .. && make -j
sudo make install
```

## 二.编译 livox\_ros\_driver2

```shell
cd ./src/livox_ros_driver2/
source /opt/ros/noetic/setup.sh
./build.sh ROS1
cd ..
cd ..
```

## 三.为livox雷达配置静态ip

### 1.安装运行 Livox Viewer 2

```shell
# 1. 下载 Livox Viewer 2
wget https://terra-1-g.djicdn.com/65c028cd298f4669a7f0e40e50ba1131/Mid360/LivoxViewer2%20for%20Ubuntu%20v2.3.0.zip

# 2. 解压
unzip "LivoxViewer2 for Ubuntu v2.3.0.zip"

# 3. 运行
cd "LivoxViewer2 for Ubuntu v2.3.0"
chmod +x LivoxViewer2.sh
./LivoxViewer2.sh
```

### 2.软件打开之后左上角ip选择虚拟机的静态ip

![](doc/1.png)

选择完成以后就会出现雷达的点云（如果雷达未出现点云，并且确认上述操作没问题。则需要排查硬件设备）

![](doc/2.png)

### 3.将雷达IP指定为固定IP

![](doc/3.png)

更改完成以后提示。点击 ok 等待几秒

![](doc/4.png)

修改完成以后需要重启雷达，才能生效。

## 四. 配置 livox_ros_driver2 配置文件

### 1. 编辑配置文件

```shell
nano ./src/livox_ros_driver2/config/MID360_config.json
```

其中 cmd_data_ip， push_msg_ip， point_data_ip， imu_data_ip 改成你虚拟机的静态IP

ip改成你雷达的静态IP

### 2. 运行测试

```shell
source devel/setup.sh
roslaunch livox_ros_driver2 rviz_MID360.launch
```

