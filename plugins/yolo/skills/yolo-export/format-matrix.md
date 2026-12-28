# Export format matrix (v8.4.264)

From `ultralytics.engine.exporter.export_formats()` — the installed version's ground truth: `from ultralytics.engine.exporter import export_formats; print(export_formats())`.

| `format=`                | Artifact             | Supported extra args                                                                       |
| ------------------------ | -------------------- | ------------------------------------------------------------------------------------------ |
| `torchscript`            | `.torchscript`       | batch, quantize, nms, dynamic, embed                                                       |
| `pt2` (torch.export)     | `.pt2`               | batch, quantize, dynamic, embed                                                            |
| `onnx`                   | `.onnx`              | batch, data, dynamic, quantize, opset, simplify, nms, fraction, embed                      |
| `openvino`               | `_openvino_model/`   | batch, data, dynamic, quantize, nms, fraction, embed                                       |
| `engine` (TensorRT)      | `.engine`            | batch, data, dynamic, quantize, opset, simplify, workspace, nms, fraction, embed, optimize |
| `coreml`                 | `.mlpackage`         | batch, dynamic, quantize, nms, embed                                                       |
| `coreai` (Apple Core AI) | `.aimodel`           | batch, data, quantize, fraction, embed                                                     |
| `saved_model` (TF)       | `_saved_model/`      | batch, opset, nms, embed                                                                   |
| `pb` (TF GraphDef)       | `.pb`                | batch, opset, embed                                                                        |
| `edgetpu`                | `_edgetpu.tflite`    | data, fraction, quantize, opset                                                            |
| `litert` (was `tflite`)  | `.tflite`            | batch, quantize, data, fraction, embed                                                     |
| `nxp` (NXP i.MX95)       | `_nxp.tflite`        | quantize, data, fraction                                                                   |
| `paddle`                 | `_paddle_model/`     | batch, embed                                                                               |
| `mnn`                    | `.mnn`               | batch, dynamic, quantize, opset, simplify, nms, embed                                      |
| `ncnn`                   | `_ncnn_model/`       | quantize, embed                                                                            |
| `imx` (Sony IMX500)      | `_imx_model/`        | data, quantize, fraction, nms                                                              |
| `rknn` (Rockchip)        | `_rknn_model/`       | batch, name, quantize, opset, simplify, data, fraction                                     |
| `rdk` (D-Robotics)       | `_rdk_model/`        | quantize, data, fraction                                                                   |
| `executorch`             | `_executorch_model/` | batch, quantize, data, fraction, embed                                                     |
| `axelera`                | `_axelera_model/`    | name, quantize, fraction, data                                                             |
| `deepx`                  | `_deepx_model/`      | data, quantize, opset, simplify, optimize                                                  |
| `qnn` (Qualcomm)         | `_qnn.onnx`          | batch, name, quantize, opset, simplify, fraction, data                                     |
| `hailo`                  | `_hailo_model/`      | name, quantize, data, fraction, simplify, conf, iou                                        |
| `ascend` (Huawei)        | `_ascend_model/`     | batch, name, quantize, opset, simplify, nms                                                |
| `xilinx` (AMD Xilinx)    | `_xilinx_model/`     | name, quantize, data, fraction, opset, simplify                                            |
| `stedgeai` (ST STM32)    | `_stedgeai.onnx`     | quantize, data, fraction, opset, simplify                                                  |
| `axera`                  | `_axera_model/`      | name, quantize, opset, simplify, data, fraction                                            |

Notes:

- `name=` doubles as the hardware target selector for `rknn` (e.g. `name=rk3588`), `qnn` (Hexagon HTP arch, e.g. `name=73`), `hailo`, `ascend`, `xilinx` (Vitis AI device), `axelera` (`metis` or `europa`), and `axera` (`AX650` or `AX8860`). When omitted it falls back to `rk3588`, `73`, `hailo8l`, `Ascend310B4`, `ve2-xc2ve3858`, `metis`, or `AX650`, so always set it. For rknn/qnn/hailo/xilinx/axelera the error message lists valid targets; for ascend pass a CANN SoC version whose kernels are installed, like `Ascend310P3`.
- `quantize` aliases canonicalize `8`/`int8`/`w8a8` to `8`, `16`/`fp16`/`w16a16` to `16`, and `32`/`fp32`/`w32a32` to `32`; `w8a16` and `w8a32` remain mixed schemes. FP32 (`32`) is usually equivalent to unset, with format-specific exceptions.
- Precision support is format-specific. FP16: `torchscript` and `pt2` (GPU only), `onnx`, `openvino`, `engine`, `coreml`, `mnn`, `ncnn`, `rknn` (chip-dependent), `ascend`, `coreai`, `executorch`, `qnn`. BF16: `axera` on `AX8860` with `quantize=16`. INT8: `onnx`, `openvino`, `engine`, `coreml`, `coreai`, `edgetpu`, `mnn`, `imx`, `rknn`, `rdk`, `axelera`, `axera`, `deepx`, `hailo`, `litert`, `nxp`, `xilinx`, `executorch`, `stedgeai`. `w8a16`: `coreml`, `coreai`, `qnn`, `litert`; `w8a32`: `litert` only. Precision values unsupported by the format fail validation; with `quantize` unset, some device formats select their required precision automatically.
- [`embed=1`](https://docs.ultralytics.com/modes/export#feature-map-outputs) appends the finest Detect feature map for appearance matching with Ultralytics Tracker. Requires a Detect head. CoreML cannot combine it with `nms=True`.
- `nms` in the table means `nms=True` can embed NMS; other formats warn and use `nms=None`. `imx` always embeds NMS for detect, pose, and segment (any `nms` value becomes `True`). `axelera` always keeps the YOLO26/YOLOv10 NMS-free head, because its runtime decodes it. `nms=False` (YOLO26/YOLOv10 NMS-free head) falls back to raw outputs with a warning on `rknn`, `ncnn`, `executorch`, `paddle`, `edgetpu`, `qnn`, `nxp`, `stedgeai`, LiteRT INT8/`w8a16`, and TensorRT <8.5 or INT8 TensorRT 10.3 on JetPack 6.
- Calibration requirements vary by backend and scheme. Pass representative `data` when required; LiteRT `w8a32` and Core AI `w8a16` need no calibration.
- Some formats pip-install heavy, pinned toolchains into the active environment on first use (imx, rknn, axelera, deepx, xilinx, nxp, axera). The first export is slow, so tell the user it isn't hung; the pins can downgrade shared packages, so prefer a dedicated virtual environment.
- `stedgeai` writes ONNX for ST Edge AI Core (STM32, including STM32N6): FP32, or whole-graph INT8 with `quantize=8` (`_int8_stedgeai.onnx`). Boxes and keypoints are normalized to `[0, 1]`, semantic logits stay at 1/8 resolution, and depth stays as 1/4-resolution log-depth. Keep the `_stedgeai.onnx` ending so Ultralytics restores pixel coordinates and metric depth. RT-DETR and YOLO-NAS are unsupported, and OBB needs a square `imgsz`.
- `pt2` needs PyTorch 2.9+ to export and run. PyTorch offers it in place of TorchScript, and PyTorch 2.16 no longer has `torch.jit.load`. Like a `.pt`, a `.pt2` can run code when loaded, so load only trusted files.
- `engine` with `optimize=True` builds at TensorRT's highest optimization level (TensorRT 8.6+): a longer build for a faster engine.
- `rdk` builds an INT8 `.bin` for the RDK X5 that takes NV12 images, and needs D-Robotics' `hb_mapper` on `PATH`, installed from `rdkx5-yolo-mapper` in a separate Python 3.10 environment on x86_64 Linux. Ultralytics exports it but cannot load it back.
- `axera` compiles with Pulsar2, which auto-installs on x86_64 or aarch64 Linux with Python 3.13; otherwise put `pulsar2` on `PATH`. The model takes `uint8` NHWC RGB images and runs on AXERA hardware through `YOLO()`.
- Core AI export requires macOS 26+ on Apple silicon or x86_64 Linux (glibc 2.34+), torch>=2.8, and Python 3.11+. The `.aimodel` runtime targets iOS 27+/macOS 27+; use CoreML for broader Apple support. `YOLO()` runs an `.aimodel` only on Apple silicon Macs.
- Core AI FP16 assets can abort while loading their Apple Neural Engine program; fall back to FP32 if one does.
