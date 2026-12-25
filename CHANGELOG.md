# Changelog

## 0.1.3 — 2026-12-25

- Load on DSH 0.4.x: widen `engines.dsh` from `>=0.2.1-rc.2 <0.4.0-0` to
  `>=0.2.1-rc.2 <0.5.0-0`. The `ctx.theme.overrideTokens` API the theme uses
  is unchanged in 0.4.0-alpha.1, and the theme stylesheets still declare all
  tokens this package overrides: 453 `--dsw-*` tokens in both 0.3.0-rc.4 and
  0.4.0-alpha.1, 0 added and 0 removed, with all 143 override keys (134
  `--dsw-*`, 9 `--shiki-*`) present. The refused bundle needed only the wider
  range.

## 0.1.2 — 2026-12-14

- Load on DSH 0.3.x: widen `engines.dsh` from `>=0.2.1-rc.2 <0.3.0-0` to
  `>=0.2.1-rc.2 <0.4.0-0`. The `ctx.theme.overrideTokens` API the theme uses
  is unchanged in 0.3.0, so the refused bundle needed only the wider range.
- Repaint the 15 color-bearing tokens 0.3.0 added outside the `--dsw-static-*`
  ramp: the JSON tree palette, the file-upload progress track, and the macOS
  sidebar tint, wash, and glass surfaces. The layer now overrides 143 tokens.

## 0.1.1 — 2026-11-11

- Publish through npm trusted publishing (OIDC); no runtime changes.

## 0.1.0 — 2026-11-11

- Initial release: Snow Storm light and Polar Night dark palettes, Frost
  accents, Aurora status and syntax colors.
- 128 theme tokens: the complete `--dsw-static-*` scale, semantic tokens with
  literal colors, Shiki syntax highlighting, and onboarding surfaces.
- Preserves the built-in Light / Dark / Follow system switch.
