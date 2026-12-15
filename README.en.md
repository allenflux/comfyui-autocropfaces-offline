# AutoCropFaces

[简体中文](README.md) · English

## About

Detect and crop faces from photos, with controls for the starting face index and the area around each face.

**Features**

- Select faces by starting index and count
- Adjust crop scale, position and aspect ratio
- Cap the number of faces per image

<details>
<summary>Supported options for common parameters</summary>

- [Auto Crop Faces](#node-1) · `aspect_ratio`  
  `9:16` · `2:3` · `3:4` · `4:5` · `1:1` · `5:4` · `4:3` · `3:2` · `16:9`

</details>

<a name="catalog"></a>

[View parameters and wiring diagram](#ports)

## Examples

<details>
<summary>Crop faces from a group photo</summary>

1. Load a group photo.
2. Set the starting face index.
3. Adjust the crop scale.
4. Output the face crops.

Nodes · [Auto Crop Faces](#node-1)

![Crop faces from a group photo (Chinese diagram)](docs-cn/art/workflow.svg)

![Auto Crop Faces wiring diagram](docs-cn/art/node-001.svg)

</details>

<details>
<summary>Crop fallback for a scene without faces</summary>

A solid image tests the no-face fallback with a `1:1` crop and a limit of `1` face.

Example node · [Auto Crop Faces](#node-1)

![Crop fallback for a scene without faces](docs-cn/art/node-001.svg)

</details>

<details>
<summary>Detect and crop a face</summary>

![Detect and crop a face](images/workflow-AutoCropFaces-Simple.png)

</details>

<details>
<summary>Crop individual faces from a group photo</summary>

![Crop individual faces from a group photo](images/workflow-AutoCropFaces-with-Constrain.png)

</details>

## ComfyUI workflow

[Crop fallback for a scene without faces · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/012-autocrop-empty-scene.json)

The preview should measure `96 × 64` pixels.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-autocropfaces-offline@1.0.8 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Auto Crop Faces`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>Auto Crop Faces</summary>

Workflow ID `AutoCropFaces` · Menu `Faces`

![Auto Crop Faces · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `number_of_faces` | `INT` | 1 to 100 |
| Required | `scale_factor` | `FLOAT` | 0.5 to 10 |
| Required | `shift_factor` | `FLOAT` | 0 to 1 |
| Required | `start_index` | `INT` | Integer |
| Required | `max_faces_per_image` | `INT` | 1 to 1000 |
| Required | `aspect_ratio` | `COMBO` | Dropdown |
| Output 1 | `face` | `IMAGE` | Image batch |
| Output 2 | `CROP_DATA` | `CROP_DATA` | — |

</details>

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
