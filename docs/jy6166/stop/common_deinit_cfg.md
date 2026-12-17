# 通用反向配置

## 简介

- 此页介绍 jy6166 的通用反向配置，对应驱动中的 `jy6166_deinit` / `jy6166_multichips_deinit` 接口配置中的必须配置项；

## 具体配置

| 配置项 | 对应寄存器 | 配置值 | 功能 | 是否必须 |
|-------|------------|-----|-----|------------|
| ADC 模块时钟失能 | 寄存器 `0x0B` 的 `bit[3:0]` | 4bit全配为0 | 失能 ADC 模块通路的所有时钟 Gating，包括 PATH/模拟/数字/PDM数字 | 是 |
| ALDO 失能 | 寄存器 `0x01` 的 `bit0` | 配为0 | 失能 ALDO 输出 | 是 |
| I2S 模块失能 | 寄存器 `0x10` 的 `bit0` | 配为0 | 失能 jy6166 I2S 模块 | 是 |
| I2S Pad 失能 | 寄存器 `0x18` 的 `bit[3:0]` | 4bit 均配为0 | 失能 jy6166 I2S 模块所有 Pad (MCLK/LRCK/BCLK/SDOUT) | 是 |
| PDMOUT 失能 | 寄存器 `0x17` 的 `bit[1:0]` | 2bit 均配为0 | 失能 PDMOUT0/1 两个通道 | 是 |
| SYSCLK 失能 | 寄存器 `0x0A` 的 `bit0` | 配为0 | 失能SYSCLK | 是 |

## 驱动配置示例

```c
// 单颗芯片配置
jy6166_deinit(JY6166_I2C_ADDR);

static const uint8_t jy6166_i2c_addrs[] = {
    JY6166_I2C_ADDR_0,
    JY6166_I2C_ADDR_1,
    JY6166_I2C_ADDR_2,
    JY6166_I2C_ADDR_3,
    JY6166_I2C_ADDR_4,
    JY6166_I2C_ADDR_5,
    JY6166_I2C_ADDR_6,
    JY6166_I2C_ADDR_7,
};

// 多颗芯片配置
jy6166_multichips_deinit(jy6166_i2c_addrs, JY6166_ARRAY_SIZE(jy6166_i2c_addrs));
```
