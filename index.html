```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>A Special Day for Roshni</title>

  <!-- Google Fonts: Playfair Display, Cormorant Garamond, DM Sans, Manrope, Cinzel, Great Vibes -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;500;600;700&family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;0,700;1,400;1,600&family=DM+Sans:ital,opsz,wght@0,9..40,400;0,9..40,500;0,9..40,700;0,9..40,800;1,9..40,400&family=Great+Vibes&family=Manrope:wght@300;400;500;600;700;800&family=Playfair+Display:ital,wght@0,400;0,500;0,600;0,700;0,800;1,400;1,600&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            playfair: ['"Playfair Display"', 'serif'],
            cormorant: ['"Cormorant Garamond"', 'serif'],
            cinzel: ['"Cinzel"', 'serif'],
            dmsans: ['"DM Sans"', 'sans-serif'],
            manrope: ['"Manrope"', 'sans-serif'],
            vibes: ['"Great Vibes"', 'cursive'],
          },
        },
      },
    };
  </script>

  <style>
    /* =========================================================================
       1. CORE VIEWPORT, GPU COMPOSITING & CONTAINMENT ARCHITECTURE
       ========================================================================= */
    :root {
      --ease-editorial: cubic-bezier(0.22, 1, 0.36, 1);
      --ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1);
    }

    *, *::before, *::after {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100vw;
      height: 100vh;
      height: 100dvh;
      overflow: hidden;
      background-color: #060913;
      font-family: 'Manrope', sans-serif;
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
      user-select: none;
    }

    #stage {
      position: relative;
      width: 100vw;
      height: 100vh;
      height: 100dvh;
      overflow: hidden;
    }

    /* Unified 60fps HTML5 Canvas Atmosphere Layer */
    #atmosphere-canvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 20;
    }

    /* Razor-Thin 2px Top Hairline Progress Bar (GPU scaleX) */
    #progress-track {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 2px;
      z-index: 50;
      pointer-events: none;
      background: rgba(255, 255, 255, 0.08);
    }

    #progress-fill {
      width: 100%;
      height: 100%;
      transform-origin: left center;
      transform: scaleX(0.125);
      background: linear-gradient(90deg, #E5C585, #FFF3D1);
      transition: transform 0.85s var(--ease-editorial), background 0.6s ease;
      will-change: transform;
    }

    /* Minimal Corner Chrome: Back Arrow (Pages 02-08) & Quiet Page Index */
    .corner-chrome {
      position: fixed;
      top: 18px;
      z-index: 45;
      transition: color 0.55s ease, opacity 0.45s var(--ease-editorial), transform 0.45s var(--ease-editorial);
    }

    #back-arrow-btn {
      left: 20px;
      width: 36px;
      height: 36px;
      display: flex;
      align-items: center;
      justify-content: center;
      border-radius: 999px;
      background: transparent;
      border: none;
      cursor: pointer;
      opacity: 0;
      pointer-events: none;
      transform: translate3d(-8px, 0, 0);
    }
    #back-arrow-btn.visible {
      opacity: 0.68;
      pointer-events: auto;
      transform: translate3d(0, 0, 0);
    }
    #back-arrow-btn.visible:hover {
      opacity: 1;
      transform: translate3d(-3px, 0, 0);
    }

    #page-index-badge {
      right: 22px;
      top: 24px;
      pointer-events: none;
      font-family: 'Cinzel', serif;
      font-size: 11px;
      letter-spacing: 0.26em;
      opacity: 0.65;
    }

    .chrome-light-text { color: #FAF6EE; }
    .chrome-dark-text  { color: #26171A; }
    .chrome-ink-text   { color: #140E24; }

    /* =========================================================================
       2. FULL-SCREEN PAGE SECTIONS & GPU BOOK-LEAF TRANSITIONS
       ========================================================================= */
    .page-world {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      opacity: 0;
      visibility: hidden;
      pointer-events: none;
      contain: layout style paint;
      transform: translate3d(0, 22px, 0) scale(1.02);
      transition:
        opacity 0.8s var(--ease-editorial),
        transform 0.9s var(--ease-editorial),
        visibility 0s linear 0.8s;
      z-index: 1;
    }

    .page-world.active {
      opacity: 1;
      visibility: visible;
      pointer-events: auto;
      will-change: transform, opacity;
      transform: translate3d(0, 0, 0) scale(1);
      transition:
        opacity 0.8s var(--ease-editorial),
        transform 0.9s var(--ease-editorial),
        visibility 0s linear 0s;
      z-index: 10;
    }

    .page-world.leaving-forward {
      opacity: 0;
      will-change: transform, opacity;
      transform: translate3d(0, -24px, 0) scale(0.985);
      z-index: 5;
    }

    .page-world.leaving-backward {
      opacity: 0;
      will-change: transform, opacity;
      transform: translate3d(0, 24px, 0) scale(0.985);
      z-index: 5;
    }

    /* Pause all CSS animations inside inactive pages for 60fps efficiency */
    .page-world:not(.active) * {
      animation-play-state: paused !important;
    }

    .page-inner {
      position: relative;
      width: 100%;
      height: 100%;
      overflow-y: auto;
      overflow-x: hidden;
      scrollbar-width: none;
      -ms-overflow-style: none;
      z-index: 15;
    }
    .page-inner::-webkit-scrollbar {
      display: none;
    }

    /* Staggered Editorial Reveal Choreography (GPU transform + opacity only) */
    .reveal {
      opacity: 0;
      transform: translate3d(0, 20px, 0);
      transition: opacity 0.78s var(--ease-editorial), transform 0.88s var(--ease-editorial);
    }
    .page-world.active .reveal {
      opacity: 1;
      transform: translate3d(0, 0, 0);
    }
    .page-world.active .d1 { transition-delay: 0.08s; }
    .page-world.active .d2 { transition-delay: 0.18s; }
    .page-world.active .d3 { transition-delay: 0.28s; }
    .page-world.active .d4 { transition-delay: 0.38s; }
    .page-world.active .d5 { transition-delay: 0.48s; }
    .page-world.active .d6 { transition-delay: 0.58s; }

    /* Shared Editorial Flow Link / Button */
    .flow-link {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      cursor: pointer;
      transition: transform 0.35s var(--ease-editorial), opacity 0.3s ease;
    }
    .flow-link svg {
      transition: transform 0.35s var(--ease-editorial);
    }
    .flow-link:hover svg {
      transform: translate3d(5px, 0, 0);
    }

    /* Subtle Floating Toast (Zero Alert Popups) */
    #toast-pill {
      position: fixed;
      bottom: 24px;
      left: 50%;
      transform: translate3d(-50%, 16px, 0);
      opacity: 0;
      pointer-events: none;
      z-index: 60;
      padding: 9px 20px;
      border-radius: 999px;
      background: rgba(14, 13, 22, 0.92);
      border: 1px solid rgba(229, 197, 133, 0.4);
      color: #FAF6EE;
      font-size: 12px;
      letter-spacing: 0.06em;
      box-shadow: 0 14px 36px rgba(0, 0, 0, 0.35);
      transition: opacity 0.4s ease, transform 0.45s var(--ease-editorial);
    }
    #toast-pill.show {
      opacity: 1;
      transform: translate3d(-50%, 0, 0);
    }

    /* =========================================================================
       3. PAGE 01 — MIDNIGHT LUXURY (#060913, #E5C585, #FAF6EE)
       ========================================================================= */
    .p1-surface {
      background:
        radial-gradient(ellipse 65% 55% at 50% 42%, rgba(28, 39, 78, 0.52) 0%, rgba(6, 9, 19, 0.96) 68%, #04060E 100%);
    }

    .gold-foil {
      background: linear-gradient(115deg, #CFA658 14%, #FFF3D1 44%, #E5C585 65%, #F8E6BD 88%);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
    }

    /* Magnetic Glowing CTA Button */
    .magnetic-gold-btn {
      position: relative;
      display: inline-flex;
      align-items: center;
      gap: 14px;
      padding: 16px 38px;
      border-radius: 999px;
      background: linear-gradient(135deg, rgba(229, 197, 133, 0.18), rgba(229, 197, 133, 0.05));
      border: 1px solid rgba(229, 197, 133, 0.65);
      color: #FAF6EE;
      box-shadow: 0 0 36px rgba(229, 197, 133, 0.2), inset 0 0 16px rgba(229, 197, 133, 0.08);
      transition: box-shadow 0.4s ease, border-color 0.4s ease, background 0.4s ease;
      cursor: pointer;
    }
    .magnetic-gold-btn:hover {
      border-color: #FFF3D1;
      background: linear-gradient(135deg, rgba(229, 197, 133, 0.28), rgba(229, 197, 133, 0.1));
      box-shadow: 0 0 52px rgba(229, 197, 133, 0.42), inset 0 0 22px rgba(255, 243, 209, 0.18);
    }

    /* =========================================================================
       4. PAGE 02 — ROMANTIC BOTANICAL (#D4848D, #6B8471, #FCF8F3)
       ========================================================================= */
    .p2-surface {
      background-color: #FCF8F3;
      background-image:
        radial-gradient(ellipse 60% 52% at 10% 14%, rgba(212, 132, 141, 0.34) 0%, transparent 65%),
        radial-gradient(ellipse 58% 54% at 90% 85%, rgba(107, 132, 113, 0.28) 0%, transparent 65%),
        radial-gradient(ellipse 46% 42% at 84% 16%, rgba(235, 198, 202, 0.36) 0%, transparent 60%);
    }

    .heirloom-sheet {
      background: linear-gradient(165deg, rgba(255, 254, 251, 0.96) 0%, rgba(252, 246, 238, 0.92) 100%);
      border: 1px solid rgba(212, 132, 141, 0.32);
      box-shadow: 0 28px 65px rgba(84, 58, 62, 0.1), 0 2px 8px rgba(84, 58, 62, 0.05);
    }

    @keyframes botanicalSway {
      0%, 100% { transform: translate3d(0, 0, 0) rotate(-1.4deg); }
      50% { transform: translate3d(0, -6px, 0) rotate(1.6deg); }
    }
    .sway-flora {
      animation: botanicalSway 8s ease-in-out infinite;
      transform-origin: top left;
    }
    .sway-flora-br {
      animation: botanicalSway 9s ease-in-out infinite reverse;
      transform-origin: bottom right;
    }

    /* =========================================================================
       5. PAGE 03 — MODERN POP ART (#FF4D5A, #6C2BD9, #FFD23F, #140E24)
       ========================================================================= */
    .p3-surface {
      background-color: #FFD23F;
      background-image:
        radial-gradient(rgba(20, 14, 36, 0.11) 1.5px, transparent 1.5px),
        linear-gradient(124deg, #FFD23F 0%, #FFE066 47%, #FF4D5A 47.2%, #FF4D5A 77%, #6C2BD9 77.2%, #6C2BD9 100%);
      background-size: 16px 16px, 100% 100%;
    }

    .neo-pop-box {
      border: 3px solid #140E24;
      box-shadow: 6px 6px 0px #140E24;
      transition: transform 0.22s var(--ease-spring), box-shadow 0.22s var(--ease-spring);
    }
    .neo-pop-box:hover {
      transform: translate3d(-3px, -3px, 0);
      box-shadow: 9px 9px 0px #140E24;
    }
    .neo-pop-box:active {
      transform: translate3d(3px, 3px, 0);
      box-shadow: 2px 2px 0px #140E24;
    }

    @keyframes kineticSpin {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }
    .kinetic-spin {
      animation: kineticSpin 28s linear infinite;
    }

    @keyframes stickerPop {
      0% { transform: scale3d(1, 1, 1); }
      35% { transform: scale3d(1.07, 1.07, 1) rotate(-2deg); }
      70% { transform: scale3d(0.97, 0.97, 1) rotate(1.5deg); }
      100% { transform: scale3d(1, 1, 1) rotate(0deg); }
    }
    .do-sticker-pop {
      animation: stickerPop 0.42s var(--ease-spring);
    }

    /* =========================================================================
       6. PAGE 04 — LUXURY EDITORIAL MAGAZINE (#4A1525, #EFE6DA, #26171A, #B88A44)
       ========================================================================= */
    .p4-surface {
      background-color: #EFE6DA;
      background-image:
        radial-gradient(circle at 86% 14%, rgba(74, 21, 37, 0.08) 0%, transparent 48%),
        radial-gradient(circle at 12% 88%, rgba(184, 138, 68, 0.1) 0%, transparent 45%);
    }

    .mag-tab {
      border: 1px solid rgba(74, 21, 37, 0.22);
      transition: background-color 0.32s ease, color 0.32s ease, border-color 0.32s ease, transform 0.32s var(--ease-editorial);
    }
    .mag-tab.active {
      background-color: #4A1525;
      color: #EFE6DA;
      border-color: #4A1525;
    }
    .mag-tab:not(.active):hover {
      background-color: rgba(74, 21, 37, 0.07);
      border-color: #B88A44;
    }

    @keyframes magCrossfade {
      from { opacity: 0; transform: translate3d(0, 10px, 0); }
      to { opacity: 1; transform: translate3d(0, 0, 0); }
    }
    .mag-fade {
      animation: magCrossfade 0.5s var(--ease-editorial) forwards;
    }

    /* =========================================================================
       7. PAGE 05 — DREAMY PASTEL MEMORY GARDEN (#EAE4F7, #E1EFFA, #F9E6EE, #2E2344)
       ========================================================================= */
    .p5-surface {
      background:
        radial-gradient(circle at 18% 20%, #EAE4F7 0%, transparent 55%),
        radial-gradient(circle at 84% 22%, #E1EFFA 0%, transparent 55%),
        radial-gradient(circle at 75% 84%, #F9E6EE 0%, transparent 56%),
        linear-gradient(135deg, #F3EEFC 0%, #EAF4FC 50%, #FCF0F5 100%);
    }

    /* Zero-blur GPU-friendly translucent keepsake card with specular edge */
    .pastel-keepsake-card {
      background: linear-gradient(155deg, rgba(255, 255, 255, 0.86) 0%, rgba(255, 255, 255, 0.64) 100%);
      border: 1px solid rgba(255, 255, 255, 0.95);
      box-shadow:
        0 18px 38px rgba(46, 35, 68, 0.09),
        inset 0 1px 0 rgba(255, 255, 255, 1);
      transition: transform 0.42s var(--ease-editorial), box-shadow 0.42s var(--ease-editorial);
    }
    .pastel-keepsake-card:hover {
      transform: translate3d(0, -7px, 0) scale(1.015);
      box-shadow:
        0 26px 52px rgba(46, 35, 68, 0.15),
        0 0 26px rgba(249, 230, 238, 0.8);
    }

    @keyframes gentleFloat {
      0%, 100% { transform: translate3d(0, 0, 0); }
      50% { transform: translate3d(0, -6px, 0); }
    }
    .float-slow-1 { animation: gentleFloat 6.2s ease-in-out infinite; }
    .float-slow-2 { animation: gentleFloat 7.4s ease-in-out 0.9s infinite; }

    /* =========================================================================
       8. PAGE 06 — LUXURY RED CARPET SURPRISE (#090608, #9E1428, #E6C17A)
       ========================================================================= */
    .p6-surface {
      background:
        radial-gradient(ellipse 65% 56% at 50% 24%, rgba(158, 20, 40, 0.48) 0%, rgba(42, 7, 14, 0.6) 46%, #090608 84%),
        #090608;
    }

    .carpet-spotlight {
      background: conic-gradient(from 180deg at 50% 0%, transparent 152deg, rgba(230, 193, 122, 0.11) 174deg, rgba(230, 193, 122, 0.18) 180deg, rgba(230, 193, 122, 0.11) 186deg, transparent 208deg);
      pointer-events: none;
    }

    @keyframes giftHover {
      0%, 100% { transform: translate3d(0, 0, 0); }
      50% { transform: translate3d(0, -9px, 0); }
    }
    .gift-hover {
      animation: giftHover 3.6s ease-in-out infinite;
    }

    .gift-lid-group {
      transition: transform 0.95s var(--ease-editorial), opacity 0.75s ease;
      transform-origin: center bottom;
    }
    .gift-is-open .gift-lid-group {
      transform: translate3d(0, -115px, 0) rotate(-16deg) scale(1.05);
      opacity: 0;
    }

    .gift-base-group {
      transition: transform 0.85s var(--ease-editorial), opacity 0.7s ease;
    }
    .gift-is-open .gift-base-group {
      transform: translate3d(0, 20px, 0) scale(0.88);
      opacity: 0;
    }

    @keyframes countBeat {
      0% { transform: scale3d(0.55, 0.55, 1); opacity: 0; }
      35% { transform: scale3d(1.1, 1.1, 1); opacity: 1; }
      78% { transform: scale3d(1, 1, 1); opacity: 1; }
      100% { transform: scale3d(1.38, 1.38, 1); opacity: 0; }
    }
    .count-beat {
      animation: countBeat 0.8s var(--ease-editorial) forwards;
    }

    .velvet-reveal-panel {
      background: linear-gradient(155deg, rgba(24, 10, 14, 0.96) 0%, rgba(54, 10, 20, 0.94) 55%, rgba(14, 9, 12, 0.98) 100%);
      border: 1px solid rgba(230, 193, 122, 0.55);
      box-shadow: 0 28px 80px rgba(0, 0, 0, 0.75), 0 0 50px rgba(230, 193, 122, 0.14);
    }

    .vip-gold-pass {
      background: linear-gradient(130deg, #B88A36 0%, #F5E1A4 34%, #D4A84E 62%, #FCECC0 86%, #B88A36 100%);
      color: #1A0E08;
      box-shadow: 0 14px 34px rgba(230, 193, 122, 0.28);
    }

    /* =========================================================================
       9. PAGE 07 — CELESTIAL DREAM (#0E0B26, #DCE6F7, #182352, #F3D999)
       ========================================================================= */
    .p7-surface {
      background:
        radial-gradient(circle at 82% 18%, rgba(62, 92, 184, 0.34) 0%, transparent 46%),
        radial-gradient(circle at 18% 80%, rgba(92, 54, 168, 0.28) 0%, transparent 50%),
        linear-gradient(160deg, #0E0B26 0%, #131138 45%, #182352 100%);
    }

    /* GPU-composited translucent wish card (zero backdrop-filter lag) */
    .wish-pill-card {
      background: linear-gradient(145deg, rgba(34, 34, 86, 0.82) 0%, rgba(20, 22, 58, 0.78) 100%);
      border: 1px solid rgba(220, 230, 247, 0.18);
      transition: transform 0.35s var(--ease-editorial), border-color 0.35s ease, background 0.35s ease;
    }
    .wish-pill-card:hover,
    .wish-pill-card.active {
      background: linear-gradient(145deg, rgba(54, 56, 132, 0.92) 0%, rgba(28, 34, 84, 0.9) 100%);
      border-color: rgba(243, 217, 153, 0.72);
      transform: translate3d(0, -2px, 0);
    }

    @keyframes starBeacon {
      0%, 100% { opacity: 0.72; transform: scale3d(1, 1, 1); }
      50% { opacity: 1; transform: scale3d(1.18, 1.18, 1); }
    }
    .star-beacon {
      transform-box: fill-box;
      transform-origin: center;
      animation: starBeacon 3.2s ease-in-out infinite;
    }

    /* =========================================================================
       10. PAGE 08 — CHAMPAGNE CELEBRATION (#F6EBDC, #FFFDF9, #C87D7B, #3D2827)
       ========================================================================= */
    .p8-surface {
      background:
        radial-gradient(circle at 50% 28%, rgba(255, 253, 249, 0.96) 0%, rgba(246, 235, 220, 0.92) 52%, rgba(230, 194, 188, 0.62) 100%);
    }

    .rosegold-foil {
      background: linear-gradient(120deg, #9C5755 0%, #DDA09D 28%, #B66B69 52%, #EABAB7 78%, #9C5755 100%);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
    }
  </style>
</head>
<body>

  <!-- Unified 60fps HTML5 Canvas Atmosphere Layer -->
  <canvas id="atmosphere-canvas" aria-hidden="true"></canvas>

  <!-- Razor-Thin 2px Top Hairline Progress Bar -->
  <div id="progress-track" aria-hidden="true">
    <div id="progress-fill"></div>
  </div>

  <!-- Minimal Unobtrusive Back Arrow (Visible Only on Pages 02–08) -->
  <button id="back-arrow-btn" class="corner-chrome chrome-light-text" aria-label="Previous Chapter" title="Previous Chapter">
    <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
      <line x1="19" y1="12" x2="5" y2="12"></line>
      <polyline points="12 19 5 12 12 5"></polyline>
    </svg>
  </button>

  <!-- Quiet Understated Page Index (01 / 08) -->
  <div id="page-index-badge" class="corner-chrome chrome-light-text" aria-live="polite">01 / 08</div>

  <!-- Subtle Floating Toast -->
  <div id="toast-pill" role="status"></div>

  <!-- =========================================================================
       FULL-SCREEN 8-CHAPTER EDITORIAL STAGE
       ========================================================================= -->
  <main id="stage">

    <!-- =======================================================================
         PAGE 01 — THE GRAND ENTRANCE (MIDNIGHT LUXURY)
         ======================================================================= -->
    <section id="page-1" class="page-world active p1-surface" data-page="0">
      <div class="page-inner flex items-center justify-center px-6 py-16">
        <div class="max-w-3xl mx-auto text-center relative z-20">
          <!-- Delicate SVG Filigree Crest -->
          <div class="reveal d1 flex items-center justify-center gap-4 mb-6 text-[#E5C585]">
            <svg class="w-16 sm:w-24 h-4 opacity-75" viewBox="0 0 100 16" fill="none">
              <path d="M0 8H76C82 8 85 3 90 3C94 3 96 8 92 11C89 13 85 11 86 8" stroke="currentColor" stroke-width="1" stroke-linecap="round" />
            </svg>
            <svg class="w-6 h-6" viewBox="0 0 32 32" fill="none">
              <path d="M16 2L18.6 13.4L30 16L18.6 18.6L16 30L13.4 18.6L2 16L13.4 13.4L16 2Z" fill="currentColor" />
            </svg>
            <svg class="w-16 sm:w-24 h-4 opacity-75 -scale-x-100" viewBox="0 0 100 16" fill="none">
              <path d="M0 8H76C82 8 85 3 90 3C94 3 96 8 92 11C89 13 85 11 86 8" stroke="currentColor" stroke-width="1" stroke-linecap="round" />
            </svg>
          </div>

          <!-- Cinzel Eyebrow -->
          <p class="reveal d2 font-cinzel text-xs sm:text-sm tracking-[0.38em] text-[#E5C585] uppercase mb-5">
            A Special Day for Roshni
          </p>

          <!-- Monumental Birthday Greeting -->
          <h1 class="reveal d3 font-playfair text-5xl sm:text-7xl md:text-[5.25rem] leading-[1.06] tracking-tight text-[#FAF6EE] font-medium mb-5">
            Happy Birthday,<br />
            <span class="gold-foil italic font-cormorant font-semibold text-6xl sm:text-8xl md:text-[6.2rem]">Roshni</span>
          </h1>

          <!-- Refined Poetic Subtitle -->
          <p class="reveal d4 font-cormorant italic text-xl sm:text-2xl text-[#FAF6EE]/80 max-w-xl mx-auto leading-relaxed mb-10">
            An interactive digital keepsake crafted to celebrate your light, your warmth, and every chapter still to unfold.
          </p>

          <!-- Magnetic-Hover Enter Experience Button -->
          <div class="reveal d5 flex flex-col items-center gap-5">
            <button id="magnetic-enter-btn" class="magnetic-gold-btn font-cinzel text-xs sm:text-sm tracking-[0.28em] uppercase">
              <span>Enter Experience</span>
              <svg class="w-4 h-4 text-[#E5C585]" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
                <line x1="5" y1="12" x2="19" y2="12"></line>
                <polyline points="12 5 19 12 12 19"></polyline>
              </svg>
            </button>
            <span class="font-manrope text-[11px] tracking-[0.22em] uppercase text-[#FAF6EE]/35">
              Scroll, Swipe, or Tap to Begin
            </span>
          </div>
        </div>
      </div>
    </section>

    <!-- =======================================================================
         PAGE 02 — A BLOOMING BEGINNING (ROMANTIC BOTANICAL)
         ======================================================================= -->
    <section id="page-2" class="page-world p2-surface" data-page="1">
      <!-- Top-Left Swaying Inline SVG Botanical Roses & Sage Leaves -->
      <svg class="sway-flora pointer-events-none absolute -top-6 -left-6 w-48 sm:w-72 md:w-88 opacity-90 z-0" viewBox="0 0 320 320" fill="none">
        <path d="M16 14C64 72 114 130 196 168" stroke="#5A7360" stroke-width="2" stroke-linecap="round" />
        <path d="M36 88C92 100 138 142 166 212" stroke="#6B8471" stroke-width="1.6" stroke-linecap="round" />
        <ellipse cx="94" cy="74" rx="28" ry="11" transform="rotate(-28 94 74)" fill="#7E9884" opacity="0.72" />
        <ellipse cx="148" cy="112" rx="25" ry="10" transform="rotate(-12 148 112)" fill="#6B8471" opacity="0.65" />
        <ellipse cx="72" cy="144" rx="26" ry="10" transform="rotate(35 72 144)" fill="#8EA894" opacity="0.7" />
        <!-- Watercolour Dusty Rose Peony -->
        <g transform="translate(88 86)">
          <circle cx="0" cy="0" r="42" fill="#E6AEB5" opacity="0.52" />
          <circle cx="-13" cy="-9" r="27" fill="#D4848D" opacity="0.68" />
          <circle cx="15" cy="-7" r="25" fill="#DF99A1" opacity="0.72" />
          <circle cx="2" cy="13" r="26" fill="#C9737D" opacity="0.65" />
          <circle cx="0" cy="0" r="17" fill="#F2CFD3" opacity="0.9" />
          <path d="M-8 -2C-4 -9 7 -7 8 0C9 7 -2 11 -7 5" stroke="#A65560" stroke-width="1.4" stroke-linecap="round" />
          <circle cx="0" cy="0" r="3.8" fill="#D4A46A" />
        </g>
        <!-- Rose Bud -->
        <g transform="translate(184 156) rotate(28)">
          <ellipse cx="0" cy="0" rx="15" ry="21" fill="#D4848D" opacity="0.78" />
          <ellipse cx="2" cy="-2" rx="9" ry="15" fill="#F0C6CB" opacity="0.92" />
        </g>
      </svg>

      <!-- Bottom-Right Swaying Inline SVG Botanical Cluster -->
      <svg class="sway-flora-br pointer-events-none absolute -bottom-8 -right-8 w-52 sm:w-80 md:w-96 opacity-90 z-0" viewBox="0 0 340 340" fill="none">
        <path d="M320 310C260 245 210 198 122 162" stroke="#5A7360" stroke-width="2" stroke-linecap="round" />
        <path d="M298 228C242 214 190 176 160 112" stroke="#6B8471" stroke-width="1.6" stroke-linecap="round" />
        <ellipse cx="230" cy="242" rx="28" ry="11" transform="rotate(-24 230 242)" fill="#7E9884" opacity="0.7" />
        <ellipse cx="176" cy="204" rx="24" ry="10" transform="rotate(-12 176 204)" fill="#6B8471" opacity="0.65" />
        <ellipse cx="256" cy="176" rx="24" ry="10" transform="rotate(36 256 176)" fill="#8EA894" opacity="0.68" />
        <g transform="translate(242 232)">
          <circle cx="0" cy="0" r="44" fill="#E6AEB5" opacity="0.5" />
          <circle cx="14" cy="9" r="27" fill="#C9737D" opacity="0.68" />
          <circle cx="-14" cy="8" r="25" fill="#D4848D" opacity="0.72" />
          <circle cx="-2" cy="-13" r="25" fill="#DF99A1" opacity="0.75" />
          <circle cx="0" cy="0" r="17" fill="#F5D7DB" opacity="0.92" />
          <path d="M-8 3C-5 -7 7 -9 10 -1C11 6 1 11 -6 6" stroke="#A65560" stroke-width="1.4" stroke-linecap="round" />
          <circle cx="0" cy="0" r="3.8" fill="#D4A46A" />
        </g>
      </svg>

      <div class="page-inner flex items-center justify-center px-5 sm:px-10 py-14">
        <article class="heirloom-sheet rounded-[2rem] w-full max-w-4xl p-7 sm:p-11 md:p-14 grid grid-cols-1 md:grid-cols-12 gap-8 md:gap-10 items-center relative z-20">
          <!-- Left Botanical Crest Column -->
          <div class="md:col-span-4 flex flex-col items-center md:items-start text-center md:text-left md:border-r md:border-[#6B8471]/25 md:pr-8">
            <div class="reveal d1 w-16 h-16 rounded-full bg-[#FCF8F3] border border-[#D4848D]/50 flex items-center justify-center mb-5">
              <svg class="w-10 h-10 text-[#6B8471]" viewBox="0 0 60 60" fill="none">
                <circle cx="30" cy="30" r="23" stroke="#D4848D" stroke-width="1" stroke-dasharray="2 2.5" />
                <path d="M30 45V17" stroke="#6B8471" stroke-width="1.3" stroke-linecap="round" />
                <path d="M30 34C22 32 18 26 19 20C25 21 29 26 30 34Z" fill="#6B8471" opacity="0.6" />
                <path d="M30 29C38 27 42 21 41 15C35 16 31 21 30 29Z" fill="#6B8471" opacity="0.48" />
                <circle cx="30" cy="16" r="4.8" fill="#D4848D" />
              </svg>
            </div>
            <p class="reveal d2 font-cinzel text-[10px] tracking-[0.28em] uppercase text-[#6B8471] mb-2">
              Chapter Two
            </p>
            <h2 class="reveal d3 font-playfair text-3xl sm:text-4xl text-[#362427] leading-tight mb-4">
              A Blooming<br /><span class="italic font-cormorant text-[#B8636D]">Beginning</span>
            </h2>
            <p class="reveal d4 font-dmsans text-xs leading-relaxed text-[#6B5A5D] max-w-[215px]">
              An heirloom birthday note, folded in quiet admiration and warm wishes for your year ahead.
            </p>
          </div>

          <!-- Right Personalised Birthday Letter -->
          <div class="md:col-span-8 flex flex-col justify-between">
            <div class="reveal d2 flex items-center justify-between border-b border-[#D4848D]/35 pb-3 mb-5">
              <span class="font-cormorant italic text-xl text-[#9C525C]">Dearest Roshni,</span>
              <span class="font-cinzel text-[10px] tracking-[0.24em] text-[#6B8471] uppercase">With Warmth</span>
            </div>

            <div class="reveal d3 font-cormorant text-lg sm:text-[1.3rem] leading-[1.74] text-[#3B2D30] space-y-4">
              <p>
                <span class="float-left font-playfair text-5xl leading-[0.82] pr-2.5 pt-1 text-[#D4848D]">T</span>here are rare souls who make every season feel softer, brighter, and infinitely more alive simply by being in the room. You are one of those rare people.
              </p>
              <p>
                May this new chapter bloom effortlessly around you—filled with slow mornings that feel like poetry, laughter that echoes past midnight, dreams that unfold bigger than you imagined, and moments where you feel deeply celebrated.
              </p>
            </div>

            <div class="reveal d4 mt-7 pt-5 border-t border-[#6B8471]/20 flex flex-wrap items-center justify-between gap-4">
              <p class="font-vibes text-3xl text-[#C46D77] leading-none">Always cheering for you</p>
              <button data-goto="2" class="flow-link px-5 py-2.5 rounded-full bg-[#6B8471] text-[#FCF8F3] text-xs font-manrope font-semibold tracking-[0.16em] uppercase hover:bg-[#58705E]">
                <span>Continue Reading</span>
                <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <line x1="5" y1="12" x2="19" y2="12"></line>
                  <polyline points="12 5 19 12 12 19"></polyline>
                </svg>
              </button>
            </div>
          </div>
        </article>
      </div>
    </section>

    <!-- =======================================================================
         PAGE 03 — THE CELEBRATION (MODERN POP ART)
         ======================================================================= -->
    <section id="page-3" class="page-world p3-surface" data-page="2">
      <!-- Kinetic SVG Starburst -->
      <svg class="kinetic-spin pointer-events-none absolute -top-16 -right-16 w-56 h-56 sm:w-72 sm:h-72 z-0" viewBox="0 0 200 200">
        <polygon points="100,4 118,52 168,26 146,74 196,86 152,114 182,160 130,148 124,196 96,154 56,188 68,136 16,138 56,102 14,68 68,72 56,18 94,54" fill="#FFD23F" stroke="#140E24" stroke-width="5" />
      </svg>

      <!-- Kinetic SVG Geometric Zigzag -->
      <svg class="pointer-events-none absolute bottom-10 left-8 w-36 h-12 hidden md:block z-0" viewBox="0 0 140 40" fill="none">
        <polyline points="4,32 24,8 44,32 64,8 84,32 104,8 124,32 136,16" stroke="#140E24" stroke-width="6" stroke-linecap="square" />
      </svg>

      <div class="page-inner flex items-center justify-center px-5 sm:px-10 py-14">
        <div class="w-full max-w-6xl grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-8 items-center relative z-20">
          <!-- Left Oversized Pop-Art Headline Block -->
          <div class="lg:col-span-6 space-y-5">
            <div class="reveal d1 inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-white border-[2.5px] border-[#140E24] shadow-[4px_4px_0_#140E24]">
              <span class="w-2.5 h-2.5 rounded-full bg-[#FF4D5A] border border-[#140E24]"></span>
              <span class="font-dmsans font-extrabold text-xs tracking-[0.18em] uppercase text-[#140E24]">Chapter Three &middot; Pure Energy</span>
            </div>

            <div class="reveal d2 bg-white neo-pop-box rounded-3xl p-6 sm:p-8">
              <h2 class="font-dmsans font-extrabold text-4xl sm:text-6xl xl:text-[4.15rem] leading-[0.94] tracking-tight text-[#140E24] uppercase">
                IT'S<br />
                <span class="font-playfair italic text-[#FF4D5A] capitalize">Roshni's</span><br />
                <span class="inline-block bg-[#FFD23F] px-3 py-0.5 mt-1 border-[3px] border-[#140E24] text-[#6C2BD9]">DAY!</span>
              </h2>
              <p class="font-dmsans font-medium text-sm sm:text-base text-[#140E24]/85 mt-4 leading-relaxed">
                Turn the celebration all the way up! Today belongs to bold laughter, extra cake, zero worries, and unstoppable main-character sparkle.
              </p>

              <!-- Live Pop Confetti Trigger + Editorial Flow CTA -->
              <div class="mt-6 flex flex-wrap items-center justify-between gap-3">
                <button id="pop-confetti-btn" class="neo-pop-box px-6 py-3.5 rounded-2xl bg-[#6C2BD9] text-white font-dmsans font-extrabold text-xs sm:text-sm tracking-[0.14em] uppercase inline-flex items-center gap-2.5 cursor-pointer">
                  <span>Pop Confetti</span>
                  <svg class="w-4 h-4 text-[#FFD23F]" viewBox="0 0 24 24" fill="currentColor">
                    <path d="M12 2l2.9 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l7.1-1.01L12 2z" />
                  </svg>
                </button>

                <button data-goto="3" class="flow-link px-5 py-3.5 rounded-2xl bg-[#FFD23F] border-[2.5px] border-[#140E24] font-dmsans font-extrabold text-xs tracking-[0.14em] uppercase text-[#140E24] hover:bg-white">
                  <span>Keep Celebrating</span>
                  <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4">
                    <line x1="5" y1="12" x2="19" y2="12"></line>
                    <polyline points="12 5 19 12 12 19"></polyline>
                  </svg>
                </button>
              </div>
            </div>
          </div>

          <!-- Right 2x2 Interactive Pop-Art Sticker Cards -->
          <div class="lg:col-span-6 grid grid-cols-2 gap-4 sm:gap-5">
            <button class="pop-sticker neo-pop-box reveal d2 rounded-3xl bg-[#FF4D5A] text-white p-5 sm:p-6 text-left flex flex-col justify-between min-h-[164px] sm:min-h-[192px] cursor-pointer" data-note="100% ICONIC — Unmatched energy, warmth & style!">
              <div class="flex items-start justify-between">
                <span class="w-11 h-11 rounded-2xl bg-[#FFD23F] border-[2.5px] border-[#140E24] flex items-center justify-center shadow-[3px_3px_0_#140E24]">
                  <svg class="w-6 h-6 text-[#140E24]" viewBox="0 0 24 24" fill="currentColor">
                    <path d="M3 18h18v2H3v-2zm0-2l2-9 5 4 2-6 2 6 5-4 2 9H3z" />
                  </svg>
                </span>
                <span class="text-[10px] font-extrabold uppercase tracking-widest bg-[#140E24] text-[#FFD23F] px-2.5 py-1 rounded-full">Tap</span>
              </div>
              <div class="mt-4">
                <p class="font-dmsans font-extrabold text-lg sm:text-xl leading-tight uppercase">100% Iconic</p>
                <p class="sticker-caption font-dmsans text-xs text-white/95 mt-1 font-medium">Burst celebratory note</p>
              </div>
            </button>

            <button class="pop-sticker neo-pop-box reveal d3 rounded-3xl bg-[#6C2BD9] text-white p-5 sm:p-6 text-left flex flex-col justify-between min-h-[164px] sm:min-h-[192px] cursor-pointer" data-note="MAIN CHARACTER — Every spotlight belongs to Roshni today!">
              <div class="flex items-start justify-between">
                <span class="w-11 h-11 rounded-2xl bg-white border-[2.5px] border-[#140E24] flex items-center justify-center shadow-[3px_3px_0_#140E24]">
                  <svg class="w-6 h-6 text-[#FF4D5A]" viewBox="0 0 24 24" fill="currentColor">
                    <polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2" />
                  </svg>
                </span>
                <span class="text-[10px] font-extrabold uppercase tracking-widest bg-[#FFD23F] text-[#140E24] px-2.5 py-1 rounded-full">Tap</span>
              </div>
              <div class="mt-4">
                <p class="font-dmsans font-extrabold text-lg sm:text-xl leading-tight uppercase">Main Character</p>
                <p class="sticker-caption font-dmsans text-xs text-white/95 mt-1 font-medium">Burst birthday hype</p>
              </div>
            </button>

            <button class="pop-sticker neo-pop-box reveal d4 rounded-3xl bg-[#FFD23F] text-[#140E24] p-5 sm:p-6 text-left flex flex-col justify-between min-h-[164px] sm:min-h-[192px] cursor-pointer" data-note="PURE RADIANCE — Your smile brightens every single room!">
              <div class="flex items-start justify-between">
                <span class="w-11 h-11 rounded-2xl bg-[#FF4D5A] border-[2.5px] border-[#140E24] flex items-center justify-center shadow-[3px_3px_0_#140E24]">
                  <svg class="w-6 h-6 text-white" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round">
                    <circle cx="12" cy="12" r="4" fill="currentColor"></circle>
                    <line x1="12" y1="2" x2="12" y2="5"></line>
                    <line x1="12" y1="19" x2="12" y2="22"></line>
                    <line x1="4.93" y1="4.93" x2="7.05" y2="7.05"></line>
                    <line x1="16.95" y1="16.95" x2="19.07" y2="19.07"></line>
                    <line x1="2" y1="12" x2="5" y2="12"></line>
                    <line x1="19" y1="12" x2="22" y2="12"></line>
                  </svg>
                </span>
                <span class="text-[10px] font-extrabold uppercase tracking-widest bg-[#140E24] text-white px-2.5 py-1 rounded-full">Tap</span>
              </div>
              <div class="mt-4">
                <p class="font-dmsans font-extrabold text-lg sm:text-xl leading-tight uppercase">Pure Radiance</p>
                <p class="sticker-caption font-dmsans text-xs text-[#140E24]/80 mt-1 font-semibold">Burst golden joy</p>
              </div>
            </button>

            <button class="pop-sticker neo-pop-box reveal d5 rounded-3xl bg-white text-[#140E24] p-5 sm:p-6 text-left flex flex-col justify-between min-h-[164px] sm:min-h-[192px] cursor-pointer" data-note="MAKE A WISH — May every bold dream come true this year!">
              <div class="flex items-start justify-between">
                <span class="w-11 h-11 rounded-2xl bg-[#6C2BD9] border-[2.5px] border-[#140E24] flex items-center justify-center shadow-[3px_3px_0_#140E24]">
                  <svg class="w-6 h-6 text-[#FFD23F]" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                    <path d="M20 21v-8a2 2 0 0 0-2-2H6a2 2 0 0 0-2 2v8"></path>
                    <path d="M4 16s.5-1 2-1 2.5 2 4 2 2.5-2 4-2 2.5 2 4 2 2-1 2-1"></path>
                    <path d="M2 21h20"></path>
                    <path d="M7 8v3"></path>
                    <path d="M12 8v3"></path>
                    <path d="M17 8v3"></path>
                  </svg>
                </span>
                <span class="text-[10px] font-extrabold uppercase tracking-widest bg-[#FF4D5A] text-white px-2.5 py-1 rounded-full">Tap</span>
              </div>
              <div class="mt-4">
                <p class="font-dmsans font-extrabold text-lg sm:text-xl leading-tight uppercase">Make a Wish!</p>
                <p class="sticker-caption font-dmsans text-xs text-[#140E24]/75 mt-1 font-semibold">Burst birthday cheer</p>
              </div>
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- =======================================================================
         PAGE 04 — A LITTLE APPRECIATION (LUXURY EDITORIAL MAGAZINE)
         ======================================================================= -->
    <section id="page-4" class="page-world p4-surface" data-page="3">
      <div class="page-inner flex items-center justify-center px-5 sm:px-10 py-14">
        <div class="w-full max-w-6xl border-y border-[#4A1525]/20 py-5 sm:py-7 relative z-20">
          <!-- High-Fashion Editorial Masthead -->
          <div class="reveal d1 flex flex-wrap items-center justify-between gap-2 pb-4 border-b border-[#4A1525]/20 text-[#4A1525]">
            <span class="font-cinzel text-[10px] sm:text-xs tracking-[0.26em] font-semibold uppercase">Chapter Four &mdash; The Roshni Issue</span>
            <span class="hidden sm:inline font-cormorant italic text-sm text-[#26171A]/80">An Ode to Light, Grace &amp; Kindness</span>
            <span class="font-cinzel text-[10px] sm:text-xs tracking-[0.24em] text-[#B88A44] uppercase font-semibold">Editorial Tribute</span>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 lg:gap-10 pt-6 sm:pt-8 items-stretch">
            <!-- Left Asymmetric Feature Headline & 4 Interactive Tabs -->
            <div class="lg:col-span-5 flex flex-col justify-between lg:border-r border-[#4A1525]/20 lg:pr-9">
              <div>
                <p class="reveal d1 font-dmsans text-[11px] tracking-[0.26em] uppercase text-[#B88A44] font-semibold mb-2">
                  Feature Essay
                </p>
                <h2 class="reveal d2 font-playfair text-4xl sm:text-5xl xl:text-[3.4rem] leading-[1.06] text-[#4A1525] font-medium mb-4">
                  The Art of<br /><span class="italic font-cormorant font-semibold text-[#26171A]">Being Roshni</span>
                </h2>
                <div class="reveal d3 flex items-center gap-3 my-4 text-[#B88A44]">
                  <span class="w-10 h-[1px] bg-[#4A1525]/40"></span>
                  <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="currentColor">
                    <path d="M12 2L14.5 9.5L22 12L14.5 14.5L12 22L9.5 14.5L2 12L9.5 9.5L12 2Z" />
                  </svg>
                  <span class="flex-1 h-[1px] bg-[#4A1525]/15"></span>
                </div>
                <p class="reveal d3 font-cormorant text-lg sm:text-[1.18rem] leading-relaxed text-[#26171A]/85">
                  In every language of the heart, <em>Roshni</em> means light—and somehow, you live up to your name effortlessly, turning ordinary days into cherished warmth.
                </p>
              </div>

              <!-- 4 Interactive Chapter Tabs -->
              <div class="reveal d4 mt-6">
                <div class="grid grid-cols-2 gap-2.5" id="mag-tabs">
                  <button class="mag-tab active px-4 py-3 rounded-xl text-left cursor-pointer" data-tab="0">
                    <span class="block font-cinzel text-[10px] tracking-[0.2em] text-[#B88A44]">01</span>
                    <span class="font-playfair text-base font-medium">Warmth</span>
                  </button>
                  <button class="mag-tab px-4 py-3 rounded-xl text-left text-[#26171A] cursor-pointer" data-tab="1">
                    <span class="block font-cinzel text-[10px] tracking-[0.2em] text-[#B88A44]">02</span>
                    <span class="font-playfair text-base font-medium">Grace</span>
                  </button>
                  <button class="mag-tab px-4 py-3 rounded-xl text-left text-[#26171A] cursor-pointer" data-tab="2">
                    <span class="block font-cinzel text-[10px] tracking-[0.2em] text-[#B88A44]">03</span>
                    <span class="font-playfair text-base font-medium">Radiance</span>
                  </button>
                  <button class="mag-tab px-4 py-3 rounded-xl text-left text-[#26171A] cursor-pointer" data-tab="3">
                    <span class="block font-cinzel text-[10px] tracking-[0.2em] text-[#B88A44]">04</span>
                    <span class="font-playfair text-base font-medium">Joy</span>
                  </button>
                </div>
              </div>
            </div>

            <!-- Right Burgundy & Antique Gold Pull-Quote Spread -->
            <div class="lg:col-span-7 flex flex-col justify-between reveal d3">
              <div id="mag-spread" class="h-full rounded-2xl bg-[#4A1525] text-[#EFE6DA] p-7 sm:p-10 flex flex-col justify-between relative overflow-hidden shadow-xl">
                <span id="mag-big-num" class="pointer-events-none select-none absolute -bottom-6 right-4 font-playfair italic text-[9rem] sm:text-[11rem] leading-none text-[#B88A44]/[0.14]">01</span>

                <div>
                  <div class="flex items-center justify-between text-[#B88A44] mb-6">
                    <span id="mag-chapter-tag" class="font-cinzel text-xs tracking-[0.28em] uppercase">01 &mdash; Warmth</span>
                    <span class="font-cormorant italic text-sm text-[#EFE6DA]/75">For Roshni</span>
                  </div>

                  <blockquote id="mag-quote" class="font-playfair italic text-2xl sm:text-3xl md:text-[2.05rem] leading-[1.28] text-[#FFF9F0] mb-6">
                    “She has the quiet magic of making everyone around her feel seen, heard, and effortlessly at home.”
                  </blockquote>

                  <div class="w-16 h-[1px] bg-[#B88A44]/60 mb-6"></div>

                  <p id="mag-body" class="font-cormorant text-lg sm:text-xl leading-[1.7] text-[#EFE6DA]/90 max-w-2xl">
                    Your kindness is never loud, yet it leaves an unforgettable imprint. Whether it is a thoughtful message or the comfort of your presence, you carry a rare warmth that softens the world.
                  </p>
                </div>

                <div class="mt-8 pt-4 border-t border-[#EFE6DA]/15 flex flex-wrap items-center justify-between gap-3">
                  <span id="mag-footer-note" class="text-[11px] font-dmsans tracking-[0.16em] uppercase text-[#B88A44]">Signature Trait: Effortless Kindness</span>
                  <button data-goto="4" class="flow-link text-xs font-cinzel tracking-[0.2em] uppercase text-[#EFE6DA] hover:text-[#B88A44]">
                    <span>Enter the Garden</span>
                    <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
                      <line x1="5" y1="12" x2="19" y2="12"></line>
                      <polyline points="12 5 19 12 12 19"></polyline>
                    </svg>
                  </button>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =======================================================================
         PAGE 05 — THE MEMORY GARDEN (DREAMY PASTEL)
         ======================================================================= -->
    <section id="page-5" class="page-world p5-surface" data-page="4">
      <div class="page-inner flex items-center justify-center px-5 sm:px-10 py-14">
        <div class="w-full max-w-6xl relative z-20">
          <!-- Peaceful Header -->
          <div class="text-center mb-7 sm:mb-9">
            <p class="reveal d1 font-cinzel text-[11px] tracking-[0.3em] uppercase text-[#6D5B8A] mb-2">
              Chapter Five &middot; Keepsakes
            </p>
            <h2 class="reveal d2 font-playfair text-4xl sm:text-5xl text-[#2E2344] font-medium">
              The Memory <span class="italic font-cormorant text-[#8E5B99]">Garden</span>
            </h2>
            <p class="reveal d3 font-dmsans text-xs sm:text-sm text-[#2E2344]/70 mt-2 max-w-lg mx-auto">
              Select any floating keepsake to read its full note—or add your own photo preview inside the frame.
            </p>
          </div>

          <!-- 5 Floating Translucent Keepsake Cards -->
          <div id="memory-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-4 sm:gap-5 items-center">
            <!-- Populated cleanly via JS -->
          </div>

          <!-- Editorial Flow Link -->
          <div class="reveal d5 mt-8 text-center">
            <button data-goto="5" class="flow-link px-6 py-3 rounded-full bg-[#2E2344] text-white font-cinzel text-xs tracking-[0.22em] uppercase hover:bg-[#463666] shadow-lg">
              <span>Unveil Surprise</span>
              <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
                <line x1="5" y1="12" x2="19" y2="12"></line>
                <polyline points="12 5 19 12 12 19"></polyline>
              </svg>
            </button>
          </div>
        </div>
      </div>

      <!-- Spotlight Keepsake Modal -->
      <div id="memory-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-[#19122B]/60 transition-opacity duration-300 opacity-0">
        <div class="relative w-full max-w-lg rounded-[2rem] bg-[#FCF9FF] border border-white shadow-[0_30px_90px_rgba(25,18,43,0.35)] overflow-hidden text-[#2E2344]">
          <button id="close-memory-modal" class="absolute top-4 right-4 z-20 w-9 h-9 rounded-full bg-white/90 hover:bg-white border border-[#2E2344]/10 flex items-center justify-center shadow-sm transition cursor-pointer" aria-label="Close">
            <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <line x1="18" y1="6" x2="6" y2="18"></line>
              <line x1="6" y1="6" x2="18" y2="18"></line>
            </svg>
          </button>

          <div id="modal-art-box" class="w-full h-56 sm:h-64 relative overflow-hidden bg-gradient-to-br from-[#EAE4F7] via-[#E1EFFA] to-[#F9E6EE]"></div>

          <div class="p-6 sm:p-8">
            <span id="modal-badge" class="inline-block px-3 py-1 rounded-full bg-[#EAE4F7] text-[#5B4580] font-cinzel text-[10px] tracking-[0.2em] uppercase mb-3">Memory</span>
            <h3 id="modal-title" class="font-playfair text-2xl sm:text-3xl text-[#2E2344] mb-3">Title</h3>
            <p id="modal-note" class="font-cormorant text-lg sm:text-xl leading-relaxed text-[#45385E] mb-6">Note</p>

            <div class="flex flex-wrap items-center justify-between gap-3 pt-4 border-t border-[#2E2344]/10">
              <label class="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-[#2E2344] text-white text-xs font-manrope font-medium tracking-wide hover:bg-[#463666] transition cursor-pointer">
                <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <rect x="3" y="3" width="18" height="18" rx="2" ry="2"></rect>
                  <circle cx="8.5" cy="8.5" r="1.5"></circle>
                  <polyline points="21 15 16 10 5 21"></polyline>
                </svg>
                <span>Preview Photo in Frame</span>
                <input id="photo-upload-input" type="file" accept="image/*" class="hidden" />
              </label>
              <span class="font-vibes text-2xl text-[#8E5B99]">Forever cherished</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =======================================================================
         PAGE 06 — THE BIRTHDAY SURPRISE (LUXURY RED CARPET)
         ======================================================================= -->
    <section id="page-6" class="page-world p6-surface" data-page="5">
      <div class="carpet-spotlight absolute inset-0 z-0"></div>

      <div class="page-inner flex items-center justify-center px-5 sm:px-10 py-14">
        <div class="w-full max-w-3xl mx-auto text-center relative z-20">

          <!-- STAGE 1: CLOSED SCULPTED RUBY & GOLD GIFT BOX -->
          <div id="surprise-closed">
            <p class="reveal d1 font-cinzel text-[11px] sm:text-xs tracking-[0.34em] text-[#E6C17A] uppercase mb-3">
              Chapter Six &middot; Red Carpet Reveal
            </p>
            <h2 class="reveal d2 font-playfair text-4xl sm:text-6xl text-[#FAF6EE] font-medium mb-3">
              The Birthday <span class="italic font-cormorant gold-foil">Surprise</span>
            </h2>
            <p class="reveal d3 font-dmsans text-xs sm:text-sm text-[#FAF6EE]/65 max-w-md mx-auto mb-8">
              Sealed in ruby velvet and metallic gold. Tap the gift box or button below to unveil your birthday surprise.
            </p>

            <!-- Sculpted Ruby & Metallic Gold SVG Gift Box -->
            <div class="reveal d4 flex justify-center mb-8">
              <button id="gift-box-btn" class="group relative focus:outline-none cursor-pointer" aria-label="Open Your Surprise">
                <div class="absolute -bottom-4 left-1/2 -translate-x-1/2 w-52 h-10 rounded-full bg-[#E6C17A]/20 blur-xl group-hover:bg-[#E6C17A]/35 transition"></div>

                <div id="gift-svg-wrap" class="gift-hover relative w-52 h-52 sm:w-64 sm:h-64 flex items-center justify-center">
                  <svg class="w-full h-full" viewBox="0 0 240 240" fill="none">
                    <defs>
                      <linearGradient id="velvetRuby" x1="0" y1="0" x2="1" y2="1">
                        <stop offset="0%" stop-color="#C41932" />
                        <stop offset="55%" stop-color="#9E1428" />
                        <stop offset="100%" stop-color="#570814" />
                      </linearGradient>
                      <linearGradient id="velvetLid" x1="0" y1="0" x2="1" y2="1">
                        <stop offset="0%" stop-color="#D91E3A" />
                        <stop offset="100%" stop-color="#7D0E1F" />
                      </linearGradient>
                      <linearGradient id="metallicGold" x1="0" y1="0" x2="1" y2="1">
                        <stop offset="0%" stop-color="#FFF2C2" />
                        <stop offset="48%" stop-color="#E6C17A" />
                        <stop offset="100%" stop-color="#A87D28" />
                      </linearGradient>
                    </defs>

                    <g class="gift-base-group">
                      <rect x="42" y="102" width="156" height="110" rx="10" fill="url(#velvetRuby)" stroke="#E6C17A" stroke-opacity="0.38" stroke-width="1.2" />
                      <rect x="42" y="102" width="156" height="14" fill="#000000" opacity="0.28" />
                      <rect x="106" y="102" width="28" height="110" fill="url(#metallicGold)" />
                      <rect x="42" y="146" width="156" height="14" fill="url(#metallicGold)" opacity="0.88" />
                    </g>

                    <g class="gift-lid-group">
                      <path d="M120 74C92 38 56 44 64 72C70 90 100 84 120 74Z" fill="url(#metallicGold)" stroke="#FFF4CC" stroke-width="1" />
                      <path d="M120 74C148 38 184 44 176 72C170 90 140 84 120 74Z" fill="url(#metallicGold)" stroke="#FFF4CC" stroke-width="1" />
                      <rect x="108" y="63" width="24" height="20" rx="7" fill="#F5DF96" stroke="#A87D28" stroke-width="1.2" />
                      <rect x="32" y="76" width="176" height="32" rx="8" fill="url(#velvetLid)" stroke="#E6C17A" stroke-opacity="0.5" stroke-width="1.2" />
                      <rect x="106" y="76" width="28" height="32" fill="url(#metallicGold)" />
                    </g>
                  </svg>
                </div>
              </button>
            </div>

            <div class="reveal d5">
              <button id="open-surprise-cta" class="magnetic-gold-btn font-cinzel text-xs sm:text-sm tracking-[0.26em] uppercase">
                <span>Open Your Surprise</span>
                <svg class="w-4 h-4 text-[#E6C17A]" viewBox="0 0 24 24" fill="currentColor">
                  <path d="M12 2L14.5 9.5L22 12L14.5 14.5L12 22L9.5 14.5L2 12L9.5 9.5L12 2Z" />
                </svg>
              </button>
            </div>
          </div>

          <!-- STAGE 2: CINEMATIC 3-2-1 COUNTDOWN -->
          <div id="surprise-countdown" class="hidden py-16 flex-col items-center justify-center">
            <p class="font-cinzel text-xs tracking-[0.38em] uppercase text-[#E6C17A]/80 mb-5">Unveiling Your Moment</p>
            <div id="countdown-num" class="font-cinzel text-8xl sm:text-9xl font-semibold gold-foil">3</div>
          </div>

          <!-- STAGE 3: REVEALED MESSAGE & GOLDEN VIP BIRTHDAY PASS -->
          <div id="surprise-revealed" class="hidden">
            <div class="velvet-reveal-panel rounded-[2rem] p-7 sm:p-10 md:p-12 text-center">
              <p class="font-cinzel text-[11px] tracking-[0.34em] uppercase text-[#E6C17A] mb-2">
                Unlocked Exclusively for Roshni
              </p>
              <h3 class="font-playfair text-3xl sm:text-5xl text-[#FAF6EE] mb-4">
                A Golden <span class="italic font-cormorant gold-foil">Promise</span>
              </h3>
              <p class="font-cormorant text-lg sm:text-[1.32rem] leading-relaxed text-[#FAF6EE]/90 max-w-xl mx-auto mb-7">
                You deserve a year overflowing with unforgettable adventures, soft victories, spontaneous laughter, and every ounce of joy your generous heart gives away so freely. Here is to celebrating you—today and always.
              </p>

              <!-- Interactive Golden VIP Birthday Pass -->
              <div class="vip-gold-pass rounded-2xl p-5 sm:p-6 max-w-md mx-auto text-left mb-7">
                <div class="border border-[#1A0E08]/25 rounded-xl p-4">
                  <div class="flex items-center justify-between text-[10px] font-cinzel tracking-[0.22em] uppercase font-bold opacity-80 mb-2">
                    <span>VIP Birthday Pass</span>
                    <span>No. 001 &middot; Unlimited</span>
                  </div>
                  <p class="font-playfair text-xl sm:text-2xl font-bold leading-snug mb-1">
                    One Unforgettable Birthday Treat
                  </p>
                  <p class="font-dmsans text-xs opacity-85 mb-4">
                    Redeemable for your favorite dinner, dessert, coffee date, or spontaneous wish—completely on us, whenever you choose.
                  </p>
                  <div class="flex items-center justify-between gap-2">
                    <span class="font-vibes text-2xl">For Roshni</span>
                    <button id="redeem-pass-btn" class="px-4 py-1.5 rounded-full bg-[#1A0E08] text-[#F5E1A4] font-cinzel text-[10px] tracking-[0.2em] uppercase hover:bg-[#361D12] transition cursor-pointer">
                      Activate Pass
                    </button>
                  </div>
                </div>
              </div>

              <div class="flex flex-wrap items-center justify-center gap-4">
                <button id="reset-surprise-btn" class="px-5 py-2.5 rounded-full border border-[#E6C17A]/40 text-[#FAF6EE]/85 text-xs font-cinzel tracking-[0.2em] uppercase hover:bg-[#E6C17A]/15 transition cursor-pointer">
                  Replay Box
                </button>
                <button data-goto="6" class="flow-link px-6 py-2.5 rounded-full bg-[#E6C17A] text-[#090608] text-xs font-cinzel font-semibold tracking-[0.2em] uppercase hover:bg-[#FFF2C2]">
                  <span>To the Stars</span>
                  <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <line x1="5" y1="12" x2="19" y2="12"></line>
                    <polyline points="12 5 19 12 12 19"></polyline>
                  </svg>
                </button>
              </div>
            </div>
          </div>

        </div>
      </div>
    </section>

    <!-- =======================================================================
         PAGE 07 — WISHES FOR ROSHNI (CELESTIAL DREAM)
         ======================================================================= -->
    <section id="page-7" class="page-world p7-surface" data-page="6">
      <!-- Glowing SVG Crescent Moon -->
      <div class="pointer-events-none absolute top-14 right-6 sm:top-16 sm:right-14 z-0">
        <svg class="w-24 h-24 sm:w-36 sm:h-36" viewBox="0 0 120 120" fill="none">
          <defs>
            <linearGradient id="celestialMoon" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0%" stop-color="#FFFFFF" />
              <stop offset="65%" stop-color="#DCE6F7" />
              <stop offset="100%" stop-color="#8FA8E0" />
            </linearGradient>
          </defs>
          <circle cx="66" cy="62" r="46" fill="#DCE6F7" opacity="0.08" />
          <path d="M78 18C52 22 34 45 38 71C42 94 63 109 86 105C68 101 55 85 55 66C55 44 65 27 78 18Z" fill="url(#celestialMoon)" />
          <circle cx="90" cy="40" r="2" fill="#F3D999" />
          <circle cx="102" cy="58" r="1.4" fill="#DCE6F7" opacity="0.8" />
        </svg>
      </div>

      <div class="page-inner flex items-center justify-center px-5 sm:px-10 py-14">
        <div class="w-full max-w-6xl grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-8 items-center relative z-20">
          <!-- Left Interactive SVG Constellation -->
          <div class="lg:col-span-7 flex flex-col">
            <div class="reveal d1 mb-4">
              <p class="font-cinzel text-[11px] tracking-[0.3em] uppercase text-[#F3D999] mb-1.5">
                Chapter Seven &middot; Written in the Stars
              </p>
              <h2 class="font-playfair text-3xl sm:text-5xl text-[#DCE6F7] font-medium">
                Wishes for <span class="italic font-cormorant text-[#F3D999]">Roshni</span>
              </h2>
            </div>

            <div class="reveal d2 relative rounded-3xl border border-[#DCE6F7]/18 bg-[#0B0920]/70 p-4 sm:p-6">
              <svg id="constellation-map" class="w-full h-56 sm:h-72" viewBox="0 0 600 320" fill="none">
                <g id="constellation-base-lines" stroke="#DCE6F7" stroke-opacity="0.32" stroke-width="1.3" stroke-dasharray="4 4">
                  <line x1="78" y1="218" x2="188" y2="118" />
                  <line x1="188" y1="118" x2="310" y2="165" />
                  <line x1="310" y1="165" x2="424" y2="86" />
                  <line x1="424" y1="86" x2="522" y2="195" />
                </g>
                <g id="constellation-active-path" stroke="#F3D999" stroke-opacity="0.85" stroke-width="2"></g>
                <g id="constellation-user-lines" stroke="#F3D999" stroke-opacity="0.55" stroke-width="1.2" stroke-dasharray="3 3"></g>
                <g id="constellation-stars-layer"></g>
                <g id="constellation-user-stars"></g>
              </svg>

              <div class="mt-3 pt-3 border-t border-white/10 flex flex-wrap items-center justify-between gap-3">
                <span class="text-xs font-manrope text-[#DCE6F7]/75">
                  Tap any star to illuminate its path, or send a new wish into Roshni's sky.
                </span>
                <button id="send-wish-sky-btn" class="px-4 py-2 rounded-full bg-[#F3D999] text-[#0E0B26] font-cinzel text-[11px] font-semibold tracking-[0.18em] uppercase hover:bg-white transition inline-flex items-center gap-2 cursor-pointer">
                  <span>Send a Wish to the Sky</span>
                  <span>&#10022;</span>
                </button>
              </div>
            </div>
          </div>

          <!-- Right Illuminated Wish Spotlight + Floating Wish Cards -->
          <div class="lg:col-span-5 flex flex-col gap-3.5">
            <div class="reveal d3 rounded-3xl border border-[#F3D999]/35 bg-gradient-to-br from-[#232663] to-[#121338] p-6 sm:p-7">
              <div class="flex items-center justify-between mb-2.5">
                <span id="celestial-star-idx" class="font-cinzel text-[11px] tracking-[0.26em] uppercase text-[#F3D999]">Star 01 of 05</span>
                <span class="text-[#F3D999] text-base">&#10023;</span>
              </div>
              <h3 id="celestial-wish-title" class="font-playfair text-2xl sm:text-3xl text-white mb-2">Endless Light</h3>
              <p id="celestial-wish-text" class="font-cormorant text-lg sm:text-[1.22rem] leading-relaxed text-[#DCE6F7]/90">
                May your path always be illuminated by clarity, wonder, and people who treasure the brightness you bring into this world.
              </p>
            </div>

            <div id="wish-list-container" class="reveal d4 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-1 gap-2">
              <!-- Populated via JS -->
            </div>

            <div class="reveal d5 pt-1 text-right">
              <button data-goto="7" class="flow-link text-xs font-cinzel tracking-[0.22em] uppercase text-[#F3D999] hover:text-white">
                <span>To the Finale</span>
                <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
                  <line x1="5" y1="12" x2="19" y2="12"></line>
                  <polyline points="12 5 19 12 12 19"></polyline>
                </svg>
              </button>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =======================================================================
         PAGE 08 — THE GRAND FINALE (CHAMPAGNE CELEBRATION)
         ======================================================================= -->
    <section id="page-8" class="page-world p8-surface" data-page="7">
      <!-- Animated Blooming Champagne & Rose-Gold SVG Flowers -->
      <svg class="sway-flora pointer-events-none absolute -top-8 -left-8 w-52 sm:w-72 opacity-90 z-0" viewBox="0 0 260 260" fill="none">
        <path d="M16 14C64 62 110 104 166 148" stroke="#C87D7B" stroke-width="1.6" stroke-linecap="round" opacity="0.7" />
        <ellipse cx="88" cy="70" rx="22" ry="9" transform="rotate(-24 88 70)" fill="#E6C3BF" opacity="0.65" />
        <ellipse cx="132" cy="112" rx="20" ry="8" transform="rotate(32 132 112)" fill="#EAD8BE" opacity="0.8" />
        <g transform="translate(86 86)">
          <circle cx="0" cy="-16" r="16" fill="#FFFDF9" />
          <circle cx="15" cy="-4" r="16" fill="#EFD2CF" />
          <circle cx="9" cy="14" r="16" fill="#F9EAE8" />
          <circle cx="-10" cy="14" r="16" fill="#E8C2BF" />
          <circle cx="-15" cy="-4" r="16" fill="#FFFDF9" />
          <circle cx="0" cy="0" r="7" fill="#C87D7B" />
        </g>
      </svg>

      <svg class="sway-flora-br pointer-events-none absolute -bottom-8 -right-8 w-56 sm:w-80 opacity-90 z-0" viewBox="0 0 280 280" fill="none">
        <path d="M262 262C212 214 164 170 104 128" stroke="#C87D7B" stroke-width="1.6" stroke-linecap="round" opacity="0.7" />
        <ellipse cx="188" cy="198" rx="24" ry="10" transform="rotate(-28 188 198)" fill="#E6C3BF" opacity="0.65" />
        <ellipse cx="144" cy="158" rx="22" ry="9" transform="rotate(28 144 158)" fill="#EAD8BE" opacity="0.8" />
        <g transform="translate(194 190)">
          <circle cx="0" cy="-18" r="18" fill="#FFFDF9" />
          <circle cx="17" cy="-5" r="18" fill="#EFD2CF" />
          <circle cx="11" cy="15" r="18" fill="#F9EAE8" />
          <circle cx="-11" cy="15" r="18" fill="#E8C2BF" />
          <circle cx="-17" cy="-5" r="18" fill="#FFFDF9" />
          <circle cx="0" cy="0" r="8" fill="#C87D7B" />
        </g>
      </svg>

      <div class="page-inner flex items-center justify-center px-5 sm:px-10 py-14">
        <div class="max-w-3xl mx-auto text-center relative z-20">
          <!-- Rose-Gold Star Emblem -->
          <div class="reveal d1 flex justify-center mb-4">
            <svg class="w-8 h-8 text-[#C87D7B]" viewBox="0 0 40 40" fill="none">
              <path d="M20 2L22.8 17.2L38 20L22.8 22.8L20 38L17.2 22.8L2 20L17.2 17.2L20 2Z" fill="currentColor" />
            </svg>
          </div>

          <p class="reveal d1 font-cinzel text-[11px] sm:text-xs tracking-[0.34em] uppercase text-[#9E5B59] mb-4">
            The Grand Finale &middot; Forever Celebrating You
          </p>

          <!-- Monumental Rose-Gold Foil Headline -->
          <h2 class="reveal d2 font-playfair text-4xl sm:text-6xl md:text-[4.65rem] leading-[1.06] tracking-tight font-semibold rosegold-foil mb-6">
            HAPPY BIRTHDAY<br />ROSHNI
          </h2>

          <!-- Heartfelt Closing Tribute -->
          <p class="reveal d3 font-cormorant text-xl sm:text-[1.42rem] leading-[1.7] text-[#3D2827] max-w-2xl mx-auto mb-8">
            Here is to another radiant year of your unmistakable light, gentle strength, and beautiful spirit. May every dream you whisper find its way to you, and may you always feel just how deeply appreciated and loved you are.
          </p>

          <!-- Clean Finale Triggers -->
          <div class="reveal d4 flex flex-wrap items-center justify-center gap-3.5 mb-10">
            <button id="finale-celebrate-btn" class="px-8 py-3.5 rounded-full bg-[#C87D7B] text-[#FFFDF9] font-cinzel text-xs tracking-[0.22em] uppercase shadow-[0_12px_28px_rgba(200,125,123,0.38)] hover:bg-[#B56967] transition cursor-pointer">
              Celebrate Again
            </button>
            <button id="finale-replay-btn" class="px-7 py-3.5 rounded-full bg-[#FFFDF9] border border-[#C87D7B]/45 text-[#3D2827] font-cinzel text-xs tracking-[0.22em] uppercase hover:border-[#C87D7B] transition cursor-pointer">
              Replay Story
            </button>
          </div>

          <!-- Great Vibes Signature -->
          <div class="reveal d5 flex flex-col items-center">
            <div class="flex items-center gap-3 mb-2.5">
              <span class="w-12 h-[1px] bg-[#C87D7B]/45"></span>
              <span class="w-1.5 h-1.5 rounded-full bg-[#C87D7B]"></span>
              <span class="w-12 h-[1px] bg-[#C87D7B]/45"></span>
            </div>
            <p class="font-vibes text-3xl sm:text-4xl text-[#B66B69]">
              Made Just for You
            </p>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- =========================================================================
       60FPS ENGINE: BOOK-LEAF NAVIGATION, MAGNETIC HOVER & SPRITE CANVAS
       ========================================================================= -->
  <script>
    (function () {
      'use strict';

      /* -----------------------------------------------------------------------
         1. PAGE METADATA & CHROME CONFIGURATION
         ----------------------------------------------------------------------- */
      const PAGE_CONFIG = [
        { chrome: 'chrome-light-text', bar: 'linear-gradient(90deg, #E5C585, #FFF3D1)' },
        { chrome: 'chrome-dark-text',  bar: 'linear-gradient(90deg, #D4848D, #6B8471)' },
        { chrome: 'chrome-ink-text',   bar: 'linear-gradient(90deg, #FF4D5A, #6C2BD9)' },
        { chrome: 'chrome-dark-text',  bar: 'linear-gradient(90deg, #4A1525, #B88A44)' },
        { chrome: 'chrome-dark-text',  bar: 'linear-gradient(90deg, #9C7CD8, #E295B8)' },
        { chrome: 'chrome-light-text', bar: 'linear-gradient(90deg, #9E1428, #E6C17A)' },
        { chrome: 'chrome-light-text', bar: 'linear-gradient(90deg, #DCE6F7, #F3D999)' },
        { chrome: 'chrome-dark-text',  bar: 'linear-gradient(90deg, #C87D7B, #E5C585)' },
      ];

      let currentPage = 0;
      let isTransitioning = false;
      let lastWheelTime = 0;
      let surpriseState = 'closed';

      const pages = Array.from(document.querySelectorAll('.page-world'));
      const progressFill = document.getElementById('progress-fill');
      const backArrowBtn = document.getElementById('back-arrow-btn');
      const pageIndexBadge = document.getElementById('page-index-badge');
      const toastPill = document.getElementById('toast-pill');

      let toastTimer = null;
      function showToast(text) {
        toastPill.textContent = text;
        toastPill.classList.add('show');
        clearTimeout(toastTimer);
        toastTimer = setTimeout(() => toastPill.classList.remove('show'), 2500);
      }

      /* -----------------------------------------------------------------------
         2. SMOOTH BOOK-LEAF PAGE TRANSITION CONTROLLER
         ----------------------------------------------------------------------- */
      function updateChrome(index) {
        const cfg = PAGE_CONFIG[index];
        const fraction = (index + 1) / pages.length;
        progressFill.style.transform = `scaleX(${fraction})`;
        progressFill.style.background = cfg.bar;

        pageIndexBadge.textContent = `0${index + 1} / 0${pages.length}`;

        ['chrome-light-text', 'chrome-dark-text', 'chrome-ink-text'].forEach((c) => {
          backArrowBtn.classList.remove(c);
          pageIndexBadge.classList.remove(c);
        });
        backArrowBtn.classList.add(cfg.chrome);
        pageIndexBadge.classList.add(cfg.chrome);

        if (index > 0) {
          backArrowBtn.classList.add('visible');
        } else {
          backArrowBtn.classList.remove('visible');
        }
      }

      function goToPage(targetIndex) {
        if (targetIndex < 0 || targetIndex >= pages.length) return;
        if (targetIndex === currentPage || isTransitioning) return;

        isTransitioning = true;
        const goingForward = targetIndex > currentPage;
        const outgoing = pages[currentPage];
        const incoming = pages[targetIndex];

        const inner = incoming.querySelector('.page-inner');
        if (inner) inner.scrollTop = 0;

        outgoing.classList.remove('active');
        outgoing.classList.add(goingForward ? 'leaving-forward' : 'leaving-backward');

        incoming.classList.remove('leaving-forward', 'leaving-backward');
        incoming.classList.add('active');

        currentPage = targetIndex;
        updateChrome(currentPage);
        atmosphere.setMode(currentPage);

        if (currentPage === 2) {
          setTimeout(() => atmosphere.burst(window.innerWidth * 0.5, window.innerHeight * 0.45, 55, 'pop'), 320);
        } else if (currentPage === 7) {
          setTimeout(() => atmosphere.burst(window.innerWidth * 0.5, window.innerHeight * 0.42, 75, 'champagne'), 360);
        }

        setTimeout(() => {
          outgoing.classList.remove('leaving-forward', 'leaving-backward');
          isTransitioning = false;
        }, 760);
      }

      backArrowBtn.addEventListener('click', () => goToPage(currentPage - 1));

      document.querySelectorAll('[data-goto]').forEach((btn) => {
        btn.addEventListener('click', () => {
          const dest = parseInt(btn.getAttribute('data-goto'), 10);
          if (!Number.isNaN(dest)) goToPage(dest);
        });
      });

      /* -----------------------------------------------------------------------
         3. NATURAL WHEEL, TOUCH SWIPE & KEYBOARD NAVIGATION
         ----------------------------------------------------------------------- */
      function isModalOpen() {
        return !document.getElementById('memory-modal').classList.contains('hidden');
      }

      // Debounced Mouse-Wheel / Trackpad Scroll (Boundary-aware if inner scrolls on tiny screens)
      window.addEventListener('wheel', (e) => {
        if (isModalOpen() || isTransitioning) return;
        const now = performance.now();
        if (now - lastWheelTime < 850) return;
        if (Math.abs(e.deltaY) < 22) return;

        const activeInner = pages[currentPage].querySelector('.page-inner');
        if (activeInner && activeInner.scrollHeight > activeInner.clientHeight + 6) {
          const atTop = activeInner.scrollTop <= 2;
          const atBottom = activeInner.scrollTop + activeInner.clientHeight >= activeInner.scrollHeight - 4;
          if (e.deltaY > 0 && !atBottom) return;
          if (e.deltaY < 0 && !atTop) return;
        }

        lastWheelTime = now;
        if (e.deltaY > 0) goToPage(currentPage + 1);
        else goToPage(currentPage - 1);
      }, { passive: true });

      // Touch Swipe (Supports both Vertical Up/Down & Horizontal Left/Right)
      let touchX = 0;
      let touchY = 0;
      window.addEventListener('touchstart', (e) => {
        if (e.touches.length !== 1) return;
        touchX = e.touches[0].clientX;
        touchY = e.touches[0].clientY;
      }, { passive: true });

      window.addEventListener('touchend', (e) => {
        if (!e.changedTouches.length || isModalOpen() || isTransitioning) return;
        const dx = e.changedTouches[0].clientX - touchX;
        const dy = e.changedTouches[0].clientY - touchY;
        const absX = Math.abs(dx);
        const absY = Math.abs(dy);

        if (Math.max(absX, absY) < 55) return;

        // Horizontal swipe takes immediate priority
        if (absX > absY * 1.25) {
          if (dx < 0) goToPage(currentPage + 1);
          else goToPage(currentPage - 1);
          return;
        }

        // Vertical swipe checks inner scroll bounds on small mobile screens
        const activeInner = pages[currentPage].querySelector('.page-inner');
        if (activeInner && activeInner.scrollHeight > activeInner.clientHeight + 6) {
          const atTop = activeInner.scrollTop <= 2;
          const atBottom = activeInner.scrollTop + activeInner.clientHeight >= activeInner.scrollHeight - 4;
          if (dy < 0 && !atBottom) return;
          if (dy > 0 && !atTop) return;
        }

        if (dy < 0) goToPage(currentPage + 1);
        else goToPage(currentPage - 1);
      }, { passive: true });

      // Keyboard Arrows & Spacebar
      window.addEventListener('keydown', (e) => {
        if (e.key === 'Escape' && isModalOpen()) {
          closeMemoryModal();
          return;
        }
        if (isModalOpen()) return;

        if (e.key === 'ArrowRight' || e.key === 'ArrowDown' || e.key === ' ') {
          e.preventDefault();
          goToPage(currentPage + 1);
        } else if (e.key === 'ArrowLeft' || e.key === 'ArrowUp') {
          e.preventDefault();
          goToPage(currentPage - 1);
        }
      });

      /* -----------------------------------------------------------------------
         4. PAGE 01 — MAGNETIC HOVER "ENTER EXPERIENCE" BUTTON
         ----------------------------------------------------------------------- */
      const enterBtn = document.getElementById('magnetic-enter-btn');
      enterBtn.addEventListener('mousemove', (e) => {
        const rect = enterBtn.getBoundingClientRect();
        const offsetX = (e.clientX - (rect.left + rect.width / 2)) * 0.24;
        const offsetY = (e.clientY - (rect.top + rect.height / 2)) * 0.28;
        enterBtn.style.transform = `translate3d(${offsetX.toFixed(1)}px, ${offsetY.toFixed(1)}px, 0)`;
      });
      enterBtn.addEventListener('mouseleave', () => {
        enterBtn.style.transform = 'translate3d(0, 0, 0)';
      });
      enterBtn.addEventListener('click', () => goToPage(1));

      /* -----------------------------------------------------------------------
         5. PAGE 03 — POP ART INTERACTIVE STICKERS & CONFETTI CANNON
         ----------------------------------------------------------------------- */
      const popBtn = document.getElementById('pop-confetti-btn');
      popBtn.addEventListener('click', () => {
        const rect = popBtn.getBoundingClientRect();
        atmosphere.burst(rect.left + rect.width / 2, rect.top + rect.height / 2, 70, 'pop');
        popBtn.classList.remove('do-sticker-pop');
        void popBtn.offsetWidth;
        popBtn.classList.add('do-sticker-pop');
      });

      document.querySelectorAll('.pop-sticker').forEach((card) => {
        card.addEventListener('click', () => {
          const rect = card.getBoundingClientRect();
          atmosphere.burst(rect.left + rect.width / 2, rect.top + rect.height / 2, 42, 'pop');
          card.classList.remove('do-sticker-pop');
          void card.offsetWidth;
          card.classList.add('do-sticker-pop');
          showToast(card.dataset.note);
        });
      });

      /* -----------------------------------------------------------------------
         6. PAGE 04 — LUXURY EDITORIAL MAGAZINE INTERACTIVE TABS
         ----------------------------------------------------------------------- */
      const TRIBUTES = [
        {
          num: '01',
          tag: '01 — Warmth',
          quote: '“She has the quiet magic of making everyone around her feel seen, heard, and effortlessly at home.”',
          body: 'Your kindness is never loud, yet it leaves an unforgettable imprint. Whether it is a thoughtful message or the comfort of your presence, you carry a rare warmth that softens the world.',
          foot: 'Signature Trait: Effortless Kindness',
        },
        {
          num: '02',
          tag: '02 — Grace',
          quote: '“Poise is not about perfection; it is the calm elegance with which Roshni moves through every season.”',
          body: 'There is something deeply inspiring about your composure and thoughtfulness. Even in life’s busiest moments, you hold onto dignity, empathy, and understated beauty.',
          foot: 'Signature Trait: Timeless Poise',
        },
        {
          num: '03',
          tag: '03 — Radiance',
          quote: '“True to her name, Roshni is not just someone who finds the light—she is the light.”',
          body: 'Some people shine brightly for a moment; you shine steadily, generously, and authentically. Today we celebrate the spark inside you that inspires gratitude in everyone who knows you.',
          foot: 'Signature Trait: Unmistakable Light',
        },
        {
          num: '04',
          tag: '04 — Joy',
          quote: '“When Roshni laughs, the whole room remembers how bright life is supposed to feel.”',
          body: 'Your enthusiasm for little joys—a shared joke, a good song, an unplanned conversation—is completely contagious, turning ordinary afternoons into golden memories.',
          foot: 'Signature Trait: Contagious Joy',
        },
      ];

      const magSpread = document.getElementById('mag-spread');
      const magBigNum = document.getElementById('mag-big-num');
      const magChapterTag = document.getElementById('mag-chapter-tag');
      const magQuote = document.getElementById('mag-quote');
      const magBody = document.getElementById('mag-body');
      const magFooterNote = document.getElementById('mag-footer-note');

      document.querySelectorAll('.mag-tab').forEach((tab) => {
        tab.addEventListener('click', () => {
          const idx = parseInt(tab.dataset.tab, 10);
          document.querySelectorAll('.mag-tab').forEach((t) => t.classList.remove('active'));
          tab.classList.add('active');

          const data = TRIBUTES[idx];
          magBigNum.textContent = data.num;
          magChapterTag.textContent = data.tag;
          magQuote.textContent = data.quote;
          magBody.textContent = data.body;
          magFooterNote.textContent = data.foot;

          magSpread.classList.remove('mag-fade');
          void magSpread.offsetWidth;
          magSpread.classList.add('mag-fade');
        });
      });

      /* -----------------------------------------------------------------------
         7. PAGE 05 — DREAMY PASTEL MEMORY GARDEN & PHOTO MODAL
         ----------------------------------------------------------------------- */
      const KEEPSAKES = [
        {
          id: 0,
          badge: 'Memory 01',
          title: 'Golden Hour',
          caption: 'Warm skies & slow talks',
          note: 'Those soft, golden-hour evenings where the sky turns lavender and blush, and time pauses just enough to savor the peace of the moment.',
          anim: 'float-slow-1',
          photo: null,
          svg: `<svg viewBox="0 0 320 220" class="w-full h-full object-cover" preserveAspectRatio="xMidYMid slice">
            <defs><linearGradient id="g1" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stop-color="#DDD2F5"/><stop offset="55%" stop-color="#F9D5E5"/><stop offset="100%" stop-color="#FFE8CC"/></linearGradient></defs>
            <rect width="320" height="220" fill="url(#g1)"/>
            <circle cx="160" cy="126" r="44" fill="#FFF7DF"/>
            <path d="M0 166 Q88 136 168 158 T320 152 L320 220 L0 220 Z" fill="#C4ACD9" opacity="0.6"/>
            <path d="M0 186 Q112 162 210 182 T320 176 L320 220 L0 220 Z" fill="#9E85BA" opacity="0.55"/>
          </svg>`,
        },
        {
          id: 1,
          badge: 'Memory 02',
          title: 'Midnight Laughter',
          caption: 'Unfiltered joy past 12 AM',
          note: 'The kind of unstoppable laughter that makes your cheeks ache—where tiny inside jokes become stories retold with the exact same grin.',
          anim: 'float-slow-2 lg:translate-y-4',
          photo: null,
          svg: `<svg viewBox="0 0 320 220" class="w-full h-full object-cover" preserveAspectRatio="xMidYMid slice">
            <defs><linearGradient id="g2" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#C2DCF7"/><stop offset="55%" stop-color="#DDD2F5"/><stop offset="100%" stop-color="#F9D6E6"/></linearGradient></defs>
            <rect width="320" height="220" fill="url(#g2)"/>
            <path d="M168 50C152 54 143 70 147 86C151 101 167 109 182 104C169 101 161 90 161 77C161 65 164 56 168 50Z" fill="#FFFFFF"/>
            <circle cx="96" cy="144" r="3.5" fill="#FFFFFF"/><circle cx="234" cy="72" r="3" fill="#FFFFFF"/><circle cx="146" cy="162" r="2.8" fill="#FFF6C9"/>
          </svg>`,
        },
        {
          id: 2,
          badge: 'Memory 03',
          title: 'Coffee & Stories',
          caption: 'Warm cups & endless dreams',
          note: 'Hours slipping away effortlessly over warm cups of coffee, trading dreams and realizing how rare it is to talk to someone who truly gets it.',
          anim: 'float-slow-1',
          photo: null,
          svg: `<svg viewBox="0 0 320 220" class="w-full h-full object-cover" preserveAspectRatio="xMidYMid slice">
            <defs><linearGradient id="g3" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#FCE4EC"/><stop offset="55%" stop-color="#F4EAFF"/><stop offset="100%" stop-color="#DFF0FA"/></linearGradient></defs>
            <rect width="320" height="220" fill="url(#g3)"/>
            <ellipse cx="160" cy="176" rx="90" ry="16" fill="#D6C4E8" opacity="0.55"/>
            <path d="M116 116 H204 V152 C204 172 184 180 160 180 C136 180 116 172 116 152 Z" fill="#FFFFFF"/>
            <path d="M204 126 C222 126 224 152 202 154" stroke="#FFFFFF" stroke-width="8" fill="none" stroke-linecap="round"/>
            <ellipse cx="160" cy="116" rx="44" ry="10" fill="#E3C3B5"/>
            <path d="M144 96 C136 82 152 70 144 54" stroke="#C5A2D6" stroke-width="3" fill="none" stroke-linecap="round"/>
            <path d="M174 96 C166 80 184 68 176 50" stroke="#E8A2BE" stroke-width="3" fill="none" stroke-linecap="round"/>
          </svg>`,
        },
        {
          id: 3,
          badge: 'Memory 04',
          title: 'Starlit Walks',
          caption: 'Quiet magic under open skies',
          note: 'Gentle evening breezes, warm streetlights, and the serene happiness of walking slowly with nowhere we urgently need to be.',
          anim: 'float-slow-2 lg:translate-y-4',
          photo: null,
          svg: `<svg viewBox="0 0 320 220" class="w-full h-full object-cover" preserveAspectRatio="xMidYMid slice">
            <defs><linearGradient id="g4" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stop-color="#CBDDF8"/><stop offset="60%" stop-color="#E6DAFA"/><stop offset="100%" stop-color="#FCE2EE"/></linearGradient></defs>
            <rect width="320" height="220" fill="url(#g4)"/>
            <path d="M135 220 C148 182 184 176 168 140 C156 116 170 105 178 96" stroke="#FFFFFF" stroke-width="24" stroke-linecap="round" opacity="0.6" fill="none"/>
            <ellipse cx="82" cy="78" rx="44" ry="18" fill="#FFFFFF" opacity="0.65"/>
            <ellipse cx="242" cy="64" rx="48" ry="18" fill="#FFFFFF" opacity="0.6"/>
            <circle cx="176" cy="48" r="4" fill="#FFF7D6"/><circle cx="90" cy="40" r="3" fill="#FFFFFF"/>
          </svg>`,
        },
        {
          id: 4,
          badge: 'Memory 05',
          title: 'Radiant Smiles',
          caption: 'The light you carry always',
          note: 'Above every place and every snapshot, the favorite memory is always your radiant smile—turning ordinary days into treasures we keep forever.',
          anim: 'float-slow-1',
          photo: null,
          svg: `<svg viewBox="0 0 320 220" class="w-full h-full object-cover" preserveAspectRatio="xMidYMid slice">
            <defs><linearGradient id="g5" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#FAD8E8"/><stop offset="50%" stop-color="#E7DAFA"/><stop offset="100%" stop-color="#D0EAFA"/></linearGradient></defs>
            <rect width="320" height="220" fill="url(#g5)"/>
            <circle cx="160" cy="110" r="52" fill="#FFFFFF" opacity="0.5"/>
            <circle cx="160" cy="110" r="34" fill="#FFF9FC" opacity="0.88"/>
            <path d="M160 88 C164 102 174 106 184 110 C174 114 164 118 160 132 C156 118 146 114 136 110 C146 106 156 102 160 88 Z" fill="#D59CE0"/>
          </svg>`,
        },
      ];

      const memoryGrid = document.getElementById('memory-grid');
      const memoryModal = document.getElementById('memory-modal');
      const modalArtBox = document.getElementById('modal-art-box');
      const modalBadge = document.getElementById('modal-badge');
      const modalTitle = document.getElementById('modal-title');
      const modalNote = document.getElementById('modal-note');
      const photoUploadInput = document.getElementById('photo-upload-input');
      let activeKeepsakeId = 0;

      function renderMemoryGrid() {
        memoryGrid.innerHTML = '';
        KEEPSAKES.forEach((item, i) => {
          const card = document.createElement('button');
          card.className = `pastel-keepsake-card ${item.anim} reveal d${Math.min(i + 2, 6)} rounded-[1.6rem] p-3 text-left flex flex-col cursor-pointer group`;
          const visual = item.photo
            ? `<img src="${item.photo}" alt="${item.title}" class="w-full h-full object-cover" />`
            : item.svg;
          card.innerHTML = `
            <div class="w-full h-36 sm:h-40 rounded-2xl overflow-hidden mb-3 relative border border-white">
              ${visual}
              <span class="absolute top-2.5 left-2.5 px-2.5 py-0.5 rounded-full bg-white/85 font-cinzel text-[9px] tracking-[0.18em] uppercase text-[#4B3A69]">${item.badge}</span>
            </div>
            <div class="px-1 pb-1">
              <h3 class="font-playfair text-lg text-[#2E2344] font-medium group-hover:text-[#7B4B8A] transition">${item.title}</h3>
              <p class="font-dmsans text-xs text-[#2E2344]/70 mt-0.5">${item.caption}</p>
            </div>
          `;
          card.addEventListener('click', () => openMemoryModal(item.id));
          memoryGrid.appendChild(card);
        });
      }

      function openMemoryModal(id) {
        activeKeepsakeId = id;
        const item = KEEPSAKES.find((k) => k.id === id);
        if (!item) return;
        modalBadge.textContent = item.badge;
        modalTitle.textContent = item.title;
        modalNote.textContent = item.note;
        modalArtBox.innerHTML = item.photo
          ? `<img src="${item.photo}" alt="${item.title}" class="w-full h-full object-cover" />`
          : item.svg;
        memoryModal.classList.remove('hidden');
        memoryModal.classList.add('flex');
        requestAnimationFrame(() => memoryModal.classList.remove('opacity-0'));
      }

      function closeMemoryModal() {
        memoryModal.classList.add('opacity-0');
        setTimeout(() => {
          memoryModal.classList.add('hidden');
          memoryModal.classList.remove('flex');
        }, 260);
      }

      document.getElementById('close-memory-modal').addEventListener('click', closeMemoryModal);
      memoryModal.addEventListener('click', (e) => {
        if (e.target === memoryModal) closeMemoryModal();
      });

      photoUploadInput.addEventListener('change', (e) => {
        const file = e.target.files && e.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = (ev) => {
          const item = KEEPSAKES.find((k) => k.id === activeKeepsakeId);
          if (item) {
            item.photo = ev.target.result;
            modalArtBox.innerHTML = `<img src="${item.photo}" alt="${item.title}" class="w-full h-full object-cover" />`;
            renderMemoryGrid();
            showToast('Photo preview added to keepsake frame');
          }
        };
        reader.readAsDataURL(file);
        e.target.value = '';
      });

      /* -----------------------------------------------------------------------
         8. PAGE 06 — LUXURY RED CARPET SURPRISE REVEAL
         ----------------------------------------------------------------------- */
      const surpriseClosed = document.getElementById('surprise-closed');
      const surpriseCountdown = document.getElementById('surprise-countdown');
      const surpriseRevealed = document.getElementById('surprise-revealed');
      const countdownNum = document.getElementById('countdown-num');
      const giftSvgWrap = document.getElementById('gift-svg-wrap');
      const redeemPassBtn = document.getElementById('redeem-pass-btn');

      function startSurpriseReveal() {
        if (surpriseState !== 'closed') return;
        surpriseState = 'counting';
        giftSvgWrap.classList.add('gift-is-open');

        setTimeout(() => {
          surpriseClosed.classList.add('hidden');
          surpriseCountdown.classList.remove('hidden');
          surpriseCountdown.classList.add('flex');

          let count = 3;
          function tickCount() {
            countdownNum.textContent = count;
            countdownNum.classList.remove('count-beat');
            void countdownNum.offsetWidth;
            countdownNum.classList.add('count-beat');

            if (count > 1) {
              count -= 1;
              setTimeout(tickCount, 800);
            } else {
              setTimeout(() => {
                surpriseCountdown.classList.add('hidden');
                surpriseCountdown.classList.remove('flex');
                surpriseRevealed.classList.remove('hidden');
                surpriseRevealed.classList.add('mag-fade');
                surpriseState = 'revealed';
                atmosphere.burst(window.innerWidth * 0.5, window.innerHeight * 0.45, 95, 'gold');
              }, 800);
            }
          }
          tickCount();
        }, 520);
      }

      function resetSurpriseReveal() {
        surpriseState = 'closed';
        surpriseRevealed.classList.add('hidden');
        surpriseCountdown.classList.add('hidden');
        surpriseCountdown.classList.remove('flex');
        surpriseClosed.classList.remove('hidden');
        giftSvgWrap.classList.remove('gift-is-open');
        redeemPassBtn.textContent = 'Activate Pass';
        redeemPassBtn.disabled = false;
      }

      document.getElementById('gift-box-btn').addEventListener('click', startSurpriseReveal);
      document.getElementById('open-surprise-cta').addEventListener('click', startSurpriseReveal);
      document.getElementById('reset-surprise-btn').addEventListener('click', resetSurpriseReveal);

      redeemPassBtn.addEventListener('click', () => {
        redeemPassBtn.textContent = '✓ Activated for Roshni';
        redeemPassBtn.disabled = true;
        atmosphere.burst(window.innerWidth * 0.5, window.innerHeight * 0.65, 50, 'gold');
        showToast('VIP Birthday Pass activated!');
      });

      /* -----------------------------------------------------------------------
         9. PAGE 07 — CELESTIAL DREAM INTERACTIVE CONSTELLATION
         ----------------------------------------------------------------------- */
      const STAR_WISHES = [
        { num: 'Star 01 of 05', title: 'Endless Light', text: 'May your path always be illuminated by clarity, wonder, and people who treasure the brightness you bring into this world.', x: 78, y: 218 },
        { num: 'Star 02 of 05', title: 'Bold Adventures', text: 'May this year carry you to breathtaking places, thrilling beginnings, and fearless dreams that make your heart race with excitement.', x: 188, y: 118 },
        { num: 'Star 03 of 05', title: 'Serene Peace', text: 'May your days be anchored in calm mornings, gentle evenings, and the quiet reassurance that everything meant for you is unfolding beautifully.', x: 310, y: 165 },
        { num: 'Star 04 of 05', title: 'Unbounded Joy', text: 'May laughter find you effortlessly—in grand celebrations and in tiny, ordinary Tuesdays that turn unexpectedly unforgettable.', x: 424, y: 86 },
        { num: 'Star 05 of 05', title: 'Magical Years', text: 'May every chapter waiting for you outshine the last, brimming with love, health, and wishes granted beyond measure.', x: 522, y: 195 },
      ];

      const starsLayer = document.getElementById('constellation-stars-layer');
      const activePathLayer = document.getElementById('constellation-active-path');
      const userLinesLayer = document.getElementById('constellation-user-lines');
      const userStarsLayer = document.getElementById('constellation-user-stars');
      const wishListContainer = document.getElementById('wish-list-container');
      const celestialStarIdx = document.getElementById('celestial-star-idx');
      const celestialWishTitle = document.getElementById('celestial-wish-title');
      const celestialWishText = document.getElementById('celestial-wish-text');

      let selectedStar = 0;
      let lastSkyPoint = { x: 522, y: 195 };
      let addedWishes = 0;

      function illuminateStar(index) {
        selectedStar = index;
        const w = STAR_WISHES[index];
        celestialStarIdx.textContent = w.num;
        celestialWishTitle.textContent = w.title;
        celestialWishText.textContent = w.text;

        wishListContainer.querySelectorAll('.wish-pill-card').forEach((el, i) => {
          el.classList.toggle('active', i === index);
        });

        // Illuminate constellation path up to selected star
        activePathLayer.innerHTML = '';
        for (let i = 0; i < index; i++) {
          const line = document.createElementNS('http://www.w3.org/2000/svg', 'line');
          line.setAttribute('x1', STAR_WISHES[i].x);
          line.setAttribute('y1', STAR_WISHES[i].y);
          line.setAttribute('x2', STAR_WISHES[i + 1].x);
          line.setAttribute('y2', STAR_WISHES[i + 1].y);
          activePathLayer.appendChild(line);
        }

        renderStars();
      }

      function renderStars() {
        starsLayer.innerHTML = '';
        STAR_WISHES.forEach((w, i) => {
          const active = i <= selectedStar;
          const current = i === selectedStar;
          const g = document.createElementNS('http://www.w3.org/2000/svg', 'g');
          g.style.cursor = 'pointer';

          const halo = document.createElementNS('http://www.w3.org/2000/svg', 'circle');
          halo.setAttribute('cx', w.x);
          halo.setAttribute('cy', w.y);
          halo.setAttribute('r', current ? '19' : '11');
          halo.setAttribute('fill', current ? 'rgba(243, 217, 153, 0.28)' : 'rgba(220, 230, 247, 0.12)');
          halo.classList.add('star-beacon');

          const rO = current ? 10.5 : 7;
          const rI = current ? 3.4 : 2.2;
          const star = document.createElementNS('http://www.w3.org/2000/svg', 'path');
          star.setAttribute('d', `M${w.x} ${w.y - rO} L${w.x + rI} ${w.y - rI} L${w.x + rO} ${w.y} L${w.x + rI} ${w.y + rI} L${w.x} ${w.y + rO} L${w.x - rI} ${w.y + rI} L${w.x - rO} ${w.y} L${w.x - rI} ${w.y - rI} Z`);
          star.setAttribute('fill', active ? '#F3D999' : '#DCE6F7');

          co
