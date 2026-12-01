# rils-capi

> [!WARNING]
> Rils 与 `rils-capi` 当前仍处于早期实验阶段（`0.x`）。C ABI、Host Manifest 与 `.rilbc` 格式尚未冻结，不同版本之间可能存在破坏性变更，原生库、生成绑定与 C# facade 须成套更新。

`rils-capi` 是 [Rils](https://github.com/rils-lang/rils) 的宿主无关 C ABI 动态库与 `.NET Standard 2.1` C# facade（`Rils.CSharp`）独立仓库，面向稳定发布的 Rils 核心版本进行绑定维护。

- **当前对应 Rils 版本**：`v0.4.0`
- **当前 C ABI 版本**：`7`
- **当前 Host Manifest 版本**：`v5`（兼容读取 v1–v4）

## 目录结构

- `src/`：Rust `cdylib` 实现（panic 边界、线程绑定 generation 句柄、Host Contract/Manifest 桥接、字符串与值转换）
- `include/rils.h`：C ABI 头文件与绑定生成器输入
- `csharp/Rils.CSharp/`：宿主无关的 `.NET Standard 2.1` 托管封装与自动生成的 P/Invoke（`Generated/NativeMethods.g.cs`）
- `csharp/Rils.CSharp.SmokeTests/`：加载真实 `rils_capi.dll` 的端到端冒烟测试
- `tools/`：绑定生成、构建和 Unity drop-in 导出脚本

## 构建与验证（Windows x64）

```console
python tools/generate-csharp-bindings.py --check
cargo fmt --check
cargo test
cargo clippy --all-targets -- -D warnings
python tools/build-capi.py
dotnet run --project csharp/Rils.CSharp.SmokeTests --configuration Release
```

`python tools/build-capi.py` 会将产物输出至本地忽略目录 `dist/win-x64/`（`rils_capi.dll`、`Rils.CSharp.dll`）。

## 导出到 Unity 工程

```console
python tools/export-unity-package.py --output D:/Path/To/UnityProject/Assets/Rils.CSharp
```

## 文档

- C# 托管接口说明见 [`csharp/README.md`](csharp/README.md)
- Rils 语言与 Host Manifest 规范见 [rils-lang/rils](https://github.com/rils-lang/rils)
- Unity 集成包见 [rils-lang/RilsForUnity](https://github.com/rils-lang/RilsForUnity)
