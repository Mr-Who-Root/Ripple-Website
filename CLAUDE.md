# CLAUDE.md — Ripple website

Public product website for **Ripple - Habit Tracker**: one app, free with ads, with **Ripple Pro** as an in-app purchase (monthly, yearly or lifetime; the separate Pro app was retired on 2026-11-14). Served by GitHub Pages from `main` at **https://mr-who-root.github.io/Ripple-Website/**. Static HTML/CSS/JS with no build step; pushing to `main` publishes in about a minute.

The workspace-level `../CLAUDE.md` has the facts about both editions and the **standing rule**: whenever a user-facing feature changes in `../PRO` or `../FREE`, update this site in the same piece of work and push it.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole site, one page (content lives here) |
| `styles.css` | Design tokens and layout. Mirrors the app (`lib/theme/app_colors.dart`, `pro_badge.dart`, the clay icon). **Shared with the privacy site**: keep both copies identical |
| `script.js` | Theme toggle (key `ripple_theme`, shared with the privacy site), footer year; the policy's TOC/copy code is inert here. Shared with the privacy site |
| `assets/icon.svg`, `favicon-32.png`, `apple-touch-icon.png` | App icon, from `../PRO/Ripple-app-icon/` (`svg/icon-full.svg`, `png/icon-32.png`, `png/icon-180.png`) |
| `assets/og-image.png` | Social preview: the 1024×500 Play feature graphic (`../PRO/Image/feature_graphic.png`) |
| `assets/screens/*.webp` | App screenshots, 620 × 1386 px WebP |
| `.nojekyll` | Serve files as-is |

## Design tokens (from the app)

Light: bg `#F4F3EE`, surface `#FFFFFF`, surface-2 `#EBEAE5`, border `#E2E1DC`, text `#1C1C1E`. Dark (OLED): bg `#000000`, surface `#1C1C1E`, border `#2C2C2E`, text `#FFFFFF`. Accent: Coral Orange `#E8613C` (text/button variants `--accent-text`, `--accent-fill` are darker for contrast). Hero gradient `#FF6A3D → #FF944D` (Insights card). Icon clay `#B5523C`, cream `#F7F1E8`. PRO tag gold `#FFE58A → #FFC23D → #F29A1F` on ink `#3B2300`. Font: **Plus Jakarta Sans** (the app's default font). Feature icons use colours from the app's habit palette. Icons: Font Awesome 6.5 (cdnjs).

## Sections in `index.html` (in order) and what to edit

1. **Hero** (`.hero`): tagline "Small actions. Massive impact." (from About), Play button, stat strip (1 tap / 86 achievements / 22 card styles / 0 accounts), two phone mock-ups (`home.webp` front, `insights.webp` back).
2. **How it works** (`#how`): three steps.
3. **Features** (`#features`): one `<article class="feature">` per feature (keep the count a multiple of 3 so the grid has no orphan). Tag it `<span class="tag tag-both">Free &amp; Pro</span>` (everyone has it) or `<span class="tag tag-pro">Pro</span>` (unlocked by Ripple Pro). If Free can get it with a rewarded ad, add `<p class="free-note">…</p>` saying how. Icon tint: `style="--c:#HEX"`.
4. **Screenshots** (`#screenshots`): `<figure class="shot">` items in a horizontal scroller. Give each an `alt` and a caption; add `<span class="tag tag-free">Free</span>` for Free-only screens.
5. **Free vs Pro** (`#compare`, plan cards have `id="get"`): the free app and in-app Ripple Pro. Never print prices: Play sets them per country. Must match `../FREE/lib/services/free_limits.dart` and the `RewardGate` call sites (`../FREE/lib/widgets/reward_gate.dart`). Use `.yes` / `.no` spans and `.note` for small print.
6. **Privacy** (`#privacy`): four summary cards and a link to the policy. Only claims true for both apps. "No analytics SDK" is true today (no Firebase etc.); if one is ever added, change this card and the policy.
7. **FAQ** (`#faq`): `<details>` items grouped by `.faq-group`, mirroring the in-app Help (`../PRO/lib/screens/help_screen.dart`, `../FREE/lib/screens/help_screen.dart`) plus a "Free & Pro" group.
8. **Final CTA** (`.cta-band`) and **footer** (Google and film-theme disclaimers).

## Pending Play links (`STORE-PENDING`)

Ripple isn't public on Google Play yet (404 on 2026-12-01). Every store button is a dashed `<span class="btn … is-pending">` preceded by a `<!-- STORE-PENDING … -->` comment holding the real `<a>` to paste in. There are four (hero, both plan cards, final CTA); the Pro card's link goes to the same app ("Get Ripple, then go Pro"). When it goes live:

```
curl -s -o /dev/null -w "%{http_code}\n" "https://play.google.com/store/apps/details?id=com.ripple.app.ripple.free"
grep -n "STORE-PENDING" index.html
```

When it returns 200, replace the spans with the `<a>` from each comment, delete the comments, and also point the header "Get Ripple" button at the live listing if you like. Update the CTA band text ("coming to Google Play").

## Checking changes

Render with headless Chrome before pushing, in both themes and at phone width:

```
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --hide-scrollbars \
  --blink-settings=preferredColorScheme=0 --window-size=1280,11000 --virtual-time-budget=6000 \
  --screenshot=/path/to/out.png "file://$PWD/index.html"
```

`preferredColorScheme=0` is dark, `1` is light. The narrowest window headless Chrome allows is 500 px. Nothing may scroll sideways at phone width (the screenshot scroller is the only intended horizontal scroll). After pushing, `curl` the page, `styles.css` and an image on the live URL and check for 200.

## Screenshots

See "Screenshots" in `../CLAUDE.md`: adb demo mode, navigate only, check for personal data, export 620 px WebP into `assets/screens/`. Current set (2026-10-06, demo data, dark theme): `home`, `habit-detail`, `insights`, `card-styles`, `achievements`, `wrapped`, `challenges`, `widgets`, `focus` (from the old Pro app) and `free-home`, `free-unlock` (debug build with Google test ads). `buddies` and `explore` were removed on 2026-12-01 with Accountability Buddies.
