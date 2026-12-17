# 休眠配置及功耗说明

## 简介

- 本页介绍 jy6311 的**休眠配置**以及休眠状态下的功耗；
- jy6311 本身**不存在**所谓的 **休眠/睡眠**等低功耗模式。在主控平台端需要进入这些低功耗模式时，把 jy6311 该关的模块关掉（或者直接把 `CE` 引脚拉低，甚至直接关断 `VDD/VDDIO` 的供电，此时功耗为 0）即可保持功耗最低状态。

## 配置步骤

| 步骤 | 操作 | 对应寄存器 | 说明 |
| :---: | :--- | :--- | :--- |
| 1 | 停止播放 / 停止录音 / 通用反向配置 | 见下方链接 | 三项按顺序全部配置完成 |
| 2 | 失能 ALDO 输出 | 寄存器 `0x01` 的 `bit0` 配为 `0` | 关掉内部 LDO |
| 3 | 失能 I2S 所有 Pad 及 DMICDAT Pad | 寄存器 `0x18` 的 `bit[5:0]` 6bit 全部配为 `1` | 关掉 I2S 及 DMICDAT 引脚 |

**步骤 1 参考文档**（按顺序全部配置）：

- [停止播放配置](../stop/play_stop_cfg.md)
- [停止录音配置](../stop/record_stop_cfg.md)
- [通用反向配置](../stop/common_deinit_cfg.md)

详见 [停止配置](../index.md#stop_cfg) 相关章节。

!!! tip "配置提示"
    如果觉得以上配置步骤繁琐，可以把**步骤 1 和 2 合并为一个软复位**操作：寄存器 `0x00` 的 `bit0` 配为 `1`（软复位完成后此 bit 会自动清 0）。软复位后，jy6311 所有寄存器全部恢复上电默认状态。

!!! warning "唤醒提示"
    从休眠/睡眠中唤醒恢复时，请务必记得**使能 I2S 所有 Pad**（寄存器 `0x18` 的 `bit[4:0]` 5bit 全部配为 `0`），并重新配置 jy6311 所有模块（跟刚上电配置一样）。

## 功耗说明

| 配置程度 | 对应步骤 | 功耗 (uA) |
| :--- | :--- | :---: |
| 只做停止配置 | 仅步骤 1（不失能 ALDO 和 I2S/DMICDAT Pad） | 290 |
| + 失能 ALDO | 步骤 1 + 2（I2S/DMICDAT Pad 不失能） | 220 |
| 全部配置 | 步骤 1 + 2 + 3 | **70** |

- **70uA** 功耗说明：按上面步骤全部配置后，jy6311 仍有 `70uA` 的耗电，此 `70uA` 功耗为 jy6311 内部 DLDO 的静态功耗 (jy6311 内部集成了2个LDO：ALDO/DLDO)，此 DLDO 上电默认即打开，无法通过寄存器配置进行关闭；若需要关闭，可直接把 `CE` 引脚拉低，或关断 `VDD` 供电；

!!! note "功耗补充"
    上表为软件配置下的功耗。若直接把 `CE` 引脚拉低，或关断 `VDD/VDDIO` 供电，功耗为 **0**。

## 驱动配置示例

```c
/****************************** 进入休眠/睡眠配置 ******************************/
// 单颗芯片配置
#if 1
jy6311_play_stop(JY6311_I2C_ADDR);
jy6311_record_stop(JY6311_I2C_ADDR);
jy6311_deinit(JY6311_I2C_ADDR, JY6311_INIT_MOD_ADC_DAC);
__JY6311_ALDO_Dis(JY6311_I2C_ADDR);
#else
__JY6311_Chip_SoftReset(JY6311_I2C_ADDR);
#endif
__JY6311_I2S_All_Pad_Dis(JY6311_I2C_ADDR);
__JY6311_DMICDAT_Pad_Dis(JY6311_I2C_ADDR);

static const uint8_t jy6311_i2c_addrs[] = {
    JY6311_I2C_ADDR_0,
    JY6311_I2C_ADDR_1,
};

// 多颗芯片配置
#if 1
jy6311_multichips_play_stop(jy6311_i2c_addrs, JY6311_ARRAY_SIZE(jy6311_i2c_addrs));
jy6311_multichips_record_stop(jy6311_i2c_addrs, JY6311_ARRAY_SIZE(jy6311_i2c_addrs));
jy6311_multichips_deinit(jy6311_i2c_addrs, JY6311_ARRAY_SIZE(jy6311_i2c_addrs), JY6311_INIT_MOD_ADC_DAC);
for (uint8_t i = 0; i < JY6311_ARRAY_SIZE(jy6311_i2c_addrs); i++) {
	__JY6311_ALDO_Dis(jy6311_i2c_addrs[i]);
}
#else
for (uint8_t i = 0; i < JY6311_ARRAY_SIZE(jy6311_i2c_addrs); i++) {
	__JY6311_Chip_SoftReset(jy6311_i2c_addrs[i]);
}
#endif
for (uint8_t i = 0; i < JY6311_ARRAY_SIZE(jy6311_i2c_addrs); i++) {
	__JY6311_I2S_All_Pad_Dis(jy6311_i2c_addrs[i]);
	__JY6311_DMICDAT_Pad_Dis(jy6311_i2c_addrs[i]);
}


/****************************** 退出休眠/睡眠配置 ******************************/
// 单颗芯片配置
__JY6311_I2S_All_Pad_En(JY6311_I2C_ADDR);			// 务必使能 I2S 所有Pad
......												// 其他全部重新配置

// 多颗芯片配置
for (uint8_t i = 0; i < JY6311_ARRAY_SIZE(jy6311_i2c_addrs); i++) {
	__JY6311_I2S_All_Pad_En(jy6311_i2c_addrs[i]);	// 务必使能 I2S 所有Pad
}
......												// 其他全部重新配置
```
