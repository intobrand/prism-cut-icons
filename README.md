# Prism Cut Icons

[Preview the collection](https://intobrand.design/icons/prism-cut) · [Asset guide](references/assets.md) · [License](LICENSE.txt)

## Install the style skill

```sh
npx skills add intobrand/prism-cut-icons
```

Choose your agent when prompted. For the artwork alone, browse [assets](assets/) or download the [asset pack](https://intobrand.design/prism-cut-icons.zip).

## Version 1.1.0

A distinctive, production-ready SVG icon system combining sharp `3.6px` architectural geometry with crystal-clear translucent emerald wash planes—engineered for crisp legibility at `24px–64px` on both light and dark surfaces.

## Package Structure

- **`assets/icons/light/` & `assets/icons/dark/`** — **100 handcrafted, audited SVG icons** in paired light and dark surface editions (200 pure-vector SVGs total, ready for Figma, web, and product UI).
- **`assets/manifest.json`** — Machine-readable catalog of all 100 icons, categories, and file paths.
- **`assets/keyline-grid-48px.svg`** — Physical 48×48 optical 4-prototype keyline grid master (`○ Ø36 / □ 34×34 / ▯ 30×36 / ▭ 36×28` + `40×40` safe area + `Ø18` inner core circle) ready to drop into Figma or any vector tool.
- **`SKILL.md`** — Complete geometric, color, and craft specification so your AI design agent can generate icon #101, #102, and beyond in the exact same style.
- **`spec.json`** — Machine-readable style tokens (48×48 canvas, 4px safe inset, 3.6px stroke rules, and dual-polarity emerald wash stops).
- **`examples/light/` & `examples/dark/`** — 8 core anchor SVGs demonstrating the foundational motifs on warm light paper (`#F4F1E8`) and deep pine dark (`#0B1F16`) surfaces.
- **`scripts/icon_audit.py`** — Zero-dependency Python 3 validator to audit every newly created SVG for vector purity and safe-area compliance.

## Quick Start

### Generate Matching New Icons with Any AI Agent
1. Point your AI design or coding agent to `SKILL.md` in this directory.
2. Provide the concepts you need (e.g., *"Generate Light and Dark 48x48 SVGs in Prism Cut Icons style for: cross-border-refund, carbon-offset, escrow-dispute, invoice-split"*).
3. Validate every output with the bundled auditor:
   ```bash
   python3 scripts/icon_audit.py path/to/generated/ --mode expressive --safe-inset 4 --strict
   ```

### Design Tokens Summary
- **Canvas**: `48×48` (`viewBox="0 0 48 48"`, `4px` safe inset)
- **Anchor Stroke**: `3.6px` (`stroke-linecap="butt"`, `stroke-linejoin="miter"`)
- **Light Surface**: `#0B1F16` anchor ink + `#0A6842` translucent ink wash (`95% -> 22%`)
- **Dark Surface**: `#F4F1E8` anchor ink + crystal emerald wash (`#34D88A 92% -> #18A668 62% -> #0A6842 22%`)

## License
Licensed under the intobrand Free Commercial License v1.0 (see `LICENSE.txt`). Free for personal and commercial projects; redistribution or resale as a standalone asset pack is prohibited.
