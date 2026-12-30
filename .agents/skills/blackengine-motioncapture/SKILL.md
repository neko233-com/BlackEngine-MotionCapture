---
name: blackengine-motioncapture
description: Develop the optional BlackEngine motion-capture and local pose-retarget module with explicit bounded ownership, calibrated quaternion math and honest provider qualification.
---

# BlackEngine MotionCapture

Read the repository AGENTS.md and README before editing. Public development checkpoint; official 1.0.11 Mac strict/source VM6/6 and Linux x64 strict/source VM6/WBC6/native6 actual for the pure controller; inference/physical device capability unqualified. MediaDevices is pinned in the authored v3 lock; never float or auto-update its branch.

## Architecture invariants

1. Capture frame ownership and OS permissions belong to the shared MediaDevices layer. Prefer owned buffers; bind provider, device, generation, timestamp and sequence. No default device access.
2. Inference is optional and isolated. It returns status and typed landmarks with coordinate conventions, validity and known/unknown confidence. A landmark position is not a quaternion rotation.
3. Joint solving explicitly validates calibrated geometry and refuses underdetermined/missing information. Retarget uses a single admitted topology and exact one-to-one parent-preserving map, explicit bind and basis rotations, finite normalized XYZW Hamilton quaternions, and unchanged target rest translations in the first rotation-only scope.
4. Precompute calibrated L/R factors by target joint, including mapped source bind. Keep quaternion math scalar float64; no temporary heap quaternion or unsupported float64 POD value struct. ApplyBuffered writes fixed private scratch, exposes only ordinary typed Option scalar functions OutputRotation/OutputTranslation/OutputMissing (stream as explicit borrowed argument, no sentinel or copy of arrays) with one live stream-local sequence lease, and refuses busy before mutation. Release/Close revoke reads. Never retain input or grow scratch in the hot path. Apply returns independent owned snapshots.
5. Successful frame application advances the stream exactly once. On malformed/foreign/stale/low-confidence input, reject without accepted-cursor or output-lease mutation (private inactive scratch may be partly written). Report gaps rather than inventing frames.
6. Do not claim ML, camera, hardware or performance support from synthetic math or mock providers. No network model fetch or private frame upload. Optional models require separately approved immutable artifact custody and licensing.

## Verification after source is qualified

Require exact adjacent `wang-toolchain.toml` version 1.0.11 and verify official v1.0.11 release artifact/checksum before commands; refuse any other compiler (maintainer gate until compiler-native enforcement). Use only the latest qualified official Wang compiler and explicit CWANG=0 on standard free public hosted runners. Check strict ownership, then focused synthetic tests: identity/bind pose, noncommuting rotation/basis, map/root/parent errors, nonfinite/low confidence, stale generation and sequence, unchanged state on rejection, closure, owned snapshot survival, stale/revoked leases, busy/late-joint failure, permuted source bind and deterministic maximum256-joint/32-frame reuse. Actual inference and physical hardware need distinct verification receipts. Do not create a release from unqualified source.
