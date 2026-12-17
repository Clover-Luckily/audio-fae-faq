# 播放EQ/DRC配置

## 简介

- 此页介绍 jy6311 的播放 EQ/DRC 配置，对应驱动中的 `jy6311_dac_eq_cfg` / `jy6311_multichips_dac_eq_cfg` 和 `jy6311_dac_drc_cfg` / `jy6311_multichips_dac_drc_cfg` 接口；
- jy6311 的播放 EQ 最多支持3段；

## 具体配置

### EQ配置

| 配置项 | 对应到寄存器 | 功能 | 是否必须配置 |
|-------|------------|-----|------------|
| EQ 模块使能 | 寄存器 `0x40` 的 `bit[2, 0]`，bit0对应EQ1，bit1对应EQ2，bit2对应EQ3 | 播放 EQ1/2/3 段使能 | 是 | 
| EQ 模块时钟使能 | 寄存器 `0x0B` 的 `bit7` 配为1 | DAC DSP（包含EQ/DRC） 模块时钟使能 | 是 |
| EQ1 b0参数配置 | 寄存器 `0x41` ~ `0x43` | EQ1 b0参数配置 | 使用 EQ1 时必须配置 |
| EQ1 b1参数配置 | 寄存器 `0x44` ~ `0x46` | EQ1 b1参数配置 | 使用 EQ1 时必须配置 |
| EQ1 b2参数配置 | 寄存器 `0x47` ~ `0x49` | EQ1 b2参数配置 | 使用 EQ1 时必须配置 |
| EQ1 a1参数配置 | 寄存器 `0x4A` ~ `0x4C` | EQ1 a1参数配置 | 使用 EQ1 时必须配置 |
| EQ1 a2参数配置 | 寄存器 `0x4D` ~ `0x4F` | EQ1 a2参数配置 | 使用 EQ1 时必须配置 |
| EQ2 b0参数配置 | 寄存器 `0x51` ~ `0x53` | EQ2 b0参数配置 | 使用 EQ2 时必须配置 |
| EQ2 b1参数配置 | 寄存器 `0x54` ~ `0x56` | EQ2 b1参数配置 | 使用 EQ2 时必须配置 |
| EQ2 b2参数配置 | 寄存器 `0x57` ~ `0x59` | EQ2 b2参数配置 | 使用 EQ2 时必须配置 |
| EQ2 a1参数配置 | 寄存器 `0x5A` ~ `0x5C` | EQ2 a1参数配置 | 使用 EQ2 时必须配置 |
| EQ2 a2参数配置 | 寄存器 `0x5D` ~ `0x5F` | EQ2 a2参数配置 | 使用 EQ2 时必须配置 |
| EQ3 b0参数配置 | 寄存器 `0x61` ~ `0x63` | EQ3 b0参数配置 | 使用 EQ3 时必须配置 |
| EQ3 b1参数配置 | 寄存器 `0x64` ~ `0x66` | EQ3 b1参数配置| 使用 EQ3 时必须配置 |
| EQ3 b2参数配置 | 寄存器 `0x67` ~ `0x69` | EQ3 b2参数配置 | 使用 EQ3 时必须配置 |
| EQ3 a1参数配置 | 寄存器 `0x6A` ~ `0x6C` | EQ3 a1参数配置 | 使用 EQ3 时必须配置 |
| EQ3 a2参数配置 | 寄存器 `0x6D` ~ `0x6F` | EQ3 a2参数配置 | 使用 EQ3 时必须配置 |

> **DAC EQ 模块时钟使能**： 在 [通用配置](../base/common_cfg.md) 中默认要求使能，如没有使能请在此处进一步确认使能，否则 DSP 模块（包含EQ/DRC）无时钟处理不了也会导致播放无声；

### DRC配置

| 配置项 | 对应到寄存器 | 功能 | 是否必须配置 |
|-------|------------|-----|------------|
| DRC 模块使能 | 寄存器 `0x70` 的 `bit0` 配为1 | 播放 DRC 模块使能 | 是 |
| DRC 模块时钟使能 | 寄存器 `0x0B` 的 `bit7` 配为1 | DAC DSP（包含EQ/DRC） 模块时钟使能 | 是 |
| DRC peak filter time 配置 | 寄存器 `0x71` | 配置 DRC peak filter time 控制 | 是 |
| DRC attack time 配置 | 寄存器 `0x72` 的 `bit[7, 4]` | 配置 DRC attack time | 是 |
| DRC decay time 配置 | 寄存器 `0x72` 的 `bit[3, 0]` | 配置 DRC decay time | 是 |
| DRC 限幅器阈值配置 | 寄存器 `0x73` 的 `bit[4, 0]` | 配置 DRC 限幅器阈值 | 是 |
| DRC 压缩器阈值配置 | 寄存器 `0x74` 的 `bit[5, 0]` | 配置 DRC 压缩器阈值 | 是 |
| DRC 扩展器阈值配置 | 寄存器 `0x75` 的 `bit[5, 0]` | 配置 DRC 扩展器阈值 | 是 |
| DRC 噪声门限阈值配置 | 寄存器 `0x76` 的 `bit[5, 0]` | 配置 DRC 噪声门限阈值 | 是 |
| DRC 限幅器斜率配置 | 寄存器 `0x77` 的 `bit[6, 4]` | 配置 DRC 限幅器斜率 | 是 |
| DRC 压缩器斜率配置 | 寄存器 `0x77` 的 `bit[2, 0]` | 配置 DRC 压缩器斜率 | 是 |
| DRC 扩展器斜率配置 | 寄存器 `0x78` 的 `bit[7, 6]` | 配置 DRC 扩展器斜率 | 是 |
| DRC 噪声门限斜率配置 | 寄存器 `0x78` 的 `bit[5, 4]` | 配置 DRC 噪声门限斜率 | 是 |
| DRC 后置增益配置 | 寄存器 `0x78` 的 `bit[3, 0]` | 配置 DRC 后置增益 | 是 |

> **DAC DRC 模块时钟使能**： 同上，在 [通用配置](../base/common_cfg.md) 中默认要求使能，如没有使能请在此处进一步确认使能，否则 DSP 模块（包含EQ/DRC）无时钟处理不了也会导致播放无声；

## AudioEffect_JY6311 工具

由于 EQ/DRC 参数配置比较繁琐，我们提供了 AudioEffect_JY6311 工具(*如需要此工具请[联系我们](../../index.md)获取，工具内置使用指南*)用于可视化配置并自动生成 EQ/DRC 配置参数，此工具生成的 DAC EQ/DRC 配置参数示例如下：

```c
/*
 * AUTO GENERATED AT Mon Dec 14 18:27:35 2026
 * USING AudioEffect_JY6311 - V1.0.1
 * @Condition: Fs = 48000, EQ PreGain = 0 dB
 */
 
static const int dac_eq_filt_coef[] = { 
    0xfece5, 0xe02635, 0xfece5, 0xe0264c, 0xfd9e1, 
    0x104de1, 0xe08ab8, 0xf2c20, 0xe08ab8, 0xf7a01, 
    0xe60bb, 0xe924d2, 0x9e919, 0xe924d2, 0x849d5, 
}; 
static const int dac_drc_filt_coef[] = { 
    0x16, 0x27, 0x5, 0x18, 
    0x14, 0x15, 0x71, 0x32, 
}; 
```

基于以上自动的 DAC EQ/DRC 配置参数，裸写寄存器及使用驱动配置示例如下参考代码所示。

### 裸写寄存器配置示例

- **EQ 配置：**

| 配置项 | 对应寄存器 | 配置值 |
|-------|------------|-----|
| EQ 模块使能 | 寄存器 `0x40` 的 `bit[2, 0]` | 3bit 均配为1(此处使用了3段EQ) |
| EQ 模块时钟使能 | 寄存器 `0x0B` 的 `bit7` | 配为1 |
| EQ1 b0[23:16]参数配置 | 寄存器 `0x41` | (uint8_t)(dac_eq_filt_coef[0] >> 16) |
| EQ1 b0[15:8]参数配置 | 寄存器 `0x42` | (uint8_t)(dac_eq_filt_coef[0] >> 8) |
| EQ1 b0[7:0]参数配置 | 寄存器 `0x43` | (uint8_t)(dac_eq_filt_coef[0]) |
| EQ1 b1[23:16]参数配置 | 寄存器 `0x44` | (uint8_t)(dac_eq_filt_coef[1] >> 16) |
| EQ1 b1[15:8]参数配置 | 寄存器 `0x45` | (uint8_t)(dac_eq_filt_coef[1] >> 8) |
| EQ1 b1[7:0]参数配置 | 寄存器 `0x46` | (uint8_t)(dac_eq_filt_coef[1]) |
| EQ1 b2[23:16]参数配置 | 寄存器 `0x47` | (uint8_t)(dac_eq_filt_coef[2] >> 16) |
| EQ1 b2[15:8]参数配置 | 寄存器 `0x48` | (uint8_t)(dac_eq_filt_coef[2] >> 8) |
| EQ1 b2[7:0]参数配置 | 寄存器 `0x49` | (uint8_t)(dac_eq_filt_coef[2]) |
| EQ1 a1[23:16]参数配置 | 寄存器 `0x4A` | (uint8_t)(dac_eq_filt_coef[3] >> 16) |
| EQ1 a1[15:8]参数配置 | 寄存器 `0x4B` | (uint8_t)(dac_eq_filt_coef[3] >> 8) |
| EQ1 a1[7:0]参数配置 | 寄存器 `0x4C` | (uint8_t)(dac_eq_filt_coef[3]) |
| EQ1 a2[23:16]参数配置 | 寄存器 `0x4D` | (uint8_t)(dac_eq_filt_coef[4] >> 16) |
| EQ1 a2[15:8]参数配置 | 寄存器 `0x4E` | (uint8_t)(dac_eq_filt_coef[4] >> 8) |
| EQ1 a2[7:0]参数配置 | 寄存器 `0x4F` | (uint8_t)(dac_eq_filt_coef[4]) |
| EQ2 b0[23:16]参数配置 | 寄存器 `0x51` | (uint8_t)(dac_eq_filt_coef[5] >> 16) |
| EQ2 b0[15:8]参数配置 | 寄存器 `0x52` | (uint8_t)(dac_eq_filt_coef[5] >> 8) |
| EQ2 b0[7:0]参数配置 | 寄存器 `0x53` | (uint8_t)(dac_eq_filt_coef[5]) |
| EQ2 b1[23:16]参数配置 | 寄存器 `0x54` | (uint8_t)(dac_eq_filt_coef[6] >> 16) |
| EQ2 b1[15:8]参数配置 | 寄存器 `0x55` | (uint8_t)(dac_eq_filt_coef[6] >> 8) |
| EQ2 b1[7:0]参数配置 | 寄存器 `0x56` | (uint8_t)(dac_eq_filt_coef[6]) |
| EQ2 b2[23:16]参数配置 | 寄存器 `0x57` | (uint8_t)(dac_eq_filt_coef[7] >> 16) |
| EQ2 b2[15:8]参数配置 | 寄存器 `0x58` | (uint8_t)(dac_eq_filt_coef[7] >> 8) |
| EQ2 b2[7:0]参数配置 | 寄存器 `0x59` | (uint8_t)(dac_eq_filt_coef[7]) |
| EQ2 a1[23:16]参数配置 | 寄存器 `0x5A` | (uint8_t)(dac_eq_filt_coef[8] >> 16) |
| EQ2 a1[15:8]参数配置 | 寄存器 `0x5B` | (uint8_t)(dac_eq_filt_coef[8] >> 8) |
| EQ2 a1[7:0]参数配置 | 寄存器 `0x5C` | (uint8_t)(dac_eq_filt_coef[8]) |
| EQ2 a2[23:16]参数配置 | 寄存器 `0x5D` | (uint8_t)(dac_eq_filt_coef[9] >> 16) |
| EQ2 a2[15:8]参数配置 | 寄存器 `0x5E` | (uint8_t)(dac_eq_filt_coef[9] >> 8) |
| EQ2 a2[7:0]参数配置 | 寄存器 `0x5F` | (uint8_t)(dac_eq_filt_coef[9]) |
| EQ3 b0[23:16]参数配置 | 寄存器 `0x61` | (uint8_t)(dac_eq_filt_coef[10] >> 16) |
| EQ3 b0[15:8]参数配置 | 寄存器 `0x62` | (uint8_t)(dac_eq_filt_coef[10] >> 8) |
| EQ3 b0[7:0]参数配置 | 寄存器 `0x63` | (uint8_t)(dac_eq_filt_coef[10]) |
| EQ3 b1[23:16]参数配置 | 寄存器 `0x64` | (uint8_t)(dac_eq_filt_coef[11] >> 16) |
| EQ3 b1[15:8]参数配置 | 寄存器 `0x65` | (uint8_t)(dac_eq_filt_coef[11] >> 8) |
| EQ3 b1[7:0]参数配置 | 寄存器 `0x66` | (uint8_t)(dac_eq_filt_coef[11]) |
| EQ3 b2[23:16]参数配置 | 寄存器 `0x67` | (uint8_t)(dac_eq_filt_coef[12] >> 16) |
| EQ3 b2[15:8]参数配置 | 寄存器 `0x68` | (uint8_t)(dac_eq_filt_coef[12] >> 8) |
| EQ3 b2[7:0]参数配置 | 寄存器 `0x69` | (uint8_t)(dac_eq_filt_coef[12]) |
| EQ3 a1[23:16]参数配置 | 寄存器 `0x6A` | (uint8_t)(dac_eq_filt_coef[13] >> 16) |
| EQ3 a1[15:8]参数配置 | 寄存器 `0x6B` | (uint8_t)(dac_eq_filt_coef[13] >> 8) |
| EQ3 a1[7:0]参数配置 | 寄存器 `0x6C` | (uint8_t)(dac_eq_filt_coef[13]) |
| EQ3 a2[23:16]参数配置 | 寄存器 `0x6D` | (uint8_t)(dac_eq_filt_coef[14] >> 16) |
| EQ3 a2[15:8]参数配置 | 寄存器 `0x6E` | (uint8_t)(dac_eq_filt_coef[14] >> 8) |
| EQ3 a2[7:0]参数配置 | 寄存器 `0x6F` | (uint8_t)(dac_eq_filt_coef[14]) |

- **DRC 配置：**

| 配置项 | 对应寄存器 | 配置值 |
|-------|------------|-----|
| DRC 模块使能 | 寄存器 `0x70` 的 `bit0` | 配为1 |
| DRC 模块时钟使能 | 寄存器 `0x0B` 的 `bit7` | 配为1 |
| DRC peak filter time 配置 | 寄存器 `0x71` | (uint8_t)dac_drc_filt_coef[0] |
| DRC attack time 和 decay time 配置 | 寄存器 `0x72` | (uint8_t)dac_drc_filt_coef[1] |
| DRC 限幅器阈值配置 | 寄存器 `0x73` | (uint8_t)dac_drc_filt_coef[2] |
| DRC 压缩器阈值配置 | 寄存器 `0x74` | (uint8_t)dac_drc_filt_coef[3] |
| DRC 扩展器阈值配置 | 寄存器 `0x75` | (uint8_t)dac_drc_filt_coef[4] |
| DRC 噪声门限阈值配置 | 寄存器 `0x76` | (uint8_t)dac_drc_filt_coef[5] |
| DRC 限幅器和压缩器斜率配置 | 寄存器 `0x77` | (uint8_t)dac_drc_filt_coef[6] |
| DRC 扩展器和噪声门限斜率及后置增益配置 | 寄存器 `0x78` | (uint8_t)dac_drc_filt_coef[7] |

### 驱动配置示例

```c
// 单颗芯片配置
jy6311_dac_eq_cfg(JY6311_I2C_ADDR, true, dac_eq_filt_coef, JY6311_ARRAY_SIZE(dac_eq_filt_coef));
jy6311_dac_drc_cfg(JY6311_I2C_ADDR, true, dac_drc_filt_coef, JY6311_ARRAY_SIZE(dac_drc_filt_coef));

static const uint8_t jy6311_i2c_addrs[] = {
    JY6311_I2C_ADDR_0,
    JY6311_I2C_ADDR_1,
};

// 多颗芯片配置
jy6311_multichips_dac_eq_cfg(jy6311_i2c_addrs, JY6311_ARRAY_SIZE(jy6311_i2c_addrs), true, dac_eq_filt_coef, JY6311_ARRAY_SIZE(dac_eq_filt_coef));
jy6311_multichips_dac_drc_cfg(jy6311_i2c_addrs, JY6311_ARRAY_SIZE(jy6311_i2c_addrs), true, dac_drc_filt_coef, JY6311_ARRAY_SIZE(dac_drc_filt_coef));
```
