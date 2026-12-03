# skwd-wall reuse notice

Wallpaper Switcher includes selected code, interface designs, translations,
fonts, and data copied or adapted from [skwd-wall](https://github.com/liixini/skwd-wall)
and [skwd-deck](https://github.com/liixini/skwd-deck), both by liixini. This
notice identifies the upstream material and the licenses that apply. It does
not imply endorsement by the upstream projects.

## Upstream sources

| Project | Revision | License |
| --- | --- | --- |
| skwd-wall | `v1.0.0-beta.13` (`9735be4ee1cf8b367773170e9e24c4f07ec3dd8b`) | GPL-3.0-or-later |
| skwd-wall | `v1.0.0-beta.24` (`965e9e0832448037f755d3a3bc999f48e347d352`) | GPL-3.0-or-later |
| skwd-wall | `v1.0.0-beta.26` (`780f2d3f53025318cbbaff1d1aa369e622e5e8fd`) | MIT |
| skwd-deck | `v1.0.0-beta.24` (`62ecd55bcba36d21e6a0d6cc33763095c145fa83`) | GPL-3.0-or-later |
| skwd-deck | `v1.0.0-beta.26` (`3e8df6dd517e676b6474c0e24bd9a4ce2d28fdc3`) | MIT |

The beta.26 upstream releases relicensed their original code under MIT; that
change does not relicense earlier beta releases. The GPL text is in
[GPL-3.0-or-later.txt](../../LICENSES/GPL-3.0-or-later.txt), and the liixini
MIT notice is in
[MIT-LIIXINI-SKWD-BETA26.txt](../../LICENSES/MIT-LIIXINI-SKWD-BETA26.txt).

## Reused and adapted material

### GPL-licensed beta.13 and beta.24 material

- Gallery presentation: layout, camera, hit geometry, card rendering data,
  and the item shader adapted in `src/upstream_slices_adapter.rs`,
  `src/donor_layout.rs`, `src/donor_scene.rs`, `shaders/skwd_item.wgsl`,
  and connected gallery modules under `src/candidate_app/`.
- Poster compression: the packed far-atlas layout and capability-gated
  BC1/BC7 texture-encoding design adapted in `src/gpu_gallery.rs`, while
  poster identity, caching, and worker ownership remain local.
- Detail and browsing interface: card-back geometry and drawing, the filter
  rail, search and tag controls, and folio/settings typography, layout,
  style, and control composition adapted in `src/donor_detail.rs`,
  `src/donor_back_layout.rs`, `src/donor_back_view.rs`, `src/donor_rail.rs`,
  `src/donor_folio.rs`, `src/donor_folio/source_ui/`, `src/donor_search.rs`,
  `src/donor_ui.rs`, and `src/candidate_app/view/settings/`.
- Depth mode: geometry and camera behavior, state defaults and effect
  identifiers, navigation and detail retiming, and filter-roll behavior
  adapted across `src/donor_layout.rs`, `src/donor_scene.rs`,
  `src/candidate_state.rs`, `src/candidate_state/`, and `src/candidate_app/`.
- Localization resources: Fluent catalogs copied or adapted under
  `assets/locales/`, together with the language and script projection in
  `src/candidate_app/localization.rs`.
- Image-effects schema: effect definitions copied or adapted from skwd-deck
  in `assets/effects/catalog.json`, with the local pending-effect form model
  in `src/candidate_state/image_effects.rs`.

### MIT-licensed beta.26 material

- Search composition and tag vocabulary in `src/donor_search.rs` and related
  browsing interface code.
- Sort analysis in `src/library/sort_metrics.rs`, plus browse comparator
  meanings and glyph identities in the filter rail.
- Theme Designer metrics and picker presentation in
  `src/candidate_app/view/settings/theme_designer.rs`.
- Starter palette data embedded in `assets/themes/starter-palettes.json`.
  The extraction inputs, conversion, and Material Colors notices are in
  [THEME-ADAPTATION.md](../../LICENSES/THEME-ADAPTATION.md).

## Bundled fonts

The files matching `assets/fonts/RobotoCondensed-Bold*.ttf` and
`assets/fonts/SymbolsNerdFont-Regular.ttf` are bundled font copies. They are
distributed under the SIL Open Font License, Version 1.1. The license text is
in [OFL-1.1.txt](../../LICENSES/OFL-1.1.txt), with the upstream copy retained
at [fonts/SKWD-OFL-1.1.txt](fonts/SKWD-OFL-1.1.txt); copyright details are in
[FONTS.md](../../LICENSES/FONTS.md).

## Scope and license application

Only selected presentation, data, and algorithmic slices are used. The
upstream daemon, IPC, provider services, online download/AI features, and
complete application shell are not vendored.

- GPL-3.0-or-later applies to the adaptations and translations derived from
  the GPL-licensed beta.13 and beta.24 sources.
- The MIT license applies to original beta.26 material used from skwd-wall
  and skwd-deck.
- SIL OFL-1.1 applies to the bundled font software.
- Material Colors and crate dependencies keep their own licenses; see
  [THEME-ADAPTATION.md](../../LICENSES/THEME-ADAPTATION.md) and
  [LICENSES/dependencies/INDEX.md](../../LICENSES/dependencies/INDEX.md).

Packages containing these adaptations must retain this notice and the
referenced license texts.
