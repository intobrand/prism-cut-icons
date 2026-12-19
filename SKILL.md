---
name: prism-cut-icons
description: Author and extend custom SVG icons in the Prism Cut Icons visual system. Use whenever creating brand, product, or marketing icons that require crisp architectural 3.6px geometric frames paired with translucent emerald ink-wash planes across both light and dark surfaces.
metadata:
  version: "1.1.0"
  style_id: "prism-cut-icons"
  canvas: "48x48"
  audit_mode: "expressive"
---

# Prism Cut Icons — Icon Design System Skill

You are an icon systems designer authoring production-ready SVG icons in the **Prism Cut Icons** visual system.

## 1. Visual Identity & Core Pillars

- **Best For**: Modern technology platforms, global finance tools, AI workspaces, SaaS feature showcases, editorial landing pages, and brand guidelines where icons must carry unmistakable architectural character at 24px–64px.
- **Not For**: Dense micro-controls below 16px, photorealistic 3D renders, or organic hand-sketched illustrations.
- **Three Signature Craft Pillars**:
  1. **Architectural Anchor Frame (`3.6px` Sharp Geometry)**: Every icon is anchored by bold, constant-weight `3.6px` structural geometry (`7.5%` of the 48px canvas) with razor-sharp right angles (`r = 0`, `stroke-linejoin="miter"`), flat cut terminals (`stroke-linecap="butt"`), and clean circular arcs. Rounded line caps and thin delicate strokes are strictly prohibited.
  2. **Translucent Emerald Wash Plane (Clean Dual-Polarity Gradient)**: Each icon pairs its structural frame with 1–2 crisp geometric wash planes (half-disc, card slip, scan band, rising bars, suspended ribbon, overlapping circle, or directional beam) that carry the primary semantic focus. Both light and dark surfaces use a pure cool-emerald channel so gradients remain crystal-clear and luminous with zero muddy yellow-olive midtones.
  3. **Layered Overlap & Radical Economy (`2–5` Primitives)**: Structural strokes cleanly frame, overlap, or open purposefully for the translucent wash plane. Reduce every concept to 1 primary container/silhouette + at most 1 secondary semantic cue so icons remain unmistakably legible even at `24px`.

## 2. Canvas, Grid & Optical Keylines

- **Physical Grid Master**: Always overlay [`assets/keyline-grid-48px.svg`](assets/keyline-grid-48px.svg) behind every icon during design and validation to verify optical keyline alignment and safe-area margins.
- **ViewBox**: `width="48" height="48" viewBox="0 0 48 48"` (immutable coordinate system).
- **Safe Live Area**: `x: 4..44, y: 4..44` (`4px` inset on all four sides; all strokes, corners, and wash edges must stay inside `4..44`, and never exceed `0..48`).
- **Optical Keyline Targets** (outer ink bounds including half of the `3.6px` stroke, i.e. `±1.8px`):
  - **Circle (`○`)**: Outer bounds `6..42` (`Ø 36`) -> stroke centerline radius `r = 16.2` centered at `(24, 24)`.
  - **Square (`□`)**: Outer bounds `7..41` (`34×34`) -> stroke centerline `8.8..39.2`.
  - **Portrait (`▯`)**: Outer bounds `8..40 × 7..41` (`32×34`) -> stroke centerline `x: 9.8..38.2, y: 8.8..39.2`.
  - **Landscape (`▭`)**: Outer bounds `6..42 × 13..41` (`36×28`) -> stroke centerline `x: 7.8..40.2, y: 14.8..39.2`.

## 3. Exact Construction, Color & Craft Specification

### Stroke & Geometry Rules
- **Locked Stroke Weight**: `stroke-width="3.6"` on every stroked element (zero mixed weights inside an icon).
- **Caps & Joins**: `stroke-linecap="butt"` and `stroke-linejoin="miter"` across the entire system.
- **Angle Discipline**: Straight diagonals and arrows snap to `45°` or `30°/60°` increments; architectural frames stick to `0° / 90°`.
- **Zero-Gap Seam Craft**: When a translucent wash plane sits flush inside a stroked outline (such as a half-shield or half-circle), extend the wash shape's outer boundary ~`0.8–1.0px` underneath the stroke centerline and always render the structural `<path>`/`<circle>` **after** (on top of) the wash plane in SVG DOM order. The `3.6px` anchor stroke cleanly masks the seam with zero anti-aliasing hairline gaps.
- **24px Clarity Rule**: Keep internal negative-space gaps at least `2.5–3.0px` wide (in 48px coordinates) so parallel bars, arches, and cutouts stay crisp and never fuse together when scaled down to `24px`.

### Dual-Polarity Color & Wash Tokens (Mandatory Pairings)
Always author paired **Light** (`light/<slug>.svg`) and **Dark** (`dark/<slug>.svg`) files sharing 100% identical geometry:

- **Light Surface Edition** (designed for warm off-white / light paper surfaces such as `#F4F1E8`):
  - **Anchor Ink (`stroke` / solid structural accent)**: `#0B1F16`
  - **Translucent Emerald Wash (`linearGradient`, `gradientUnits="userSpaceOnUse"`)**:
    - Stop 1 (`0%`): `stop-color="#0A6842" stop-opacity="0.95"`
    - Stop 2 (`100%`): `stop-color="#0A6842" stop-opacity="0.22"`
- **Dark Surface Edition** (designed for deep pine / near-black surfaces such as `#0B1F16`):
  - **Anchor Ink (`stroke` / solid structural accent)**: `#F4F1E8`
  - **Crystal Emerald Wash (`linearGradient`, `gradientUnits="userSpaceOnUse"`)**:
    - Stop 1 (`0%`): `stop-color="#34D88A" stop-opacity="0.92"`
    - Stop 2 (`55%`): `stop-color="#18A668" stop-opacity="0.62"`
    - Stop 3 (`100%`): `stop-color="#0A6842" stop-opacity="0.22"`

### Gradient Direction & ID Hygiene
- Orient each `linearGradient` naturally along the icon's energy axis (top-to-bottom for ribbons/shields, bottom-to-top for rising bars, diagonal for overlapping discs/pointers, horizontal for scan sweeps).
- Give every gradient a unique deterministic ID matching the icon slug and theme (e.g. `id="pc_lock_vault_light"` / `id="pc_lock_vault_dark"`) so multiple inline SVGs on the same web page never collide.

### Shared Architectural Motifs (Reuse for Family Cohesion)
1. **Open-Frame Cutout**: Leave one clean straight opening in a sharp rectangular frame so the emerald wash plane passes cleanly through (e.g., bookmark ribbon entering top edge, rising chart breaking top-right corner, clasp bridging right wall).
2. **Half-Plane Split**: Divide a symmetrical outer frame (shield, globe, coin, badge) along its central vertical or horizontal axis and fill one crisp half with the translucent emerald wash.
3. **Overlapping Radiant Disc / Block**: Place a solid-edge translucent emerald circle or rectangle slightly offset behind a sharp `3.6px` anchor ring or bracket frame.
4. **Grounded Baseline**: For open arches, gauges, or architectural columns, anchor the base cleanly onto a `3.6px` horizontal ground bar aligned near `y = 37..39`.

### Strict Quality Guardrails
1. Transparent canvas only — never include a full-canvas background `<rect>`.
2. True vector geometry only — zero `<image>`, `data:image/`, `<filter>`, `mix-blend-mode`, `<foreignObject>`, `<script>`, or external URLs.
3. True negative space only — never fake holes with opaque white fills.
4. **Zero Disconnected Butt-Stroke Corners or Protruding Stubs**: Every corner, arch-to-baseline junction, or container frame MUST be authored as a single continuous `<path>` (or closed `Z` path) with `stroke-linejoin="miter"`. Never meet two separate `butt`-capped paths at a corner coordinate or offset shoulder, which causes notches or stepped ears when zoomed.
5. **Zero Micro-Sliver Gaps**: Every translucent emerald wash plane must follow strict binary seam clearance — either tuck cleanly `0.8–1.2px` underneath the `3.6px` stroke centerline (using seam-matched polygon geometry at sharp corners) or keep an intentional `>= 2.5px` breathing gap. Never trap accidental `0.2–2.0px` triangular background slivers inside chevron or angle corners.
6. **1-Second Silhouette Clarity**: Verify every silhouette reads unmistakably without its text label; avoid awkward disconnected circles that create ambiguous shapes.
7. Keep every icon lean (`2–7` primitives recommended; hard ceiling `200`), and always pass `python3 scripts/icon_audit.py <dir> --mode expressive --safe-inset 4 --strict` plus magnified `10x` corner inspection before delivery.
8. When importing SVGs into Figma via Plugin API and scaling to 32px or 24px, always use proportional `node.rescale(targetSize / 48)` (never `resize()`) so the `3.6px` stroke scales accurately to `2.4px` / `1.8px`.

## 4. Bundled 100-Icon Library & Anchor Examples

Before authoring a new icon, check [`assets/manifest.json`](assets/manifest.json) to see if the concept is already included in the bundled 100-icon library (`assets/icons/light/` and `assets/icons/dark/`).

Inspect at least 3 anchor SVGs in `examples/light/` and `examples/dark/` before authoring any new icon:
- `examples/light/shield-verified.svg` (half-plane split + zero-gap stroke masking)
- `examples/light/wallet-vault.svg` (landscape open-frame container + layered wash card)
- `examples/light/fx-sync.svg` (overlapping radiant disc + sharp anchor ring)
- `examples/light/analytics-pulse.svg` (open-corner square frame + spaced rising wash bars)
- `examples/light/smart-scan.svg` (four corner brackets + vertical wash band)
- `examples/light/ledger-bookmark.svg` (portrait open-top frame + suspended swallowtail ribbon)

## 5. Step-by-Step Workflow for Creating New Icons

1. **Concept Reduction**: Distill the requested concept into 1 primary geometric silhouette + 1 translucent emerald wash plane carrying the semantic action/focus. Avoid decorative clutter.
2. **Motif & Keyline Selection**: Overlay `assets/keyline-grid-48px.svg`, assign the icon to one of the four optical keylines (`○ / □ / ▯ / ▭`), and pick one of the four shared architectural motifs above.
3. **Dual-Theme SVG Authoring**: Author clean, human-readable `48×48` SVGs in both `light/<slug>.svg` and `dark/<slug>.svg` using `kebab-case` filenames, `3.6px` `butt`/`miter` strokes, unique gradient IDs, and DOM layering (wash planes first, structural anchor strokes on top).
4. **Mandatory Engineering Audit**: Run the bundled zero-dependency validator on every generated file and resolve all errors before delivery:
   ```bash
   python3 scripts/icon_audit.py path/to/new-icons/ --mode expressive --safe-inset 4 --strict
   ```
5. **Visual Verification**: Render and inspect every icon at `48px` and `24px` (plus magnified grid view) on both `#F4F1E8` light and `#0B1F16` dark surfaces. Confirm zero stroke stubs, zero hairline gaps at seams, balanced optical weight, and unmistakable 24px legibility.
