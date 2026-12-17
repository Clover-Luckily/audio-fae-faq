# 录音基础配置

## 简介

- 此页介绍 jy6311 的录音基础配置，对应驱动中的 `jy6311_record_start` / `jy6311_multichips_record_start` 接口配置中的必须配置项；
- 必须确保此配置正确后，芯片才能正常**录音**。

## 具体配置

| 配置项 | 对应到寄存器 | 配置值 | 功能 | 是否必须 |
|-------|------------|-----|-----|------------|
| ADC 模拟模块使能 | 寄存器 `0x7A` 的 `bit[2, 0]` | 3bit 均配为1 | 使能 ADC 的 PAG/SDM 模拟模块 | 是 |
| ADC 数字模块使能 | 寄存器 `0x1A` 的 `bit0` | 配为1 | 使能 ADC 数字模块 | 是 |
| I2S Tx 使能 | 寄存器 `0x10` 的 `bit2` | 配为1 | 使能 I2S 模块发送 | 是 |

## 驱动配置示例

```c
// 单颗芯片配置
jy6311_record_start(JY6311_I2C_ADDR);

static const uint8_t jy6311_i2c_addrs[] = {
    JY6311_I2C_ADDR_0,
    JY6311_I2C_ADDR_1,
};

// 多颗芯片配置
jy6311_multichips_record_start(jy6311_i2c_addrs, JY6311_ARRAY_SIZE(jy6311_i2c_addrs));
```
