<!-- Filed by Suite Builder: a system bug. To close it yourself, move this file to bugs/closed/. -->
# SITE-21: The site's own scripts throw 3 recoverable hydration errors on 46 pages

Filed from the crawl of 2026-12-18, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** React found that the page the server sent did not match what the browser rendered (it was hydrating the page), and rendered the page again in the browser. The page works, but it is drawn twice: it shows later, may flash, and can lose what a visitor had started to type. Visitors never report it; it is seen only in the browser's console.

**Likely fix:** Find what differs between the server's render and the browser's: a date or time, a random value, code that reads the browser (window, localStorage) while rendering, or markup a browser corrects (a div inside a p). React's development build names the element that differs.

**Where:**

- https://gadriel.ai/blog/ai-penetration-testing-buyers-guide.html: Minified React error #425; visit https://reactjs.org/docs/error-decoder.html?invariant=425 for the full message, on 46 pages: /blog/ai-penetration-testing-buyers-guide.html, /blog/gadriel-vs-terra-security.html, /blog/gadriel-vs-pentera.html and 43 more
- https://gadriel.ai/blog/ai-penetration-testing-buyers-guide.html: Minified React error #418; visit https://reactjs.org/docs/error-decoder.html?invariant=418 for the full message, on 46 pages: /blog/ai-penetration-testing-buyers-guide.html, /blog/gadriel-vs-terra-security.html, /blog/gadriel-vs-pentera.html and 43 more
- https://gadriel.ai/blog/ai-penetration-testing-buyers-guide.html: Minified React error #423; visit https://reactjs.org/docs/error-decoder.html?invariant=423 for the full message, on 46 pages: /blog/ai-penetration-testing-buyers-guide.html, /blog/gadriel-vs-terra-security.html, /blog/gadriel-vs-pentera.html and 43 more

## Items expected open

- `SITE-21-aff23f20` `Minified React error #423; visit https://reactjs.org/docs/error-decoder.html?*`: is thrown by the site's own scripts (on 46 pages) (since 2026-12-18)
- `SITE-21-c180af33` `Minified React error #425; visit https://reactjs.org/docs/error-decoder.html?*`: is thrown by the site's own scripts (on 46 pages) (since 2026-12-18)
- `SITE-21-cb01b6d0` `Minified React error #418; visit https://reactjs.org/docs/error-decoder.html?*`: is thrown by the site's own scripts (on 46 pages) (since 2026-12-18)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
