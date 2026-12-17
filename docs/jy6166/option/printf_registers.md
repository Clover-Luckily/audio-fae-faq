# 打印寄存器配置接口

## 简介

本页介绍 jy6166 打印寄存器配置接口 `jy6166_all_regs_read` / `jy6166_multichips_all_regs_read` 的使用方法及注意事项。

| 接口 | 用途 |
| :--- | :--- |
| `jy6166_all_regs_read` | 打印单颗 jy6166 芯片的寄存器配置 |
| `jy6166_multichips_all_regs_read` | 打印多颗 jy6166 芯片的寄存器配置 |

## 关键参数说明

**`print_all`**：控制打印范围。

| 取值 | 行为 | 适用场景 |
| :---: | :--- | :--- |
| `true` | 打印 jy6166 的 **所有** 寄存器配置值 | 需要完整寄存器快照、与默认值逐项比对 |
| `false` | **只打印** 被改动过的非默认值寄存器 | 日常调试，一眼看出配置了哪些寄存器 |

!!! tip "调试建议"
    实际调试中一般配为 `false`，输出更精简，方便一眼看出到底配置了哪些寄存器。

## 使用注意事项

!!! warning "调用时机"
    通过打印寄存器排查问题时，请务必在 **所有需要配置的接口都调用完成之后**，再调用此接口打印最终的寄存器配置；提前打印只能看到中间状态造成误判。

一般在下列接口全部调用完成后，再调用打印接口：

```text
jy6166_init → jy6166_i2s_cfg → jy6166_sysclk_cfg
            → 其他可选配置（音量增益、 PDMOUT/PDMIN等）
            → jy6166_record_start
            → jy6166_all_regs_read(...)   ← 最后打印
```

## 打印输出示例

打印输出示例如下所示，每行打印一个寄存器配置：**方括号内为寄存器地址，冒号后为对应的寄存器值**。

```c
[0x01]: 0x2d
[0x0a]: 0x01
......
```

逐行含义：

| 寄存器地址 | 配置值 |
| :--- | :--- |
| `0x01` | `0x2d` |
| `0x0a` | `0x01` |

## 使用示例

```c
// 单颗芯片打印
jy6166_all_regs_read(JY6166_I2C_ADDR, false);  // false: 只打印被改动过的非默认值的寄存器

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

// 多颗芯片打印
jy6166_multichips_all_regs_read(jy6166_i2c_addrs, JY6166_ARRAY_SIZE(jy6166_i2c_addrs), false);
```
