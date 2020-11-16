# SUMO & OMNet++ & Veins

介绍三者功能及关系

## SUMO

[官网](https://www.eclipse.org/sumo)

SUMO(Simulation of Urban MObility) 用于对交通系统建模，包括道路，车辆，公共交通，行人等等；也就是构建道路系统。

## OMNet++

[官网](https://omnetpp.org)

OMNNet++是一个基于C++的仿真库/框架。同时，OMNet++提供基于Eclipse的IDE和图形化运行环境，并支持其他工具。OMNNet++本身不是仿真器，但是被广泛用作仿真平台，比如Veins。

## Veins

[官网](https://veins.car2x.org)

Veins是基于OMNet++的仿真框架，同时需要于SUMO通信，后者主要提供道路和车辆的仿真。

## Relations

三者关系如图所示。Veins是主体，通过操作预制的`sumo-launchd.py`Python脚本与SUMO通信：本质上SUMO作为服务器通过TraCI提供TCP通信API，而Veins作为客户端，操作Python脚本与SUMO通信。通信的具体内容通过后面的学习会知道是对车辆的仿真，Veins创建的车辆实例会通过TraCI发送到SUMO仿真后回传显示。

![Relations](https://veins.car2x.org/documentation/veins-arch.png)

# Installation

## Vitual Machine

Veins推荐使用预制虚拟机，[下载地址及教程](https://veins.car2x.org/documentation/instant-veins/)

## On Linux

Linux为Veins推荐平台；推荐使用Ubuntu

### Install SUMO

[SUMO官方教程](https://sumo.dlr.de/docs/Downloads.php#linux_binaries)


```
sudo add-apt-repository ppa:sumo/stable
sudo apt-get update
sudo apt-get install sumo sumo-tools sumo-doc
```

可以通过 `dpkg -L sumo` 获取sumo的安装目录

### Install OMNet++

#### Install Required Packages

```
sudo apt-get install build-essential gcc g++ bison flex perl tcl-dev tk-dev blt libxml2-dev zlib1g-dev default-jre doxygen graphviz libwebkitgtk-1.0-0 openmpi-bin libopenmpi-dev libpcap-dev autoconf automake libtool libproj-dev libgdal1-dev libfox-1.6-dev libxerces-c-dev qt4-dev-tools
```

#### Install OMNet++

切换到想要放置的目录，比如 `cd ~/Downloads`

下载OMNet++，[版本目录](https://omnetpp.org/download/) `wget https://github.com/omnetpp/omnetpp/releases/download/omnetpp-5.6.2/omnetpp-5.6.2-src-linux.tgz`

解压 `tar xzf omnetpp-5.6.2-src-linux.tgz`

切换到OMNet++目录 `cd omnetpp-5.6.2`

配置 `./configure`

编译 `make`

按照上一命令的输出(结尾)，先打开环境变量配置文件`~/.bashrc`，然后添加工作目录到PATH，比如 

`export PATH=$PATH:/home/YOUR_USER_NAME/Downloads/omnetpp-5.6.2/bin`

重开Terminal或者刷新环境变量 `source ~/.bashrc`

启动OMNet++ `omnet++`

### Download Veins

切换到想要放置的目录，比如 `cd ~/Downloads`

下载Veins，[版本目录](https://veins.car2x.org/download/) `wget https://veins.car2x.org/download/veins-5.0.zip`

解压 `unzip veins-5.0.zip`

连接Veins和SUMO，请替换Veins目录以及SUMO命令位置(可以通过`which sumo`)，比如 

`~/Downloads/veins-5.0/sumo-launchd.py -vv -c /usr/bin/sumo`

为方便之后使用，可以为以上命令添加alias，打开`~/.bashrc`，比如`nano ~/.bashrc`

然后在适当位置(系统定义的alias附近或者文件最后)添加自己的alias，请替换Veins目录以及SUMO命令位置，比如

`alias veins='python /home/YOUR_USER_NAME/Downloads/veins-veins-5.0/sumo-launchd.py -vv -c /usr/bin/sumo'`

## On Windows

TBD

## On MacOS

TBD







