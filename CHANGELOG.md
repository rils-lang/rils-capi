# Changelog

## Unreleased

- 从 `rils-lang/rils` 主仓库拆分为独立仓库维护，基线对齐 Rils `v0.4.0`（C ABI v7 / Host Manifest v5）。

## 0.4.0

- C ABI v7：支持 `RilsHostTypeV2`/`V3`、16B `InlineValue`、宿主 enum 与 `[Flags]`/`BitFlags`、拥有型 UTF-8 `RILS_VALUE_STRING` 句柄、输出回调、宿主值格式化回调及一键授权标准库宿主能力。
- 提供 `.NET Standard 2.1` `Rils.CSharp` facade、自动化 C# P/Invoke 生成器、真实 DLL 冒烟测试及 Unity drop-in 导出脚本。
