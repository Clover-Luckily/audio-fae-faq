# 停止播放配置

## 简介

此页介绍 jy6311 的 **停止播放配置**，对应驱动中的 `jy6311_play_stop` / `jy6311_multichips_play_stop` 接口配置中的必须配置项。

本页配置与 **[播放基础配置](../base/play_base_cfg.md)** 互为反向操作：播放是按「I2S → 数字 → 模拟」逐级使能，停止则按相反顺序逐级失能。

## 具体配置

| 配置项 | 对应寄存器 | 配置值 | 功能 | 是否必须 |
| :--- | :--- | :--- | :--- | :---: |
| DAC Ramp up/down 失能 | 寄存器 `0x81` 的 `bit7` | 配为 `0` | 关闭 DAC Ramp up/down 功能 | 否 |
| DAC 模拟模块失能 | 寄存器 `0x80` 的 `bit1` 和 `bit0` | 2 bit 均配为 `0` | 失能 DAC 的 DCT 和 OUT 模拟模块 | **是** |
| DAC 输出源选择 | 寄存器 `0x80` 的 `bit3` 和 `bit2` | `bit3` 配为 `0`<br>`bit2` 保留默认值 `0` | 配置 DAC 输出源，DAC 或 MIC 均关闭 | **是** |
| DAC 数字模块失能 | 寄存器 `0x3A` 的 `bit0` | 配为 `0` | 失能 DAC 数字模块 | **是** |
| I2S Rx 失能 | 寄存器 `0x10` 的 `bit1` | 配为 `0` | 失能 I2S 模块接收 | **是** |

!!! note "必配项提醒"
    表中标为 **是** 的 4 项必须全部配置正确，播放才能干净停止；DAC Ramp up/down 失能为可选项，按产品方案决定是否关闭。

!!! warning "关断顺序与时钟要求"
    若启用了 DAC Ramp up/down（寄存器 `0x81` 的 `bit7` 为 `1`），在关闭 DAC 模拟模块后，必须 **保持系统时钟源供给** 并等待 Ramp down 下电逻辑完成，才能关断系统时钟源，否则会导致后续播放无声。详见 [播放基础配置](../base/play_base_cfg.md#dac_ramp_cfg)。

> 关于 **DAC Ramp up/down 失能** 配置项的配置说明，请参考 [播放基础配置](../base/play_base_cfg.md#dac_ramp_cfg) 中的相应章节。

## 播放 / 停止配置对照

便于对照检查，停止播放即把播放基础配置逐项反向：

| 配置项 | 播放（使能） | 停止（失能） |
| :--- | :--- | :--- |
| DAC Ramp up/down（`0x81` bit7） | 可选 | 可选（需与播放侧保持一致） |
| I2S Rx（`0x10` bit1） | `1` | `0` |
| DAC 数字模块（`0x3A` bit0） | `1` | `0` |
| DAC 输出源（`0x80` bit3/bit2） | bit3 = `1`，bit2 = `0` | bit3 = `0`，bit2 = `0` |
| DAC 模拟模块（`0x80` bit1/bit0） | 均 `1` | 均 `0` |

## 驱动配置示例

```c
// 单颗芯片配置
jy6311_play_stop(JY6311_I2C_ADDR);

static const uint8_t jy6311_i2c_addrs[] = {
    JY6311_I2C_ADDR_0,
    JY6311_I2C_ADDR_1,
};

// 多颗芯片配置
jy6311_multichips_play_stop(jy6311_i2c_addrs, JY6311_ARRAY_SIZE(jy6311_i2c_addrs));
```
