# JY6311 音频调试 FAQ

> 快速定位 JY6311 在**播放 / 录音 / ALSA 驱动**中的常见问题。  
> 若您遇到的问题仍未能解决，请[联系我们](../index.md)获取专业技术支持。

---

## 🔥 高频问题

<div class="grid cards" markdown>

-   :material-cog:{ .lg .middle } **系统时钟配置错误**

    ---
	
    芯片不工作、采样率不对、播放内部debug 1K信号无声、录音0数据
    [:octicons-arrow-right-24: 去看系统时钟配置](base/sysclk_cfg.md)

-   :material-volume-off:{ .lg .middle } **播放无声**

    ---
	
     寄存器配置正常且I2S 有数据但喇叭没声音
    [:octicons-arrow-right-24: 排查播放无声](play/no_sound.md)

-   :material-microphone:{ .lg .middle } **录音有杂音**

    ---
	
    录音数据异常、持续杂音
    [:octicons-arrow-right-24: 解决录音杂音](record/noise.md)

</div>

## 📚 按模块浏览

<a id="base_cfg"></a>
### ⚙️ 基础配置

| 文档 | 解决什么问题 |
|------|-------------|
| [通用配置](base/common_cfg.md) | 模块时钟使能、ALDO使能、MICBIAS使能等 |
| [I2S 配置](base/i2s_cfg.md) | 主从模式、位宽、格式（I2S/左对齐/PCM-A/PCM-B） |
| [系统时钟配置](base/sysclk_cfg.md) | 系统时钟源选择、PLL 设置 |
| [播放基础配置](base/play_base_cfg.md) | I2S Rx使能、DAC数字和模拟使能 |
| [录音基础配置](base/record_base_cfg.md) | I2S Tx使能、ADC数字和模拟使能 |

!!! warning
    - 此处的5项基础配置，其中前面3项(通用/I2S/系统时钟)是必须均配置正确后芯片才能正常工作，所以无论您在调试过程中遇到什么问题，第一步是先确认此处的3项是否均配置正确，确认均配置正确后再根据具体遇到的问题继续往下排查！！！
	- 若只使用播放功能，必须在前面3项基础上，再确保播放基础配置正确后再往下排查！！！
	- 若只使用录音功能，必须在前面3项基础上，再确保录音基础配置正确后再往下排查！！！
	- 若同时使用播放和录音功能，必须在前面3项基础上，再确保播放和录音基础配置均正确后再往下排查！！！

### 💡 可选配置

| 文档 | 解决什么问题 |
|------|-------------|
| [播放音量配置](option/play_vol_cfg.md) | 播放音量配置 |
| [录音音量配置](option/record_vol_cfg.md) | 录音音量配置 |
| [播放EQ/DRC配置](option/play_eq_drc_cfg.md) | 播放EQ/DRC配置 |
| [录音EQ/DRC配置](option/record_eq_drc_cfg.md) | 录音EQ/DRC配置 |
| [PDMIN 配置](option/pdmin_cfg.md) | PDMIN 接口配置 |
| [Debug 配置](option/debug_cfg.md) | Debug 内部数据配置 |
| [打印寄存器配置](option/printf_registers.md) | 打印寄存器配置 |
| [Loopback 配置](option/loopback_cfg.md) | Loopback配置 |
| [Chip_ID 读取](option/chip_id.md) | 读取 jy6311 的芯片ID |
| [休眠配置](option/sleep.md) | 休眠配置 |

<a id="stop_cfg"></a>
### ⏹️ 停止配置

| 文档 | 解决什么问题 |
|------|-------------|
| [停止播放配置](stop/play_stop_cfg.md) | 停止播放配置 |
| [停止录音配置](stop/record_stop_cfg.md) | 停止录音配置 |
| [通用反向配置](stop/common_deinit_cfg.md) | 通用反向配置 |

### ▶️ 播放问题

| 文档 | 解决什么问题 |
|------|-------------|
| [播放无声](play/no_sound.md) | 寄存器配置正常且I2S 有数据但喇叭没声音 |
| [短促音频播放无声](play/briefness_no_sound.md) | 播放一些短促的音频如按键音没有声音 |

### 🎙️ 录音问题

| 文档 | 解决什么问题 |
|------|-------------|
| [录音杂音](record/noise.md) | 录音有数据但声音异常、有杂音等 |
| [录音开始稳定过程](record/start_stable_process.md) | 录音开始存在一小段缓慢建立稳定过程，后续录音正常 |

### 📋 产品方案
| 文档 | 解决什么问题 |
|------|-------------|
| [对讲机方案调试指南](product/interphone.md) | 对讲机方案音频通路增益及噪声抑制配置 |

### 🐧 ALSA 驱动问题

| 文档 | 解决什么问题 |
|------|-------------|
| [hw_params 调用失败](alsa/hw_params_fail.md) | 使用tinyalsa等工具测试播放录音但日志打印 hw_params 调用失败 |

---

## 🔗 相关

- [JY6166 FAQ](../jy6166/index.md)