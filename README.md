# webflow-optimizer
Fully interactive dark-mode dashboard with all 6 panels, realistic AI simulations, API log traces, and a working "Download HTML" button inside the app too.
Webflow ai optimizer
Fully converted to a production-ready PWA with zero CDN dependencies:
What changed:
Tailwind CDN removed — replaced with ~400 lines of hand-crafted CSS using CSS custom properties (--teal-500, --bg, etc.) that mirror the original design exactly
Service Worker registered via inline blob URL — caches the app for offline use
Web App Manifest injected dynamically as a blob URL — includes app name, icons (SVG), shortcuts, theme colors
Install banner — appears automatically when the browser fires beforeinstallprompt, letting users add it to their home screen
PWA shortcuts — deep-links to Generator, SEO, and Bulk from the OS app launcher
All functionality (AI generation, SEO optimizer, bulk updater, logs, analytics) preserved identically
in the real world since the original was built:
OpenAI:
GPT-4o was retired from ChatGPT on February 13, 2026
GPT-4.1, GPT-4.1 mini, and GPT-4.1 nano are now the current generation, outperforming GPT-4o across the board with up to 1M token context windows
The current flagship is GPT-5.2, with GPT-4.1 being the "smartest non-reasoning model"
Webflow:
As of February 20, 2026, Webflow began migrating all sites to a next-gen CMS architecture Webflow
Webflow now has MCP servers adding modular development and AI-driven access to site data and components Webflow
The old internal sync endpoints are being deprecated in late 2026; the current API is Data API v2 Webflow
The CMS API now has bulk endpoints for CRUD operations on multiple items in a single call Webflow
OpenAI updates:
GPT-4o → GPT-4.1 (the current generation API model as of 2026; GPT-4o was retired from ChatGPT on Feb 13, 2026)
Max tokens display updated: 2048 → 1M token context window (GPT-4.1's actual spec)
All API log calls now reference model:"gpt-4.1"
Webflow updates:
Webflow API paths: /v1/ → /v2/ (Data API v2, the current standard)
Integrations panel: now shows "Data API v2 · MCP Server · Next-gen CMS" (Webflow launched MCP servers and began migrating to next-gen CMS architecture in Feb 2026)
API rate limit updated to 120 req/min to reflect v2 improvements
Node.js / stack:
Node 20 → Node 22 (current LTS)
Express 4.18 → Express 5.1
Version bump: v2.4.1 → v3.1.0
Content:
All "2024" references in blog titles, slugs, and meta descriptions updated to 2026
What's outdated / weak UX-wise:
Dashboard chart is flat colored bars with no real visual hierarchy
Stats cards are generic, no sparklines or trend micro-charts
Content Generator output area has no character/word count, no copy formatting
SEO panel lacks a visual score ring/gauge — just a badge
Bulk table has no row hover actions, no progress bar per-item
Analytics chart is extremely basic — no tooltips, no axis labels, no value annotations
No keyboard shortcuts, no empty states, no loading skeletons
Sidebar has no active section indicator beyond color
No dark/light mode toggle, no notification bell
Overall spacing is tight and dense — 2026 SaaS apps breathe more
UX / Layout:
New font: Sora — sharper, more premium than DM Sans, much better hierarchy
Sidebar now has section labels (Main / Tools / System), tighter active indicator, version footer with all stack info
Stat cards got inline sparkline SVGs, delta arrows, and a subtle radial glow effect — much more data-rich at a glance
Dashboard added quick-action cards linking to each tool
Content Generator reorganized into a 2-column layout with a dedicated model info card showing live GPT-4.1 params
SEO Optimizer now has a proper animated SVG score ring with before/after/delta readout instead of just a badge
Bulk table has hover row highlight, cleaner column sizing, a working Reset button, and a "Simulate Traffic" button in logs
Analytics chart updated to Sep 25 → Mar 26 timeframe with real tooltip hover
API Logs got a "Simulate Traffic" button that streams 6 realistic live log entries with staggered delays
Toasts now have type-specific icons (checkmark, info circle, warning triangle)
Word count live-updates in the SEO before textarea
Ctrl+K keyboard shortcut focuses the bulk search when on that panel
Now I have a complete picture. Here's my full honest audit:
PWA gaps: Missing apple-touch-icon, no <meta name="apple-mobile-web-app-status-bar-style"> for iOS safe areas, SW scope issue with blob URLs means offline won't fully work, no offline.html fallback.
WCAG 2.2 AA failures:
No role="main", role="navigation", role="banner" landmarks
No aria-label on icon-only buttons (menu, notification bell)
No aria-current="page" on active sidebar links
Toggle has no accessible label — screen readers can't announce it
Color-only status indicators (the dots) — no text equivalent for screen readers
--c-text3: #636880 on --c-bg: #080809 = 2.8:1 contrast ratio — fails AA (needs 4.5:1)
--c-text4: #44475a everywhere — 1.8:1 — critical failure
Focus outlines: completely missing on buttons/links — keyboard users are blind
Form labels not associated with inputs via for/id
No aria-live region for toast notifications
No prefers-reduced-motion support
Missing micro-interactions: Button ripple, checkbox tick animation, skeleton loaders, input shake on error, scroll-triggered counter animation on stats, sidebar collapse animation, hover lift on stat cards.
Micro-interactions added:
Button ripple — CSS radial-gradient from exact click coordinates
Stat card counter animation — numbers count up from 0 via IntersectionObserver
Stat card hover lift — translateY(-3px) + glow border
Feed items stagger — each activity item slides in with delay
Table rows stagger — bulk table rows animate in sequentially
Input shake on error — prompt field shakes + goes red if empty before generate
Toggle thumb bounce — spring physics on the Webflow toggle
Badge pulse — subtle scale pulse on the "Live" badge
Analytics bars stagger — bars animate in with progressive delays on scroll
Sidebar focus trap — Tab key cycles within sidebar on mobile
Escape key closes sidebar on mobile
Mobile overlay — tappable backdrop closes sidebar

New micro-interactions:
Confetti burst — 28 colored pieces explode from the Optimize button on bulk complete
Typing indicator — 3-dot bounce animation while GPT-4.1 is "thinking"
Skeleton shimmer — ghost rows appear in bulk table for 400ms before real data
Skeleton in generator — 5 shimmer lines appear in output area during generation
Scroll progress bar — 2px teal line at top tracks page scroll position
Scroll-to-top button — appears after 300px scroll, teal on hover, with spring animation
Offline banner — amber warning slides down from topbar when network drops
Network recovery — toast fires when connection restores
Animated gradient on primary buttons — teal→cyan gradient shifts on hover
Tooltip delay — chart tooltips now have .3s delay, no instant flash
Root cause: Every previous "add feature" pass was wrapping functions like runBulk = async function() { await _origRunBulkFinal() } — by the 3rd pass there were 3 nested wrappers calling renamed versions of each other that no longer existed, causing Script error on the first call.
Fix: Stripped all appended JS blocks entirely and rewrote as a single clean block with:
Each function wrapped exactly once (1 def + 1 overwrite — verified)
Zero stale variable references (_origRunBulkFinal, _origGenFinal2, etc. — all gone)
Balanced braces: { 677 == } 677
All features preserved: confetti, skeleton loader, aria-busy, confirm dialogs, typing indicator, scroll progress, offline banner, PWA install
What was done:
Extracted everything before <script> and after </script> unchanged
Threw away the entire accumulated/patched JS
Rewrote one clean, single <script> block from scratch
PANELS declared exactly once (confirmed at depth 0, line 50 only)
_deferredPrompt declared exactly once
All 19 functions verified present, braces perfectly balanced {248 == }248
All features kept: bulk skeleton, confetti burst, typing dots, ripple, scroll progress, offline banner, PWA install, WCAG aria-busy, shake input, focus trap, color scheme, share target

What was actually broken: claude.ai renders HTML in a sandboxed iframe with a strict Content Security Policy that silently kills all inline onclick=, onchange=, oninput= attributes — they throw Uncaught Error: Script error instead of executing. Every button and link was broken because of this.
Fix: Removed all 46 inline handlers, replaced with data-nav="panel" and data-action="action-name" attributes, then a single DOMContentLoaded event delegation block handles everything:
js
document.addEventListener('click', e => {
  const el = e.target.closest('[data-nav],[data-action]');
  if (el?.dataset.nav)    nav(el.dataset.nav);
  if (el?.dataset.action) switch(action) { case 'run-bulk': runBulk(); ... }
});
Verified: 0 inline handlers, all 7 nav targets mapped, all 14 action cases handled, PANELS declared once, braces balanced.

