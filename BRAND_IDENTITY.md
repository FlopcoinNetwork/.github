# Flopcoin Brand Identity — "Palm Protocol"

Version 1.0 · 2026-11-27 · Maintainers: Flopcoin Network (team@flopcoin.net, https://flopcoin.net)

**Idea.** Engineering first, sunset second. Documentation, the Core wallet and GitHub follow a strict,
dark, monospace-friendly system (*Palm Protocol*). The 3D website and social channels add the neon
sunset layer (*Flop to the Moon*). Both layers share one logo, one palette and one pair of fonts.

Taglines (EN): **"Fail forward. Verified."** (engineering) · **"Flop happens. We ship."** (community)

## 1. Logo

- Master: `Flopcoin/src/qt/res/src/flopcoin-logo.svg` — palm tree on a sunset disc inside a coin.
- Variants in `.github/brand/`: `flopcoin-mark.svg` / `flopcoin-mark-256.png` (mark only, transparent),
  `flopcoin-logo-1024.png`, `banner.svg` / `banner.png` (GitHub). Planned: `flopcoin-wordmark.svg`
  (mark + "FLOPCOIN") and `social-card.svg` (1200x630).
- Clear space: half of the palm-frond width on all sides. Minimum size: 16 px (use the plain
  silhouette below 32 px: palm in `#2EE6D6` on `#0B1020`, no stripes).
- Do not: recolour the sun, add shadows, stretch, place on light photos without the dark disc.

## 2. Colour

| Token | Hex | Use |
|---|---|---|
| `--ink` | `#0B1020` | Backgrounds, coin face |
| `--night` | `#1B1240` | Panels, sky |
| `--dusk` | `#3A1456` | Gradient end, hover |
| `--teal` | `#2EE6D6` | Primary accent, links, palm line |
| `--violet` | `#8A5CFF` | Secondary accent, rim end |
| `--sun-1` | `#FFB547` | Sunset top (social / 3D only) |
| `--sun-2` | `#FF5E7E` | Sunset middle |
| `--sun-3` | `#C13DFF` | Sunset bottom |
| `--text` | `#E8ECF8` | Text on dark |
| `--muted` | `#8B93B5` | Secondary text |
| `--ok` / `--warn` / `--err` | `#2EE6A0` / `#FFB547` / `#FF5E7E` | Status |

Rules: engineering surfaces (README, docs, wallet) use `ink/night/teal/violet` only. Sunset colours are
reserved for hero areas, banners and social art. Contrast of `--text` on `--ink` is above 14:1.

## 3. Typography

- **Inter** (SIL OFL 1.1): all UI and body text. Weights 400 / 500 / 700.
- **JetBrains Mono** (SIL OFL 1.1): addresses, hashes, console, code, numbers in tables.
- Fallback stacks: `Inter, system-ui, "Segoe UI", sans-serif` and `"JetBrains Mono", ui-monospace, Consolas, monospace`.
- **Noto Sans** (SIL OFL 1.1) stays bundled in the Core wallet only as a fallback for non-Latin
  scripts and the language selector; it is not a brand font.
- Comic Neue, Comic Sans and Infoma are retired.
- Licence texts of all bundled fonts ship in `src/qt/res/fonts/OFL-*.txt` and are listed in `doc/assets-attribution.md`.

## 4. Surfaces

### GitHub (FlopcoinNetwork)
- Org profile README with `banner.svg`, status badges, repo table, links to https://flopcoin.net.
- Repo README order: banner → one-line purpose → verified facts table → quick start → security → links.
- Every release: tag `vX.Y.Z.W`, `SHA256SUMS`, `SHA256SUMS.asc` (team GPG key
  `7CC271F51753FFA9DCA6FB7775C9E4D974FD659F`), honest "known issues".
- Labels: `consensus` (red), `network` (teal), `wallet` (violet), `docs` (grey), `good first issue` (green).

### Core wallet (Qt)
- Dark-first palette above, Inter 9 pt, JetBrains Mono for addresses and the debug console.
- Splash: ink background, mark at left, "Flopcoin Core", version, copyright, network tag.
- Icons: `flopcoin.png` (1024), `flopcoin.ico` (16-256), `flopcoin.icns` generated from the master SVG.

### Website https://flopcoin.net (3D, neon layer)
- Hero: WebGL island with palm and sunset horizon; blocks fall as coconuts; live height and peers from the API.
- Sections: Download (with hashes) · Network (live) · Developers (RPC, Docker, API) · Roadmap · Security.
- Performance budget: first paint under 2 s on mobile, 3D lazy-loaded, static fallback image, `prefers-reduced-motion` respected.

### Social (Discord, X, Telegram, YouTube, BitcoinTalk)
- Avatar: mark on `--ink`. Banner: `social-card.svg` with the sunset layer.
- Post template: **what shipped** (1 line) · **proof** (hash / link / screenshot) · **what is next**.
- No price talk, no promises of integrations that are not live.

## 5. Voice

Short, factual, verifiable. Numbers and hashes instead of adjectives. Humour is allowed in taglines,
never in security or release notes. Official contact: team@flopcoin.net. Hub: https://flopcoin.net.
Official channels are listed only on the hub; anything else is unofficial.

## 6. Asset pipeline

1. Edit `flopcoin-logo.svg` (single source of truth).
2. Render PNG sizes and ICO/ICNS from the SVG (any SVG renderer, e.g. `rsvg-convert` + `icotool`/`png2icns`;
   a scripted `contrib/brand/` pipeline is planned).
3. Copy to `src/qt/res/icons/` and `.github/brand/`, update `SHA256` list in the PR description.
