# PhysChem-DigitizerP Wiki

**PhysChem-DigitizerP** 是一个开源的物理/化学实验数字化采集系统，为中学和大学实验室提供低成本、高精度的传感器解决方案。项目包含硬件（ESP32 / ESP8266 / Arduino 固件）和软件（Python + PySide6 + FluentWidgets，WinUI3 风格界面）两部分，实现从传感器数据采集、实时可视化到数据导出的完整流程。

- **低成本替代**：单传感器成本 < ¥30（商业方案通常 > ¥500）
- **开源透明**：GPL-3.0-only 协议，[源码](https://github.com/wangzhidong2/PhysChem-DigitizerP)完全开源
- **模块化设计**：新增传感器只需丢文件，无需修改主程序
- **现代化界面**：FluentWindow（WinUI3 风格）+ 亮/暗主题基础设施
- **双绘图引擎**：matplotlib（静态美观）/ pyqtgraph（高性能交互），设置页一键热切换
- **优雅降级**：pyserial / bleak / matplotlib / pyqtgraph 均为可选依赖，缺失时程序照常启动

> 当前版本 **v1.3.1** · 许可证 **GPL-3.0-only**

## 📚 页面导航

### 使用者

| 页面 | 内容 |
|------|------|
| [[快速开始]] | 环境要求、依赖安装、固件烧录、启动与通用操作流程 |
| [[传感器模块总览]] | 全部传感器模块 / 固件对照表，及各模块详细使用说明入口 |
| [[故障排除]] | 串口诊断工具、常见问题、依赖缺失时的表现 |
| [[配置与主题]] | `sensor_config.json` / `app_config.json`、保存配置开关、清除用户设置、图表引擎切换 |

### 开发者

| 页面 | 内容 |
|------|------|
| [[架构说明]] | FluentWindow 主体、动态模块加载器、`main.py` / `core.py` 组成 |
| [[串口与无线通信]] | 数据协议、SerialThread / SimulatorThread / BLESerialThread（NUS） |
| [[ChartPanel-图表系统]] | 双引擎统一抽象、事务式绘制 API、悬停交互、引擎降级 |
| [[添加新传感器模块]] | 2 步接入新传感器的完整教程（含模板代码） |

### 模块使用说明

| 模块 | 传感器 | 类别 |
|------|--------|------|
| [[超声波模块使用说明]] | HC-SR04（位移 + 速度测量） | 物理 |
| [[力传感器模块说明]] | HX711 力/质量 | 物理 |
| [[电压模块说明]] | ESP32 ADC / HX711 / ADS1115 | 物理 |
| [[电流模块使用说明]] | ACS712（5A/20A/30A，AC/DC） | 物理 |
| [[pH模块使用说明]] | SEN0161 酸碱度 | 化学 |

## 🚀 最速上手

```bash
# 1. 安装依赖（至少安装一个绘图引擎）
pip install PySide6>=6.4.0 numpy>=1.21.0 PySide6-Fluent-Widgets pyserial matplotlib

# 2. 启动主程序
python main.py
```

无需任何硬件即可用各模块的「模拟器」模式体验全部功能。接入真实传感器的方式见 [[快速开始]]。

## 📂 项目结构速览

```
PhysChem-DigitizerP/
├── main.py            # 主程序：FluentWindow + 主页 + 动态加载器
├── core.py            # 公共模块：通信线程 / 配置 / 图表 / 样式
├── main_legacy.py     # 迁移前单文件存档（不再维护）
├── test_serial.py     # 串口诊断工具
└── 传感器代码/         # 下位机 .ino + 上位机 .py 同目录
    ├── 超声波位移传感器/
    ├── ph传感器/
    ├── 力传感器/
    ├── 电压传感器/
    └── 电流传感器/
```

## 🌐 项目地址

- **GitHub**：https://github.com/wangzhidong2/PhysChem-DigitizerP
- **Gitee**：https://gitee.com/wangzhidong2/PhysChem-DigitizerP
- **GitCode**：https://gitcode.com/wangzhidong2/PhysChem-DigitizerP

问题反馈请提交 [GitHub Issue](https://github.com/wangzhidong2/PhysChem-DigitizerP/issues)。
