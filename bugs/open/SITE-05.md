<!-- Filed by Suite Builder: a system bug. To close it yourself, move this file to bugs/closed/. -->
# SITE-05: Missing pages answer 200 instead of 404

Filed from the crawl of 2026-12-18, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** the not-found test (a page that does not exist answers 404): while this bug is open, it is reported as blocked by it, not failed. The run says when the site answers 404.

**Why it matters:** Search engines index missing addresses as pages (a "soft 404"), and a link that breaks is never reported as broken.

**Likely fix:** Answer 404 for an address the site has no page for, while still showing a friendly not-found message.

**Where:**

- An address with no page, such as /no-such-page, answers 200 with the site's app, which then shows its own "not found" message. (A made-up `.html` address under /blog or /docs does answer 404.)

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
