# I2S 配置

## 简介

- 此页介绍 jy6166 的 I2S 接口配置，对应驱动中的 `jy6166_i2s_cfg` 接口配置中的必须配置项；
- 必须确保此配置正确后，芯片才能正常工作。

## 具体配置

| 配置项 | 对应到寄存器 | 功能 | 是否必须配置 |
|-------|------------|-----|------------|
| I2S 主从配置 | 寄存器 `0x10` 的 `bit2`，jy6166 的 I2S 作主时配为1，作从时配为0 | 配置 jy6166 I2S 接口的主从角色 | 是 |
| I2S 格式配置 | 寄存器 `0x13` 的 `bit[5, 4]`，I2S格式配为0，左对齐格式配为1，PCM-A格式配为2，PCM-B格式配为3 | 配置 jy6166 I2S 接口的通信格式 | 是 |
| I2S 数据宽度 | 寄存器 `0x13` 的 `bit[3, 2]`，16bit 配为0，20bit配为1，24bit配为2，32bit配为3 | 配置 jy6166 I2S 接口的通信数据宽度 | 是 |
| I2S BCLK极性 | 寄存器 `0x13` 的 `bit7`，Normal配为0，Invert配为1 | 配置 jy6166 I2S 接口的 BCLK 极性 | 是 |
| I2S LRCK极性 | 寄存器 `0x13` 的 `bit6`，Normal配为0，Invert配为1 | 配置 jy6166 I2S 接口的 LRCK 极性 | 是 |

以上部分参数具体含义:

- **I2S 数据宽度**：单芯片使用时，此参数代表 I2S 总线上实际发送的数据宽度，与 slot 宽度无关，但必须确保 slot 宽度大于等于此处的发送数据宽度；多芯片使用时，此参数代表 I2S 总线上实际发送的数据宽度以及 slot 宽度，即此时发送的数据宽度与 slot 宽度相等，此参数必须按 slot 宽度配置；
- **I2S BCLK极性**: Normal时数据默认在 BCLK 下降沿发送，上升沿采样；极性反转后则变成数据在 BCLK 上升沿发送，下降沿采样；
- **I2S LRCK极性**：以 I2S 格式为例，Normal时默认 LRCK 低电平时为左声道，高电平为右声道；极性反转后则变成 LRCK 高电平时为左声道，低电平为右声道；DSP/PCM 格式也类似，默认同步脉冲为高电平，极性反转后则变成同步脉冲为低电平；

### 多颗芯片额外配置

多颗芯片是指两颗及以上codec芯片连接在同一套I2S接口上共用LRCK/BCLK/SDIN/SDOUT，包括多颗jy6166或者单颗jy6166与其他codec芯片组合。*jy6166支持最多8颗芯片一起使用，即同一套I2S接口上最多支持同时挂载8颗jy6166。*

| 配置项 | 对应到寄存器 | 功能 | 是否必须配置 |
|-------|------------|-----|------------|
| I2S Tx Slot 个数 | 寄存器 `0x14` 的 `bit[2, 0]`，每颗芯片均配置为相同的Slot个数，其中此处Slot个数即芯片个数 | 使用多颗芯片时，根据芯片个数来配置每颗芯片的I2S Tx Slot 个数以让每颗芯片I2S接口均知道总Slot个数 | 使用多颗芯片时必须配置 |
| I2S Tx Slot Index | 寄存器 `0x15` 的 `bit[2, 0]`，其中第1颗芯片配为0，第2颗芯片配为1...第8颗芯片配为7 | 使用多颗芯片时，分别配置每颗芯片的Tx Slot Index以让每颗芯片分别在不同的Slot Index上发送数据 | 使用多颗芯片时必须配置 |
| I2S Tx 空闲状态 | 寄存器 `0x13` 的 `bit[1, 0]`， 每颗芯片均配置为3(即此2bit均配为1) | 使用多颗芯片时，让每颗芯片在发送完自己的数据后把自己的SDOUT切换到高阻态，从而不影响其他芯片分时复用SDOUT进行数据发送 | 使用多颗芯片必须配置 |
| I2S Tx Speed |  寄存器 `0x14` 的 `bit3`，正常标准格式(包括TDM)配为0，多倍速配为1，每颗芯片均配置为相同的值 | 使用多颗芯片时，配置 I2S Tx Speed的模式，此项配置详细介绍请参考下面的 [Multi-speed模式简介](#multi-speed)章节 | 使用多颗芯片必须配置 |

<a id="multi-speed"></a>
## Multi-speed模式简介

jy6166 I2S支持Normal模式和multi-speed模式，Normal模式即标准的2ch模式和分时复用TDM模式，而所谓的multi-speed模式即把 I2S 多通道的 TDM格式转换为标准的 2 通道格式来进行数据传送，此转换通过倍频 LRCK 来实现，如16ch 16K录音，则转换为2ch 128K（16K * 16/2）录音。

此模式一般用在主控 AP 端不支持 TDM 格式传输，只支持标准的 2 通道传输的应用上。使能此模式传输时 jy6166 I2S 模块发送的前面2个通道数据（其他通道数据不进行通道编号，数据正常发送）会占用有效采样位数的低 4bit （word length为32bit时占用的是整个32bit数据的bit7~4）来进行通道编号传输，
以保证上层应用可以识别具体哪个通道编号的数据与实际的硬件 MIC 对应。通道编号为A和B，上层通过识别此通道编号来判断一帧数据的开始，以保证所有通道数据的录音同步性。

jy6166 I2S 模块 multi-speed 模式使用注意事项如下：

- 使用 multi-speed 模式时前面2个通道的数据会占用有效采样位数的低 4bit 来进行通道编号，故有效采样位数会减 4，如 16bit 录音，则真正有效的采样位数只有 12bit，若需要 16bit 有效，则需要配置word length为 20bit或以上;

- 上层调用录音时，需要按照 jy6166 转换之后的通信格式，也即可主控端真正接收到的 I2S 通信格式来配置，如 16K 16ch 32bit 录音，则 multi-speed 模式转换后为 128K 2ch 32bit 录音，那么正常的 LRCK 和 BCLK 应该为 128K 和 128K*2*32=8.192M；录上来的 PCM 数据用软件如 AU 打开时应该选择实际的 16K 16ch 32bit 来打开;

## 驱动配置示例

```c
// JY6166 I2S Config
JY6166_I2SCfgTypeDef i2s_cfg;
memset((void *)&i2s_cfg, 0x0, sizeof(i2s_cfg));

i2s_cfg.bclk_invert = false;					// BCLK极性： 不反转
i2s_cfg.lrck_invert = false;					// LRCK极性： 不反转
i2s_cfg.fmt = JY6166_I2S_FMT_I2S;				// I2S 格式配置： I2S
i2s_cfg.role = JY6166_I2S_ROLE_SLAVE;			// I2S 主从配置： Slave
i2s_cfg.word_len = JY6166_I2S_WORD_LEN_16bit;	// I2S 数据宽度： 16bit
jy6166_i2s_cfg(JY6166_I2C_ADDR, &i2s_cfg);

// 多颗芯片额外配置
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
jy6166_multichips_i2s_ext_cfg(jy6166_i2c_addrs, 
	JY6166_ARRAY_SIZE(jy6166_i2c_addrs), JY6166_I2S_TX_SPEED_MODE_NORMAL);
```
