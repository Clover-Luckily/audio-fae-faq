# 录音音量配置

## 简介

此页介绍 jy6166 的录音音量配置，对应驱动中的 `jy6166_record_vol_cfg` / `jy6166_multichips_record_vol_cfg`（或 `__JY6166_ADC0_DigVol_Set/__JY6166_ADC1_DigVol_Set`）和 `jy6166_record_gain_cfg` / `jy6166_multichips_record_gain_cfg` 接口。

jy6166 的录音音量配置包含两个部分：**模拟 PGA 增益配置** 和 **数字音量配置**，请根据本页使用建议进行配置。

| 配置项 | 对应驱动接口 | 说明 |
| :--- | :--- | :--- |
| 模拟 PGA 增益 | `jy6166_record_gain_cfg` / `jy6166_multichips_record_gain_cfg` | 模拟域放大 |
| 数字音量 | `jy6166_record_vol_cfg` / `jy6166_multichips_record_vol_cfg` 或 `__JY6166_ADC0_DigVol_Set/__JY6166_ADC1_DigVol_Set` | 数字域放大 |

## 具体配置

### 1. 模拟 PGA 增益配置

| 配置项 | 对应寄存器 | 功能 |
| :--- | :--- | :--- |
| 录音模拟 PGA 增益 | 寄存器 `0x30` 和 `0x31` 的 `bit[7:4]` | 配置录音模拟 PGA 增益 |

**寄存器 `0x30` 和 `0x31` 的 `bit[7:4]` 取值说明**

| 配置值 | 增益 | 配置值 | 增益 |
| :---: | :---: | :---: | :---: |
| 0 | 0 dB | 8 | 24 dB |
| 1 | 0 dB | 9 | 27 dB |
| 2 | 6 dB | 10 | 30 dB |
| 3 | 9 dB | 11 | 33 dB |
| 4 | 12 dB | 12 | 36 dB |
| 5 | 15 dB | 13 | 39 dB |
| 6 | 18 dB | 14 | 42 dB |
| 7 | 21 dB | 15 | 42 dB |

> 步进为 3 dB；0 和 1 均为 0 dB，2 为 6 dB，3 为 9 dB……13 为 39 dB，14 和 15 均为 42 dB。

### 2. 数字音量配置

| 配置项 | 对应寄存器 | 功能 |
| :--- | :--- | :--- |
| 录音数字音量 | 寄存器 `0x22` 和 `0x23` | 配置录音数字音量 |

**寄存器 `0x22` 和 `0x23` 取值说明**

| 项目 | 说明 |
| :--- | :--- |
| 可配范围 | `[0x00, 0xFF]` |
| 步进 | 0.5 dB |
| `0x00` | mute |
| `0x01` | -95 dB |
| `0x02` | -94.5 dB |
| …… | 依次递增 0.5 dB |
| `0xBF` | 0 dB |
| …… | 继续递增 0.5 dB |
| `0xFF` | +32 dB |

## 配置建议

| 使用场景 | 模拟 PGA 增益 | 数字音量 |
| :--- | :--- | :--- |
| 智能音箱等远距离拾音 | 优先使用，以增加拾音灵敏度 | 保持默认 0 dB，模拟增益不够时再放大 |
| 对讲机等近距离拾音、环境噪声敏感 | 不要过大，建议 3 / 6 / 9 dB 档位 | 音量不足时配合放大 |

### 原理说明

录音通路信号链如下：

```
MIC → 模拟 PGA 增益 → 数字音量
```

**两类增益的差异**
: MIC 进来的声音信号先经过 jy6166 内部的模拟 PGA，再到数字音量处理。其中 **数字音量** 对信号和噪声进行等比例、无差别的放大，而 **模拟 PGA** 对噪声有一定抑制能力、不会等比例放大，因此模拟 PGA 的 SNR 信噪比相比数字音量要更好一点。

**远距离拾音场景**
: 从远处过来的小信号本身信噪比就很小，此时需要信噪比更好的模拟 PGA 才能对小信号进行有效拾音放大，否则小信号容易淹没在噪声中，所以优先使用 **模拟 PGA 增益**。

**近距离拾音且对环境噪声敏感场景**
: 情况刚好相反，本身就希望把环境背景声中的小信号过滤掉，所以 **模拟 PGA 增益** 不要设置过大，再配合后面的 **数字音量** 进行放大，效果会更好。

## 驱动配置示例

```c
// V1.0 的驱动版本未提供 jy6166_record_vol_cfg / jy6166_multichips_record_vol_cfg  接口，
// 请直接使用 __JY6166_ADC0_DigVol_Set/__JY6166_ADC1_DigVol_Set 宏接口进行配置

// 单颗芯片配置
jy6166_record_vol_cfg(JY6166_I2C_ADDR, 191);       // 191 = 0xBF，即 0dB(V1.1(含)之后的驱动版本)
__JY6166_ADC0_DigVol_Set(JY6166_I2C_ADDR, 191);    // 191 = 0xBF，即 0dB(V1.0 的驱动版本)
__JY6166_ADC1_DigVol_Set(JY6166_I2C_ADDR, 191);    // 191 = 0xBF，即 0dB(V1.0 的驱动版本)

jy6166_record_gain_cfg(JY6166_I2C_ADDR, JY6166_ADC_PGA_GAIN_30dB);  // 30dB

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
jy6166_multichips_record_vol_cfg(jy6166_i2c_addrs, JY6166_ARRAY_SIZE(jy6166_i2c_addrs), 191);	// (V1.1(含)之后的驱动版本)
for (uint8_t i = 0; i < JY6166_ARRAY_SIZE(jy6166_i2c_addrs); i++) {
	__JY6166_ADC0_DigVol_Set(jy6166_i2c_addrs[i], 191);    // (V1.0 的驱动版本)
	__JY6166_ADC1_DigVol_Set(jy6166_i2c_addrs[i], 191);    // (V1.0 的驱动版本)
}

jy6166_multichips_record_gain_cfg(jy6166_i2c_addrs, JY6166_ARRAY_SIZE(jy6166_i2c_addrs), JY6166_ADC_PGA_GAIN_30dB);
```
