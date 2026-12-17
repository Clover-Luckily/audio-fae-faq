# 停止录音配置

## 简介

- 此页介绍 jy6166 的停止录音配置，对应驱动中的 `jy6166_record_stop` / `jy6166_multichips_record_stop` 接口配置中的必须配置项；

- 本页为 [录音基础配置](../base/record_base_cfg.md) 的反向操作，但关闭顺序与开启顺序不完全相反，部分模块在停止时不操作。

## 具体配置

| 配置项 | 对应寄存器 | 配置值 | 功能 | 是否必须 |
| :--- | :--- | :--- | :--- | :---: |
| ADC HPF 失能 | 寄存器 `0x21` 的 `bit1` 和 `bit0` | 2 bit 均配为 `0`<br>`bit0` 对应 ADC0，`bit1` 对应 ADC1 | 失能 ADC0/1 HPF 模块 | **是** |
| ADC 数字模块失能 | 寄存器 `0x20` 的 `bit1` 和 `bit0` | 2 bit 均配为 `0`<br>`bit0` 对应 ADC0，`bit1` 对应 ADC1 | 失能 ADC0/1 数字模块 | **是** |
| ADC 模拟模块失能 | 寄存器 `0x30` 和 `0x31` 的 `bit[1:0]` | 2 个寄存器的 2 bit 均配为 `0`<br>`0x30` 对应 ADC0，`0x31` 对应 ADC1 | 失能 ADC0/1 的 PGA/SDM 模拟模块 | **是** |
| I2S Tx 失能 | 寄存器 `0x10` 的 `bit1` | 配为 `0` | 失能 jy6166 I2S 模块发送 | **是** |

!!! note "ADC0/1 独立配置"
    ADC HPF、模拟和数字模块使能配置，ADC0/1 两个通道是 **独立配置** 的；若只使用其中一个通道，只需配置其中一个即可。

## 录音开启 / 停止 对照

同一寄存器在开启与停止时的取值相反，可对照检查：

| 配置项 | 寄存器 / 位域 | 录音开启 | 停止录音 |
| :--- | :--- | :---: | :---: |
| ADC HPF | `0x21` 的 `bit1` / `bit0` | `1`（录 Debug 常量数据时为 `0`） | `0` |
| ADC 数字模块 | `0x20` 的 `bit1` / `bit0` | `1` | `0` |
| ADC 模拟模块 | `0x30` / `0x31` 的 `bit[1:0]` | `1` | `0` |
| I2S Tx | `0x10` 的 `bit1` | `1` | `0` |
| I2S 模块使能 | `0x10` 的 `bit0` | `1` | 不操作 |
| I2S Pad 使能 | 寄存器 `0x18` 的 `bit[3:0]` | 1 | 不操作 |

## 驱动配置示例

```c
// 单颗芯片配置
jy6166_record_stop(JY6166_I2C_ADDR);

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
jy6166_multichips_record_stop(jy6166_i2c_addrs, JY6166_ARRAY_SIZE(jy6166_i2c_addrs));
```
