---
name: narrative-choice-validation
description: Design and test authored choice-driven narrative graphs, persistent consequences and meaningful interactions without exposing hidden state as arbitrary scores.
---

# Narrative choice validation

- Begin with an existing setting, known versus unknown facts, motives, and the intended decision-to-consequence graph. Keep every meaningful branch explicit and reviewable.
- Make small meaningful authored interactions support a larger purpose: discovery, witness verification, comparing records, logistics problems and decisions with tradeoffs. Avoid repeated generic interaction prompts as the only interaction.
- Record prerequisites, choice IDs, state transitions, consequences, available future options and terminal states. Preserve persistence and do not rely on elapsed time if the story is explicitly choice-driven.
- Validate reachability, contradictory flags, missing or repeated events, state migration, legitimate alternate paths and consistency after save/resume. Test deterministic replay with synthetic or temporary isolated saves.
- Communicate hidden relationships through credible authored text/behavior where intended; do not expose scores unless approved.

A flowchart proves design intent, not implemented narrative or saved-state correctness. Author and validate the smallest playable pilot before expanding the entire campaign.
