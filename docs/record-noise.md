# JY6166 Driver

## 目录结构

```
.
├── documentation   # jy6166 驱动使用说明及相关帮助文档
├── driver          # jy6166 驱动源代码
├── example         # jy6166 驱动使用示例代码
└── readme.md       # 本readme文档
```

## 适用平台

- Bare metal
- RTOS

## 版本历史

- **Release V1.0 - 2025/12/1**
  - Initial release version.
- **Release V1.1 - 2026/3/13**
  - Update PLL params config, add 256K input freq support.
  - All registers and bit definition add JY6166 prefix.
  - Add ADC digital volume config function.
  - Add chip ID get macro.
  - Add different config examples.
