# 通用配置

## 简介

- 此页介绍 jy6166 的通用配置，对应驱动中的 `jy6166_init` / `jy6166_multichips_init` 接口配置中的必须配置项；
- 必须确保此配置正确后，芯片才能正常工作。

## 具体配置

| 配置项 | 对应寄存器 | 配置值 | 功能 | 是否必须 |
|-------|------------|-----|-----|------------|
| ALDO 使能 | 寄存器 `0x01` 的 `bit0` | 配为1 | 使能 ALDO 输出给芯片内部的模拟电路供电 | 是 |
| ADC 模块时钟使能 | 寄存器 `0x0B` 的 `bit[3:0]` | 4bit全配为1 | 使能 ADC 模块通路的所有时钟 Gating，包括 PATH/模拟/数字/PDM数字 | 是 |
| ADC 性能优化 | 寄存器 `0x0B` 的 `bit4` | 配为1 | ADC 性能优化 | 是 |
<!-- | IO Mapping | 寄存器 `0x10` 的 `bit4` 和 寄存器 `0x16` 的 `bit0` | 全配为1 | 配置 IO Mapping 与 ES7243 Pin2Pin | 需要与 ES7243 Pin2Pin 时才需要配置 | -->

## 驱动配置示例

```c
// 单颗芯片配置
jy6166_init(JY6166_I2C_ADDR);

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
jy6166_multichips_init(jy6166_i2c_addrs, JY6166_ARRAY_SIZE(jy6166_i2c_addrs));
```
