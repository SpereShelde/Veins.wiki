# Intro to Veins

有了对SUMO和OMNet++的基础了解，接下来主要学习使用Veins。

## Why Veins

首先要知道为什么要用Veins，也就是Veins的作用

Veins主要是对车联网中RSU(Roadside Unit)相关内容进行仿真。简单来说就是车辆之间可以通过RSU传递消息，分享路况，比如遇到车祸，后车及时刹车。

[车联网介绍1](https://zhuanlan.zhihu.com/p/51408781)

[车联网介绍2](https://zhuanlan.zhihu.com/p/52579354)

[DSRC](https://zhuanlan.zhihu.com/p/41335421)

## Learn From The Example

对Veins内置例子进行深入理解，[参考](https://blog.csdn.net/xiaoxiao123jun/article/details/79406654)

### Files

首先了解examples文件夹内各个文件的作用。

- antenna.xml 车辆天线配置，可以不修改
- config.xml 物理层无线电传播相关参数，可以不修改
- erlangen.launchd.xml 与SUMO的通信，不可更改
- erlangen.net.xml 通过之前对SUMO的学习知道，`.net.xml`是地图文件，在项目中需要自定义
- erlangen.poly.xml `poly.xml`文件记录地图中建筑信息的文件
- erlangen.rou.xml `.rou.xml`是交通文件，在项目中需要自定义
- erlangen.sumo.cfg `sumo.cfg`是SUMO的配置文件，在项目中需要自定义；与之前学习SUMO中的`.sumocfg`文件一样
- RSUExampleScenario.ned 网络拓扑结构的文件，通过这个文件逐渐深入学习
- omnetpp.ini 配置文件，用于修改参数

主体的源文件比即`.ned`和`.cc`文件在同级的`src`目录下。

#### omnetpp.ini

通过对OMNet++的学习，可以知晓`omnetpp.ini`文件中配置项的生效位置，参看注释可知

- TraCIScenarioManager parameters 与SUMO的通信配置
- RSU SETTINGS 总体参数
- App Layer 应用层相关参数
- NIC-Settings MAC层相关参数
- Mobility 移动驱动层相关参数

参数调整暂不做深入介绍

### Dig into Files

Q&A中提到可以生成NED文档来查看模块及用法，但是实际过程中会出错。不过文档本质就是注释和函数名，直接查看文件效果一样。定义功能的cpp文件直接看`.h`即可了解接口。

从`RSUExampleScenario.ned`开始逐级往上，读懂代码并了解其用法。

点开`RSUExampleScenario.ned`可知网络主要继承于`Scenario`

除了继承的`Scenario`，`RSUExampleScenario`还定义了一个`RSU`，也就是前文说的路侧件。

后文分别从这两个方向网上逐级深入

#### Scenario

`Scenario`提供预制的`Annotations`，`World`，`Manager`，`Obstacles`，`ConnectionManager`和`Node`模块。其中`Node`就是车辆模块。

##### Annotations

标注注解，暂不深入

##### World

提供一些整个项目可用的函数，暂不深入

##### Manager

这个是与`sumo-launchd.py`脚本交互的类，实现与SUMO通信。主要是对小车的仿真。主要的的函数实现在`src/veins/modules/mobility/traci/TraCICommandInterface.cc`文件内；与SUMO交互的接口函数在同目录下的`TraCIConnection.cc`内。

> Example中小车是源源不断的生成。具体逻辑还待研究

##### Obstacles

ObstacleControl即障碍的控制类。障碍会阻碍信号传播，均为多边形(polygon)。相关类文件在`src/veins/modules/obstacle/`内，障碍的位置通过前文提到的`erlangen.poly.xml`定义。

但是不懂为什么这样设定

```
Transmissions that cross one of the polygon's lines will have their receive power set to zero.
```

##### Node (Car)

Node是一个元素类型为Car的数组，也就是仿真需要的所有车辆。

> 这里的Node和`src/veins/nodes`不是一个概念，后者是拓扑网络中的各个模块

Car有三个模块分别是
- appl 应用层
- nic MAC层
- veinsmobility 移动驱动层

其中nic定义了上下层的接口，可以不作修改

而veinsmobility定义了底层，包括位置速度参数等，定义函数比如获取速度，前往下一个坐标等，可以修改/替换，至少需要实现`IMobility`这个接口

例子中的apply应用层是`TraCIDemo11p.cc`只是定义了几个简单的消息处理函数，开发中需要自己添加其他功能

#### RSU

打开`RSU.ned`可知RSU也分为
- appl 应用层，通过默认参数定义成`TraCIDemoRSU11p`，其cpp文件为`src/veins/modules/application/traci/TraCIDemoRSU11.cc`，也只是定义了简单的消息处理函数
- nic MAC层，与Car一致
- mobility 移动驱动层，通过`BaseMobility`定义成静态非移动物件

## Your Own Project

推荐通过修改而非新建来实现自己的项目。而通过上文的学习可知，主要需要修改的三个地方
- 地图/道路/障碍文件
- 小车的应用层
- RSU的应用层

逐步实现

### SUMO Related XML files

修改道路等文件，可以手动创建xml文件，[参考连接](https://blog.csdn.net/PERSEUS_/article/details/103254916)

也可以导入真实地图快速获取xml文件，参看之前的SUMO教程。注意，`.rou.xml`文件需要手动通过netedit生成；`.sumocfg`也需要根据`erlangen.rou.xml`修改。

### Appl - Cars

TBD



