# ComfyUI Fashion VTON Workflows

ComfyUI workflows for fashion virtual try-on and video motion transfer.

## Files

- `fashion_01_single_image_tryon_fashn.json` - single image virtual try-on with FASHN.
- `fashion_02_tryon_to_motion_mimicmotion.json` - generate a try-on image, then drive it with a reference video using MimicMotion.
- `fashion_03_video_pose_mask_preprocess_installed.json` - video pose and mask preprocessing using installed local nodes.
- `fashion_vton_missing_nodes.md` - local installation notes, custom node list, dependency status, and model notes.

## Local Install Path

These workflows were prepared for:

```text
D:\ComfyUI
```

The active Python base was moved to:

```text
D:\Python311
```

The ComfyUI virtual environment is:

```text
D:\ComfyUI\venv
```

Workflow copies are also stored locally under:

```text
D:\ComfyUI\user\default\workflows\fashion_vton
```

## Required Custom Nodes

Installed and tested locally:

- `ComfyUI-FASHN-VTON`
- `ComfyUI-MimicMotion`
- `ComfyUI-IDM-VTON`
- Existing helper nodes already present in the local ComfyUI installation

See `fashion_vton_missing_nodes.md` for the exact local status and remaining model download notes.

## Notes

Workflow JSON files include `class_type` metadata on executable nodes for compatibility with ComfyUI prompt validation.

Large model files, ComfyUI runtime folders, outputs, caches, and Python virtual environments are intentionally excluded from this repository.
