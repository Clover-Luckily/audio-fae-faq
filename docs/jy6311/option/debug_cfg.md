# Debug 内部数据配置

## 简介

jy6311 内部集成了一个 **Debug 模块**，支持播放/录音固定常量数据，包括 `Zero_Data` / `0xA5A5` / `0x1234` / `0dB_Sin`，用于辅助定位播放或录音通路问题。

!!! note "0dB_Sin 频率换算"
    Debug 模块内部存储的 `0dB_Sin` 是 **16 kHz 采样率下的 1 kHz 正弦波**，因此实际输出频率随播放/录音采样率等比变化：

    | 采样率配置 | 输出正弦波频率 | 计算方式 |
    | :--- | :--- | :--- |
    | 16 kHz | 1 kHz | 基准 |
    | 48 kHz | 3 kHz | 48 / 16 × 1 kHz |
    | 其他采样率 | 按比例换算 | 采样率 / 16 kHz × 1 kHz |

    若实测正弦波频率与上表计算结果不一致，说明 **DAC/ADC 模块的工作时钟频率配置错误**，请参考 [系统时钟配置](../base/sysclk_cfg.md) 章节进行排查。

!!! note "`0xA5A5` / `0x1234` Debug 数据变化"
	Debug 模块内部存储的 `0xA5A5` / `0x1234` 常量数据随 I2S 接口配置的数据宽度(寄存器 `0x13` 的 `bit[3, 2]`)变化而有所变化，如下表格所示：
	
	| I2S 数据宽度 | `0xA5A5` / `0x1234` Debug 数据 |
	| :--- | :--- |
	| 16bit | `0xA5A5` / `0x1234` |
	| 20bit | `0xA5A5A` / `0x12345` |
	| 24bit | `0xA5A5A5` / `0x123454` |
	| 32bit | `0xA5A5A5` / `0x123454` |
	
	此面描述均以 16bit 为例，即 `0xA5A5` / `0x1234`，请知悉。

## 具体配置

<a id="play_debug_cfg"></a>
### 1. 播放 Debug 配置

| 配置项 | 对应寄存器 | 配置值 | 功能 | 是否必须 |
| :--- | :--- | :--- | :--- | :---: |
| Debug 模块选择 | 寄存器 `0xFA` 的 `bit2` | 配为 `1` | 配置 Debug 模块为 DAC | 是 |
| Debug Pattern 选择 | 寄存器 `0xFA` 的 `bit[1:0]` | `0` = `Zero_Data`<br>`1` = `0xA5A5`<br>`2` = `0x1234`<br>`3` = `0dB_Sin` | 配置 Debug Pattern | 是 |
| Debug 使能 | 寄存器 `0xFA` 的 `bit3` | 配为 `1` | 使能 Debug 模块 | 是 |

**配置效果**
: 配置完成后，jy6311 的 **DAC 播放数据源** 即切换为内部 Debug 数据，并忽略 I2S 总线上接收到的播放数据。

**典型用法**
: 一般将 Debug Pattern 选为 `0dB_Sin`，用于判断 DAC 模块播放是否正常。若喇叭或耳机能听到正确频率的正弦波声音，说明 DAC 模块配置正常。

**驱动配置示例**
```c
// 在调用 jy6311_play_start / jy6311_multichips_play_start 接口之前配置即可
__JY6311_DebugSel_DAC(JY6311_I2C_ADDR);							// Debug 模块选择 DAC
__JY6311_DebugPat_Set(JY6311_I2C_ADDR, JY6311_DBG_PAT_0dB_Sin);	// Debug Pattern 选择 0dB_Sin
__JY6311_Debug_En(JY6311_I2C_ADDR);								// Debug 使能
```

!!! warning "请注意"
	使用 DAC Debug 模式时，请确保 DAC 数字音量配置为默认 0dB，并关闭 EQ/DRC 模块，否则 Debug 模式常量数据经过这些模块处理后数据会发生改变。

<a id="record_debug_cfg"></a>
### 2. 录音 Debug 配置

| 配置项 | 对应寄存器 | 配置值 | 功能 | 是否必须 |
| :--- | :--- | :--- | :--- | :---: |
| ADC HPF 失能 | 寄存器 `0x1A` 的 `bit2` | 配为 `0` | 关闭 ADC 的 HPF 高通滤波器（Debug 固定常量数据经过 HPF 后会被过滤为0） | 是 |
| Debug 模块选择 | 寄存器 `0xFA` 的 `bit2` | 配为 `0` | 配置 Debug 模块为 ADC | 是 |
| Debug Pattern 选择 | 寄存器 `0xFA` 的 `bit[1:0]` | `0` = `Zero_Data`<br>`1` = `0xA5A5`<br>`2` = `0x1234`<br>`3` = `0dB_Sin` | 配置 Debug Pattern | 是 |
| Debug 使能 | 寄存器 `0xFA` 的 `bit3` | 配为 `1` | 使能 Debug 模块 | 是 |

**配置效果**
: 配置完成后，jy6311 的 **ADC 录音数据源** 即切换为内部 Debug 数据，并忽略 MIC 采集回来的数据。

**典型用法**
: 一般将 Debug Pattern 选为 `0xA5A5` 或 `0x1234`，用于判断 jy6311 I2S 发送 → 主控 I2S 接收保存这一整条录音通路是否正常。若主控录音保存下来的数据为 `0xA5A5` / `0x1234`，说明 I2S 收发通路正常。

**驱动配置示例**
```c
// 在调用 jy6311_record_start / jy6311_multichips_record_start 接口之前配置即可
__JY6311_ADC_HPF_Dis(JY6311_I2C_ADDR);							// ADC HPF 失能
__JY6311_DebugPat_Set(JY6311_I2C_ADDR, JY6311_DBG_PAT_0x1234);	// Debug Pattern 选择 0x1234
__JY6311_DebugSel_ADC(JY6311_I2C_ADDR);							// Debug 模块选择 ADC
__JY6311_Debug_En(JY6311_I2C_ADDR);								// Debug 使能
```

!!! warning "请注意"
	使用 ADC Debug 模式时，请确保 ADC 数字音量配置为默认 0dB，并关闭 HPF/EQ/DRC 模块 (其中 HPF 模块在上面描述已要求关闭)，否则 Debug 模式常量数据经过这些模块处理后数据会发生改变。

### 3. 寄存器速查

| 寄存器 | 位域 | 功能 | 取值说明 |
| :--- | :--- | :--- | :--- |
| `0xFA` | `bit2` | Debug 模块选择 | `1` = DAC（播放 Debug）<br>`0` = ADC（录音 Debug） |
| `0xFA` | `bit[1:0]` | Debug Pattern 选择 | `0` = `Zero_Data`<br>`1` = `0xA5A5`<br>`2` = `0x1234`<br>`3` = `0dB_Sin` |
| `0xFA` | `bit3` | Debug 使能 | `1` = 使能<br>`0` = 关闭 |
