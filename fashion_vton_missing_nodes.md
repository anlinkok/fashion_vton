# Fashion VTON workflow notes

Generated for local ComfyUI at `D:\ComfyUI`.

## Files

- `fashion_01_single_image_tryon_fashn.json`: single image virtual try-on.
- `fashion_02_tryon_to_motion_mimicmotion.json`: try-on image, then imitate motion from a reference video.
- `fashion_03_video_pose_mask_preprocess_installed.json`: installed-node preprocessing/debug workflow for pose and SAM2 masks.

## Installed custom nodes

Installed into `D:\ComfyUI\custom_nodes`:

- `ComfyUI-FASHN-VTON`
- `ComfyUI-MimicMotion`
- `ComfyUI-IDM-VTON`

Dependency check passed with:

- `fashn-human-parser 0.1.1`
- `decord 0.6.0`
- `moviepy 1.0.3`
- `piexif 1.1.3`
- `rotary-embedding-torch 0.8.9`
- `blend-modes 2.2.0`
- `onnx 1.21.0`
- `segment-anything 1.0`
- `wget 3.2`
- `gdown 6.0.0`
- `easydict 1.13`
- `timm 1.0.27`
- `transparent-background 1.3.4`

The venv check reported no broken requirements.
ComfyUI `--quick-test-for-ci` completed with no custom node import failures.

Runtime environment was normalized to D drive:

- Python base: `D:\Python311`
- ComfyUI venv: `D:\ComfyUI\venv`
- C user Python package environment removed: `C:\Users\Administrator\AppData\Roaming\Python\Python311`

The workflow JSON files were updated so executable nodes include `class_type` and `_meta.title`; this fixes prompt validation errors like `Node '(Down)load Fashn VTON' has no class_type`.

## Reference install commands

```powershell
cd /d D:\ComfyUI\custom_nodes
git clone https://github.com/drphero/ComfyUI-FASHN-VTON.git
cd ComfyUI-FASHN-VTON
..\..\venv\Scripts\python.exe -m pip install -r requirements.txt
```

```powershell
cd /d D:\ComfyUI\custom_nodes
git clone https://github.com/AIFSH/ComfyUI-MimicMotion.git
cd ComfyUI-MimicMotion
..\..\venv\Scripts\python.exe -m pip install -r requirements.txt
```

Optional alternative VTON node:

```powershell
cd /d D:\ComfyUI\custom_nodes
git clone https://github.com/TemryL/ComfyUI-IDM-VTON.git
cd ComfyUI-IDM-VTON
..\..\venv\Scripts\python.exe install.py
```

Note: FASHN-VTON was installed from the GitHub zip archive because `git clone` hit a transient TLS handshake error. I installed FASHN/MimicMotion requirements directly into `D:\ComfyUI\venv`; I did not run IDM's `install.py` because it would also download the large IDM model and force old dependency pins.

IDM-VTON was patched for your current `diffusers 0.37.1` install by updating old import paths to the new `diffusers.models.transformers.*` module paths. I did not downgrade `diffusers`, `transformers`, or `accelerate`.

## Model downloads

- FASHN-VTON downloads `fashn-ai/fashn-vton-1.5` and DWPose files to `D:\ComfyUI\models\fashn-vton` on first use.
- MimicMotion DWPose files were downloaded during import check. SVD/MimicMotion generation weights still download inside its custom node folder on first execution.
- IDM-VTON model weights were not downloaded yet.
- The first run can take a long time and needs network access.

## Clothing category mapping

- `tops`: upper garment.
- `bottoms`: pants/skirt lower garment.
- `one-pieces`: dress.
- Full outfit: run `tops`, save output, then use that output as the person image and run `bottoms`.

## Practical limits

Direct per-frame video clothing replacement is not reliable with the current FASHN/IDM ComfyUI nodes because common VTON nodes process a single image at a time. The more stable production path is:

1. Make a dressed reference image with workflow 01.
2. Use workflow 02 or your existing WanAnimate workflow to imitate the action video.
3. Use workflow 03 to debug pose/mask when doing advanced video compositing.

Use only adult, authorized model/video material for body-shape or motion emphasis.
