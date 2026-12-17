# 通用反向配置

## 简介

此页介绍 jy6311 的通用反向配置，对应驱动中的 `jy6311_deinit` / `jy6311_multichips_deinit` 接口配置中的必须配置项；

## 具体配置

| 配置项 | 对应寄存器 | 配置值 | 功能 | 是否必须配置 |
|-------|------------|-----|-----|------------|
| MICBIAS 失能 | 寄存器 `0x02` 的 `bit0` | 配为0 | 失能 MICBIAS 输出 | 使用 MICBIAS 给外部 MIC 供电时才需要配置 |
| ADC 模块时钟失能 | 寄存器 `0x0B` 的 `bit[3, 0]` | 4bit全配为0 | 失能 ADC 模块通路的所有时钟 Gating，包括 PATH/模拟/数字/DSP | 使用ADC录音功能时才需要配置 |
| DAC 模块时钟失能 | 寄存器 `0x0B` 的 `bit[7, 4]` | 4bit全配为0 | 失能 DAC 模块通路的所有时钟 Gating，包括 PATH/模拟/数字/DSP | 使用DAC播放功能时才需要配置 |
| I2S 模块失能 | 寄存器 `0x10` 的 `bit0` | 配为0 | 失能 jy6311 的 I2S 模块 | 播放和录音功能均不使用时才需要配置 |
| SYSCLK 失能 | 寄存器 `0x0A` 的 `bit0` | 配为0 | 失能SYSCLK | 播放和录音功能均不使用时才需要配置 |


## 驱动配置示例

```c
// 单颗芯片配置
jy6311_deinit(JY6311_I2C_ADDR, JY6311_INIT_MOD_ADC);		// 只使用ADC录音功能
jy6311_deinit(JY6311_I2C_ADDR, JY6311_INIT_MOD_DAC);		// 只使用DAC播放功能
jy6311_deinit(JY6311_I2C_ADDR, JY6311_INIT_MOD_ADC_DAC);	// 同时使用ADC录音和DAC播放功能

static const uint8_t jy6311_i2c_addrs[] = {
    JY6311_I2C_ADDR_0,
    JY6311_I2C_ADDR_1,
};

// 多颗芯片配置
jy6311_multichips_deinit(jy6311_i2c_addrs, JY6311_ARRAY_SIZE(jy6311_i2c_addrs), JY6311_INIT_MOD_ADC);
jy6311_multichips_deinit(jy6311_i2c_addrs, JY6311_ARRAY_SIZE(jy6311_i2c_addrs), JY6311_INIT_MOD_DAC);
jy6311_multichips_deinit(jy6311_i2c_addrs, JY6311_ARRAY_SIZE(jy6311_i2c_addrs), JY6311_INIT_MOD_ADC_DAC);
```
