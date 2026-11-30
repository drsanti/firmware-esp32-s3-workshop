# Agent guidance — firmware-esp32-s3-workshop

> **macOS continuation (2026-11-16):** read the [current agent handoff](../robotos/docs/MACOS-COORDINATE-HANDOFF.md)
> before building or shipping. New work is uncommitted; recover the private source
> transfer/working trees first. Git pull alone is insufficient. Old Mac smoke does
> not certify the new feature; no automatic commit/push/publication is authorized.



## Generic frame API and runtime integration (2026-11-16)

Source contract: [frame API spec](../robotos/docs/specs/coordinate-frames.md)
and [ADR 0029](../robotos/docs/adr/0029-configurable-coordinate-conventions.md).
Canonical access is `object.frame.directions`, alias `.dirs`; F/B/L/R/U/D
alias the full direction names. `.axes.X/Y/Z` is the local basis; `.convention`
is metadata. No robot.F, robot.axes.F, .dir or implicit world/frame globals.

Implemented in robotos source: local immutable values, explicit node startup
files, immutable/idempotent declarations and read-only UUID queries via
`/{UUID}/_axes` (coordinates/v1 proto). CLI axes list/get reads running nodes;
configure edits a file and requires restarting opted-in apps. Frames default
to none; a node convention does not reinterpret existing payloads. Metadata
is self-reported, not authentication or a physical transform.

Source update 2026-11-16: host quantity bindings, immutable node/topic/schema
contracts, strict authority-filtered subscriptions, graph/inspector hints and
same-origin vector/quaternion/3x3 vector-covariance conversion are implemented.
Simulator --coordinates-file adds separate Y-up profile topics; legacy warehouse
XY/Z-yaw and sensor/body semantics remain compatible. Quaternion conversion is
C_parent R C_child^-1; physical TF and pose/Euler covariance are not implemented.
Browser has local frame/basis math only. Gateway adapters, recording metadata,
live rebuilt-simulator lesson smoke and feature packages remain pending. Earlier
student bundles lack the new API. Reuse the shared core config parser and spec;
never clear a publisher contract when its endpoint closes.
