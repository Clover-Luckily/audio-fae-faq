# I2S 配置

## 简介

- 此页介绍 **jy6166** 的 I2S 接口配置，对应驱动中的 `jy6166_i2s_cfg` / `jy6166_multichips_i2s_cfg` 接口配置中的必须配置项；
- 必须确保此配置正确后，芯片才能正常工作。

## 具体配置

| 配置项 | 对应寄存器 | 配置值 | 功能 | 是否必须 |
| :--- | :--- | :--- | :--- | :---: |
| I2S 主从配置 | 寄存器 `0x10` 的 `bit2` | `1` = 作主<br>`0` = 作从 | 配置 jy6166 I2S 接口的主从角色 | **是** |
| I2S 格式配置 | 寄存器 `0x13` 的 `bit[5:4]` | `0` = I2S<br>`1` = 左对齐<br>`2` = PCM-A<br>`3` = PCM-B | 配置 jy6166 I2S 接口的通信格式 | **是** |
| I2S 数据宽度 | 寄存器 `0x13` 的 `bit[3:2]` | `0` = 16 bit<br>`1` = 20 bit<br>`2` = 24 bit<br>`3` = 32 bit | 配置 jy6166 I2S 接口的通信数据宽度 | **是** |
| I2S BCLK 极性 | 寄存器 `0x13` 的 `bit7` | `0` = Normal<br>`1` = Invert | 配置 jy6166 I2S 接口的 BCLK 极性 | **是** |
| I2S LRCK 极性 | 寄存器 `0x13` 的 `bit6` | `0` = Normal<br>`1` = Invert | 配置 jy6166 I2S 接口的 LRCK 极性 | **是** |

### 部分参数具体含义

**I2S 数据宽度**（单颗 / 多颗语义不同，重点区分）

| 使用场景 | 此参数含义 | 约束 |
| :--- | :--- | :--- |
| **单颗** 芯片 | I2S 总线上实际 **发送数据宽度** | 与 slot 宽度无关，但必须确保 **slot 宽度 ≥ 此数据宽度** |
| **多颗** 芯片 | I2S 总线上实际 **发送数据宽度，同时即 slot 宽度** | 两者相等，此参数 **必须按 slot 宽度配置** |

**I2S BCLK 极性**
: Normal 时数据默认在 **BCLK 下降沿发送、上升沿采样**；极性反转后变为 **上升沿发送、下降沿采样**。

**I2S LRCK 极性**
: 以 I2S 格式为例，Normal 时默认 **LRCK 低电平 = 左声道，高电平 = 右声道**；极性反转后变为 **高电平 = 左声道，低电平 = 右声道**。DSP/PCM 格式同理，默认同步脉冲为高电平，极性反转后变为低电平。

!!! warning "主从两侧必须一致"
    格式、数据宽度、BCLK/LRCK 极性这几项，jy6166 与主控端 **必须逐项一致**。不一致的典型症状：录回常量数据出现左移 / 右移 1 bit（如 `0x1234` 变 `0x2468` / `0x091A`）。

## 多颗芯片额外配置

**多颗芯片** 指两颗及以上 codec 连接在同一套 I2S 接口上，共用 `LRCK / BCLK / SDIN / SDOUT`，包括多颗 jy6166，或单颗 jy6166 与其他 codec 组合。

!!! note "数量上限"
    jy6166 支持最多 **8 颗** 芯片一起使用，即同一套 I2S 接口上最多同时挂载 8 颗 jy6166。

| 配置项 | 对应寄存器 | 配置值 | 功能 | 是否必须配置 |
| :--- | :--- | :--- | :--- | :---: |
| I2S Tx Slot 个数 | 寄存器 `0x14` 的 `bit[2:0]` | 每颗芯片配为 **相同值**，Slot 个数 = 芯片个数 | 让每颗芯片都知道总 Slot 个数 | 使用多颗芯片时必须 |
| I2S Tx Slot Index | 寄存器 `0x15` 的 `bit[2:0]` | 第 1 颗 = `0`，第 2 颗 = `1` …… 第 8 颗 = `7` | 让每颗芯片在各自 Slot Index 上发送数据 | 使用多颗芯片时必须 |
| I2S Tx 空闲状态 | 寄存器 `0x13` 的 `bit[1:0]` | 每颗芯片均配为 `3`（2 bit 均配为 `1`） | 每颗芯片发完自己的数据后把 SDOUT 切到 **高阻态**，不影响其他芯片分时复用 SDOUT | 使用多颗芯片时必须 |
| I2S Tx Speed | 寄存器 `0x14` 的 `bit3` | `0` = 正常标准格式（含 TDM）<br>`1` = 多倍速<br>每颗芯片配为 **相同值** | 配置 I2S Tx Speed 模式，详见下方 [Multi-speed 模式简介](#multi-speed) | 使用多颗芯片时必须 |

**速记:** Slot 个数（共几路，全芯片一致） → Slot Index（我占哪路，逐颗不同） → 空闲高阻（不抢 SDOUT） → Tx Speed（倍速与否，全芯片一致）。

<a id="multi-speed"></a>

## Multi-speed 模式简介

jy6166 I2S 支持 **Normal 模式** 和 **multi-speed 模式**：

| 模式 | 说明 |
| :--- | :--- |
| Normal | 标准的 2ch 模式，以及分时复用 TDM 模式 |
| multi-speed | 把 I2S 多通道 TDM 格式转换为标准 2 通道格式传送，通过 **倍频 LRCK** 实现 |

**转换示例**：16ch 16K 录音 → 转换为 2ch 128K 录音（16K × 16 / 2）。

**适用场景**：主控 AP 端不支持 TDM 格式传输、只支持标准 2 通道传输的应用。

**通道编号机制**：使能此模式时，jy6166 I2S 模块发送的前 **2 个通道** 数据会占用有效采样位数的 **低 4 bit**（word length 为 32 bit 时占用整个 32 bit 数据的 `bit[7:4]`）来传输通道编号，其余通道不做通道编号、数据正常发送。通道编号为 **A** 和 **B**，上层通过识别此通道编号判断一帧数据的开始，以保证所有通道数据的录音同步性。

### 使用注意事项

**有效采样位数减 4**
: 前 2 个通道的低 4 bit 被用于通道编号，故有效采样位数减 4。例如配 16 bit 录音，实际有效采样只有 **12 bit**；若需要 16 bit 有效，需把 word length 配为 **20 bit 或以上**。

**上层按转换后的格式配置**
: 录音调用时，主控端需按 jy6166 转换后的 I2S 通信格式配置 LRCK / BCLK。例如 16K 16ch 32bit 录音，转换后为 **128K 2ch 32bit**，则 LRCK = 128K、BCLK = 128K × 2 × 32 = **8.192M**；而录上来的 PCM 数据用软件（如 AU）打开时，仍应选择 **实际的 16K 16ch 32bit**。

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

// 单颗芯片配置
jy6166_i2s_cfg(JY6166_I2C_ADDR, &i2s_cfg);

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
jy6166_multichips_i2s_cfg(jy6166_i2c_addrs, JY6166_ARRAY_SIZE(jy6166_i2c_addrs), &i2s_cfg);

// 多颗芯片额外配置
jy6166_multichips_i2s_ext_cfg(jy6166_i2c_addrs, JY6166_ARRAY_SIZE(jy6166_i2c_addrs), JY6166_I2S_TX_SPEED_MODE_NORMAL);
```
