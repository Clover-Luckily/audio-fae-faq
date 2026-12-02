# JY6311 Driver

## 目录结构

```
.
├── documentation   # jy6311 驱动使用说明及相关帮助文档
├── driver          # jy6311 驱动源代码
├── example         # jy6311 驱动使用示例代码
└── readme.md       # 本readme文档
```

## 适用平台

- Bare metal
- RTOS

## 版本历史

- **Release V1.0 - 2024/11/6**
  - Initial release version.
- **Release V1.1 - 2025/8/25**
  - Add multichips config functions.
  - Fix TX_SLOTx_EN macro Pos and Msk definition error.
  - Separate headphone DAC rampup/rampdown time control.
- **Release V1.2 - 2026/3/13**
  - DAC optimize ramp up/down config, add output delay level config.
  - Update PLL params config, add 256K input freq support.
  - All registers and bit definition add JY6311 prefix.
  - Add ADC digital volume config function.
  - Add chip ID get macro.
  - Add different config examples.
- **Release V1.3 - 2026/7/6**
  - ALDO enable delay change to 2ms from 10ms.
  - Change I2S interface LEFT_J format TX/RX mapping.
  - DAC play normal mode 8K change to 256 OSR.
  - DAC_LINEOUT_ONLY_EN macro default set to enable.
  - DAC_OUTPUT_DLY_LVL macro default set to FAST.
- **Release V2.0 - 2026/8/19**
  - DAC_LINEOUT_ONLY_EN macro change to JY6311_DAC_OUTPUT_RAMP_MODE, add RAMP_MOS mode.
  - DAC play path config modify to Single/Diff mode from Headphone/Lineout.
 