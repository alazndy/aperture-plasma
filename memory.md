# memory.md

## Context

- Aperture is a KDE Plasma 6 global theme: color scheme, Plasma style, Kvantum, GTK 3/4, Konsole, Kate, splash, wallpaper, lock screen.
- Stack: SVG assets, KDE color-scheme files, Kvantum config/SVG, GTK CSS, shell installer.
- Last milestone (2026-11-18): removed orange outlines and moved to layered near-black surfaces with `#FF7A1A` accent.

## Active Objectives

- Keep every theme surface consistent with the borderless palette.
- Verify new windows and panels after each install.

## Technical Decisions

- Borderless Plasma chrome: delete the `ap-*` outline paths from all desktoptheme SVGs. Do not edit masks or hints.
- Kvantum focus edges use neutral `#34343C`, not orange. Accent stays for selected and checked fills.
- Palette: window `#0B0B0D`, view `#101014`, surface `#17171C`, text `#F0F0F2`, muted `#8C8C96`, accent `#FF7A1A`, blue `#2AA7EA`.
- Dual accent roles: orange for primary actions, selection, toggled buttons and tabs; blue for checks, radios, switches, sliders, progress and links. Reason: clear state language and less monotone UI.
- KWin blend is neutral (`42,42,49` active, `32,32,38` inactive) so window frames show no orange line.
- GTK is an override layer (`gtk/aperture.css`) imported after `colors.css`. KDE may regenerate `colors.css`; never edit it as the source of truth.
- Preview is generated from `assets/preview.html` with Chromium headless.

## Important Links & Paths

- Repo: https://github.com/alazndy/aperture-plasma
- Color scheme: `color-schemes/Aperture.colors` and `plasma/desktoptheme/Aperture/colors`
- Plasma SVGs: `plasma/desktoptheme/Aperture/**/*.svg`
- Kvantum: `kvantum/Aperture/Aperture.kvconfig`, `kvantum/Aperture/Aperture.svg`
- GTK: `gtk/aperture.css`
- Konsole: `konsole/Aperture.colorscheme`
- Installer: `install.sh`, `uninstall.sh`

## Current Focus

- Confirm panel, popup, window frame, Konsole, and GTK rendering after a fresh login.

## Change Log & Agent Trail

- [2026-11-18] [OpenCode Kaira]: Removed orange outlines from Plasma SVGs. Recolored Kvantum and color scheme to the layered palette. Added GTK skin and installer hook. Updated Konsole palette and KWin blend. Regenerated preview. Reason: user asked for solid borderless surfaces and better colors.
- [2026-11-18] [OpenCode Kaira]: Added dual accent fills. Orange stays on primary actions, selection and toggles; blue now fills checks, radios, switches, sliders, progress and links. Neutralized generic frame and tab-frame edges. Reason: user asked for orange or blue fills on some buttons and components.
