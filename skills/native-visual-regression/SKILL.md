---
name: native-visual-regression
description: Compare real native screenshots and frame timing with matched workload, explicit capture scope and evidence-backed acceptance.
---

# Native visual regression

1. Record engine/version, GPU/driver, renderer, actual viewport dimensions, camera, scene identity, state, quality settings, frame cap and cache conditions.
2. Capture paired screenshots with the same scene, camera, controls and material state. Confirm image is neither black nor still covered by a transition. Inspect reference and candidate in context; use actual rendered photo bounds rather than logical layout coordinates when scaling/stretching occurs.
3. For unchanged assets, compare decoded exact pixels, max channel difference, local masks and changed regions. For an intentional visual improvement, choose a meaningful ROI and visual quality gate rather than demanding identical screenshots.
4. Repeat native render workloads, collect individual frame intervals and p50/p95/p99/worst or slow-frame counts. Distinguish headless CPU logic timings, GPU timing, actual frame pacing, offline renders and synthetic tests.
5. Check observable input-to-ready states, not just initialization events. Separate cold startup, cached repeated actions and transitions. Verify independent platform compatibility, normal-save safety and actual packaged boot.
6. Preserve original screenshots, raw logs, artifact identities and methodology. Be explicit about untested conditions. A test fixture is not a gameplay or production acceptance gate.

Don't use fake screen captures, averages alone or undocumented hardware/scene differences as proof of improvement.
