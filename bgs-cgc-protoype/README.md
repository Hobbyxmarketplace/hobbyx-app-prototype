# HobbyX Multi-Grader: static export (Samples 1, 2 and 3)

Open `index.html` directly (double-click) or host the folder on any static server. No build step and no network needed at runtime.

```
index.html      Sample 1: coach-mark tips over the real screens
sample-2.html   Sample 2: 8-slide walkthrough carousel with animated gesture demos
sample-3.html   Sample 3: 7-page static walkthrough with arrows (no motion)
styles.css      static CSS shared by all pages: @font-face + compiled Tailwind + app tokens/animations
script.js       all three samples, JSX precompiled to plain JS. Each page sets <html data-sample="Sample N">
                and only that sample's code runs (each sample is wrapped in its own function).
assets/         images, vendored React 18.3.1 production UMD, <image-slot> element, fonts/ (Nunito + Noto Sans HK, woff2)
```

- No Babel, Tailwind CDN, Google Fonts or unpkg at runtime. No blob: URLs, no script injection.
- The sample dropdown in the toolbar switches between the three pages and keeps the current view (Auth, Grading, and so on).
- Walkthrough flags in localStorage: Sample 1 `hobbyx_tip_*`, Sample 2 `hobbyx_s2_intro_done`, Sample 3 `hobbyx_s3_intro_done`. "Show Guide" resets them.
- The design-time toolbar above the phone (Show Guide, sample picker, Auth/Grading/Empty/Only Grading/Loading, Light/Dark, Online/Offline) is a prototype control. Remove it from `App()` in each sample's root code for production.
- Outbound links (cert lookups, HobbyX site, social) open the real websites. Nothing else is fetched from the network.
