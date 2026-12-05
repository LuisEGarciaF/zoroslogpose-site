# DESIGN.md — ZorosLogPose

**Design theme:** The leveling road — a dark fantasy route-map aesthetic. Ink-navy canvas like a night map, quest-gold accent (the "!" and "?" of WoW questing), emerald route line. Distinct from the Ninja Looter Report site.

## Palette

| Role | Color | Hex | Usage |
|------|-------|-----|-------|
| Canvas | ink navy | `#0b0f17` | page background |
| Surface | panel | `#111726` | cards, panel mock |
| Surface 2 | inner | `#182033` | nested panels, code |
| Border | hairline | `#26304a` | card borders |
| Text | parchment | `#e9ecf4` | headings/body |
| Muted | slate | `#8b94ab` | secondary text |
| Accent (quest gold) | gold | `#f0b844` | primary CTA, brand, "!" markers |
| Accent 2 (route) | emerald | `#3fd68f` | route line, progress, done state |
| Danger | corpse red | `#e5484d` | hardcore/death accents only |

## Typography

- **Display + UI:** `Sora` (Google Fonts) — geometric, mapmaker feel. 700/800 headings.
- **Mono:** `JetBrains Mono` — commands, coords, step numbers.
- Scale: hero clamp(40px, 6vw, 66px); h2 clamp(28px, 4vw, 40px); body 16px/1.6.

## Spacing & radii

- Section padding 96px desktop / 60px mobile.
- Radii: cards 14px, buttons 9px, panel mock 12px.

## Signature elements

- **The route line:** an animated SVG dashed path threading through the page — hero shows a route with numbered waypoint stops (the quest chain). Dashes animate like progress.
- **The panel mock:** hero visual recreates the real addon panel — step card, XP pacing gauge, Next/Skip buttons, minimap dot.
- **Quest markers:** gold "!" and "?" glyphs as bullet/decoration (classic WoW quest givers).
- **Pacing bar:** XP-style progress bar motif used for the level-pace section.

## Do NOT

- No gold everywhere — gold is questing, emerald is the road, red is death only.
- No emojis as icons; inline SVG only.
- No purple/magic gradients (that's the other addon's language).