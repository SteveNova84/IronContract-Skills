---
name: storage-and-loading
description: Measure actual game export and installed sizes, memory footprint and player-visible loading; reduce unnecessary data without degrading useful quality.
---

# Storage and loading

1. Establish source size, packaged payload, installed bytes, actual RAM/VRAM and load-to-usable-input separately. Save the exact baseline hash, platform, configuration and export manifest.
2. Inventory actual exported members and hash exact payloads. Find duplicates and development-only metadata. Trace resource references, dynamic paths, import mappings and dependency closure before any exclusion.
3. Preserve unique sources, provenance and recovery artifacts. Keep canonical resource paths, use stable aliases only when the source bytes and relevant import settings match. Revalidate alias equality after authoring changes.
4. Separate initialization, resource decoding, transition/fade, first displayed frame and usable input. Measure cold and warm, repeated runs, median/tails and worst. Avoid blank overlays that obscure a ready UI.
5. Try bounded reuse, platform-appropriate compression or asynchronous preloading only after measuring the cost and avoiding unnecessary memory residency. Keep quality-sensitive UI lossless as needed.
6. Export and verify real package bytes, exact expected dependency changes, valid boot, native appearance and relevant input behavior. Capture failures and retain a reversible baseline.

A smaller source file may create a larger imported resource. A smaller download may load slower. Per-resource timing is not whole-game loading. Do not claim zero latency; use hardware-specific measured budgets and reduce visible stalls.
