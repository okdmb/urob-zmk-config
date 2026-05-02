# Graph Report - .  (2026-05-03)

## Corpus Check
- Corpus is ~4,278 words - fits in a single context window. You may not need a graph.

## Summary
- 18 nodes · 8 edges · 10 communities detected
- Extraction: 0% EXTRACTED · 100% INFERRED · 0% AMBIGUOUS · INFERRED: 8 edges (avg confidence: 0.86)
- Token cost: 3,564 input · 824 output

## Community Hubs (Navigation)
- [[_COMMUNITY_Eyelash Corne Config|Eyelash Corne Config]]
- [[_COMMUNITY_Numword Auto Layer|Numword Auto Layer]]
- [[_COMMUNITY_Smart Mouse Layer|Smart Mouse Layer]]
- [[_COMMUNITY_Swapper Tri-State|Swapper Tri-State]]
- [[_COMMUNITY_Homerow Mods|Homerow Mods]]
- [[_COMMUNITY_Leader Key|Leader Key]]
- [[_COMMUNITY_Default Layer|Default Layer]]
- [[_COMMUNITY_Nav Layer|Nav Layer]]
- [[_COMMUNITY_Hyper Key|Hyper Key]]
- [[_COMMUNITY_Local Build Env|Local Build Env]]

## God Nodes (most connected - your core abstractions)
1. `eyelash_corne module` - 2 edges
2. `Numword` - 2 edges
3. `Layer NUM` - 1 edges
4. `Layer MOUSE` - 1 edges
5. `Home Row Mods Left` - 1 edges
6. `42 Key Matrix Layout` - 1 edges
7. `eyelash_corne build targets` - 1 edges
8. `zmk-auto-layer module` - 1 edges
9. `zmk-tri-state module` - 1 edges
10. `zmk-leader-key module` - 1 edges

## Surprising Connections (you probably didn't know these)
- `Numword` --conceptually_related_to--> `Layer NUM`  [INFERRED]
  readme.md → config/layers.h
- `Smart-Mouse` --conceptually_related_to--> `Layer MOUSE`  [INFERRED]
  readme.md → config/layers.h
- `Timeless Homerow Mods` --conceptually_related_to--> `Home Row Mods Left`  [INFERRED]
  readme.md → config/defines.h
- `42 Key Matrix Layout` --conceptually_related_to--> `eyelash_corne module`  [INFERRED]
  config/eyelash_matrix.h → config/west.yml
- `eyelash_corne module` --conceptually_related_to--> `eyelash_corne build targets`  [INFERRED]
  config/west.yml → build.yaml

## Hyperedges (group relationships)
- **ZMK Custom Modules** — west_zmk_auto_layer, west_zmk_tri_state, west_zmk_leader_key [INFERRED 0.90]

## Communities

### Community 0 - "Eyelash Corne Config"
Cohesion: 0.67
Nodes (3): eyelash_corne build targets, 42 Key Matrix Layout, eyelash_corne module

### Community 1 - "Numword Auto Layer"
Cohesion: 0.67
Nodes (3): Layer NUM, Numword, zmk-auto-layer module

### Community 2 - "Smart Mouse Layer"
Cohesion: 1.0
Nodes (2): Layer MOUSE, Smart-Mouse

### Community 3 - "Swapper Tri-State"
Cohesion: 1.0
Nodes (2): Swapper, zmk-tri-state module

### Community 4 - "Homerow Mods"
Cohesion: 1.0
Nodes (2): Home Row Mods Left, Timeless Homerow Mods

### Community 5 - "Leader Key"
Cohesion: 1.0
Nodes (2): Leader Key Usage, zmk-leader-key module

### Community 6 - "Default Layer"
Cohesion: 1.0
Nodes (1): Layer DEF

### Community 7 - "Nav Layer"
Cohesion: 1.0
Nodes (1): Layer NAV

### Community 8 - "Hyper Key"
Cohesion: 1.0
Nodes (1): HYPER Modifier

### Community 9 - "Local Build Env"
Cohesion: 1.0
Nodes (1): Local Build Environment

## Knowledge Gaps
- **16 isolated node(s):** `Layer DEF`, `Layer NUM`, `Layer NAV`, `Layer MOUSE`, `HYPER Modifier` (+11 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **Thin community `Smart Mouse Layer`** (2 nodes): `Layer MOUSE`, `Smart-Mouse`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Swapper Tri-State`** (2 nodes): `Swapper`, `zmk-tri-state module`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Homerow Mods`** (2 nodes): `Home Row Mods Left`, `Timeless Homerow Mods`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Leader Key`** (2 nodes): `Leader Key Usage`, `zmk-leader-key module`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Default Layer`** (1 nodes): `Layer DEF`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Nav Layer`** (1 nodes): `Layer NAV`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Hyper Key`** (1 nodes): `HYPER Modifier`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Local Build Env`** (1 nodes): `Local Build Environment`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Are the 2 inferred relationships involving `eyelash_corne module` (e.g. with `eyelash_corne build targets` and `42 Key Matrix Layout`) actually correct?**
  _`eyelash_corne module` has 2 INFERRED edges - model-reasoned connections that need verification._
- **Are the 2 inferred relationships involving `Numword` (e.g. with `zmk-auto-layer module` and `Layer NUM`) actually correct?**
  _`Numword` has 2 INFERRED edges - model-reasoned connections that need verification._
- **What connects `Layer DEF`, `Layer NUM`, `Layer NAV` to the rest of the system?**
  _16 weakly-connected nodes found - possible documentation gaps or missing edges._