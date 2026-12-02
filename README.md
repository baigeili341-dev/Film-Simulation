# Film-Simulation（胶片模拟）v3.0.0 Windows 修改版

> 本仓库是基于 [trouble123456/Film-Simulation v3.0.0](https://github.com/trouble123456/Film-Simulation/releases/tag/v3.0.0) 的 Windows 引擎修改版（修改日期：2026-12-02，引擎版本标识：`0.1.0+libraw.202611+vram1`）。  
> 上游原版说明文档保留于 [README.zh-CN.md](README.zh-CN.md) 与 [README.upstream-en.md](README.upstream-en.md)。

## 本次更新内容（相对官方 v3.0.0）

本次仅修改并重编译原生 C++/Vulkan 后端引擎 `filmlab-host.exe`（前端桌面界面与 51 个 Vulkan `.spv` 着色器保持原版一致，未引入额外外部 DLL 依赖），完整源码改动见 [patches/vram1.patch](patches/vram1.patch)：

### 1. 修复尼康「高效率 / 高效率★」NEF 解码失败
- 将静态链接的 **LibRaw** 由 `0.22.2` 升级为 **`0.23.0`（202611 快照，修订 `4ebe3c7`）**，并保持静态 OpenMP 多线程解码支持。
- 移除 `engine/src/io/raw_decoder.cpp` 中按解码函数名拦截 `nikon_he_load_raw` 的旧限制，使尼康 Z5 II 等机型的「高效率 / 高效率★」NEF 可直接解码并正常调用 Vulkan 独立显卡完成胶片预览与全分辨率导出。

### 2. 优化高像素导出显存预算，大幅提升 8 GB 独显原尺寸导出上限
- **原版问题**：官方 v3.0.0 在普通全尺寸导出（`export_frame`）前套用静态保守公式（固定以最大 `DEVICE_LOCAL` 显存堆的 50% 为上限，按 `168 B/像素` 估算），导致 8 GB 独显在无片边时仅 **24.83 MP** 就会静默降尺寸（33—60 MP 的 3:2 照片全被缩为 `6,102×4,068`），24.5 MP 照片开启 135 片边也会被削减源分辨率。
- **本次改动**：
  - 在 `engine/src/gpu/gpu.hpp`、`engine/src/gpu/vulkan_gpu.cpp` 中接入 **`VK_EXT_memory_budget`**，实时查询当前独立显卡设备本地堆的 `heapBudget` 与 `heapUsage`（若旧驱动/设备不支持则自动安全回退至 Vulkan 1.0 与静态 50% 预算）。
  - 在 `engine/src/pipeline/engine.cpp` 全尺寸导出估算前，先清理可重建的预览级缓存与闲置 Vulkan 缓冲池（`trim_pool(0)`），再按实际可用显存采样预算（默认取剩余预算的 80% 与扣除至多 512 MiB 保留量二者的较小值）。
  - 将峰值估算替换为按光晕、颗粒、片边画布、RGBA16 打包缓冲及原尺寸缩小预滤波峰值建模的分阶段估算，二分求解最大安全渲染边长，避免 OOM 与严重溢出至系统共享显存。
  - 新增两个可选环境变量供调试或高级覆盖（日常使用无需配置）：
    - `SPEKTRAFILM_EXPORT_VRAM_FRACTION`：覆盖可用显存预算系数（有效范围 `0.50`—`0.95`）。
    - `SPEKTRAFILM_EXPORT_NO_DOWNSCALE=1`：跳过显存预算缩图，强制尝试原尺寸导出（存在 OOM 风险，日常不建议开启）。

---

## 真机实测对比（RTX 4060 Laptop 8 GB，现代 `export_frame`）

以下均在 Windows x64 + NVIDIA GeForce RTX 4060 Laptop GPU（Vulkan 显存堆 7.77 GiB）上实测，实际输出尺寸均经输出文件头复核：

| 测试样本与场景 | 官方 v3.0.0 行为 | **本修改版（`v3.0.0-mod1`）** | 进程专用显存峰值 | 整卡最低空闲 | 耗时 |
|---|---|---|---:|---:|---:|
| 尼康 Z5 II 高效率★ NEF（24.5 MP，无片边） | 解包报错 `decode_failed` | **正常解码，4,040×6,064 原尺寸导出** | 2,439 MiB | 4,422 MiB | 840 ms |
| 尼康 Z5 II 高效率★ NEF（24.5 MP，**开 135 片边**） | 源长边被削至 5,891（降尺寸） | **源长边完整 6,064**（画布 5,855×6,340） | 3,964 MiB | 2,898 MiB | 1,235 ms |
| 32.7 MP（`7,008×4,672`）JPEG / PNG / TIFF16 | 静默缩至 6,102×4,068 | **7,008×4,672（100% 原尺寸）** | 3,027 MiB | 3,829–3,844 MiB | 1.50–3.32 s |
| 45.4 MP（`8,256×5,504`）JPEG / PNG / TIFF16 | 静默缩至 6,102×4,068 | **8,256×5,504（100% 原尺寸）** | 4,190 MiB | 2,672–2,676 MiB | 1.87–4.47 s |
| 45.4 MP（先预览再导出 JPEG） | 静默缩至 6,102×4,068 | **8,256×5,504（100% 原尺寸）** | 4,518 MiB | 2,349 MiB | 1,378 ms |
| 45.4 MP（开 135 片边 JPEG） | 源长边 5,890 | 源长边 **6,418**（自动安全保护，6,710×6,197） | 4,439 MiB | 2,423 MiB | 2,046 ms |
| **60.2 MP（`9,504×6,336`）自动预算 JPEG** | 静默缩至 6,102×4,068 | **9,504×6,336（100% 原尺寸）** | 5,544 MiB | 1,319 MiB | 2,429 ms |
| 101.8 MP（`11,648×8,736`）自动预算 JPEG | 缩至 5,753×4,314 | **6,035×4,526**（自动安全保护，无 OOM） | 5,299 MiB | 1,564 MiB | 1,706 ms |

> 同步验证了 Intel UHD 核显（`--device 1`）的 `VK_EXT_memory_budget` 预览与原尺寸 JPEG 导出，运行稳定。

---

## 下载与使用

前往本仓库 **[Releases](https://github.com/baigeili341-dev/Film-Simulation/releases)** 页面下载：

1. **全新使用**：下载 `Film-Simulation-v3.0.0-mod1-Windows-x64.zip`，解压后直接运行 `胶片模拟 3.0.exe`。
2. **从官方 v3.0.0 原地升级**：退出软件，备份原安装目录下的 `filmlab-host.exe`，再将 Release 中的 `filmlab-host-v3.0.0-mod1-win64.exe` 重命名为 `filmlab-host.exe` 覆盖即可。
3. **校验文件完整性**：可对照 Release 中的 `SHA256SUMS.txt` 核验。

---

## 已知兼容性边界

- **GPU 渲染**：所有解码通过的 RAW 均在 CPU（LibRaw）完成解包与去马赛克后统一送入 Vulkan 独立显卡渲染；前端暂未改动，触发显存保护降尺寸时桌面界面无额外弹窗提示，可通过输出文件尺寸或 `--log-level debug` 日志核验。
- **RAW 编解码器边界**：沿用上游无外部可选解码库的 LibRaw 构建配置（`LibRaw::capabilities() == 0`），支持常规 Bayer RAW（Nikon NEF/NRW 含 Z5 II 高效率★、Canon CR2/CR3/C-RAW、Sony ARW 含无损压缩、Fujifilm RAF/X-Trans、Olympus ORF、Panasonic RW2、Pentax PEF、无压缩与无损 JPEG DNG 等）；暂不支持需要额外依赖的 Deflate DNG（缺 `USE_ZLIB`）、Lossy JPEG DNG（缺 `USE_JPEG`）、JPEG XL DNG（缺 `USE_DNGSDK`）、GoPro GPR 与 Sigma Foveon X3F。

---

## 从源码构建（Windows）

依赖：CMake、Ninja、MinGW-w64 GCC（支持 OpenMP）与 Vulkan 头文件（或配合 `-DSPEKTRALAB_PREBUILT_SPIRV_DIR` 复用官方 `.spv` 着色器）。

```powershell
# 1. 拉取并校验 LibRaw 0.23.0 (202611 快照)
powershell -ExecutionPolicy Bypass -File engine/setup-libraw.ps1

# 2. 按 engine/build-windows.ps1 或 CMake 配置编译 filmlab-host.exe
```

详见 [engine/WINDOWS.md](engine/WINDOWS.md) 与 [patches/vram1.patch](patches/vram1.patch)。

---

## 致谢与开源许可

本项目的完整上游链路如下：

- 胶片物理模型、28 款实测配置与放大 LUT：**Andrea Volpato** — [andreavolpato/spektrafilm](https://github.com/andreavolpato/spektrafilm)（**CC BY-SA 4.0**）
- 原生 C++/Metal 引擎与 macOS 应用：**JamesQiu2005** — [JamesQiu2005/SpektraLab](https://github.com/JamesQiu2005/SpektraLab)（**GPL-3.0-or-later**）
- Windows（Vulkan + Tauri）移植版 v3.0.0：**trouble123456** — [trouble123456/Film-Simulation](https://github.com/trouble123456/Film-Simulation)（**GPL-3.0-or-later**）

| 组件 | 许可证 |
|---|---|
| 应用本体与渲染引擎源码 | [GNU GPL-3.0-or-later](LICENSE) |
| 胶片/相纸配置与放大 LUT | [CC BY-SA 4.0](CC-BY-SA-4.0-profiles.txt) |

---

## English Summary

This repository is a Windows x64 engine fork/modification based on [trouble123456/Film-Simulation v3.0.0](https://github.com/trouble123456/Film-Simulation/releases/tag/v3.0.0) (`filmlab-host.exe` version `0.1.0+libraw.202611+vram1`, modified 2026-12-02):

1. **Nikon HE / HE★ RAW Fix**: Upgraded bundled static LibRaw from `0.22.2` to `0.23.0` (`Snapshot202611`, commit `4ebe3c7`) with OpenMP enabled, and removed the legacy `nikon_he_load_raw` rejection in `engine/src/io/raw_decoder.cpp`. Verified on Nikon Z5 II High Efficiency★ NEF files.
2. **Dynamic Vulkan VRAM Budget for High-MP Export**: Integrated `VK_EXT_memory_budget` live heap querying (`engine/src/gpu/vulkan_gpu.cpp`, safe fallback on unsupported drivers), pre-export preview-cache release (`engine/src/pipeline/engine.cpp`), and a staged memory peak model replacing the static `0.5 × VRAM` / `168 B/px` cap. On an 8 GB RTX 4060 Laptop GPU, full-resolution export without downscaling increased from **24.8 MP** to **60.2 MP** (no overscan), and 24.5 MP with 135 Film Edge overscan now preserves full native source resolution.
3. **Optional Env Overrides**: `SPEKTRAFILM_EXPORT_VRAM_FRACTION` (`0.50`–`0.95`) and `SPEKTRAFILM_EXPORT_NO_DOWNSCALE=1`.
4. **Downloads**: Grab the portable Windows x64 ZIP or drop-in `filmlab-host.exe` from [Releases](https://github.com/baigeili341-dev/Film-Simulation/releases). Full patch available in [patches/vram1.patch](patches/vram1.patch).