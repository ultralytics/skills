# Base training argument reference (default.yaml, v8.4.264)

`yolo cfg` prints the installed base schema and defaults. Check the run’s `args.yaml` for [training settings](https://docs.ultralytics.com/usage/cfg#train-settings) supplied by a task trainer, loaded checkpoint, or explicit argument. Names are identical in CLI and Python.

## Train settings

| Arg                             | Default         | Meaning                                                                                                     |
| ------------------------------- | --------------- | ----------------------------------------------------------------------------------------------------------- |
| `model`                         | None            | .pt weights (fine-tune) or .yaml architecture (scratch)                                                     |
| `data`                          | None            | dataset yaml, or folder for classify (a detection yaml trains a multi-label classifier)                     |
| `epochs`                        | 100             | training epochs                                                                                             |
| `time`                          | None            | max hours; overrides epochs                                                                                 |
| `patience`                      | 100             | early-stop epochs without val improvement                                                                   |
| `batch`                         | 16              | int; `-1` AutoBatch; float 0–1 = VRAM fraction                                                              |
| `imgsz`                         | 640             | global default; classify uses 224 when unset; checkpoints retain their saved value                          |
| `save` / `save_period`          | True / -1       | checkpointing; save_period=N saves every N epochs                                                           |
| `cache`                         | False           | `True` (RAM) / `"disk"` image caching                                                                       |
| `device`                        | None            | `0`, `[0,1]`, `cpu`, `mps`, `npu:0`, `xpu:0`, `-1` auto-idle                                                |
| `workers`                       | 8               | dataloader workers (per DDP rank)                                                                           |
| `project` / `name` / `exist_ok` | None/None/False | output dir control                                                                                          |
| `pretrained`                    | True            | load pretrained weights                                                                                     |
| `cls_remap`                     | True            | remap pretrained cls-head rows by matching class names                                                      |
| `optimizer`                     | auto            | SGD, MuSGD, Adam, Adamax, AdamW, NAdam, RAdam, RMSprop, auto (case-insensitive)                             |
| `seed` / `deterministic`        | 0 / True        | reproducibility                                                                                             |
| `single_cls`                    | False           | treat all classes as one                                                                                    |
| `rect`                          | False           | rectangular batching                                                                                        |
| `cos_lr`                        | False           | cosine LR schedule                                                                                          |
| `close_mosaic`                  | 10              | disable mosaic, MixUp, CutMix, and Copy-Paste for the final N epochs                                        |
| `resume`                        | False           | resume from last.pt                                                                                         |
| `amp`                           | True            | True/`"fp16"`, `"bf16"` on supported CUDA devices, or False/`"fp32"`                                        |
| `quantize`                      | None            | `8`/`"int8"`: QAT fine-tune of trained weights for onnx/engine INT8; torch≥1.13                             |
| `fraction`                      | 1.0             | train ratio/count, or `[train,val]`/`[train,val,test]`; two items keep test full, only test may be 0        |
| `profile`                       | False           | profile ONNX/TensorRT speeds during training                                                                |
| `freeze`                        | None            | int N, or list of layer indices/module names such as `"23.cv2"`                                             |
| `multi_scale`                   | 0.0             | imgsz jitter fraction during training                                                                       |
| `compile`                       | False           | torch.compile: True/`"default"`/`"reduce-overhead"`/`"max-autotune-no-cudagraphs"`                          |
| `channels_last`                 | None            | auto: torch≥1.11 non-Windows NVIDIA train/FP16 infer; ≥1.13 MKLDNN CPU infer (Linux/Windows x86, Linux ARM) |
| `overlap_mask` / `mask_ratio`   | True / 4        | segment: merge overlapping masks; mask downsample                                                           |
| `dropout`                       | 0.0             | classify only                                                                                               |
| `val` / `plots`                 | True / True     | validate + plot during training                                                                             |
| `nms`                           | None            | epoch-val head (picks `best.pt`): None/True = one-to-many + NMS; False = NMS-free head if available         |
| `tile` / `tile_overlap`         | False / 0.2     | True = imgsz tiles; int or `[h, w]` = source-pixel size; overlap fraction 0–<1; train/val/predict           |

## Hyperparameters (LR, loss weights)

| Arg                                                    | Default          | Meaning                                                                                            |
| ------------------------------------------------------ | ---------------- | -------------------------------------------------------------------------------------------------- |
| `lr0` / `lrf`                                          | 0.01 / 0.01      | initial LR (ignored by `optimizer=auto`) / final LR = lr0×lrf                                      |
| `momentum`                                             | 0.937            | SGD or MuSGD momentum / Adam beta1. Auto starts at 0.9 and can change MuSGD momentum during warmup |
| `weight_decay`                                         | 0.0005           |                                                                                                    |
| `warmup_epochs` / `warmup_momentum` / `warmup_bias_lr` | 3.0 / 0.8 / 0.1  | `warmup_bias_lr` becomes 0 under `optimizer=auto`                                                  |
| `box` / `cls` / `dfl`                                  | 7.5 / 0.5 / 1.5  | box/class/distance loss; `dfl` is L1 on DFL-free YOLO26                                            |
| `cls_pw`                                               | 0.0              | class-weights power for class imbalance (0=off, 1=full inverse-frequency)                          |
| `pose` / `kobj` / `rle`                                | 12.0 / 1.0 / 1.0 | pose loss weights                                                                                  |
| `angle`                                                | 1.0              | OBB angle loss                                                                                     |
| `dlog` / `dgrad` / `dlam`                              | 1.0 / 0.5 / 1.0  | depth loss weight, gradient loss weight, and SILog scale invariance                                |
| `distill_model` / `dis`                                | None / 6.0       | knowledge-distillation teacher + weight                                                            |
| `nbs`                                                  | 64               | nominal batch size; accumulates max(round(nbs / batch), 1) batches                                 |

## Augmentation

| Arg                                             | Default               | Meaning / when to change                                  |
| ----------------------------------------------- | --------------------- | --------------------------------------------------------- |
| `hsv_h` / `hsv_s` / `hsv_v`                     | 0.015 / 0.7 / 0.4     | color jitter; reduce `hsv_h` for color-defined classes    |
| `degrees`                                       | 0.0                   | rotation; `degrees=180` for aerial/top-down               |
| `translate` / `scale` / `shear` / `perspective` | 0.1 / 0.5 / 0.0 / 0.0 | geometric; `scale` accepts (min,max) tuple                |
| `flipud` / `fliplr`                             | 0.0 / 0.5             | `flipud=0.5` for aerial; pose flips need `flip_idx`       |
| `bgr`                                           | 0.0                   | channel-swap probability                                  |
| `mosaic`                                        | 1.0                   | 4-image mosaic (off for last `close_mosaic` epochs)       |
| `mixup` / `cutmix`                              | 0.0 / 0.0             | try 0.1 for crowded scenes                                |
| `copy_paste` / `copy_paste_mode`                | 0.0 / flip            | fraction of eligible polygon objects; try 0.3 for overlap |
| `auto_augment`                                  | randaugment           | classify: randaugment/autoaugment/augmix                  |
| `erasing`                                       | 0.4                   | classify random erasing                                   |

When to deviate: aerial/top-down (incl. OBB) → `degrees=180 flipud=0.5`; orientation-meaningful content → keep `degrees=0`; never disable augmentation to make training loss look better — that's overfitting on purpose.

Depth training automatically disables `mosaic`, `mixup`, `cutmix`, and `copy_paste`; passing them has no effect because multi-image composition would invalidate depth maps.
