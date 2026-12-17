# 录音基础配置

## 简介

- 此页介绍 **jy6166** 的录音基础配置，对应驱动中的 `jy6166_record_start` / `jy6166_multichips_record_start` 接口配置中的必须配置项；
- 必须确保此配置正确后，芯片才能正常 **录音**。

## 具体配置

| 配置项 | 对应寄存器 | 配置值 | 功能 | 是否必须 |
| :--- | :--- | :--- | :--- | :---: |
| ADC 模拟模块使能 | 寄存器 `0x30` 和 `0x31` 的 `bit[1:0]` | 2 个寄存器的 2 bit 均配为 `1`<br>`0x30` 对应 ADC0，`0x31` 对应 ADC1 | 使能 ADC0/1 的 PGA/SDM 模拟模块 | **是** |
| ADC HPF 使能或失能 | 寄存器 `0x21` 的 `bit1` 和 `bit0` | 录 Debug 常量数据时 2 bit 均配为 `0`，否则 2 bit 均配为 `1`<br>`bit0` 对应 ADC0，`bit1` 对应 ADC1 | 使能或失能 ADC0/1 HPF 模块 | **是** |
| ADC 数字模块使能 | 寄存器 `0x20` 的 `bit1` 和 `bit0` | 2 bit 均配为 `1`<br>`bit0` 对应 ADC0，`bit1` 对应 ADC1 | 使能 ADC0/1 数字模块 | **是** |
| I2S Tx 使能 | 寄存器 `0x10` 的 `bit1` | 配为 `1` | 使能 jy6166 I2S 模块发送 | **是** |
| I2S 模块使能 | 寄存器 `0x10` 的 `bit0` | 配为 `1` | 使能 jy6166 I2S 模块 | **是** |
| I2S Pad 使能 | 寄存器 `0x18` 的 `bit[3:0]` | 4 bit 均配为 `1` | 使能 jy6166 I2S 模块所有 Pad（MCLK / LRCK / BCLK / SDOUT） | **是** |

!!! note "ADC0/1 独立配置"
    ADC HPF、模拟和数字模块使能配置，ADC0/1 两个通道是 **独立配置** 的；若只使用其中一个通道，只需配置其中一个即可。

## ADC0 / ADC1 通道位域速查

以下 3 项为通道相关配置，ADC0 与 ADC1 位域一一对应，便于对照填写：

| 功能 | 寄存器 | ADC0 | ADC1 |
| :--- | :--- | :---: | :---: |
| ADC 模拟模块使能 | `0x30` / `0x31` | `0x30` 的 `bit[1:0]` | `0x31` 的 `bit[1:0]` |
| ADC HPF 使能/失能 | `0x21` | `bit0` | `bit1` |
| ADC 数字模块使能 | `0x20` | `bit0` | `bit1` |

!!! tip "I2S 三项共性配置"
    I2S Tx 使能（`0x10` 的 `bit1`）、I2S 模块使能（`0x10` 的 `bit0`）、I2S Pad 使能（`0x18` 的 `bit[3:0]`）为整芯片共性配置，不区分 ADC0/1，录音时必须全部打开。

## 驱动配置示例

```c
// 单颗芯片配置
jy6166_record_start(JY6166_I2C_ADDR);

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
jy6166_multichips_record_start(jy6166_i2c_addrs, JY6166_ARRAY_SIZE(jy6166_i2c_addrs));
```
