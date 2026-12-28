---
name: yolo-inference
description: >
  Use when testing, running, or deploying Ultralytics YOLO inference in Platform or code on images, video, webcams, or streams — Platform Predict and dedicated endpoints, model.predict()/yolo predict, Results API boxes/masks/keypoints, reading text (OCR), persistent tracking, annotated video, and Solutions such as counting, heatmaps, speed, queues, and parking. For optimized runtime exports, see yolo-export.
---

# Inference, Results API & tracking

## Fastest route: test and deploy in Platform

Every Platform model has a **Predict** tab: upload an image, choose an example, or capture a webcam frame; inference runs automatically and shows the task overlay, summary, raw JSON, and timing. Adjust `conf`, `iou`, and `imgsz` with the same meanings used below.

For production, open **Deploy**, choose a nearby region, and wait for the dedicated endpoint to become **Ready**. Its deployment page provides health, metrics, logs, a Predict panel, and ready-to-use Python/JavaScript/cURL examples. Call `/predict` with the deployment's bound API key as a bearer token:

```python
import requests

with open("image.jpg", "rb") as image_file:
    response = requests.post(
        "https://YOUR_DEPLOYMENT_URL.run.app/predict",
        headers={"Authorization": "Bearer YOUR_API_KEY"},
        files={"file": image_file},
        data={"conf": 0.25, "iou": 0.5, "imgsz": 640},
    )
response.raise_for_status()
print(response.json())
```

Default-size endpoints scale to zero, so expect a cold start after idle periods; custom sizes keep a warm instance billed for uptime. See [Platform Inference](https://docs.ultralytics.com/platform/deploy/inference) and [Dedicated Endpoints](https://docs.ultralytics.com/platform/deploy/endpoints).

## Quickstart

```python
from ultralytics import YOLO

model = YOLO("yolo26n.pt")  # or your runs/detect/train/weights/best.pt
results = model("https://ultralytics.com/images/bus.jpg")  # list[Results], one per image
results[0].show()
```

```bash
yolo predict model=yolo26n.pt # source= omitted → the bundled bus.jpg and zidane.jpg, saved to runs/detect/predict
```

**The one rule for video/streams: `stream=True`.** The default builds a list of ALL results in RAM — OOM on long videos. `stream=True` returns a generator:

```python
for r in model("video.mp4", stream=True):
    ...
```

## Sources

Accepted directly: image, video, or PDF path (one result per page), directory, glob, URL, webcam index (`0`), RTSP(S)/RTMP(S)/TCP/UDP/RTP/HTTP streams, YouTube URL, PIL image, numpy array (assumed BGR), torch tensor, or a list of images. A directory skips its PDFs, so pass a glob such as `"scans/*.pdf"`. `vid_stride=N` processes every Nth frame.

## Arguments that matter

| Arg            | Default | Notes                                                                                                                        |
| -------------- | ------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `conf`         | 0.25    | lower → more recall + more false positives                                                                                   |
| `iou`          | 0.5     | NMS threshold; ignored by the NMS-free head (`nms=False`)                                                                    |
| `nms`          | None    | default: one-to-many head + NMS; `False`: faster NMS-free YOLO26 head; `True`: embed NMS on export. Exports keep that choice |
| `imgsz`        | model   | inherited from the checkpoint; set explicitly for a different shape (static exports always run at their export size)         |
| `classes`      | None    | keep only these ids, e.g. `classes=[0]`                                                                                      |
| `max_det`      | 1000    | 8.4.246+ honors higher PyTorch checkpoint limits. Before 8.4.228, and in `val` and `train`, the default is 300               |
| `quantize`     | None    | `16` selects FP16 compute for PyTorch/TorchScript off CPU; artifact/runtime precision otherwise applies; replaces `half`     |
| `batch`        | 1       | >1 speeds up folders/videos with `stream=True`                                                                               |
| `retina_masks` | True    | `masks.data` at the original image size; `False`, the default before 8.4.228, returns the inference size                     |
| `augment`      | False   | detect-only test-time augmentation (+accuracy, ~3× slower); `nms=False` and exports warn and run normal inference            |
| `verbose`      | True    | False in loops to silence per-frame logs                                                                                     |

Saving/drawing: `save`, `save_txt`, `save_conf`, `save_crop`, `show`, `line_width` → `runs/<task>/predict*/`.

## Results API

For an object detector, count detections by class and read the box coordinates.

```python
from collections import Counter

from ultralytics import YOLO

r = YOLO("yolo26n.pt")("https://ultralytics.com/images/bus.jpg")[0]
counts = Counter(r.names[int(c)] for c in r.boxes.cls)
print(counts, r.boxes.xyxy.shape)
```

Read only the fields for the model's task. Each `Results` object also carries `names` (class ID to label), `orig_img` (BGR), and `speed`.

| Task                  | Result fields                                           | Interpretation                                                                          |
| --------------------- | ------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| Detection             | `r.boxes.xyxy`, `xywh`, `xyxyn`, `xywhn`, `conf`, `cls` | One row per detection. Coordinates are in pixels or normalized for names ending in `n`. |
| Instance segmentation | `r.boxes`, `r.masks.xy`                                 | Pixel polygons aligned with boxes. Check `r.masks is not None` first.                   |
| Semantic segmentation | `r.semantic_mask.data[y, x]`                            | Class ID at a pixel.                                                                    |
| Depth                 | `r.depth.data[y, x]`                                    | Estimated distance in meters at a pixel.                                                |
| Classification        | `r.probs.top1`, `r.probs.top1conf`                      | Image label: `r.names[r.probs.top1]`. Multi-label: classes where `r.probs.data > 0.5`.  |
| Pose                  | `r.keypoints.xy`, `r.keypoints.conf`                    | Pixel coordinates of shape `(N, K, 2)` and optional confidence of shape `(N, K)`.       |
| Oriented detection    | `r.obb.xyxyxyxy`, `r.obb.xywhr`                         | Four corners or center, size, and rotation in radians.                                  |
| OCR                   | `r.texts`, `r.obb`                                      | One dict per read, in reading order, with `text`, `confidence`, `line`, and `polygon`.  |

Use `.plot()`, `.show()`, `.save()`, `.save_txt()`, `.save_crop()`, and `.summary()`. The only exporters are `to_df()`, `to_csv()`, and `to_json()`.

`model.embed("https://ultralytics.com/images/bus.jpg")` returns feature vectors (similarity search, clustering).

## Reading text (OCR)

```python
from ultralytics import YOLO

ocr = YOLO("yolo26m-ocr.pt")
for word in ocr("https://ultralytics.com/images/bus.jpg")[0].texts:
    print(word["line"], word["text"], word["confidence"])
```

One model reads Latin, Chinese, Japanese, Korean, Cyrillic, Arabic, Devanagari, and Thai text at any rotation, with no language setting. It predicts and exports (`openvino`, `engine`) but does not train or validate. Its defaults are `conf=0.18 iou=0.45 max_det=2048 imgsz=1920`; use `imgsz=2048 max_det=4096` for [dense pages](https://docs.ultralytics.com/guides/ocr#why-are-words-missing-on-dense-pages). It replaces `solutions.OCR`, removed in 8.4.253.

## Tracking (persistent IDs across frames)

```python
from ultralytics import YOLO

model = YOLO("yolo26n.pt")
for r in model.track("https://ultralytics.com/assets/solutions_ci_demo.mp4", stream=True, verbose=False):
    tracks = r.obb if r.obb is not None else r.boxes
    if tracks.id is not None:
        print(tracks.id.int().tolist())
```

For consecutive frames from your own capture loop, use `model.track(frame, persist=True)[0]` to keep IDs across calls. Without `persist=True`, separate calls can reset the tracker.

- Select one of [seven trackers](https://docs.ultralytics.com/modes/track#supported-trackers) with `tracker=`. **`ultralytics-tracker.yaml`** is the default since v8.4.231. It uses motion and native appearance features on compatible PyTorch models. For supported exports, set [`embed=1`](https://docs.ultralytics.com/modes/export#feature-map-outputs) during export to retain appearance matching.
- Use `bytetrack.yaml` for a motion-only baseline. `botsort.yaml`, `tracktrack.yaml`, and `deepocsort.yaml` support optional ReID (`with_reid: True`) and camera-motion compensation (`gmc_method`). Other choices are `ocsort.yaml` and `fasttrack.yaml`.
- Copy the selected YAML from `ultralytics/cfg/trackers/` and pass its path to `tracker=`. Tune `max_age` in seconds for Ultralytics Tracker or `track_buffer` in frames for ByteTrack. In ByteTrack, `track_high_thresh` sets the minimum score for first-stage matching.
- Tracking accepts all predict args but defaults to `conf=0.1` so trackers see low-confidence boxes. Track IDs can be `None` until the tracker assigns them.

## Annotated-video writing pattern

```python
import cv2
from ultralytics import YOLO
from ultralytics.utils.checks import check_file

model = YOLO("yolo26n.pt")
cap = cv2.VideoCapture(check_file("https://ultralytics.com/assets/solutions_ci_demo.mp4"))
size = (int(cap.get(cv2.CAP_PROP_FRAME_WIDTH)), int(cap.get(cv2.CAP_PROP_FRAME_HEIGHT)))
out = cv2.VideoWriter("out.mp4", cv2.VideoWriter_fourcc(*"mp4v"), cap.get(cv2.CAP_PROP_FPS), size)
while True:
    ok, frame = cap.read()
    if not ok:
        break
    r = model.track(frame, persist=True, verbose=False)[0]
    out.write(r.plot())  # annotated BGR frame
cap.release()
out.release()
```

## Performance checklist

1. For PyTorch/TorchScript on a supported GPU, benchmark `quantize=16` against FP32.
2. Export to the target-native backend (TensorRT/OpenVINO/CoreML) and benchmark it (see yolo-export; exports load straight back into `YOLO()`).
3. Use a smaller model or `imgsz`, or the NMS-free YOLO26 head (`nms=False`).
4. Set `batch>1` for offline folders; use `vid_stride` when every frame isn't needed.
5. Set `verbose=False`; skip `.plot()` when only coordinates are needed.
6. Use one `YOLO()` instance per thread — never share across threads.

## Troubleshooting

| Symptom                            | Cause / fix                                                                                                                                   |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| No detections on visible objects   | `conf` too high; wrong weights; `imgsz` far from training size                                                                                |
| Boxes offset                       | you pre-resized manually — pass the raw image, preprocessing is internal                                                                      |
| Red/blue swapped in PIL/matplotlib | Results arrays (`orig_img`, `.plot()`) are BGR; convert with `cv2.cvtColor(..., cv2.COLOR_BGR2RGB)`                                           |
| RAM climbs on video                | missing `stream=True`                                                                                                                         |
| `boxes.id is None` crash           | guard for None; `persist=True` in manual loops                                                                                                |
| Duplicate boxes                    | lower `iou`; drop `nms=False` (its NMS-free head ignores `iou`; re-export such artifacts); add `agnostic_nms=True` for cross-class duplicates |
| Detections hit the limit           | raise `max_det`                                                                                                                               |
| Slow first inference               | warmup — benchmark from the second call                                                                                                       |

## Related pages

- [`solutions.md`](solutions.md) (this folder) — read BEFORE hand-rolling counting, heatmaps, speed estimation, zone logic, queues, parking, workout counting, or privacy blurring: a prebuilt Solution almost certainly exists.

If the installed version rejects an argument, trust the error text and `yolo cfg` over this file.
