# The Overthinker — Roadmap

Parked ideas and next steps. Nothing here is committed work yet — it's a
holding place so ideas survive the ephemeral build environment.

## Distribution

### Custom domain
Serve it from a real URL like `overthinker.<yourdomain>`.
- Host the single `index.html` (GitHub Pages, or any static host).
- Add a `CNAME` file with the domain + point a DNS `CNAME` record at the host.
- Auto HTTPS on GitHub Pages. ~10-minute task.

### iOS app
Owner is a certified Apple developer — App Store / TestFlight is on the table.
Three routes, smallest to largest effort:
1. **`WKWebView` wrapper** — embed this exact HTML in a thin native shell →
   real `.ipa`, ships to TestFlight/App Store. Almost no rewrite.
2. **PWA** — add a web-app manifest + icons so "Add to Home Screen" gives a
   real icon and full-screen chrome. Feels native, no Xcode.
3. **Native SwiftUI rebuild** — most work, best animations, true offline.

## Quality

### Better branches (the real lever)
The app's value lives entirely in how funny the branches are. Highest-impact
improvement: rewrite the AI prompt to enforce the comedy mechanics —
- **Specificity** over generality ("your dentist tells your mom", not "something bad happens").
- **Callbacks**: the cosmic finale should pay off the *original* dilemma.
- **The deadpan turn**: the laugh is the one-sentence pivot from reasonable to insane.
- **Contrast**: of the 3 branches, mix mundane / plausible-bad / unhinged rather than 3x unhinged.

Also: make the procedural (offline) generator less mad-libs-y, or keep it as the
"works offline" floor and lean on AI for quality.

## Testing notes
- Agents can drive it headless via Playwright: `page.goto('file://…/overthinker/index.html')`,
  fill `#q`, click `#go`, then click `.node` elements to expand.
- To evaluate **AI** branches (not the weaker procedural floor), set localStorage
  `ot_ai=1` and `ot_key=<anthropic key>` before testing.
