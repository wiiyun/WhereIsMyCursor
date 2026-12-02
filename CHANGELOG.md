# Changelog

## 0.1.1 — 2026-12-02 (Public preview)

- 修复双屏之间来回晃动鼠标时无法触发指针放大的问题。
- 指针放大后跨过屏幕边界时，放大动画保持连续。两块屏幕的缩放比例不同时，也会按移动量连续计算晃动。

- Fixed shake-to-enlarge when the pointer moves back and forth across two displays.
- Kept the enlargement animation continuous across display boundaries, including displays with different scaling settings.

## 0.1.0 — 2026-10-30 (Public preview)

First public preview; compatibility testing across systems and applications is ongoing.

- Added configurable post-shake hold duration (default 0.35 seconds).
- Added built-in Chinese and English selected by Windows display language.
- Settings apply immediately and save automatically.
- Default sensitivity is 0.8; each slider has a Default button and numeric input.
- Refined the compact settings layout and clarified slider descriptions.
- Wheel up increases slider values; wheel down decreases them.
- Added MIT licensing, publishing documentation and source/portable packaging.
- Unified application and package versioning through the root VERSION file.
