# Solutions — prebuilt vision apps

Solutions wrap model + tracker + geometry + drawing into one callable. If the request matches a module below, use it — don't hand-roll track-ID bookkeeping and line-crossing math.

## Universal pattern

Construct once → call per frame → returns `SolutionResults` with `.plot_im` (annotated frame) plus solution-specific fields.

```python
import cv2
from ultralytics import solutions

counter = solutions.ObjectCounter(
    model="yolo26n.pt",
    region=[(20, 400), (1080, 400)],  # 2 points = line crossings (in/out); 3+ = polygon entries
    classes=[2, 3, 5, 7],  # COCO car, motorcycle, bus, truck
    show=False,
)
cap = cv2.VideoCapture("traffic.mp4")
while cap.isOpened():
    ok, frame = cap.read()
    if not ok:
        break
    results = counter(frame)
    # results.plot_im, counter.in_count, counter.out_count, counter.classwise_count
```

Common constructor args (`SolutionConfig`): `model`, `region` (pixel coords in the frame), `classes`, `conf`, `iou`, `tracker` (`ultralytics-tracker.yaml` for tracking, `None` for per-frame prediction), `device`, `show`, `line_width`, `imgsz`, `quantize` (same semantics as predict; `half` is deprecated). Invalid keys raise `ValueError` with a link to the argument docs; `SolutionConfig`'s fields are the valid keys.

## Catalog (CLI name → class)

| Need                                  | CLI         | Class                  | Notes                                                                                        |
| ------------------------------------- | ----------- | ---------------------- | -------------------------------------------------------------------------------------------- |
| Count line-crossings / region entries | `count`     | `ObjectCounter`        | in/out + per-class                                                                           |
| Count per multiple named zones        | `region`    | `RegionCounter`        |                                                                                              |
| Track only inside a zone              | `trackzone` | `TrackZone`            |                                                                                              |
| Movement heatmap                      | `heatmap`   | `Heatmap`              | `colormap=cv2.COLORMAP_JET` etc.                                                             |
| Speed estimation                      | `speed`     | `SpeedEstimator`       | set `meter_per_pixel` and the video's `fps` (default 30) for real units; estimate, not radar |
| Queue length monitoring               | `queue`     | `QueueManager`         | polygon region                                                                               |
| Parking occupancy                     | `parking`   | `ParkingManagement`    | slots via `ParkingPtsSelection()` GUI → JSON                                                 |
| Workout rep counting                  | `workout`   | `AIGym`                | pose model + `kpts=[6,8,10]` joint indices                                                   |
| Alert on detections                   | `security`  | `SecurityAlarm`        | `authenticate(from_email, password, to_email)` then emails                                   |
| Privacy blur                          | `blur`      | `ObjectBlurrer`        | `blur_ratio`                                                                                 |
| Crop detections to files              | `crop`      | `ObjectCropper`        | `crop_dir`                                                                                   |
| Read scene text (OCR)                 | `ocr`       | `OCR`                  | PP-OCRv6 and `results.texts` (Python 3.8+ on CPU, 3.11+ on CUDA)                              |
| Segmentation overlay + tracking       | `isegment`  | `InstanceSegmentation` | needs `-seg` model                                                                           |
| Point-to-object mapping               | `visioneye` | `VisionEye`            | `vision_point`                                                                               |
| Live charts of counts                 | `analytics` | `Analytics`            | line/bar/pie/area via `analytics_type`; call takes `(im0, frame_number)`                     |
| Distance between two tracks           | —           | `DistanceCalculation`  | interactive                                                                                  |
| Semantic image search                 | —           | `VisualAISearch`       | natural-language search over a folder                                                        |
| Browser demo, zero code               | `inference` | `Inference`            | Streamlit UI                                                                                 |

CLI: `yolo solutions SOLUTION arg=value...`, e.g.

```bash
yolo solutions count source=video.mp4 region="[(20,400),(1080,400)]"
yolo solutions heatmap source=video.mp4
yolo solutions inference # Streamlit app (note: `yolo streamlit-predict` does NOT exist)
yolo solutions help
```

Output video lands in `runs/solutions/exp*/`. An invalid solution name falls back to `count` (with a logged warning) — spell exactly.

## Notes

- Region coordinates are **pixels in the frame** — grab one frame, note the resolution, then define regions. Each track ID counts once, so double counts on a line come from ID switches; place the line where objects are unoccluded, perpendicular to travel direction.
- Solutions accept any custom-trained `best.pt` matching their task type.
- In `ultralytics` 8.4.246+, `solutions.OCR()` uses `yolo26m-text.pt` at up to 1600 px. In 8.4.248+, reuse `ocr = solutions.OCR(show_boxes=False)` for text only and read `ocr("page.jpg").texts`. For CPU recognition, try `recognizer="openvino"`.
- The released YOLO26-Text weights save `max_det=1500`. In 8.4.248+, `ocr(page, imgsz=3200, max_det=4096)` overrides these settings for one [dense page](https://docs.ultralytics.com/guides/ocr#why-are-words-missing-on-dense-pages). Render PDFs one page at a time.
- `OCR` reads Chinese, Japanese, and Latin-script text by default (Vietnamese only partially). For Korean, Cyrillic, Arabic, Devanagari, Thai, Greek, Tamil, or Telugu pass a PP-OCRv5 model such as `recognizer="cyrillic_PP-OCRv5_mobile_rec"` (no language auto-detection, no Hebrew).
- Read state from attributes (`in_count`, `classwise_count`, …), not by parsing the drawn frame; `dir(obj)` lists what a module exposes.
- Enumerate what the installed version ships: `python -c "from ultralytics import solutions; print([s for s in dir(solutions) if s[0].isupper()])"`
- **When NOT to use**: bespoke multi-stage pipelines (detect → classify crop → OCR), 3D/homography geometry, event logic no module models — build on `model.track()` + Results API instead (see SKILL.md).
