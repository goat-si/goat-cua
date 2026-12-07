# Hyprland plugin requalification, 2026-12-07T20:14:12Z

CI requalification of the Cua Hyprland plugin per Hyprland build. Not native certification and not a package: the reviewed kit/profile process stays the release gate.

| Channel | Hyprland | ABI key | Plugin (refs) | Build | CTest | Load | Input smoke | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| arch | 0.57.2-3 | `7ff74fb14539f042` | main (`48b1b7fa3712`) | pass | pass (21/21) | pass | pass | pass |
| arch | 0.57.2-3 | `7ff74fb14539f042` | cua-driver-rs-v0.38.0 (`aa330aebe172`) | **FAIL** | n/a | n/a | n/a | **FAIL** |
| omarchy-edge | 0.57.2-3 | `7ff74fb14539f042` | main (`48b1b7fa3712`) | pass | pass (21/21) | pass | pass | pass |
| omarchy-edge | 0.57.2-3 | `7ff74fb14539f042` | cua-driver-rs-v0.38.0 (`aa330aebe172`) | **FAIL** | n/a | n/a | n/a | **FAIL** |
| omarchy-rc | 0.57.2-12 | `391499c4e6331260` | cua-driver-rs-v0.38.0 (`aa330aebe172`) | **FAIL** | n/a | n/a | n/a | **FAIL** |
| omarchy-rc | 0.57.2-12 | `391499c4e6331260` | main (`48b1b7fa3712`) | **FAIL** | n/a | n/a | n/a | **FAIL** |
| omarchy-stable | 0.57.2-12 | `391499c4e6331260` | cua-driver-rs-v0.38.0 (`aa330aebe172`) | **FAIL** | n/a | n/a | n/a | **FAIL** |
| omarchy-stable | 0.57.2-12 | `391499c4e6331260` | main (`48b1b7fa3712`) | **FAIL** | n/a | n/a | n/a | **FAIL** |

## Header and module hashes

| Hyprland | Binary SHA-256 | Header inventory SHA-256 | GCC | Module SHA-256 | Plugin tree |
| --- | --- | --- | --- | --- | --- |
| 0.57.2-12 | `` | `` |  | `` | `48b1b7fa3712` |
| 0.57.2-12 | `` | `` |  | `` | `aa330aebe172` |
| 0.57.2-3 | `09abd35f7e5dd720c742d40f24fa9a0f458b0365b2b9b1bcfd04c7f639ce9335` | `3287ddd09b7bc46cc63e22a79daa55b1dfb9fb8f5a1c71d83ead220309033b6e` | 16.2.1 20260810 | `ee022cb98319f4557fcb93b47620c6d8106daa5d40b59dc87e09e4b0e157f37f` | `48b1b7fa3712` |
| 0.57.2-3 | `09abd35f7e5dd720c742d40f24fa9a0f458b0365b2b9b1bcfd04c7f639ce9335` | `3287ddd09b7bc46cc63e22a79daa55b1dfb9fb8f5a1c71d83ead220309033b6e` | 16.2.1 20260810 | `` | `aa330aebe172` |

Upstream Hyprland: [v0.57.2](https://github.com/hyprwm/Hyprland/releases/tag/v0.57.2) (packaged).

Omarchy `cua-hyprland-plugin 0.47.8-19` on omarchy-edge: installable.

Omarchy `cua-hyprland-plugin 0.47.8-15` on omarchy-rc: installable.

Omarchy `cua-hyprland-plugin 0.47.8-15` on omarchy-stable: installable.
