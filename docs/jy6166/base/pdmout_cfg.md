# PDMOUT 配置

## 简介

- 此页介绍 jy616 6的 PDMOUT 接口配置，对应驱动中的 `jy6166_pdm_out_cfg` 接口配置中的必须配置项；
- 使用 PDMOUT 接口时才需要配置，不使用无需配置。

## 具体配置

| 配置项 | 对应到寄存器 | 功能 | 是否必须配置 |
|-------|------------|-----|------------|
| PDMOUT 时序配置 | 寄存器 `0x17` 的 `bit3`，根据需要配为 1 或者 0 (默认为0) | 配置 PDMOUT 的左右通道时序 | 是 |
| PDMOUT DAT 引脚复用 | 寄存器 `0x17` 的 `bit7` 配为1 | 把 jy6166 I2S 接口的 SDOUT 引脚复用为 PDMOUTDAT，同时 BCLK 引脚会自动复用为 PDMOUTCLK | 是 |
| PDMOUT 使能 | 寄存器 `0x17` 的 `bit[1, 0]` 2bit 均配为1 | 使能 PDMOUT0/1 两个通道 | 是 |

## 驱动配置示例

```c
jy6166_pdm_out_cfg(JY6166_I2C_ADDR, true, false);	// PDMOUT 时序配置为0
```
