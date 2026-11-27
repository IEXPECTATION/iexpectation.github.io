+++
date = '2026-11-27T14:57:14+08:00'
title = 'ESP32启动流程'
+++

## 启动流程概述

ESP32启动流程主要包含3个阶段：

1. 一级 (ROM) 引导加载程序 被固化在了 ESP32-S3 内部的 ROM 中，它会从 flash 的 0x0 偏移地址处加载二级引导加载程序至 RAM (IRAM & DRAM) 中。
2. 二级引导加载程序 从 flash 中加载分区表和主程序镜像至内存中，主程序中包含了 RAM 段和通过 flash 高速缓存映射的只读段。
3. 应用程序启动阶段 运行，这时第二个 CPU 和 RTOS 调度器启动，接着运行 main_task，从而执行 app_main。

## 阶段1

- PRO CPU初始化、APP CPU复位在`call_start_cpu0`中失效。
- 根据`GPIO_STRAP_REG`确定启动模式，其保存复位后*bootstrap*引脚电平状态。
  - **深度睡眠模式**： 如果`RTC_CNTL_STORE6_REG`非零，且`RTC_CNTL_STORE7_REG`中的地址保存的CRC有效，则使用`RTC_CNTL_STORE6_REG`中的值启动，否则继续启动。
  - **上电复位、软件SoC复位、看门狗SoC复位**：检查`GPIO_STRAP_REG`是否存在自定义启动模式。例如：UART下载模式。如果有，ROM会执行自定义加载模式，否则像软件CPU复位继续启动。
  - **软件 CPU 复位、看门狗 CPU 复位**根据 EFUSE 中的值配置 SPI flash，然后尝试从 flash 中加载代码

## 阶段2

ESP32官方文档提出使用二级引导加载程序可以实现更灵活的flash分区、flash加密、安全引导和空中升级等。

二级引导程序程序默认从*flash*的`0x8000`处加载分区表。引导加载程序会寻找工厂分区和 OTA 应用程序分区。如果在分区表中找到了 OTA 应用程序分区，引导加载程序将查询 otadata 分区以确定应引导哪个分区。

* 对于在内部 IRAM（指令 RAM） 或 DRAM（数据 RAM） 中具有加载地址的段，将把数据从 flash 复制到它们的加载地址处。
* 对于一些加载地址位于 DROM（数据存储在 flash 中） 或 IROM（代码从 flash 中运行） 区域的段，通过配置 flash MMU，可为从 flash 到加载地址提供正确的映射。

## 阶段3

第三阶段主要是从应用程序开始执行直到`app_main`函数运行之前的过程。主要分三个阶段：

- 硬件和基本 C 语言运行环境的端口初始化。
- 软件服务和 FreeRTOS 的系统初始化。
- 运行主任务并调用 app_main。

### 端口初始化

TODO： <https://docs.espressif.com/projects/esp-idf/zh_CN/latest/esp32s3/api-guides/startup.html#id4>

### 系统初始化

TODO: <https://docs.espressif.com/projects/esp-idf/zh_CN/latest/esp32s3/api-guides/startup.html#id5>

### APP CPU内核启动流程

TOPO：<https://docs.espressif.com/projects/esp-idf/zh_CN/latest/esp32s3/api-guides/startup.html#app-cpu>
 