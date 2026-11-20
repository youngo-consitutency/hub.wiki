# Design system

One language for the public site and the signed-in Hub.

| What                                                    | Where                                                         |
| ------------------------------------------------------- | ------------------------------------------------------------- |
| Colour, radius, spacing (source of truth)               | `design/tokens/core.json`                                     |
| Working-group themes                                    | `design/tokens/wg-themes.json`                                |
| Accessibility contrast rules                            | `design/tokens/contrast.json`                                 |
| Build + contrast guard                                  | `design/build.mjs` → `src/member/styles/tokens.generated.css` |
| Components and layout                                   | `src/member/styles/parts/design-language.css`                 |
| Hand-authored tokens (elevation, motion, z-index, type) | `src/member/styles/tokens.css`                                |
| Audits                                                  | `scripts/ops/a11y-audit.mjs`, `a11y-manual.mjs`, `shot.mjs`   |

## What YOUNGO is, and what that means for design

The official children and youth constituency of the UNFCCC: volunteer-run, global, horizontal. From the policies in `docs/`:

| Source                                                                            | Design consequence                                                                                                                  |
| --------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Principles: **Horizontality**, no individual holds power over the collective      | No leaderboards, "top contributors", ranks or follower counts. Activity is shown per group, event or call, never ranked per person. |
| Principles: **Dignity**, **Inclusiveness**                                        | Calm, warm, high-contrast UI. No shaming empty states. Illustration shows varied people.                                            |
| Child Safeguarding Policy: a minor's name or image is published only with consent | No real member photos in public UI. People appear as illustrated avatars (Dicebear open-peeps). No named individual presence.       |
| Data Protection Policy                                                            | Live signals are aggregate ("14 members here now") or content-level (an event, a group's new resource).                             |
| Policies published in FR / ES / PT / ZH / RU / AR                                 | Logical CSS properties, direction-aware icons, no fixed-width labels, no clipped titles.                                            |
| Communication policy: events start with the Team/WG name                          | The group chip leads every event row.                                                                                               |

## Principles

1. **People first.** Groups, events, avatars and recent activity outrank decoration.
2. **Alive, never fake.** Every live element reads real Hub data and renders nothing when there is none (`HeroPulse`, `CommunityPanel`, `HubPulse`). No invented users, counts or "recent joins".
3. **One accent.** Forest green; lime marks _live / new_ and is always paired with text or a shape.
4. **Soft and sleek, with default behaviour.** Native elements and React Aria Components; decoration is optional and switched off by `prefers-contrast`, forced colours, reduced motion and reduced transparency.
5. **Motion means something.** Pulse = live. Lift = clickable. Nothing moves under `prefers-reduced-motion`.

## Editing the design (Figma ⇄ Hub)

Tokens are the contract. A designer changes a value in Figma, it lands in `design/tokens/*.json`, and the build turns it into CSS. The build refuses to produce CSS if any colour pair is below WCAG 2.2 AA.

1. In Figma install **Tokens Studio for Figma** (open source plugin).
2. Settings → Sync → **GitHub**: repository `youngo-consitutency/hub`, a feature branch, file path `hub/design/tokens` (a folder). Enable **Use DTCG format** so values are stored as `$value` / `$type`.
3. Edit tokens in the plugin (`color.accent`, `radius.card`, …) and **Push**. Tokens Studio adds `$metadata.json` and `$themes.json` next to ours; the build ignores them.
4. Open the pull request. CI or a developer runs `npm run design:build`. If a pair fails, the output names the pair and ratio.
5. Merge. Names map 1:1 to CSS variables (`color.bg-page` → `--bg-page`), so no component changes.

Developers: `npm run design:build` (generate), `npm run design:check` (verify only, for CI).

`wg-themes.json` and `contrast.json` are plain JSON, edited by hand in a pull request rather than in Figma.

## Working groups change; the design follows

Working groups are Hub records (slug, name, monogram, tags). They are **not** given colours in the database: a colour stored where anyone with edit rights can change it could ship an unreadable page. Instead each group maps **by slug** to one of seven contrast-checked theme families (`forest`, `ocean`, `sun`, `violet`, `rose`, `teal`, `indigo`) in `wg-themes.json`.

- Any element with `data-wg="<slug>"` receives `--wg-accent`, `--wg-tint`, `--wg-on-tint`. Group cards, the public group cards and the workspace header already carry it.
- A new or unmapped group falls back to the brand green, so nothing breaks when a group is created.
- `HUB_URL=https://… npm run design:groups` lists Hub groups that have no theme yet and mappings for groups that no longer exist. Run it after groups change.
- The theme colours icons and accents only; the group name is always text.

## Accessibility bar

Target: WCAG 2.2 AA everywhere, AAA where cheap (focus appearance, target size 44px), usable with a screen reader, magnifier, keyboard, switch, voice control and Windows High Contrast.

- **Measured, not assumed.** `npm run a11y` runs axe-core (WCAG 2.2 AA + best practice) on every public and member route at 320, 390, 820 and 1280px, plus checks axe cannot make: language and title, one `h1`, skip link first, visible focus, and the WCAG 1.4.12 text-spacing override. Current result on the production build: **0 violations**.
- **Focus** is a 3px outline on every surface (lime on dark), never removed from fields.
- **Colour is never the only cue.** Active nav has a bar and a dot; the phone tab bar adds an indicator and bold weight; forced-colours mode maps shapes to system colours.
- **Screen readers.** Hub routes set the document title and move focus to the page heading; the command palette is a real combobox (React Aria `Autocomplete`, `ListBox`, `Modal`); the rail tooltips are React Aria `Tooltip`; the number ticker exposes the final value, not frames; decorative generated text uses the empty alt (`content: '…' / ''`).
- **Reflow and zoom.** No sideways scroll at 320px; fixed bars release below 500px height; titles are never line-clamped; controls grow with text size; base type is in `rem`.
- **RTL.** Logical properties across the stylesheets, `--dir` for translate animations, directional icons mirror via `components/dirIcons.tsx` (`<Arrow />`, `TbChevronRight`, …).

## Layout system

Two kinds of breakpoint, never mixed.

- **Viewport, page chrome only:** phone ≤767 (top bar + bottom tabs) · tablet 768–1279 (icon rail with tooltips, two-column hero) · desktop ≥1280 (full sidebar) · wide ≥1920.
- **Container, everything inside a page:** card grids, split layouts and detail headers use `@container`. The existing `.cardGrid`, `.homeColumns` and `.workspaceColumns` already respond to their container; new layouts should do the same rather than add viewport breakpoints.

## Elements

| Element         | Class / component                 | Notes                                                        |
| --------------- | --------------------------------- | ------------------------------------------------------------ |
| Eyebrow         | `.eyebrow`, `.sectionLabel`       | 12px, tracked, leading rule                                  |
| Buttons         | `.btn-primary`, `.btn-secondary`  | Pill; grow with text, never clip                             |
| Card            | `.card`, `.entityCard`, `.ldCard` | 20px radius, elevation on hover                              |
| Live pill       | `.dlLive`                         | Pulsing dot (still when motion is reduced); always has words |
| Avatar / stack  | `.dlAvatar`, `.dlStack`           | Illustrated only                                             |
| Floating nav    | `.siteHeader`                     | Glass pill; solid under reduced transparency                 |
| Community panel | `CommunityPanel`                  | Sign-in: real counts and next call, nothing if empty         |
| Rail tooltip    | `RailTip`                         | Only active in the 768–1279 rail                             |
| WG theme        | `[data-wg]`                       | See above                                                    |

## Open-source building blocks

In use: React Aria Components (a11y primitives), Tailwind v4, Motion, react-icons (Tabler), Dicebear open-peeps, Style Dictionary + `@tokens-studio/sd-transforms`, `@axe-core/playwright`.

Candidates for the code clean-up: React Aria `Disclosure`/`Menu` for the public site sub-menu and the Hub mobile sheet; `tailwind-variants` for the `.btn-*` / `.chip-*` families; stylelint with logical-properties rules to enforce RTL safety.

## Known gaps

- Language and direction (`lang`, `dir="auto"`) on translated policy text are content-level and not set yet.
- Sign-in and registration still use per-field errors without a linked summary; focus now moves to the first invalid field.
- The mobile navigation sheet and the public submenu are still hand-built (native `<dialog>` / React Aria `Menu` recommended).
- Verified widths: 320, 390, 820, 1280 (axe) and 390, 820, 1280 (visual). Not yet checked visually: 1920+.
