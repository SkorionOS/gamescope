# SKOS Gamescope 3.17.4 migration

The production branch sk-gamescope at d465650e (3.16.31.sk1) is merged with
Valve tag 3.17.4 (ee46987d). Preserve the prior tag and branch history.
The package release must wait for the exact candidate source build and tests.

- Upstream now includes the nested touch frame forwarding fix (566039670),
  Steam/X focus corrections, fixed/VRR pacing improvements and present timing.
  Both the native touch path and Steam's per-game left-click emulation remain
  intact. No default touch mode change. The report after a Steam client update
  still requires a real device and the runtime STEAM_TOUCH_CLICK_MODE value.
- Preserve SKOS custom refresh rates (known display Lua profiles win),
  rotation compatibility, pointer switches, Steam/QAM hotkeys, DPMS and
  half-rate Steam UI policy. Retain the previous requested FPS and upstream
  CLI base limit through refresh-cycle changes.
- Preserve pre-colorop AMD LUT/CTM property checks and Intel persistent
  color adjustment fallback; the upstream DRM color pipeline and regamma
  capability remain independent. Keep the NVIDIA present-wait workaround
  with scoped chain restoration alongside upstream present timing.
- Preserve the upstream timer lock/pre-wake scheduling and SKOS timerfd drain;
  DPMS changes cannot reuse a stale repeated composite.
- Adopt upstream nested Wayland input implementation, including keyboard
  ownership and new touch frame handling. Retain and adapt the offline input
  and display regression suites, including colorop capability and touch frames.
- Upstream now pins libliftoff 47b903e6a0c018852ff327ececba2e9ad8c62c37
  from matte-schwartz/libliftoff. Its git object was verified reachable from
  that remote. Packager must use this source (not emersion/libliftoff) and
  the pinned vkroots submodule, with current Vulkan headers.

Cloud source-level checks: SKOS policy executable, display compatibility
(4 suites), input compatibility (24 CLI cases, pointer policy, physical
hotkeys and nested touch lifecycle/frame) passed. Full package-configuration
CI and hardware rendering, VRR, HDR, input and session regression tests are
separate acceptance gates. No claim of physical testing.

Both deployed Gamescope session fork branches have no commits behind their
ChimeraOS upstream branches. Their existing CLI parameters remain supported.
