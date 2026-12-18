# Changelog

## 0.1.3 — 2026-12-18

- Polish the interface: cards line up with the header and footer, setting controls sit centred on their titles, card padding and button padding are even, the page selector slides between pages, and the window cross-fades when the KDE palette changes. Motion follows Plasma's animation speed.
- Explain that `ENABLE_LAYER_MESA_ANTI_LAG` does nothing without Mesa's separate anti-lag layer; Mesa 26.3+ RADV supports `VK_AMD_anti_lag` without it.
- Read `mesa_glthread` as Mesa does: only `true` and `false` count, other values are shown as invalid.
- Open the window with no overrides, and say why, when `profile.json` cannot be read.
- Ignore layer manifest variable names that are not valid shell names, and remove temporary files after a failed write.
- Remove the Graphics Pipeline Library (`RADV_PERFTEST=gpl`) and memory fault (`RADV_DEBUG=nomemfault`) controls: current Mesa documents neither flag. Saved overrides for them are kept but no longer exported.
- Label values inherited from the application's own session file, and stop writing a flag back into that file after its override was removed.
- Enable a Vulkan layer with the value from its manifest's `enable_environment`, instead of always `1`.
- Do not pass the AppImage runtime's `APPIMAGE`, `APPDIR`, `ARGV0` and `OWD` variables to applications launched from the AppImage.

## 0.1.2 — 2026-11-06

- Allow Anti-Lag and Low Latency Layer session settings when their disable variables are absent, while protecting sessions that inherit a disable variable.
- Update GitHub Actions artifact upload and download dependencies.

## 0.1.1 — 2026-10-22

- Remove layer-disabling environment variables when enabling Anti-Lag or Korthos, including inherited `0` and empty values.
- Match Vulkan Loader's presence-based disable precedence in the UI, and use `env -u` in Steam options.
- Reject session exports requiring variable removal, preserving existing files and explaining the supported Launch/Steam alternatives.
- Add real child-environment, Steam execution and optional live Vulkan Loader regression checks.
- List every AMD GPU, including integrated, discrete and 3D controllers, with sysfs fallback and refresh support.
- Update the tuning headline and detected-theme label.

## 0.1.0 — 2026-10-21

- English Rust + Slint interface using Material 3 components and KDE palette integration.
- Inherited environment values, explicit unknown defaults and manual per-setting overrides.
- Optional Korthos Low Latency Layer discovery and conditional visibility.
- Profile persistence, command launching, Steam options and user-session export.
- Animated switches, content-sized buttons and consistent card geometry.
- Original SVG icon, per-user installer, documentation screenshots and source packaging.
- Unit, command-line, packaging, animation and rendered layout checks.
