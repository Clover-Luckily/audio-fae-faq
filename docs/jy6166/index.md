# JY6166 音频调试 FAQ

> 快速定位 JY6166 在**录音 / ALSA 驱动**中的常见问题。  
> 若您遇到的问题仍未能解决，请联系我们获取专业技术支持，联系方式见 [本平台首页](../index.md) 底部。

---

## 🔥 高频问题

<div class="grid cards" markdown>

-   :material-cog:{ .lg .middle } **系统时钟配置错误**

    ---
	
    芯片不工作、采样率不对、录音0数据
    [:octicons-arrow-right-24: 去看系统时钟配置](base/sysclk_cfg.md)

-   :material-microphone:{ .lg .middle } **录音有杂音**

    ---
	
    录音数据异常、持续杂音
    [:octicons-arrow-right-24: 解决录音杂音](record/noise.md)

</div>

## 📚 按模块浏览

### ⚙️ 基础配置

| 文档 | 解决什么问题 |
|------|-------------|
| [通用配置](base/common_cfg.md) | 模块时钟使能、ALDO使能、MICBIAS使能等 |
| [I2S 配置](base/i2s_cfg.md) | 主从模式、位宽、格式（I2S/左对齐/PCM-A/PCM-B） |
| [PDMOUT 配置](base/pdmout_cfg.md) | PDMOUT 输出接口设置 |
| [系统时钟配置](base/sysclk_cfg.md) | 系统时钟源选择、PLL 设置 |
| [录音基础配置](base/record_base_cfg.md) | I2S Tx使能、ADC数字和模拟使能 |

!!! warning
    此处的5项基础配置，I2S配置和PDMOUT配置根据实际所使用的输出接口二选一，其他3项加上二选一的一项共4项是必须均配置正确后芯片才能正常工作，所以无论您在调试过程中遇到什么问题，第一步是先确认此处的4项是否均配置正确，确认均配置正确后再根据具体遇到的问题继续往下排查！！！

### 💡 可选配置

| 文档 | 解决什么问题 |
|------|-------------|
| [PDMIN 配置](option/pdmin_cfg.md) | PDMIN 接口配置 |
| [Debug 配置](option/debug_cfg.md) | Debug 内部数据配置 |

### 🎙️ 录音问题

| 文档 | 解决什么问题 |
|------|-------------|
| [录音杂音](record/noise.md) | 录音有数据但声音异常、有杂音等 |
| [录音开始稳定过程](record/start_stable_process.md) | 录音开始存在一小段缓慢建立稳定过程，后续录音正常 |

### 🐧 ALSA 驱动问题

| 文档 | 解决什么问题 |
|------|-------------|
| [hw_params 调用失败](alsa/hw_params_fail.md) | 使用tinyalsa等工具测试录音但日志打印 hw_params 调用失败 |

---

## 🔗 相关

- [JY6311 FAQ](../jy6311/index.md)