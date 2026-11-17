# 1 · How a Look is built (the mental model)

A Look is four small things plus optional art:

| Piece | File | What it is |
|---|---|---|
| **Enum value** | `app/.../ui/theme/LookStyle.kt` → `TccUiLook` | The Look's id + display name |
| **Spec** | `app/.../ui/theme/TccLookSpec.kt` → `<Name>LookSpec` + `specForLook()` | Shapes, fonts, and which **style** each part uses |
| **Colors** | `app/.../ui/theme/TccLookColors.kt` → `resolveLookColors()` | Per-Look colors derived from the active palette |
| **Fonts** (optional) | `app/src/main/res/font/tcc_*.ttf` + `ui/theme/TccFonts.kt` | Bundled OFL fonts |
| **Renderers** (only for a *new* visual style) | `app/.../ui/components/looks/<Name>Renderers.kt` | Custom drawing for cards/tiles/gauges/sliders/nav |

The `LookTraits` inside a spec pick one value from each **style enum**:

- `CardStyle`, `TileStyle`, `GaugeStyle`, `SliderStyle`, `NavStyle`, `BackdropStyle`, `HeaderStyle`

Each enum value maps (in `ui/components/looks/LookRenderers.kt`, via the `.renderer()` `when` blocks) to a renderer object. The first few values are shared `BuiltIn*Renderer`s; every other value belongs to one Look's `*Renderers.kt`.

## Two levels of effort

- **Level 1 — Remix existing styles (recommended, ~1 file of real work).** Compose a new Look purely from style values that already exist (e.g. `CardStyle.GLASS` + `TileStyle.NEON` + `GaugeStyle.RING` + a bundled font + new colors). **No rendering code** — just enum + spec + colors. Most "new themes" are this.
- **Level 2 — New visual style (advanced).** Invent a new card/tile/gauge/slider/nav look. Add an enum value to the relevant style enum, write a renderer object implementing the interface, and wire it into the `.renderer()` `when`. The Kotlin compiler forces you to handle the new value (exhaustive `when`), which is a helpful checklist.

---

## Users can also build Looks in the app (Theme Studio)

The companion's **Themes** section has a Theme Studio. It saves user-made looks as `CustomLook` overrides on a base Look (`ui/theme/CustomLook.kt`), selected with `overlay_look = "custom:<id>"`. It needs no code changes, so reach for it before adding a built-in Look. Things to keep in mind when you change the Look system:

- Every style enum has a `CUSTOM` value backed by `ui/components/looks/CustomRenderers.kt` and its settings in `CustomRenderParams`. New renderer interface methods need a Custom implementation too. A new trait or spec field that users should control needs a matching `CustomLook` field, a line in `toSpec()`, JSON in `CustomLookJson`, and a Theme Studio control.
- Looks are shared as `.tcplooks.json` packs (`ui/theme/LookPack.kt`) via `/sdcard/TCP Themes/{themes,fonts}` (`system/ThemeFolder.kt`) and GitHub theme repos (`system/ThemeSources.kt`). The repo template lives in [`theme-template/`](https://github.com/BrianJr03/command-panel/tree/main/theme-template), and its README documents the pack format. When you add a field that packs should carry, update that README too. The `ThemePackTest` example-pack test keeps the template's sample pack valid.
- Don't branch on `spec.look == ...` for visuals. A custom look keeps its base Look's id, so checks like that leak the base look's behavior into every custom look built on it (this already broke custom card shapes on the Auto base once).

---

**Next:** [[Quick Start: Level 1|Quick-Start-Level-1]]
