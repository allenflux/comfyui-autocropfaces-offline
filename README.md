<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="AutoCropFaces · 从多人合照中自动裁出人脸特写"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/012-autocrop-empty-scene.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

自动定位图像中的人脸并裁出肖像区域。适合在面部修复或制作参考图前先去掉多余背景，减少逐张手工取景。

## 使用示例

![载入多人合照 → 设定起始人脸索引 → 调整裁切比例 → 输出人脸特写](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.0.8**　·　**1** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-autocropfaces-offline@1.0.8 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **Auto Crop Faces**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Auto Crop Faces](#node-1) | `AutoCropFaces` | 7 / 0 | `IMAGE` · `CROP_DATA` |

<a name="node-1"></a>

### Auto Crop Faces

工作流标识 `AutoCropFaces`　·　菜单 `Faces`

![Auto Crop Faces · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `number_of_faces` | `INT` | 1 ～ 100 |
| 必填 | `scale_factor` | `FLOAT` | 0.5 ～ 10 |
| 必填 | `shift_factor` | `FLOAT` | 0 ～ 1 |
| 必填 | `start_index` | `INT` | 整数 |
| 必填 | `max_faces_per_image` | `INT` | 1 ～ 1000 |
| 必填 | `aspect_ratio` | `COMBO` | 下拉选项 |
| 输出 1 | `face` | `IMAGE` | 图像批次 |
| 输出 2 | `CROP_DATA` | `CROP_DATA` | — |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-autocropfaces-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-AutoCropFaces](https://github.com/liusida/ComfyUI-AutoCropFaces) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`2` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
