# 录音EQ/DRC配置

## 简介

- 此页介绍 jy6311 的录音 EQ/DRC 配置，对应驱动中的 `jy6311_adc_eq_cfg` / `jy6311_multichips_adc_eq_cfg` 和 `jy6311_adc_drc_cfg` / `jy6311_multichips_adc_drc_cfg` 接口；
- jy6311 的 录音 EQ 最多支持1段；

## 具体配置

### EQ配置

| 配置项 | 对应到寄存器 | 功能 | 是否必须配置 |
|-------|------------|-----|------------|
| EQ 模块使能 | 寄存器 `0x20` 的 `bit0` | 录音 EQ1 段使能 | 是 | 
| EQ 模块时钟使能 | 寄存器 `0x0B` 的 `bit3` 配为1 | ADC DSP（包含EQ/DRC） 模块时钟使能 | 是 |
| EQ1 b0参数配置 | 寄存器 `0x21` ~ `0x23` | EQ1 b0参数配置 | 是 |
| EQ1 b1参数配置 | 寄存器 `0x24` ~ `0x26` | EQ1 b1参数配置 | 是 |
| EQ1 b2参数配置 | 寄存器 `0x27` ~ `0x29` | EQ1 b2参数配置 | 是 |
| EQ1 a1参数配置 | 寄存器 `0x2A` ~ `0x2C` | EQ1 a1参数配置 | 是 |
| EQ1 a2参数配置 | 寄存器 `0x2D` ~ `0x2F` | EQ1 a2参数配置 | 是 |

> **ADC EQ 模块时钟使能**： 在 [通用配置](../base/common_cfg.md) 中默认要求使能，如没有使能请在此处进一步确认使能，否则 DSP 模块（包含EQ/DRC）无时钟处理不了会导致录音异常；

### DRC配置

| 配置项 | 对应到寄存器 | 功能 | 是否必须配置 |
|-------|------------|-----|------------|
| DRC 模块使能 | 寄存器 `0x30` 的 `bit0` 配为1 | 录音 DRC 模块使能 | 是 |
| DRC 模块时钟使能 | 寄存器 `0x0B` 的 `bit3` 配为1 | ADC DSP（包含EQ/DRC） 模块时钟使能 | 是 |
| DRC peak filter time 配置 | 寄存器 `0x31` | 配置 DRC peak filter time 控制 | 是 |
| DRC attack time 配置 | 寄存器 `0x32` 的 `bit[7, 4]` | 配置 DRC attack time | 是 |
| DRC decay time 配置 | 寄存器 `0x32` 的 `bit[3, 0]` | 配置 DRC decay time | 是 |
| DRC 限幅器阈值配置 | 寄存器 `0x33` 的 `bit[4, 0]` | 配置 DRC 限幅器阈值 | 是 |
| DRC 压缩器阈值配置 | 寄存器 `0x34` 的 `bit[5, 0]` | 配置 DRC 压缩器阈值 | 是 |
| DRC 扩展器阈值配置 | 寄存器 `0x35` 的 `bit[5, 0]` | 配置 DRC 扩展器阈值 | 是 |
| DRC 噪声门限阈值配置 | 寄存器 `0x36` 的 `bit[5, 0]` | 配置 DRC 噪声门限阈值 | 是 |
| DRC 限幅器斜率配置 | 寄存器 `0x37` 的 `bit[6, 4]` | 配置 DRC 限幅器斜率 | 是 |
| DRC 压缩器斜率配置 | 寄存器 `0x37` 的 `bit[2, 0]` | 配置 DRC 压缩器斜率 | 是 |
| DRC 扩展器斜率配置 | 寄存器 `0x38` 的 `bit[7, 6]` | 配置 DRC 扩展器斜率 | 是 |
| DRC 噪声门限斜率配置 | 寄存器 `0x38` 的 `bit[5, 4]` | 配置 DRC 噪声门限斜率 | 是 |
| DRC 后置增益配置 | 寄存器 `0x38` 的 `bit[3, 0]` | 配置 DRC 后置增益 | 是 |

> **ADC DRC 模块时钟使能**： 同上，在 [通用配置](../base/common_cfg.md) 中默认要求使能，如没有使能请在此处进一步确认使能，否则 DSP 模块（包含EQ/DRC）无时钟处理不了会导致录音异常；

## AudioEffect_JY6311 工具

由于 EQ/DRC 参数配置比较繁琐，我们提供了 AudioEffect_JY6311 工具(*如需要此工具请[联系我们](../../index.md)获取，工具内置使用指南*)用于可视化配置并自动生成 EQ/DRC 配置参数，此工具生成的 ADC EQ/DRC 配置参数示例如下：

```c
/*
 * AUTO GENERATED AT Tue Dec 15 09:57:48 2026
 * USING AudioEffect_JY6311 - V1.0.1
 * @Condition: Fs = 48000, EQ PreGain = 0 dB
 */
  
static const int adc_eq_filt_coef[] = { 
    0xfe6ba, 0xe0328c, 0xfe6ba, 0xe032b3, 0xfcd9c, 
}; 
static const int adc_drc_filt_coef[] = { 
    0x16, 0x27, 0x5, 0x12, 
    0x18, 0x10, 0x72, 0xb3, 
}; 
```

基于以上自动的 ADC EQ/DRC 配置参数，裸写寄存器及使用驱动配置示例如下参考代码所示。

### 裸写寄存器配置示例

- **EQ 配置：**

| 配置项 | 对应寄存器 | 配置值 |
|-------|------------|-----|
| EQ 模块使能 | 寄存器 `0x20` 的 `bit0` | 配为1 |
| EQ 模块时钟使能 | 寄存器 `0x0B` 的 `bit3` | 配为1 |
| EQ1 b0[23:16]参数配置 | 寄存器 `0x21` | (uint8_t)(adc_eq_filt_coef[0] >> 16) |
| EQ1 b0[15:8]参数配置 | 寄存器 `0x22` | (uint8_t)(adc_eq_filt_coef[0] >> 8) |
| EQ1 b0[7:0]参数配置 | 寄存器 `0x23` | (uint8_t)(adc_eq_filt_coef[0]) |
| EQ1 b1[23:16]参数配置 | 寄存器 `0x24` | (uint8_t)(adc_eq_filt_coef[1] >> 16) |
| EQ1 b1[15:8]参数配置 | 寄存器 `0x25` | (uint8_t)(adc_eq_filt_coef[1] >> 8) |
| EQ1 b1[7:0]参数配置 | 寄存器 `0x26` | (uint8_t)(adc_eq_filt_coef[1]) |
| EQ1 b2[23:16]参数配置 | 寄存器 `0x27` | (uint8_t)(adc_eq_filt_coef[2] >> 16) |
| EQ1 b2[15:8]参数配置 | 寄存器 `0x28` | (uint8_t)(adc_eq_filt_coef[2] >> 8) |
| EQ1 b2[7:0]参数配置 | 寄存器 `0x29` | (uint8_t)(adc_eq_filt_coef[2]) |
| EQ1 a1[23:16]参数配置 | 寄存器 `0x2A` | (uint8_t)(adc_eq_filt_coef[3] >> 16) |
| EQ1 a1[15:8]参数配置 | 寄存器 `0x2B` | (uint8_t)(adc_eq_filt_coef[3] >> 8) |
| EQ1 a1[7:0]参数配置 | 寄存器 `0x2C` | (uint8_t)(adc_eq_filt_coef[3]) |
| EQ1 a2[23:16]参数配置 | 寄存器 `0x2D` | (uint8_t)(adc_eq_filt_coef[4] >> 16) |
| EQ1 a2[15:8]参数配置 | 寄存器 `0x2E` | (uint8_t)(adc_eq_filt_coef[4] >> 8) |
| EQ1 a2[7:0]参数配置 | 寄存器 `0x2F` | (uint8_t)(adc_eq_filt_coef[4]) |

- **DRC 配置：**

| 配置项 | 对应寄存器 | 配置值 |
|-------|------------|-----|
| DRC 模块使能 | 寄存器 `0x30` 的 `bit0` | 配为1 |
| DRC 模块时钟使能 | 寄存器 `0x0B` 的 `bit3` | 配为1 |
| DRC peak filter time 配置 | 寄存器 `0x31` | (uint8_t)adc_drc_filt_coef[0] |
| DRC attack time 和 decay time 配置 | 寄存器 `0x32` | (uint8_t)adc_drc_filt_coef[1] |
| DRC 限幅器阈值配置 | 寄存器 `0x33` | (uint8_t)adc_drc_filt_coef[2] |
| DRC 压缩器阈值配置 | 寄存器 `0x34` | (uint8_t)adc_drc_filt_coef[3] |
| DRC 扩展器阈值配置 | 寄存器 `0x35` | (uint8_t)adc_drc_filt_coef[4] |
| DRC 噪声门限阈值配置 | 寄存器 `0x36` | (uint8_t)adc_drc_filt_coef[5] |
| DRC 限幅器和压缩器斜率配置 | 寄存器 `0x37` | (uint8_t)adc_drc_filt_coef[6] |
| DRC 扩展器和噪声门限斜率及后置增益配置 | 寄存器 `0x38` | (uint8_t)adc_drc_filt_coef[7] |

### 驱动配置示例

```c
// 单颗芯片配置
jy6311_adc_eq_cfg(JY6311_I2C_ADDR, true, adc_eq_filt_coef, JY6311_ARRAY_SIZE(adc_eq_filt_coef));
jy6311_adc_drc_cfg(JY6311_I2C_ADDR, true, adc_drc_filt_coef, JY6311_ARRAY_SIZE(adc_drc_filt_coef));

static const uint8_t jy6311_i2c_addrs[] = {
    JY6311_I2C_ADDR_0,
    JY6311_I2C_ADDR_1,
};

// 多颗芯片配置
jy6311_multichips_adc_eq_cfg(jy6311_i2c_addrs, JY6311_ARRAY_SIZE(jy6311_i2c_addrs), true, adc_eq_filt_coef, JY6311_ARRAY_SIZE(adc_eq_filt_coef));
jy6311_multichips_adc_drc_cfg(jy6311_i2c_addrs, JY6311_ARRAY_SIZE(jy6311_i2c_addrs), true, adc_drc_filt_coef, JY6311_ARRAY_SIZE(adc_drc_filt_coef));
```
