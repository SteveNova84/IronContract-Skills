---
name: texture-import-and-sharing
description: Deduplicate identical textures and test Godot texture formats against actual native quality, packaged bytes and resource-load cost.
---

# Texture import and sharing

- Compare original decoded dimensions, source hash, import parameters, color-space/data role and actual imported payload. Exact byte matches are candidates, not automatically removable duplicates.
- Trace embedded relative texture URIs, material resources, runtime path construction and import UIDs. Only rebind verified equivalent aliases; preserve original asset files and attribution. Rebind affected model image references without changing geometry, transforms or other material properties.
- Test export exclusions for unused alias paths only. Audit expected removed/added members and unchanged payloads. Verify all canonical resource names resolve, including fallback names and dynamic material paths.
- For opaque full-resolution surface/image assets, compare lossless, lossy and hardware-ready profiles using actual importer output. Compression blocks, color handling, normal maps, alpha, mipmaps and platform support matter. Do not blanket-convert UI art, text, transparent images or every asset.
- Measure visual quality at actual projected display size, close view, and real native renderer. Use decoded image comparisons and in-scene inspection. Check load-to-input, resource-call duration, memory and package bytes separately. Preserve a verified fallback for Web and unsupported devices.
- When alias bytes or parameters diverge, the equality gate fails: restore distinct visuals and update dependency records.

Do not ship a compressed profile solely because it is smaller. GPU-ready formats may save decoding time but are device-dependent; check native capabilities and actual exports.
