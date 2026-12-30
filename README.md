# BlackEngine-MotionCapture

Optional offline pose-stream and calibrated skeletal retargeting module for BlackEngine. MIT.

**Status: development scaffold.** This repository currently contains design and engineering guidance, not a qualified motion-capture runtime. No camera or microphone access, ML inference model, device driver, native provider, editor integration, or release artifact is shipped yet.

## Planned first supported scope

- A typed, bounded local-quaternion pose stream with explicit skeleton signatures, provider identity, capture generation, timestamps and sequence numbers.
- Rotation-only retargeting through an explicitly calibrated, one-to-one parent-preserving joint map. Target rest translations remain unchanged. Missing or low-confidence joints refuse the whole candidate frame; gaps are reported rather than silently interpolated.
- A separate landmark inference provider boundary. An optional Apple Vision provider is a candidate for supported Apple devices; an offline portable provider needs independently verified runtime and model provenance. Landmark positions do not directly determine full joint rotations.
- No automatic model or background downloads, private-frame upload, sensor activation, hidden platform fallback, or claim of solving arbitrary skeletons, IK, root motion, or positional capture.

The first source candidate will be admitted only after the shared media-device contract and an exact supported Wang compiler are available. Actual qualification uses explicit `CWANG=0` and bounded public hosted runner checks.

## 中文

本项目是 BlackEngine 的可选离线动作捕捉与骨骼重定向模块，目前仅建立公开 MIT 工程及研发边界。尚未提供真实摄像头、ML 推理、设备驱动或稳定发布。首阶段为纯本地四元数旋转重定向，后续将分别验证媒体设备、姿态推理、关节求解和引擎适配。不会自动下载模型、上传私人画面或启用设备。

License: [MIT](LICENSE).
