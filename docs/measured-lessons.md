# Selected measured development lessons

The values below summarize isolated Windows Godot 4.8 QA experiments on the project. Units are decimal MB; reported resource-call times are NOT full-game load times or FPS. They are useful examples, not universal budgets or guaranteed outcomes.

| Experiment | Measured result | Why it matters |
|---|---|---|
| Correct runtime package and exact texture sharing | A corrected 99.58 MB package became 74.48 MB after exact reference-aware sharing and exclusion of unnecessary historical metadata. | Counting raw files is not the same as measuring shipped bytes. Preserve assets and verify dependencies. |
| Short menu transition | Median usable visible-menu upper-bound launch time improved from 2.51 to 2.03 s at 1600×900; at 1280×800, 2.44 to 1.89 s. Final menu screenshots matched exactly. | The covering fade, not merely disk size, delayed usable input. Do not equate state readiness with visibility. |
| CPU-decoded high-quality lossy images | Seven 1600×900 texture imports went from 14.10 MB to 6.43 MB, but texture load calls increased from ~23.5 to ~45.6 ms and full-display fidelity decreased. | Smaller can be worse for loading and quality; reject tradeoffs that miss the objective. |
| Desktop GPU-compressed briefing images | Seven texture imports reduced from 14.10 to 10.08 MB; measured cache-ignore native packed resource-load calls fell from ~23.5 to ~0.9 ms; all source dimensions preserved. | Platform-specific GPU-ready formats can outperform CPU-decoded images. This was a supported desktop test only, not a Web recommendation. |
| Exact residual alias cleanup | Actual Windows PCK 70.46 → 66.14 MB, with no nonempty byte-identical duplicate payload groups in that particular audited package. Fourteen ordinary models and material-swatch comparisons produced 32/32 pixel-identical native before/after pairs. | Canonical paths + explicit dependency closure can avoid quality loss without stripping unique assets. |
| Verified standalone EXE | Original isolated 204.12 MB developer QA executable → 170.69 MB candidate. Both direct native menu boot resolutions passed; embedded pack checked exactly. | Separate player package size, executable size, and runtime memory. This is QA-only evidence, not a production release. |

## Testing discipline

The native fixture ran at 1600×900 and 1280×800 on a GTX 1080 using Godot 4.8 Forward+ Vulkan. The whole game's actual playability, cold startup, frame pacing under full gameplay, Web compatibility and runtime memory are separate gates. No raw project data, private images, source files or proprietary assets are published here. Reproduce the methods on your own project and hardware.
