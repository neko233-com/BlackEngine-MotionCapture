# BlackEngine-MotionCapture

**Public MIT development checkpoint; official 1.0.11 Mac strict/source-VM and Linux x64 strict/source/WBC/native qualified for the pure controller; device qualification pending. Not a package release.**
Pure rotation-only retarget controller with one pinned shared MediaDevices readonly descriptor-class contract dependency. No camera/ML model, hardware inference, tracking performance, live platform support, or automatic engine integration is implemented. No FFI, network, clock, or device acquisition.

## Checked contract
- Source and target skeletons contain 1–256 joints, stable ASCII case-sensitive IDs, single root at index 0, parents preceding each child, local rest translations and local bind quaternions in XYZW order. The SHA-256 binds exact source float64 bits, ID order and parent layout. Coordinate convention: right-handed, active Hamilton quaternions, local axes; scales are identity in this first cohort.
- Map is an explicitly calibrated bijection (target joint index to source index) preserving the parent mapping. Each target joint has an explicit unit quaternion B mapping source-local delta axes to target-local delta axes. Result is normalized targetBind * (B * (inverse(sourceBind)*sourceLocalPose) * inverse(B)). No guessed name correspondence, IK, limb solving, root motion, positional capture, hierarchy change or scale retargeting. Target rest translations are retained.
- All input quaternions must be finite, squared norm within [0.999,1.001], then normalized. Confidence is finite in [0,1]; any joint below threshold refuses the whole frame without advancing state. Floats use tolerance-based verification, not cross-CPU bitwise claims. Calibration precomputes left/right factors in target order from the mapped source bind; only two Hamilton products per joint per observation (previously four), implemented entirely with scalar float64 locals and reused squared norms; no quaternion value-struct ABI or heap quaternion object. Apply returns newly owned output lists; ApplyBuffered instead uses a fixed-size stream-private scratch initialized once, with no returned mutable references or per-pose list growth. This is an algorithmic allocation/work reduction, not measured latency.
- Provider/device identity, generation and schema digest must match. Positive sequence and nonnegative nanosecond timestamp strictly increase after the first accepted frame; count gaps explicitly (first observation initializes the sequence, no synthetic prior frames). No hidden interpolation, stale frame, fallback or cross-generation merge. Close is explicit; no thread safety claim (single owner). ApplyBuffered returns empty string on acceptance; its observation sequence selects an output lease on this exact stream. Read checked scalar options via ordinary `MotionCapture.OutputRotation(stream, sequence, index)`, `MotionCapture.OutputTranslation(stream, sequence, index)` and `MotionCapture.OutputMissing(stream, sequence)`; `stream.OutputJointCount(sequence)` gives the admitted joint count. A missing/stale/revoked or out-of-range read returns None, never a scalar sentinel or a borrowed buffer. ReleaseOutput consumes that lease. Busy rejects before mutation and retains no frame; producers may supply only the latest frame later, with skipped sequence count exposed. No implicit queue or cross-thread sharing. Release and Close revoke scalar reads; the owned Apply snapshots remain independent.
- Outputs are actor-local rotation.xyzw/rest translation.xyz compatible in concept with BlackEngine glTF SkinPose local TRS; no adapter mutation of engine yet.

## Future shared media/inference provider boundary
Use the separately qualified MediaDevices.VideoFrame {Format, TimestampNanoseconds, Sequence, Bytes} and DeviceIdentity {Provider, Identifier, Generation}; single-plane Gray8/RGBA8/BGRA8 initially; the host owns device authorization and frame copy. A provider accepts a frame synchronously or by an explicit owned async lease, returns either a typed PoseObservation (exact timestamp/sequence/generation/schema) or explicit unavailable/cancel/error, with no retained raw pointers. Device identities use the exact shared IsValidDevice contract; joint IDs alone use the narrower stable ASCII schema. An approved calibration maps provider joint coordinates/quats into this exact local schema. The MediaDevices public development checkpoint is pinned to exact commit b6382d4ef02edff874bf79375434615fb938dcb7 in the authored v3 lock; it is not a stable package release. CreateForDevice and MatchesCapturedFrame use the typed identity and frame validation without retaining the input. Synthetic/recorded PoseObservation is sufficient for this controller. ML weights, hardware selection, latency, cancellation and platform-specific host code are separate qualification gates.

## Required Wang toolchain

The adjacent `wang-toolchain.toml` declares exact required version 1.0.11 (official tag v1.0.11). Maintainers verify the official released artifact and checksum and refuse every other compiler; current sidecar is a maintainer gate, not yet a compiler-native manifest feature. Exact scoped official [v1.0.11 release](https://github.com/neko233-com/wang-mig/releases/tag/v1.0.11) is available for admitted targets; no global or other-target claim.

## Qualification
On free standard public hosted runner with exact verified official Wang release, CWANG=0: first explicitly install MediaDevices at the locked exact commit using the supported named-branch install command; verify wang.lock is unchanged, then wang check . --ownership; wang test tests/MotionCapture.test.wang --strict -j1. The v3 lock is authored against the current schema, not compiler-generated; no floating branch resolution or lock update allowed. Use only the latest qualified official Wang release; do not support older compiler syntax or retry obsolete compiler versions. Only claim actual measured runtime after pass. Tests nontrivial +90 source X, +90 Z basis and target +90 Y → 180° target Y, bind offsets preserved, unique mapping, bad norm, stale generation/time, gaps and post-close refusal. Additional focused buffered lifecycle tests include busy/release/revoke, partial late-joint failure without publication, stale ticket, wrong index and a bounded 256-joint/32-observation deterministic mapped-bind fixture. No real devices.

Actual exact official Mac arm64 v1.0.11 compiler SHA256
`da1e03b7ec26f5a51114ba8cb23aaad987791f16a361fcdc2c4cd2a0422f9f9b`,
target release receipt `7515e74d6a7ef41d7eb8e1fe5eaf632147aa6381407702826cabdab5a163d860`,
CWANG=0, isolated cache and Git-only PATH for immutable source verification.
Exact MediaDevices install `b6382d4ef02edff874bf79375434615fb938dcb7`;
wang.lock unchanged SHA256 `1935a57643bb7e7ac25d40930eff2dc92b8d1d3454688aa009ff2956e3e314d5`.
After moving Option reads from method signatures to ordinary typed functions,
strict ownership 0 (56 functions,2 modules) and source VM6/6, including
explicit Some(0)/None, stale/revoked lease and maximum-joint fixture.
Strict receipt `80334c96db628c8ba70bc5b601180533c3b63e6d6ac9aec5bb0a844327a509c1`;
VM receipt `e9c6a4bd538027a7a37d4dd3e6102b0b7064928c7d9db1a3b1169919ca136d16`.
### Official Linux x64 pure-controller qualification

Exact source checkpoint `05b48c6db86d0e46da37f66a953da878b6c14e8c`,
standard public Linux x64 hosted gate run `52745000264` attempt1, artifact
18239050379 (ZIP SHA256 `e86a82f19bb11be220156ab2d5ccbb370befcd999e287382e4bde21263427191`).
Actual Wang v1.0.11 target compiler SHA256
`6d9e46b347e4f833bdf36102db3267db7957fd7df71aff0c242ab5cf8816b5e2`,
scoped ELF provider in-tree-elf-experimental, CWANG=0, CLI-only static
Linux package (no host sidecar asserted). Exact MediaDevices dependency
and lock SHA unchanged. Strict ownership 0; six expected tests executed
and passed in **each** source VM, WBC and native lane (18/18 total).
Generated native SHA256
`8fd2bac1216373a69c349945c453ba8e8beaa3e2e04eef6f152c9b58bbc28e09`;
qualification receipt SHA256
`bb7baa29b36fc041dc55a4fcaf10c0f207b35bf8e3d7fcffdf437657970e51a4`.
No Mac WBC/native equivalence, other target, inference, latency, camera
or physical device qualification asserted; no stable package release.


## 中文

公开 MIT 开发阶段源码，正式 Wang 1.0.11 Mac 严格所有权检查与源 VM 6/6 已通过；Linux x64 严格检查及源 VM、WBC、原生三模式各 6/6 已通过（纯重定向控制器）。实际设备及推理仍未完成。首阶段仅提供显式标定的本地四元数旋转重定向、严格的骨骼拓扑和媒体帧身份检查。无摄像头激活、ML 推理、位置求解、IK 或自动上传/下载。共享 MediaDevices 固定到上述提交，禁止浮动解析或擅自更新锁。
