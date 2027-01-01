---
product_id: AOMxyLaf1DaQIvrx8Z
sku_code: null # 内部货号待匹配
manufacturer_sku: null # 官网未列独立货号
brand: GEPRC
model: GEP-M10
variant: GEP-M10nano
source_url: https://geprc.com/product/gep-m10-series-gps-module/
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
  Manufacturer Model: GEP-M10nano
  Device Dimensions: null
  Weight: null
  Size and Weight Scope: 官网正文与规格图不一致
  Device Footprint: 15 × 15 mm
  Dimensions From Product Text: 15 × 15 × 7.5 mm
  Weight From Product Text: 4.1 g
  Dimensions From Diagram: 15 × 15 × 5.5 mm
  Weight From Diagram: 2.5 g
  Antenna: Ceramic
  Antenna Size: 12 × 12 mm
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
  Has Magnetometer: false
  Magnetometer: null
  Has Barometer: false
  Barometer: null
skus:
  - sku_code: AOMxyLaf1DaQIvrx8Z-01
    attributes:
      model: GEP-M10nano
      official_option: GEP-M10nano
      antenna_size: 12 × 12 mm
      magnetometer: none
      barometer: none
sources:
  - type: official
    url: https://geprc.com/product/gep-m10-series-gps-module/
  - type: spec
    url: https://geprc.com/wp-content/uploads/2023/06/9-2.jpg
  - type: spec
    url: https://geprc.com/wp-content/uploads/2023/06/8-4.jpg
  - type: spec
    url: https://geprc.com/wp-content/uploads/2023/06/6-7.jpg
  - type: spec
    url: https://geprc.com/wp-content/uploads/2023/06/7-4.jpg
images: []
tags: [GEPRC, GEP-M10nano, GPS, GNSS, u-blox]
---

# GEPRC GEP-M10nano GPS 定位模块

## 产品介绍

GEP-M10nano 采用 u-blox M10050 芯片和 12 × 12 mm 陶瓷天线。仅提供卫星定位，不含磁力计和气压计。模块带有状态指示灯、Flash 存储器和法拉电容，支持配置保存和热启动。

## 技术参数

| 项目 | 规格 |
|---|---|
| 官方型号选项 | GEP-M10nano |
| 模块尺寸与重量 | 平面尺寸 15 × 15 mm，厚度和重量待核实 |
| 陶瓷天线 | 12 × 12 mm |
| 磁力计 | 无 |
| 气压计 | 无 |
| 供电 | 3.3–5 V |
| 定位方式 | GPS、北斗、Galileo、QZSS 和 SBAS 联合定位 |
| 通道与卫星数 | 72 通道，最多 32 颗导航卫星 |
| 数据输出 | UART（u-blox），115200 bps，10 Hz |
| 标称精度 | 水平定位 1.5 m（二维，受天气影响），速度 0.05 m/s，授时 30 ns |
| 接收灵敏度 | 跟踪 −162 dBm，捕获 −160 dBm |

## 兼容性

- 主控需支持 UART 和 u-blox 数据格式。该型号使用四线连接。

## 包装清单

| 物品 | 数量 |
|---|---:|
| GEP-M10nano 定位模块 | 1 个 |
| 端子连接线 | 1 条 |
| GPS 模块说明书 | 1 份 |
| GEPRC 贴纸 | 1 张 |
| 热缩管 | 1 段 |

## 官方资料与校验说明

- [GEP-M10 系列产品页](https://geprc.com/product/gep-m10-series-gps-module/) · [型号与传感器对照表](https://geprc.com/wp-content/uploads/2023/06/9-2.jpg) · [技术规格图](https://geprc.com/wp-content/uploads/2023/06/8-4.jpg) · [尺寸图](https://geprc.com/wp-content/uploads/2023/06/6-7.jpg) · [接口图](https://geprc.com/wp-content/uploads/2023/06/7-4.jpg)
- 官网正文标注 15 × 15 × 7.5 mm、4.1 g，规格图标注 15 × 15 × 5.5 mm、2.5 g。厚度及重量待实测，未选用任一组作为确定值。
- 官网接收频段包含 GLONASS L1，联合定位列表未列 GLONASS，两项分别记录。
- 模块尺寸和重量用于产品规格。包装长宽高及物流毛重待实测。
