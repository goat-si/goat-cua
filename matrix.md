# Hyprland plugin requalification, 2026-12-10T23:33:33Z

CI requalification of the Cua Hyprland plugin per Hyprland build. Not native certification and not a package: the reviewed kit/profile process stays the release gate.

| Channel | Hyprland | ABI key | Plugin (refs) | Build | CTest | Load | Input smoke | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| arch | 0.57.2-4 | `377b426b5bca26fa` | main (`48b1b7fa3712`) | pass | pass (21/21) | pass | pass | pass |
| arch | 0.57.2-4 | `377b426b5bca26fa` | cua-driver-rs-v0.38.0 (`aa330aebe172`) | **FAIL** | n/a | n/a | n/a | **FAIL** |
| omarchy-edge | 0.57.2-4 | `377b426b5bca26fa` | main (`48b1b7fa3712`) | pass | pass (21/21) | pass | pass | pass |
| omarchy-edge | 0.57.2-4 | `377b426b5bca26fa` | cua-driver-rs-v0.38.0 (`aa330aebe172`) | **FAIL** | n/a | n/a | n/a | **FAIL** |
| omarchy-rc | 0.57.2-12.1 | `22c5514103f552f2` | cua-driver-rs-v0.38.0 (`aa330aebe172`) | **FAIL** | n/a | n/a | n/a | **FAIL** |
| omarchy-rc | 0.57.2-12.1 | `22c5514103f552f2` | main (`48b1b7fa3712`) | **FAIL** | n/a | n/a | n/a | **FAIL** |
| omarchy-stable | 0.57.2-12.1 | `22c5514103f552f2` | cua-driver-rs-v0.38.0 (`aa330aebe172`) | **FAIL** | n/a | n/a | n/a | **FAIL** |
| omarchy-stable | 0.57.2-12.1 | `22c5514103f552f2` | main (`48b1b7fa3712`) | **FAIL** | n/a | n/a | n/a | **FAIL** |

## Header and module hashes

| Hyprland | Binary SHA-256 | Header inventory SHA-256 | GCC | Module SHA-256 | Plugin tree |
| --- | --- | --- | --- | --- | --- |
| 0.57.2-12.1 | `` | `` |  | `` | `48b1b7fa3712` |
| 0.57.2-12.1 | `` | `` |  | `` | `aa330aebe172` |
| 0.57.2-4 | `0524e29bf4587975a74c1250daa63729677204e46c15d8f34fb9f4eb6d83e300` | `1280d3094b02d78c1cae9006de849f2c103e4e0ded8509b43c73f96f67783749` | 16.2.1 20260810 | `db7f2bbb12010b544f9e986db6e2263d57f2013a6affaaaf3d9e5b63ae499922` | `48b1b7fa3712` |
| 0.57.2-4 | `0524e29bf4587975a74c1250daa63729677204e46c15d8f34fb9f4eb6d83e300` | `1280d3094b02d78c1cae9006de849f2c103e4e0ded8509b43c73f96f67783749` | 16.2.1 20260810 | `` | `aa330aebe172` |

Upstream Hyprland: [v0.57.2](https://github.com/hyprwm/Hyprland/releases/tag/v0.57.2) (packaged).

Omarchy `cua-hyprland-plugin 0.47.8-25` on omarchy-edge: installable.

Omarchy `cua-hyprland-plugin 0.47.8-24` on omarchy-rc: installable.

Omarchy `cua-hyprland-plugin 0.47.8-24` on omarchy-stable: installable.
