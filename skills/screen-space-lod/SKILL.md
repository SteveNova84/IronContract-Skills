---
name: screen-space-lod
description: Design and validate visual level of detail by projected pixel size with stable pivots, resource sharing, hysteresis and measured frame pacing.
---

# Screen-space LOD

Use actual on-screen coverage, not world distance alone, especially with an orthographic or zoomable camera.

1. Define high-detail master, normal play tier and distant tiers. Decide which silhouettes, landmarks and material partitions must survive. Keep pivots, placement, object identity and collision independent from visual choices.
2. Fit simplification to projected pixel size. Retain conspicuous thin geometry until its visual contribution is genuinely negligible. Bake minor surface detail rather than multiplying tiny geometry at every distance.
3. Use hysteresis or blended transition boundaries to avoid oscillation, pops and stalls. Reuse resident resources and common materials where warranted; avoid loading or constructing a new resource every zoom change.
4. Compare frozen baseline versus simplified forms at the same camera, scale and lighting. Check silhouette intersection/union, local features, shading seams and distance-specific visibility. A passing average does not override an important feature error.
5. Measure native frame intervals across stationary and changing camera workloads, representative instance densities, draw/primitive counts where available, resource residency and package size. Keep cold/warm conditions separate.

Every new asset family needs an appropriate threshold, not a universal triangle target. Do not degrade collision or gameplay systems to optimize visual rendering.
