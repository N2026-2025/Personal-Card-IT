# Profile Card
1. Open `index.html` in a modern browser, or serve with `python -m http.server 8000` and visit `http://localhost:8000`.
2. Theme loads before paint from saved preference or system color scheme.
3. Theme choice persists in local storage and syncs `aria-pressed`.
4. Connect expands an accessible inline drawer with contact actions.
5. Save Contact builds a vCard 3.0 Blob and revokes its download URL.
6. Copy Email uses Clipboard API with textarea fallback for `file://`.
7. CSS custom properties provide the light/dark theme system.
8. Grid/flex layouts wrap cleanly down to 320px.
9. Landmarks, focus rings, live feedback, and reduced motion aid access.

I built a single-file, responsive personal profile card (index.html) featuring a flicker-free light/dark theme toggle and an interactive quick-connect drawer for one-click email copying and .vcf vCard downloads using zero external dependencies. I tested the layout down to 320px mobile viewports, keyboard navigation states, and local file:// clipboard and storage fallbacks in browser DevTools with zero console errors. Saturday, December 19, 2026 – 15:47 UTC-3 (Argentina Time / America/Argentina/Buenos_Aires)
