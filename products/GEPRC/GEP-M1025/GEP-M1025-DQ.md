---
product_id: iUMsH4t8W5JDKXOMt0
sku_code: null # 内部货号待匹配
manufacturer_sku: null # 官网未列独立货号
brand: GEPRC
model: GEP-M1025
variant: GEP-M1025-DQ
source_url: https://geprc.com/product/gep-m1025-series-gps-module/
source_platform: brand
collected_at: '2027-01-01T22:18:00+08:00'
status: unverified
category: GPS Module
collected_by: ChatGPT
official_verified_at: '2027-01-01'
official_verification_scope: 'Series specifications, model option, sensor matrix and package contents. No physical inspection.'
specifications:
  Length: null # 包装长 (mm)
  Width: null # 包装宽 (mm)
  Height: null # 包装高 (mm)
  Shipping Package Weight: null # 物流包裹毛重 (g)
  Manufacturer Model: GEP-M1025-DQ
  Device Dimensions: 29 × 29 × 8.5 mm
  Weight: 13 g
  Size and Weight Scope: M1025 系列标称值
  Antenna: Ceramic
  Antenna Size: 25 × 25 mm
  GPS Chip: u-blox M10050
  Input Voltage: 3.3–5 V
  Receiving Bands: GPS L1 / GLONASS L1 / BDS B1 / Galileo E1 / SBAS L1 / QZSS L1
  Positioning Mode: GPS + BDS + Galileo + QZSS + SBAS
  Channels: 72
  Maximum Navigation Satellites: 32
  GNSS Interface: UART (u-blox)
  Baud Rate: 115200 bps
  Output Frequency: 10 Hz
  Speed Accuracy: 0.05 m/s
  Horizontal Positioning Accuracy: 1.5 m (2D, weather dependent)
  Timing Accuracy: 30 ns
  Tracking Sensitivity: -162 dBm
  Acquisition Sensitivity: -160 dBm
  Maximum Altitude: 50000 m
  Maximum Speed: 500 m/s
  Maximum Acceleration: 4 g
  Flash Memory: true
  Supercapacitor: true
  Status LED: true
  Has Magnetometer: true
  Magnetometer: QMC5883L
  Has Barometer: true
  Barometer: DPS310 / DPS368
  Barometer Batch Dependent: true
  Sensor Interface: I2C
  INAV Magnetometer Alignment: CW 0° flip
skus:
  - sku_code: iUMsH4t8W5JDKXOMt0-01
    attributes:
      model: GEP-M1025-DQ
      official_option: GEP-M1025-DQ GPS
      antenna_size: 25 × 25 mm
      magnetometer: QMC5883L
      barometer: DPS310 / DPS368
sources:
  - type: official
    url: https://geprc.com/product/gep-m1025-series-gps-module/
  - type: spec
    url: https://geprc.com/wp-content/uploads/2023/10/8.jpg
  - type: spec
    url: https://geprc.com/wp-content/uploads/2023/10/7.jpg
  - type: spec
    url: https://geprc.com/wp-content/uploads/2023/10/5-scaled.jpg
  - type: spec
    url: https://geprc.com/wp-content/uploads/2023/10/6-1.jpg
images: []
tags: [GEPRC, GEP-M1025-DQ, GPS, GNSS, u-blox, QMC5883L, barometer]
---

# GEPRC GEP-M1025-DQ GPS 定位模块

## 产品介绍

GEP-M1025-DQ 采用 u-blox M10050 芯片和 25 × 25 mm 陶瓷天线。集成 QMC5883L 磁力计及气压计，气压计型号随批次变化。模块带有状态指示灯、Flash 存储器和法拉电容，支持配置保存和热启动。

## 技术参数

| 项目 | 规格 |
|---|---|
| 官方型号选项 | GEP-M1025-DQ GPS |
| 模块尺寸与重量 | 29 × 29 × 8.5 mm，13 g（M1025 系列标称值） |
| 陶瓷天线 | 25 × 25 mm |
| 磁力计 | QMC5883L |
| 气压计 | DPS310 / DPS368（随批次二选一） |
| 供电 | 3.3–5 V |
| 定位方式 | GPS、北斗、Galileo、QZSS 和 SBAS 联合定位 |
| 通道与卫星数 | 72 通道，最多 32 颗导航卫星 |
| 数据输出 | UART（u-blox），115200 bps，10 Hz。传感器通过 I²C 通信 |
| 标称精度 | 水平定位 1.5 m（二维，受天气影响），速度 0.05 m/s，授时 30 ns |
| 接收灵敏度 | 跟踪 −162 dBm，捕获 −160 dBm |

## 兼容性

- 主控需支持 UART 和 u-blox 数据格式。读取板载传感器还需 I²C 接口。
- GEPRC 对本款 QMC5883L 磁力计标注的 INAV 方向为 CW 0° flip。
- 官网注明 DPS310 与 DPS368 两种气压计会混批发货，每件只安装其中一种。指定气压计型号前需核对实物。

## 包装清单

| 物品 | 数量 |
|---|---:|
| GEP-M1025-DQ 定位模块 | 1 个 |
| 端子连接线 | 1 条 |
| GPS 模块说明书 | 1 份 |
| GEPRC 贴纸 | 1 张 |
| 热缩管 | 1 段 |

## 官方资料与校验说明

- [GEP-M1025 系列产品页](https://geprc.com/product/gep-m1025-series-gps-module/) · [型号与传感器对照表](https://geprc.com/wp-content/uploads/2023/10/8.jpg) · [技术规格图](https://geprc.com/wp-content/uploads/2023/10/7.jpg) · [尺寸图](https://geprc.com/wp-content/uploads/2023/10/5-scaled.jpg) · [接口图](https://geprc.com/wp-content/uploads/2023/10/6-1.jpg)
- 官网接收频段包含 GLONASS L1，联合定位列表未列 GLONASS，两项分别记录。
- 模块尺寸和重量用于产品规格。包装长宽高及物流毛重待实测。
