# Model asset names (v8.4.264)

`ultralytics.utils.downloads.GITHUB_ASSETS_NAMES` is the package-known fast-path set, not an exhaustive release catalog. For other names, the downloader queries the `ultralytics/assets` GitHub release (the pinned tag, then latest). Use the exact names and patterns below and official model/task docs; do not guess or interpolate them.

## YOLO detectors and task variants

Sizes: `n s m l x` unless noted. Pattern: `{family}{size}{suffix}.pt`.

| Family                                   | Suffixes available                                                            |
| ---------------------------------------- | ----------------------------------------------------------------------------- |
| `yolo26`                                 | _(detect)_, `-seg`, `-sem`, `-depth`, `-cls`, `-pose`, `-obb`                 |
| `yolo26{size}-objv1`                     | `-150`, `-seg` (Objects365-pretrained)                                        |
| `yolo11`                                 | _(detect)_, `-seg`, `-cls`, `-pose`, `-obb` (+ `yolo11n-grayscale.pt`)        |
| `yolo12`                                 | _(detect only)_                                                               |
| `yolov8`                                 | _(detect)_, `-seg`, `-cls`, `-pose`, `-obb`, `-oiv7` (+ `yolov8x-pose-p6.pt`) |
| `yolov5{size}u`, `yolov5{size}6u`        | detect (u = updated head)                                                     |
| `yolov3u`, `yolov3-sppu`, `yolov3-tinyu` | detect only; no size letter                                                   |
| `yolov9`                                 | sizes `t s m c e`, detect; `-seg` for `c e`                                   |
| `yolov10`                                | sizes `n s m b l x`, detect                                                   |

Examples: `yolo26s-seg.pt`, `yolo26n-depth.pt`, `yolo11m-pose.pt`, `yolov8x-oiv7.pt`.

## Specialized official assets

| Use                      | Names                             | Acquisition                                                             |
| ------------------------ | --------------------------------- | ----------------------------------------------------------------------- |
| ADE20K semantic models   | `yolo26{n,s,m,l,x}-sem-ade20k.pt` | auto-download from release assets                                       |
| Distilled COCO detectors | `yolo26{n,s,m,l,x}-distill.pt`    | auto-download from release assets                                       |
| Tracking ReID encoders   | `yolo26{n,s,m,l,x}-reid.onnx`     | auto-download when a tracker sets `with_reid: True` and `model:` to one |
| OCR models               | `yolo26{n,s,m,l,x}-ocr.pt`        | auto-download; [usage](../yolo-inference/SKILL.md#reading-text-ocr)     |
| OCR text detectors (OBB) | `yolo26{n,s,m,l,x}-text.pt`       | auto-download; text boxes only, no reading                              |

## Open-vocabulary and promptable

| Model            | Names                                                                            |
| ---------------- | -------------------------------------------------------------------------------- |
| YOLO-World       | `yolov8{s,m,l,x}-world.pt`, `yolov8{s,m,l,x}-worldv2.pt`                         |
| YOLOE (v8-based) | `yoloe-v8{s,m,l}-seg.pt`, `yoloe-v8{s,m,l}-seg-pf.pt`                            |
| YOLOE (11-based) | `yoloe-11{s,m,l}-seg.pt`, `yoloe-11{s,m,l}-seg-pf.pt`                            |
| YOLOE (26-based) | `yoloe-26{n,s,m,l,x}-seg.pt`, `yoloe-26{n,s,m,l,x}-seg-pf.pt`                    |
| SAM              | `sam_b.pt`, `sam_l.pt`, `mobile_sam.pt`                                          |
| SAM 2 / 2.1      | `sam2_{t,s,b,l}.pt`, `sam2.1_{t,s,b,l}.pt`                                       |
| SAM 3 / 3.1      | `sam3.pt`, `sam3.1_multiplex.pt` (request access and download from Hugging Face) |
| FastSAM          | `FastSAM-s.pt`, `FastSAM-x.pt` (capitalization matters)                          |

`-pf` = prompt-free YOLOE (built-in large vocabulary, no prompts needed).

SAM 3 and SAM 3.1 do not auto-download. Request access at `https://huggingface.co/facebook/sam3` (or `https://huggingface.co/facebook/sam3.1`), download `sam3.pt` (or `sam3.1_multiplex.pt`, image prediction only) after approval, and pass its local path to `SAM()`.

## Other detectors

| Model    | Names                                                                                                              |
| -------- | ------------------------------------------------------------------------------------------------------------------ |
| RT-DETR  | `rtdetr-l.pt`, `rtdetr-x.pt`                                                                                       |
| YOLO-NAS | [8.4.265 is the last `ultralytics` version that runs it](https://docs.ultralytics.com/models/yolo-nas); use YOLO26 |
