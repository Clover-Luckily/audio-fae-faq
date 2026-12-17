# 通用配置

## 简介

- 此页介绍 jy6311 的通用配置，对应驱动中的 `jy6311_init` / `jy6311_multichips_init` 接口配置中的必须配置项；
- 必须确保此配置正确后，芯片才能正常工作。

## 具体配置

| 配置项 | 对应寄存器 | 配置值 | 功能 | 是否必须配置 |
|-------|------------|-----|-----|------------|
| ALDO 使能 | 寄存器 `0x01` 的 `bit0` | 配为1 | 使能 ALDO 输出给芯片内部的模拟电路供电 | 是 |
| MICBIAS 使能 | 寄存器 `0x02` 的 `bit0` | 配为1 | 使能 MICBIAS 输出 | 使用 MICBIAS 给外部 MIC 供电时必须配置 |
| ADC 模块时钟使能 | 寄存器 `0x0B` 的 `bit[3, 0]` | 4bit全配为1 | 使能 ADC 模块通路的所有时钟 Gating，包括 PATH/模拟/数字/DSP | 使用ADC录音功能时必须配置 |
| DAC 模块时钟使能 | 寄存器 `0x0B` 的 `bit[7, 4]` | 4bit全配为1 | 使能 DAC 模块通路的所有时钟 Gating，包括 PATH/模拟/数字/DSP | 使用DAC播放功能时必须配置 |

## 驱动配置示例

```c
// 单颗芯片配置
jy6311_init(JY6311_I2C_ADDR, JY6311_INIT_MOD_ADC);		// 只使用ADC录音功能
jy6311_init(JY6311_I2C_ADDR, JY6311_INIT_MOD_DAC);		// 只使用DAC播放功能
jy6311_init(JY6311_I2C_ADDR, JY6311_INIT_MOD_ADC_DAC);	// 同时使用ADC录音和DAC播放功能

static const uint8_t jy6311_i2c_addrs[] = {
    JY6311_I2C_ADDR_0,
    JY6311_I2C_ADDR_1,
};

// 多颗芯片配置
jy6311_multichips_init(jy6311_i2c_addrs, JY6311_ARRAY_SIZE(jy6311_i2c_addrs), JY6311_INIT_MOD_ADC);
jy6311_multichips_init(jy6311_i2c_addrs, JY6311_ARRAY_SIZE(jy6311_i2c_addrs), JY6311_INIT_MOD_DAC);
jy6311_multichips_init(jy6311_i2c_addrs, JY6311_ARRAY_SIZE(jy6311_i2c_addrs), JY6311_INIT_MOD_ADC_DAC);
```
