# PDMIN 配置

## 简介

- 此页介绍 jy6311 的 PDMIN 接口配置，对应驱动中的 `jy6311_pdm_cfg` / `jy6311_multichips_pdm_cfg` 接口配置中的必须配置项；
- 使用 PDMIN 接口时才需要配置，不使用无需配置。
- 此处的 PDMIN 接口也叫做 DMIC 接口，或者驱动中直接只写 PDM 接口，因为 jy6311 只有 PDMIN 接口（没有 PDMOUT 接口），即此处的 PDMIN/DIMC/PDM 均是指同一个接口，用于连接 DMIC 输入进行录音。

## 具体配置

| 配置项 | 对应到寄存器 | 功能 | 是否必须配置 |
|-------|------------|-----|------------|
| PDMIN 时序配置 | 寄存器 `0x1A` 的 `bit4`，根据需要配为 1 或者 0 (默认为0) | 配置 PDMIN 的左右通道时序 | 是 |
| PDMIN CLK 引脚复用 | 寄存器 `0x1A` 的 `bit7` 配为1 | 把 Pin 20 DEV_ID 引脚复用为 PDMINCLK(DMICCLK)，PDMINDAT(DMICDAT) 引脚为 Pin 5 | 是 |
| PDMIN DAT 引脚使能 | 寄存器 `0x18` 的 `bit5` 配为0(默认为0) | PDMINDAT(DMICDAT) 引脚使能 | 是 |
| PDMIN 使能 | 寄存器 `0x1A` 的 `bit3` 配为1 | 使能 PDMIN 接口 | 是 |

> *PDMIN CLK 引脚复用：除了 DEV_ID 外，还可以复用 MCLK 引脚为 PDMINCLK(DMICCLK)，把寄存器 `0x10` 的 `bit[7, 6]` 配为1即可。如无特殊情况，推荐复用 DEV_ID。*

## 驱动配置示例

```c
JY6311_PDMCfgTypeDef pdm_cfg;
memset((void *)&pdm_cfg, 0, sizeof(pdm_cfg));

pdm_cfg.timing_invert = false;						// PDMIN 时序配置为0
pdm_cfg.clk_io = JY6311_PDMCLK_IO_DEV_ID;			// PDMIN CLK 引脚复用 DEV_ID

// 单颗芯片配置
jy6311_pdm_cfg(JY6311_I2C_ADDR, true, &pdm_cfg);

static const uint8_t jy6311_i2c_addrs[] = {
    JY6311_I2C_ADDR_0,
    JY6311_I2C_ADDR_1,
};

// 多颗芯片配置
jy6311_multichips_pdm_cfg(jy6311_i2c_addrs, JY6311_ARRAY_SIZE(jy6311_i2c_addrs), true, &pdm_cfg);
```
