# AutoCropFaces

简体中文 · [English](README.en.md)

## 简介

自动定位图像中的人脸并裁出肖像区域。

**主要功能**

- 按起始索引和数量选择人脸
- 调整裁切范围、偏移和宽高比
- 限制每张图片的最大人脸数量

<details>
<summary>常用参数的可选值</summary>

- [Auto Crop Faces](#node-1) · `aspect_ratio`  
  `9:16` · `2:3` · `3:4` · `4:5` · `1:1` · `5:4` · `4:3` · `3:2` · `16:9`

</details>

<a name="catalog"></a>

[查看参数与接线图](#ports)

## 示例

<details>
<summary>从合照中裁出人脸</summary>

从合照中自动定位并裁出人脸。先选择起始人脸索引，再调整裁切比例，为后续修复或制作参考图保留适量的头发和背景。

相关节点　[Auto Crop Faces](#node-1)

![从合照中裁出人脸](docs-cn/art/workflow.svg)

![Auto Crop Faces 接线图](docs-cn/art/node-001.svg)

</details>

<details>
<summary>无人脸场景裁切</summary>

用无人脸的纯色图测试裁切回退逻辑，目标比例设为 `1:1`，最多选取 `1` 张脸。

示例节点　[Auto Crop Faces](#node-1)

![无人脸场景裁切](docs-cn/art/node-001.svg)

</details>

<details>
<summary>自动定位并裁剪人脸</summary>

![自动定位并裁剪人脸](images/workflow-AutoCropFaces-Simple.png)

</details>

<details>
<summary>从合照中分别裁出人像</summary>

![从合照中分别裁出人像](images/workflow-AutoCropFaces-with-Constrain.png)

</details>

## ComfyUI 工作流

[无人脸场景裁切 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/012-autocrop-empty-scene.json)

预览图尺寸应为 `96 × 64` 像素。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-autocropfaces-offline@1.0.8 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Auto Crop Faces`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>Auto Crop Faces</summary>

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

</details>

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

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
