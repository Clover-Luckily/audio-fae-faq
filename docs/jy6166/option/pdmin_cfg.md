# PDMIN 配置

## 简介

- 此页介绍 jy6166 的 PDMIN 接口配置，对应驱动中的 `jy6166_pdm_in_cfg` / `jy6166_multichips_pdm_in_cfg` 接口配置中的必须配置项；
- 使用 PDMIN 接口时才需要配置，不使用无需配置。

## 具体配置

| 配置项 | 对应寄存器 | 配置值 | 功能 | 是否必须 |
|-------|------------|-----|-----|------------|
| PDMIN 时序配置 | 寄存器 `0x20` 的 `bit5` | 根据需要配为 1 或者 0 (默认为0) | 配置 PDMIN 的左右通道时序 | 是 |
| PDMIN 引脚复用 | 寄存器 `0x20` 的 `bit4` | 配为1 | 把 Pin 17/8 DEV_ID0/DEV_ID1 引脚复用为 PDMINCLK(DMICCLK)/PDMINDAT(DMICDAT) | 是 |
| PDMIN 使能 | 寄存器 `0x20` 的 `bit3` | 配为1 | 使能 PDMIN 接口 | 是 |

## 驱动配置示例

```c
// 单颗芯片配置
jy6166_pdm_in_cfg(JY6166_I2C_ADDR, true, false);	// PDMIN 时序配置为0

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
jy6166_multichips_pdm_in_cfg(jy6166_i2c_addrs, JY6166_ARRAY_SIZE(jy6166_i2c_addrs), true, false);
```
