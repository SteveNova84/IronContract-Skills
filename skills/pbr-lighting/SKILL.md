---
name: pbr-lighting
description: Calibrate physically plausible original environment materials and lighting in a matched-camera neutral art workflow.
---

# PBR and lighting

- Freeze camera, scene scale, material identity, renderer, exposure, tone transform, sample settings and asset hashes before comparisons.
- Start with neutral swatches and a coherent sky or environment map. Separate painted, exposed metal, concrete, soil, snow and glass response. Use color maps as color data and normal/roughness/metallic/occlusion as appropriate noncolor data.
- Check tangent-space convention and normal direction, UV scale, material roughness and contact shading. Reflections need believable surroundings; avoid indiscriminate gloss or black clay.
- Add scene-appropriate key and fill, then exposure/tone mapping. Compare clear and overcast where relevant. Keep shadow contrast, details and terrain readability. Treat weathering or moisture as localized material variation.
- Inspect fixed same-camera close and normal play views; distinguish offline rendering, actual native renderer and unsupported Web profiles. Never transfer physical light values between different engines without understanding their units and transforms.

Use only original or appropriately licensed assets and maintain provenance. Do not hide geometry defects with post-processing or claim native performance from a static beauty render.
