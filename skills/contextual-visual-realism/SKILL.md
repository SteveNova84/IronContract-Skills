---
name: contextual-visual-realism
description: Choose scene-appropriate original material and lighting realism cues with explicit performance and readability gates.
---

# Contextual visual realism

Choose what the scene needs, not every possible effect.

| Cue | Apply when useful | Avoid |
|---|---|---|
| Wetness variation | Lower roughness and vary darkening in damp areas, local low-point reflections | Uniform mirror ground |
| Ground detail | Cluster shared vegetation and small surface detail, preserve paths | Dense unique meshes, uniform patterns |
| Water depth | Depth-responsive color/transparency and restrained edge foam | Flat blue paint, altered gameplay depth |
| Close eye detail | Believable highlight and moist surface on visible close portraits | Costly eye detail at tiny screen size |
| Distance haze | Match sky and atmosphere, maintain readable silhouettes | Opaque global wash |
| Low side light | Shape-defining shadows in the appropriate dawn/dusk scene | Forced sunset everywhere |
| Thin material backlight | Subtle transmission for backlit vegetation or cloth | Whole-object emission |
| Surface ageing | Material-specific dirt, dust and edge wear by exposure | All-over noise, repeating grime |
| Environment reflections | Credible sky/ground reflections on metal | Mirror metal or per-prop probes |
| Local brightness | Restrained halo and nearby light for existing emitters | Everything glowing, unreadable UI |
| Familiar scale | Existing people, doors, vehicles, rulers and recognizable proportions | Distorted scale or gameplay camera changes |
| Warm/cool balance | Complementary ambient and local practical lights | Universal color grading |
| Sparse light shafts | A few coherent shafts where atmosphere and openings justify them | Full-screen beams, costly particles |
| Contact shade | Subtle soft occlusion beneath and between objects | Dirty black outlines |
| Focal blur | Noninteractive inspection or presentation with clear subject | Blurring player information |
| Tracks/marks | Only if specifically part of the approved visual scope and budget | Persistent geometry or decals merely for effect |
| Break repetition | Stable tile variation and broad material modulation | Unnecessary unique textures |
| Optical window depth | Shared inexpensive interior illusions for non-enterable facades | Building full unseen rooms |
| Motion blur | Optional restrained cosmetic presentation, reduced-motion support | Camera-turn blur, unreadability |
| Edge treatment | Reference-appropriate bevels, chips or normal detail where visible | Blanket rounding or excessive geometry |

Integrate one cue at a time. Preserve scene identity, existing gameplay geometry and controls. Reuse authoring data and cheap fallbacks, compare same-camera native baseline at close/normal/wide zoom, and measure frame times, bytes, memory and load cost. Reject expensive or intrusive effects whose visible benefit is not justified. All cues are independent suggestions, not required features.
