# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.18] - 2026-12-26

### Changed

- The now-playing queue heading spans the whole queue row and its station title
  ellipsizes on one line; the context line's icon does not shrink.
- Removed the Stop Radio control from the now-playing specimen.

## [0.2.17] - 2026-12-25

### Added

- `custom-radio` icon.
- k15b station card pieces: `.hs-card--station`, `.hs-card__badge`, and the
  play disc visible while busy or playing.
- Radio now-playing parts: `.hs-now-playing__context`,
  `.hs-now-playing__queue-bar`, `.hs-now-playing__queue-heading`,
  `.hs-now-playing__queue-note` and `.hs-now-playing__lyrics-loading`.

## [0.2.16] - 2026-12-24

### Changed

- Synced lyrics move smoothly instead of jumping. The panel clips with no scrollbar and
  the column slides by `--hs-lyrics-offset` on the new `--hs-duration-lyrics` token
  (500 ms, 0 ms under reduced motion); lines fade colour and opacity on the same timeline.
  `.hs-lyrics--instant` skips the transition for first placement, resizes and browsing.

## [0.2.15] - 2026-12-23

### Changed

- Home section headers and shelves sit on the page title's line: 24 px from the view
  edge, 16 px on phones (was 32 px and 14 px).

## [0.2.14] - 2026-12-23

### Changed

- `.hs-toast` grows to fit its message instead of truncating it to one line: the message
  wraps (up to three lines in practice) and the toast takes 24 px corners when it does.
  A one-line toast looks as before.

## [0.2.13] - 2026-10-26

### Fixed

- `.hs-dialog` is as tall as its content again (`height: fit-content`). Centring with `inset: 0`
  and `margin: auto` in 0.2.12 stretched a short dialog to the full viewport height.

## [0.2.12] - 2026-10-26

### Fixed

- `.hs-hero__more` is a button that reads as a link: the biography's Show more opens the whole text
  in a dialog instead of expanding the clamped paragraph in place, which grew the hero and moved the
  portrait. `.hs-hero__bio-toggle`, `.hs-hero__more-open` and their `:checked` rules are gone.
- `.hs-dialog` centres with `inset` and `margin` instead of a `translate` transform. A transformed
  element is the containing block of a `position: fixed` descendant, so a drop-down's list opened in
  a dialog (the instance dialog's import-root mode) was placed against the card and cut off by its
  scroll box; the list and the row menus are placed in viewport coordinates and now land on the
  trigger.

## [0.2.11] - 2026-10-25

### Added

- `.hs-hero__by-link` and `.hs-track-row__link` style an album's artist name as a link: the
  hero by-line keeps its weight and tone, and a track row's artist name takes presses back from
  the covering play button and lifts above it. Both underline on hover and keyboard focus only
  (E-E-2).

### Fixed

- The plugin permission row is a grid, so a long permission value wraps inside its column
  instead of painting under the risk pill in the 340 px Install confirmation (UR3).

## [0.2.10] - 2026-10-24

### Changed

- The song library mark is drawn beside the track title instead of in the status cell: a muted
  `adwaita-check` at 11 px, four pixels after the title, so it reads as a detail of the title and
  stays visible on phones, where the status cell is hidden. The album card badge is unchanged.
  `hs-track-row__title-line` lays the title and the mark out on one line.

## [0.2.9] - 2026-10-24

### Added

- The library mark: `hs-library-mark` for a song in the user's library, drawn in a track row's
  status cell, and `hs-card__library-mark` for an album the library holds, drawn as a badge on
  the bottom-left of the card cover. Both carry the `adwaita-check` glyph; an item that is not in
  the library carries no mark.

## [0.2.8] - 2026-10-22

### Added

- The p26 storage usage bar and its legend have an Other part for the space on the server's
  filesystems that is neither library, downloads, cache nor free: `hs-storage-bar__other` and
  `hs-storage-legend__swatch--other`, a neutral between the muted Folders and the faint Free.

## [0.2.7] - 2026-10-21

### Fixed

- The flush shelf header rule is declared after the width rules (0.2.6 nested it inside the
  phone block), so the header is flush on desktop and phone alike.

## [0.2.6] - 2026-10-21

### Fixed

- A flush shelf's header is flush on phones too (the phone padding rule came after the flush
  rule and won).

## [0.2.5] - 2026-10-21

### Fixed

- A flush shelf's header sits on the page margin with its shelf, instead of keeping the Home
  shelf's 32 px (14 px phone) inset.

## [0.2.4] - 2026-10-21

### Fixed

- A search field no longer shows Chromium's native cancel button beside the approved Clear
  action.

## [0.2.3] - 2026-10-20

### Added

- A destructive menu item (`hs-menu__item--destructive`), in the danger tone with its icon.

### Fixed

- The detail hero's text column is 12 px apart, as l09 draws it.

## [0.2.2] - 2026-10-20

### Added

- `--hs-track-row-inset` names the row's lead inset, and `hs-shelf--flush` a shelf that sits
  on the page margin.

### Fixed

- A card's play disc is pressed instead of the card link that sits above it.
- The shelf header is 44 px (42 px on phones) with `border-box`, so art sits the approved
  distance under its title.
- The phone track list declares three columns, so the row's actions end at its padding.
- The play disc stays above the card link even while the cover is promoted for a press or
  focus.

## [0.2.1] - 2026-10-20

### Fixed

- A shelf's scrollport keeps room for the card's 8 px hover tile, so the tile is never clipped.
- The app shell's main column reserves the scrollbar's gutter, so a page that grows past the
  viewport does not shift sideways.

## [0.2.0] - 2026-10-20

### Added

- `Hearthsound Mask`, a one-glyph web font that draws the password disc, so Chromium and
  Firefox show the same round dots (0.76 em on a 0.88 em advance, Geist's vertical metrics;
  `scripts/mask-font.py` regenerates it).

### Changed

- Masked password fields keep the normal text size and spacing; only the glyph changes.
  The 17 px bullet sizing of 0.1.2-0.1.10 is withdrawn.

## [0.1.10] - 2026-10-20

### Fixed

- A reorder list has no list indent or markers.

## [0.1.9] - 2026-10-20

### Fixed

- The phone sign-in shows the plain frame (no toned brand bar).
- The phone step line's marker is the current-step disc.

## [0.1.8] - 2026-10-20

### Fixed

- Phone setup keeps the plain frame's 24 px top padding; setup step titles stay 23 px on
  phones; the phone sign-in column is centred with the 20vh upward bias.
- `hs-inline-code` padding matches the approved board (1 px 5 px).

## [0.1.7] - 2026-10-20

### Added

- `hs-inline-code`, `hs-group-heading`, `hs-setting-row__subtitle--error`,
  `hs-setting-row__icon--success` / `--error`, `hs-drop-zone--small`, and the permission
  list's insets inside a grey group (first-run setup).

### Fixed

- A checkbox or radio row's native control covers the row, so pointer clicks and test
  drivers reach it.
- `hs-setting-row__subtitle--mono` works outside a reorder list.
- The phone sign-in form starts about 20vh down in the split frame too.

## [0.1.6] - 2026-10-20

### Added

- A lockup can be a link (`a.hs-lockup`): no underline, the shared focus treatment.

## [0.1.5] - 2026-10-20

### Fixed

- The mini player's play disc sits at the right end of the card when the cover and title
  are a button.

## [0.1.4] - 2026-10-20

### Added

- The `adwaita-repeat-song` icon for the player's Repeat Song state.

## [0.1.3] - 2026-10-20

### Changed

- The segmented control has no outer margin by default.
- Nested settings rows line up with their parent instead of indenting 32 px.
- Masked password bullets are 17 px.

### Fixed

- Cards keep the approved 8 px gap between the cover and the text.

## [0.1.2] - 2026-10-20

### Added

- `hs-segmented__thumb`: the segmented control's selection slides between segments.

### Fixed

- Mosaic tiles are spliced edge to edge; only the whole mosaic is rounded.
- A disabled settings row dims its contents, so its separator keeps the shared colour.
- `hs-settings-group` on a list element has no indent or markers.
- Masked passwords show larger bullets.

## [0.1.1] - 2026-10-20

### Fixed

- The k05 drop-down list classes `hs-listbox`, `hs-option`, `hs-option--selected` and
  `hs-option--active`, which the spec names but 0.1.0 did not style.
- An invalid drop-down (`hs-select` with `aria-invalid="true"`) shows the invalid tint like
  a text field.

## [0.1.0] - 2026-10-20

### Added

- Every design token from the frozen foundations, with light and dark values and the
  System / Light / Dark `data-scheme` choice.
- Base stylesheet: the Geist, Bricolage Grotesque and Geist Mono faces, the type scale,
  links, the focus treatment, `hs-visually-hidden`, the `hs-icon` base class and reduced
  motion.
- Component stylesheets for the approved components, built only from `--hs-*` tokens and
  `hs-` classes.
- The approved Adwaita and custom icons, an SVG sprite built from them, and the
  `iconNames` / `IconName` exports.
- The approved mark, lockup assets, app icons and scheme-switching favicon.
- Font and icon attributions in `THIRD-PARTY.md`.
- `npm run check` (build plus verification) and the unpublished `specimen/` visual
  reference built by `npm run specimen`.
- CI that runs the checks and a dry-run pack, and a tag-triggered release that publishes
  to npm through Trusted Publishing and creates the GitHub release.

[Unreleased]: https://github.com/hearthsound/design/compare/v0.2.8...HEAD
[0.2.8]: https://github.com/hearthsound/design/compare/v0.2.7...v0.2.8
[0.2.7]: https://github.com/hearthsound/design/compare/v0.2.6...v0.2.7
[0.2.6]: https://github.com/hearthsound/design/compare/v0.2.5...v0.2.6
[0.2.5]: https://github.com/hearthsound/design/compare/v0.2.4...v0.2.5
[0.2.4]: https://github.com/hearthsound/design/compare/v0.2.3...v0.2.4
[0.2.3]: https://github.com/hearthsound/design/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/hearthsound/design/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/hearthsound/design/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/hearthsound/design/compare/v0.1.10...v0.2.0
[0.1.10]: https://github.com/hearthsound/design/compare/v0.1.9...v0.1.10
[0.1.9]: https://github.com/hearthsound/design/compare/v0.1.8...v0.1.9
[0.1.8]: https://github.com/hearthsound/design/compare/v0.1.7...v0.1.8
[0.1.7]: https://github.com/hearthsound/design/compare/v0.1.6...v0.1.7
[0.1.6]: https://github.com/hearthsound/design/compare/v0.1.5...v0.1.6
[0.1.5]: https://github.com/hearthsound/design/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/hearthsound/design/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/hearthsound/design/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/hearthsound/design/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/hearthsound/design/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/hearthsound/design/releases/tag/v0.1.0
