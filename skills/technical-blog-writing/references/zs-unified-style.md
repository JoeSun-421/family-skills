# Unified Blog Style (`ZS.` / `joesun-421.github.io`)

Every blog post — both standalone local HTML drafts and published `joesun-421.github.io` posts — must follow this single visual, motion, and prose standard.

## 1. Visual System & Themes
- **Default theme**: `Nocturne` dark (`#131210` ground, `#f5f2eb` ivory ink, `#e58e68` warm terracotta accent, radial dot pattern), with a live 4-theme switcher (`Nocturne` / `Paper` / `Ink` / `Grid`) persisted via `localStorage` and `?theme=`.
- **Chrome**: Italic serif `ZS.` topbar, `⌘K` quick-jump dialog, reading progress bar, sticky left numbered TOC rail (`01..N` + `%` / remaining minutes), and collapsible mobile TOC.

## 2. Required Interactive Motion Stack
Never ship static stripped-down HTML. Preserve every `ghio` motion primitive (all degrading cleanly under `prefers-reduced-motion: reduce`):
1. **Hero choreography**: `.eyebrow.hero-stagger.hero-stagger-1`, `h1.hero-title-curtain`, `.hero-sub.hero-stagger.hero-stagger-2`, `.post-meta.hero-stagger.hero-stagger-3`, plus `.post-header::after` hairline draw-in.
2. **Interactive constellation hero**: Single `requestAnimationFrame` loop on `#blog-hero-field` with pointer Bezier tethers, click ripples, and `blog:themechange` color sync (never attach duplicate loops to the same canvas).
3. **Scroll & theme motion**: `IntersectionObserver` scroll reveal (`.reveal-item` → `.is-revealed`) with `h2::before` rule draw-in; spring-physics theme pill + `ViewTransition` circular ripple; Web Animations API smooth `<details>` accordions.
4. **Figure lightbox**: `<dialog id="figure-lightbox" class="lightbox">` with `.lightbox-bar` / `.lightbox-top` and 2× zoom toggle on inline SVGs.

## 3. Empirical / RUA / CoT Components
- **KPI strip**: 4-card `.kpi-grid` directly under Section 01.
- **Charts**: Inline opaque-white SVGs inside `.figure-frame` (crisp across dark and light themes).
- **Video + CoT**: Side-by-side `.trace-layout` pairing `.cot-card` (`win` / `impasse` accent, `.hl-good` / `.hl-bad` verbatim highlights, `.cot-note`, expandable `<details class="deep-dive">`) with `.video-card` (H.264 `yuv420p` MP4, `controls playsinline muted preload="metadata"`).

## 4. Tone & Prose Discipline
- **Concise & direct**: Lead with setup, key numbers, and causal findings. Cut repetition across summary, body, and case cards.
- **Professional register**: Strictly avoid internet/colloquial slang (e.g., `拉爆`, `打穿`, `狂烧`, `撞死`, `反杀`, `脑补`, `破冰`, `破零`, `雪崩`, `DEAD`). Use precise engineering phrasing (`上下文溢出`, `语义误判`, `触及上限提前终止`, `1.0× 预算内完成`).

## 5. Delivery & Hygiene Gate
- **Local draft vs. publish**: Save local drafts as self-contained `<dir>/{index.html, source.md, figures/, videos/}` with a `Local HTML Draft · Not Published` badge; do not touch `joesun-421.github.io` unless explicitly asked to publish.
- **Layout invariants**: `text-wrap: balance` on `h1`; `minmax(0, 1fr)` (never bare `1fr`) in mobile `@media` grids; `overflow-x: clip` on `body`; `white-space: nowrap` on ID `td:first-child code`; dot-only theme switcher on `<=640px`.
- **Pre-flight**: Pass `check_blog.py` (0 errors / 0 warnings) and verify rendered desktop (`Nocturne` + `Paper`) and narrow mobile layouts + loaded video frames in Chrome.
