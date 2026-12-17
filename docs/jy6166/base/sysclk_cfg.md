# 系统时钟配置

## 简介

- 此页介绍 jy6166 的系统时钟配置，对应驱动中的 `jy6166_sysclk_cfg` / `jy6166_multichips_sysclk_cfg` 接口配置中的必须配置项；
- 必须确保此配置正确后，芯片才能正常工作。
- jy6166 的 BCLK 与 PDMCLK 都复用在同一个引脚 Pin 6 上，当默认使用 I2S 接口输出时，pin 6 引脚功能为BCLK；当使能 PDMOUT 输出时，pin 6 引脚功能为 PDM OUT 的时钟输入引脚，即本页所说的 PDMCLK。

## 具体配置

### SYSCLK配置

| 配置项 | 对应寄存器 | 配置值 | 功能 | 是否必须 |
|-------|------------|-----|-----|------------|
| SYSCLK 源 | 寄存器 `0x0A` 的 `bit[2, 1]` | MCLK配为0，BCLK/PDMCLK配为1，PLL配为2 (*选择PLL时还需要配置PLL模块，请参考下面 [PLL配置](#pll_cfg)章节*) | 配置系统时钟源 | 是 |
| SYSCLK 使能 | 寄存器 `0x0A` 的 `bit0` | 配为1 | 使能SYSCLK | 是 |
| ADC 采样率 | 寄存器 `0x0C` 的 `bit[2, 0]` | 参考datasheet根据实际录音采样率进行配置 | 配置ADC模块的录音采样率 | 是 |
| ADC 过采样OSR | 寄存器 `0x0D` 的 `bit[5, 4]`| 一般配置为1即64倍OSR | 配置ADC模块的过采样倍数 | 是 |
| ADC 模块时钟分频比 | 寄存器 `0x0D` 的 `bit[3, 0]` | 参考datasheet根据实际情况进行配置 | 配置ADC模块时钟的分频比，ADC模块时钟源为 SYSCLK | 是 |
| BCLK 时钟分频比 | 寄存器 `0x11` 的 `bit[3, 0]` | 参考datasheet根据实际情况进行配置 | I2S作主时，配置 BCLK 的时钟分频比，BCLK 的时钟源为 SYSCLK | jy6166的I2S作主时必须配置 |
| LRCL 时钟分频比 | 寄存器 `0x12` | 参考datasheet根据实际情况进行配置 | I2S作主时，配置 LRCK 的时钟分频比，LRCK 的时钟源为 BCLK | jy6166的I2S作主时必须配置 |

<a id="pll_cfg"></a>
### PLL配置

> *注：此处的 PLL 配置只有在 SYSCLK 源选择 PLL 时才需要配置！*

| 配置项 | 对应到寄存器 | 配置值 | 功能 | 是否必须 |
|-------|------------|-----|-----|------------|
| PLL 时钟源 | 寄存器 `0x0A` 的 `bit4` | MCLK配为0，BCLK/PDMCLK配为1 |配置 PLL 的输入时钟源 | 是 |
| PLL 电路使能 | 寄存器 `0x03` 的 `bit0` | 配为1 | 使能 PLL 电路 | 是 |
| PLL 时钟使能 | 寄存器 `0x0A` 的 `bit3` | 配为1 | 使能 PLL 时钟 | 是 |
| PLL 倍频参数N | 寄存器 `0x05` | 参考datasheet根据实际情况进行配置 | 配置 PLL 倍频参数N | 是 |
| PLL 倍频参数P | 寄存器 `0x04` 的 `bit[4, 0]` | 参考datasheet根据实际情况进行配置 | 配置 PLL 倍频参数P | 是 |
| PLL 倍频参数M | 寄存器 `0x06` 的 `bit[3, 0]` | 参考datasheet根据实际情况进行配置 | 配置 PLL 倍频参数M | 是 |

其中PLL倍频参数`N、P、M`请根据采样率系列(48K/44.1K)及输入的时钟源频率参考jy6166 Datasheet中关于PLL章节的两个系列配置表格进行查找配置(若查找不到请参考附近的频率点并根据计算公式进行计算配置或[联系我们](../../index.md)进行技术支持)；

> *为了让 PLL 工作在最做优状态，当 PLL 输入时钟源的频率为 256K 或者 6M 时，请把寄存器 `0x03` 的 `bit[2, 1]` 配为0，否则保留默认值1即可。*

## 系统时钟配置说明

jy6166 内部的时钟框图如下图所示，这里所说的系统时钟即图中的 **SYSCLK**：

![jy6166_clock_diagram](../img/jy6166_clock_diagram.png)

jy6166 正常工作需要提供一个外部时钟 `extclk`，这个时钟可以从 **MCLK** 或者 **BCLK/PDMCLK** 引脚输入，输入频率范围支持最小 256K、最大 24.576M。

jy6166 内部 ADC 模块工作需要的时钟频率 `ADC_DCLK` 与采样率及过采样率 OSR 相关：

```
ADC_DCLK = rec_smp_rate × OSR
```

其中采样率通过寄存器 `0x0C` 的 `bit[2, 0]` 进行配置，ADC 的过采样率 OSR 通过寄存器 `0x0D` 的 `bit[5, 4]` 进行配置(一般配置为64)。

SYSCLK 在给到 ADC 模块使用前还经过一个分频器（如上图的 2 个 div 小方框所示），此分频比的计算公式为：

```
ADC_DIV = SYSCLK / ADC_DCLK
```

- ADC 的分频比通过寄存器 `0x0D` 的 `bit[3, 0]` 进行配置；

> *需要注意的是，此处 ADC 分频比寄存器的可配置选项只有 [1, 2, 3, 4, 6, 8, 12, 16, 24]，因此上面公式计算出来的分频比必须是此处罗列出来的寄存器支持的配置并且必须刚好是整除的才可以，否则均必须使用 PLL 来倍频出精确的时钟来使用。*

外部供过来的 `extclk` 如果刚好是 `ADC_DCLK` 的整数倍，并且倍数为 [1, 2, 3, 4, 6, 8, 12, 16, 24] 其中的一个，则会直接使用 `extclk` 分频下来给到 ADC 模块作为工作时钟使用，即把外部供过来的 MCLK 或者 BCLK/PDMCLK 作为 SYSCLK 源使用。
否则就需要使用 `extclk` 作为时钟源，通过 jy6166 内部的 PLL 倍频出一个满足的时钟频率（一般为 128 倍的 48K或44.1K）再给到 ADC 模块使用。

另外，由上图可看出，当jy6166的I2S作主时，SYSCLK系统时钟同样给到I2S模块作为BCLK的时钟源经过分频后得到BCLK，分频比通过寄存器 `0x11` 的 `bit[3, 0]` 来配置；然后BCLK又作为LRCK的时钟源经过分频后得到LRCK，分频比通过寄存器 `0x12` 来配置。
其中 LRCK = 采样率；BCLK = LRCK × 通道数 × Slot宽度。因此当寄存器 `0x10` 的 `bit2` 配为1(I2S作主)时，还需要配置此处的两个分频比寄存器 `0x11` 和 `0x12` 以得到想要的BCLK和LRCK。

## 系统时钟配置示例

**1. 使用 ADC 录音 48K 采样率音频，`extclk` 通过 MCLK 引脚供 12.288M 时钟（I2S作主）：**

假如我们选择 ADC 的 OSR 为常用的 64，即把寄存器 `0x0D` 的 `bit[5, 4]` 配为 1，此时 ADC 模块工作需要的时钟频率为：

```
ADC_DCLK = rec_smp_rate × OSR = 48K × 64 = 3.072M
extclk / ADC_DCLK = 12.288M / 3.072M = 4
```

即外部供过来的 `extclk` 刚好是 `ADC_DCLK` 的 4 倍，可以直接使用 `extclk` 作为 SYSCLK 进行 4 分频后给到 ADC 模块作为工作时钟使用，不需要使用 PLL。

另外，I2S作主，我们需要配置 BCLK 和 LRCK 的分频比以输出正确频率的 BCLK/LRCK 时钟。I2S Slot 宽度假如我们选择16，通道数为2，则 BCLK/LRCK 的时钟频率及其分频比分别为：

```
LRCK = 采样率 = 48K
BCLK = LRCK × 通道数 × Slot宽度 = 48K × 2 × 16 = 1.536M
BCLK_DIV = SYSCLK / BCLK = 12.288M / 1.536M = 8
LRCK_DIV = BCLK / LRCK = 通道数 × Slot宽度 = 2 × 16 = 32
```

根据以上分析，我们需要配置的寄存器如下：

| 配置项 | 对应寄存器 | 配置值 |
|-------|------------|-----|
| ADC 的采样率配为 48K | 寄存器 `0x0C` 的 `bit[2, 0]` | 配为 5 |
| ADC 的过采样率 OSR 配为 64 | 寄存器 `0x0D` 的 `bit[5, 4]` | 配为 1 |
| ADC 的 ADC_DIV 配为 4 | 寄存器 `0x0D` 的 `bit[3, 0]` | 配为 3 |
| SYSCLK 源选择 MCLK | 寄存器 `0x0A` 的 `bit[2, 1]` | 配为 0 |
| SYSCLK 使能 | 寄存器 `0x0A` 的 `bit0` | 配为 1 |
| BCLK 的分频比配置为8 | 寄存器 `0x11` 的 `bit[3, 0]` | 配为5 |
| LRCK 的分频比配置为32 | 寄存器 `0x12` | 配为31 |

对应驱动配置示例如下：

```c
JY6166_SysclkCfgTypeDef sysclk_cfg;
sysclk_cfg.extclk_freq = 12288000;						// 外部输入的 extclk 频率为12.288M
sysclk_cfg.extclk_src = JY6166_EXT_CLK_SRC_MCLK;		// extclk 从 MCLK 引脚输入
sysclk_cfg.rec_smp_rate = JY6166_USER_SR_48K;			// 录音采样率为 48K
sysclk_cfg.work_mode = JY6166_ADDA_WORK_MODE_NORMAL;	// 正常配置为默认 Normal 模式即可
sysclk_cfg.i2s_lrck_period = 32;						// I2S 作主，需配置此参数，即 LRCK_DIV，32

// 单颗芯片配置
jy6166_sysclk_cfg(JY6166_I2C_ADDR, &sysclk_cfg);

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
jy6166_multichips_sysclk_cfg(jy6166_i2c_addrs, JY6166_ARRAY_SIZE(jy6166_i2c_addrs), &sysclk_cfg);
```

**2. 使用 ADC 录音 16K 采样率音频， extclk 通过 BCLK 引脚供 512K 时钟（I2S作从）：**

假如我们选择 ADC 的 OSR 为常用的 64，寄存器 `0x0D` 的 `bit[5, 4]` 配为 1，此时 ADC 模块工作需要的时钟频率为：

```
ADC_DCLK = rec_smp_rate × OSR = 16K × 64 = 1.024M
extclk / ADC_DCLK = 512K / 1.04M = 0.5
```

即外部供过来的 `extclk` 不满足 ADC 模块工作时钟要求(ADC_DIV为0.5非整数倍)，所以需要使用 PLL 进行倍频。

通过查看Datasheet中PLL配置48K系列表格可知，PLL的3个倍频参数`N、P、M`分别应该配置为`192、1、16`。PLL倍频出来的时钟频率为6.144M，此时钟作为SYSCLK源给到ADC模块进行使用。此时ADC_DIV为：

```
ADC_DIV = SYSCLK / ADC_DCLK = 6.144M / 1.024M = 6
```

根据以上分析，我们需要配置的寄存器如下：

| 配置项 | 对应寄存器 | 配置值 |
|-------|------------|-----|
| ADC 的采样率配为 16K | 寄存器 `0x0C` 的 `bit[2, 0]` | 配为 2 |
| ADC 的过采样率 OSR 配为 64 | 寄存器 `0x0D` 的 `bit[5, 4]` | 配为 1 |
| ADC 的 ADC_DIV 配为 6 | 寄存器 `0x0D` 的 `bit[3, 0]` | 配为 4 |
| PLL 时钟源选择BCLK/PDMCLK | 寄存器 `0x0A` 的 `bit4` | 配为1 |
| PLL 的倍频参数N配为192 | 寄存器 `0x05` | 配为191 |
| PLL 的倍频参数P配为1 | 寄存器 `0x04` | 配为0 |
| PLL 的倍频参数M配为16 | 寄存器 `0x06` | 配为8 |
| PLL 时钟使能 | 寄存器 `0x0A` 的 `bit3` | 配为1 |
| PLL 电路使能 | 寄存器 `0x03` 的 `bit0` | 配为1 |
| SYSCLK 源选择 PLL | 寄存器 `0x0A` 的 `bit[2, 1]` | 配为 2 |
| SYSCLK 使能 | 寄存器 `0x0A` 的 `bit0` | 配为 1 |

对应驱动配置示例如下：

```c
JY6166_SysclkCfgTypeDef sysclk_cfg;
sysclk_cfg.extclk_freq = 512000;						// 外部输入的 extclk 频率为512K
sysclk_cfg.extclk_src = JY6166_EXT_CLK_SRC_BCLK;		// extclk 从 BCLK 引脚输入
sysclk_cfg.rec_smp_rate = JY6166_USER_SR_16K;			// 录音采样率为 16K
sysclk_cfg.work_mode = JY6166_ADDA_WORK_MODE_NORMAL;	// 正常配置为默认 Normal 模式即可
sysclk_cfg.i2s_lrck_period = 0;							// I2S 作从，无需配置此参数，保留默认值 0

// 单颗芯片配置
jy6166_sysclk_cfg(JY6166_I2C_ADDR, &sysclk_cfg);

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
jy6166_multichips_sysclk_cfg(jy6166_i2c_addrs, JY6166_ARRAY_SIZE(jy6166_i2c_addrs), &sysclk_cfg);
```
