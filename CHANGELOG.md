# Changelog

All notable changes are listed here. See `VERSIONING.md` for the versioning rules.

## Unreleased

- MolmoAct2: convert actions to physical units in float32. With bfloat16 weights, joint angles in degrees were rounded to steps of 0.5 above 64 and 1 above 128 (in the checkpoint's joint frame).
- Local runtime: a missing or invalid camera or state returns `INVALID_REQUEST` naming it, instead of `INFERENCE_FAILED: Local inference failed`.
- SO101 adapters: log a warning when the first joint state of a session looks like radians or LeRobot's earlier SO100 frame.

## v1.0.1 — 2026-12-17

First versioned baseline. No functional change from the previous `main`; this release adds the versioning policy and aligns the package version with the tag.

### Impact on stations
- Stations can now pin `v1.0.1`. Run a tagged release instead of an untracked copy.

### Impact on model owners
- Pin `v1.0.1` of the SDK. Any `1.0.x` SDK is compatible with stations running client `1.0.x`.
