+++
date = '2026-11-01T22:11:38+08:00'
title = 'Everything_my_first_time_using_i2c'
+++

## 前期准备

因为本人正在自学自制飞控，在网上下单了一个 *MPU6500* 模块，该模块同时支持 *SPI* 和 *I2C*。手头上又有一台 *Milkv Duo 256M*，就先想着用它使用 *I2C* 总线连接一下 *MPU6500*，并查看一下 *MPU6500* 实际的效果。

第一步，先找到 *Milkv Duo 256M* 上的 *I2C* 总线。我用的是 GP4 和 GP5，刚好这两个 GPIO 默认的功能是 *I2C*。

第二步，使用杜邦线和面包板将 *MPU6500* 和 *Milkv Duo* 连接起来。

之后就可以在 *Milkv Duo* 的 Linux 环境下使用 *I2C* 了。

## 检查 *I2C* 是否加载

官方提供的 Linux 环境已经提供 *I2C* 的驱动，我们只需要在 Linux 上使用`ls /dev/`命令来查看 Linux 加载的设备。如果显示内容存在``，就表明我们已经可以使用对应 *I2C* 总线了。

## 安装 PinPong

在文档中刚好看到 *Milkv Duo* 支持 *PinPong*，但不巧的是，官方提供的 SDK V2 中并没有移植 *PinPong*。 好在论坛中已经有人将 *PinPong* 打包好了。直接在该帖子上下载移植好的 *PinPong*：[Milkv Duo 安装 pinpong 库，Python 点亮蓝色 LED 灯，适合自己编译 包含Python 3.9的镜像](https://community.milkv.io/t/milkv-duo-pinpong-python-led-python-3-9/615)。安装好了 *PinPong*，我们就可以使用 Python 来控制 *I2C* 总线，而不必再使用 C。

## 使用 PinPong

首先，我们需要先创建一个 **Board**:

```
Board("MILKV-DUO").begin()
```

*Board* 会去寻找定义好的板载资源，这样方便我们直接使用板子上的资源。

第二步，创建一个 *I2C* 的类，该类可直接使用 *I2C* 的功能

```
i2c = I2C(bus_num=1)
```

这里的 bus_num 必须是 Linux 中加载的设备标号。如果没有该设备，这行代码就会报错。

第三步，使用 *I2C* 类的方法来使用 *I2C* 总线读取或写入数据。

```
ret = i2c.readfrom_mem(0x68,0x75,1) # 从 I2C 设备的寄存器 2 读取 6 个数据;Read 6 data from register 2 of the
print(f"WHO_AM_I: {ret}")
```

这行代码作用为读取 MPU6500 的 0x68 寄存器，该寄存器是 WHO_AM_I。

完整代码如下：

```
from pinpong.board import Board,I2C

Board("MILKV-DUO").begin()  # 初始化，选择板型和端口号，不输入端口号则�.行自动识别;Initialize,

i2c = I2C(bus_num=1) # 设置使用的 I2C 号;Specifies the I2C device number.

l=i2c.scan() # 扫描 I2C 总线上的设备 - [0x33];Scan for devices on the I2C bus - [0x33].
print("i2c list:",l)

ret = i2c.readfrom_mem(0x68,0x75,1) # 从 I2C 设备的寄存器 2 读取 6 个数据;Read 6 data from register 2 of the
print(f"WHO_AM_I: {ret}")
```