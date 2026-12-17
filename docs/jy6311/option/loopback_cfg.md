# Loopback 配置

## 简介

本页介绍 jy6311 的 **Loopback 回环测试**配置。

## 前置条件

请先确认 jy6311 的**播放和录音功能正常**，再进行 Loopback 回环测试配置。否则请先按照 [基础配置](../index.md#base_cfg) 中的几个配置项（*Loopback 回环测试可不用关心 I2S 接口配置*）确认配置正常、播放/录音功能正常后，再进行 Loopback 配置。

!!! warning "前置确认"
    此处 Loopback 配置**只是配置数据通路**——把 DAC 播放的数据源选择为 ADC 的录音数据。故必须确保播放和录音功能本身是正常的，配置 Loopback 后才能立即进行回环测试，否则请先排查播放/录音问题。

## 具体配置

| 配置项 | 对应寄存器 | 配置值 | 功能 | 是否必须 |
| :--- | :--- | :--- | :--- | :---: |
| DAC 数字混音器数据源选择 | 寄存器 `0x3D` 的 `bit[1:0]`<br>`bit0` → DAC_DI 使能<br>`bit1` → ADC_DO 使能 | `bit1` 配为 `1`<br>`bit0` 配为 `0` | DAC 数字混音器数据源选择 **ADC_DO** | **是** |

**数据通路**：`ADC 录音数据 (ADC_DO) → DAC 数字混音器 → DAC 播放`，即"录什么就放什么"。

**部分参数说明**：

- **DAC_DI**：I2S 接口混音器送过来的、正常用于播放的数据；
- **ADC_DO**：ADC 采样后送出来的录音数据。

!!! tip "配置要点"
    回环的本质是**把 DAC 播放源从 DAC_DI 切到 ADC_DO**：关掉 DAC_DI、打开 ADC_DO，播放端即可直接听到录音端采集的声音。

## 驱动配置示例

```c
// 配置位置无特殊要求，一般在 jy6311_play_start / jy6311_record_start 之前配置即可
__JY6311_DAC_Dig_MixerSrcDACDI_Dis(JY6311_I2C_ADDR);	// 关掉 DAC_DI
__JY6311_DAC_Dig_MixerSrcADCDO_En(JY6311_I2C_ADDR);		// 打开 ADC_DO
```
