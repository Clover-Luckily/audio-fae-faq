# hw_params 调用失败

## 前置条件

声卡驱动已加载成功，使用 tinyalsa 等工具测试录音时，日志打印 `hw_params` 调用失败，log 内容包含如下打印：

```c
jy6166 don't support slot width[0].
```

!!! note "联系我们"
    若经过此页分析排查后问题仍未能解决，请联系我们获取专业技术支持，联系方式见 [本平台首页](../../index.md) 底部。

---

## 原因分析

从上面的 log 可以看出，出错原因是：**jy6166 不支持 `slot_width` 值为 `0`**。

jy6166 ALSA 驱动中的 `slot` 个数和 `slot_width` 需要在 **machine 层驱动** 中调用 `set_tdm_slot` 接口来配置；若不配置，默认值为 `0`，即上面 log 打印出来的错误。

| 项目 | 说明 |
| :--- | :--- |
| 出错参数 | `slot_width = 0` |
| 根因 | machine 层未调用 `set_tdm_slot`，`slot` / `slot_width` 保持默认值 `0` |
| 修复方向 | 在 machine 层调用 `set_tdm_slot` 显式配置 `slots` 和 `slot_width` |

---

## 解决方法

### 方法一：在 machine 层调用 `set_tdm_slot`（推荐）

!!! tip "推荐使用"
    此方法通用，推荐优先使用。

在 **machine 层驱动** 中调用 `set_tdm_slot` 接口进行配置即可，参考代码如下：

```c
for_each_rtd_codec_dais(rtd, i, codec_dai) {
	if (codec_dai->driver->ops && codec_dai->driver->ops->set_tdm_slot) {
		ret = snd_soc_dai_set_tdm_slot(codec_dai, 0, 0, dais->slots,
						dais->slot_width);
		if (ret) {
			SND_LOG_ERR("codec dai set tdm slot failed\n");
			return ret;
		}
	}
}
```

**关键点**：通过 `dais->slots` 和 `dais->slot_width` 传入实际配置值，避免 `slot_width` 为 `0`。

---

### 方法二：在 `jy6166_hw_params` 中手动调用（不推荐）

!!! warning "不通用，不推荐"
    此方法参数被固定，不通用，仅在确实不想改 machine 层驱动时使用。

如果确实不想在 machine 层驱动中调用 `set_tdm_slot` 接口，也可以直接在 `jy6166_hw_params` 开头最前面手动调用 `jy6166_set_dai_tdm_slot` 来配置，缺点是参数被固定、不通用。参考代码如下：

```c
static int jy6166_hw_params(struct snd_pcm_substream *substream,
                            struct snd_pcm_hw_params *params,
                            struct snd_soc_dai *dai)
{
    struct snd_soc_component *component = dai->component;
    struct jy6166_priv *jy6166 = snd_soc_component_get_drvdata(component);
    struct jy6166_data *pdata = &jy6166->pdata;
    struct regmap *regmap = jy6166->regmap;
    JY6166_I2S_WordLenETypeDef word_len;
    JY6166_SysclkCfgTypeDef sysclk_cfg;
    unsigned int channels;

    static int jy6166_set_dai_tdm_slot(struct snd_soc_dai *dai,
                                       unsigned int tx_mask, unsigned int rx_mask,
                                       int slots, int slot_width);

    // slot 个数配为 2，slot width 配为 32（根据实际情况配置），其他参数 jy6166 未使用，直接配为 0 即可
    jy6166_set_dai_tdm_slot(dai, 0, 0, 2, 32);

    // set channels
    channels = params_channels(params);
	......
```

**关键点**：`jy6166_set_dai_tdm_slot(dai, 0, 0, 2, 32)` 中 `2` 为 slot 个数、`32` 为 slot width，需根据实际业务场景修改，不能照搬。
