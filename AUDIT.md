# Automated site review: gadriel.ai

97 pages of `https://gadriel.ai`, read on 2026-12-18 by Suite Builder's crawler in a real browser, logged out, as a first-time visitor sees them. Nothing was sent, bought or signed in to. This review reads the public site as it is served. It also observes the site's own security guards, as a visitor's browser sees them. It sends nothing and attacks nothing.

## Links that need a look (1)

Each of these links answered an error when the crawl followed it. Please check each one by hand.

- `https://cabforum.org/2025/04/11/ballot-sc-081v3-introduce-schedule-of-reducing-validity-and-data-reuse-periods/` answered 404; linked from /quantum-assurance/post-quantum-migration-roadmap; the same ballot is at `https://cabforum.org/2025/04/11/ballot-sc081v3-introduce-schedule-of-reducing-validity-and-data-reuse-periods/` (no hyphen after "sc") (SITE-33)

**2 major, 5 minor.** Major: lets a visitor or a search engine down now. Minor: worth fixing. Each finding lists every page the read saw it on; the read is a sample of a big site, so a finding can reach further than it lists.

## What this review checked

Of 41 checks, 39 ran on this crawl; 2 could not be confirmed.

<details>
<summary>The checks, by kind</summary>

Pages and links (11 of 12 ran)
- Pages that answer an error yet draw content
- Links that answer an error
- Links that redirect before they arrive
- Page titles that are shared or missing
- An address that cannot exist but answers as a page
- Chains of redirects
- Images that do not load
- Links that send visitors from https to http
- Links to other sites that lead nowhere
- Links that answer an error on purpose
- Links to other sites that did not answer the crawler
- Pages a script or a test cannot scroll: not confirmed

Markup, accessibility and search (13 of 13 ran)
- Links and buttons with nothing for a screen reader to say
- Form fields without a label
- Images with no address
- Placeholder text left on pages
- The viewport setting for phones
- Canonical links that point somewhere else
- Images without alt text
- The language each page declares
- The main heading of each page
- Links to a part of the page that is not there
- Descriptions for search results
- The year in the copyright notice
- Form fields whose only label is a placeholder

Loading and speed (6 of 7 ran)
- Scripts, style sheets and data requests that fail to load
- Errors thrown by the site's own scripts
- Pages slow to answer or to load
- Requests over plain http from an https page
- Requests to other sites' hosts that fail
- Pages that did not finish loading: not confirmed
- What failed for the crawler on other sites, or from no known source

The site's own addresses, certificate and headers (9 of 9 ran)
- Addresses of the site that do not answer
- Response headers that browsers act on
- Server software and version announced in headers
- The certificate's end date, name and trust
- Whether the http address sends visitors to https
- The sitemap
- A contact for security reports (security.txt)
- One site answering at two names
- The certificate chain, as the crawler's machine sees it

Not confirmed: the crawl file records what such a check saw only when it saw something, so it cannot show whether the check ran and found nothing, or did not run.

</details>

## What the crawl saw of the sitemap

The sitemap lists 117 addresses. Every one of them is linked from a page the crawl read. By kind of address, the most unread first:

- `/docs/gca/*` 42 listed, 32 read, 10 linked but not read
- `/blog/*` 20 listed, 14 read, 6 linked but not read
- `/quantum-assurance/*` 21 listed, 18 read, 3 linked but not read
- `/agent-safety-certificate/*` 8 listed, 6 read, 2 linked but not read
- `/*` 20 listed, 20 read, 0 linked but not read
- `/code-security/*` 3 listed, 3 read, 0 linked but not read
- `/` 1 listed, 1 read, 0 linked but not read
- `/behavioral-assurance/*` 1 listed, 1 read, 0 linked but not read
- `/deployment-assurance/*` 1 listed, 1 read, 0 linked but not read

A page linked but not read was skipped because the crawl reads a limited number of pages, or had already read enough pages of that kind.

## Major · SITE-08: 4 form fields on 3 pages have no label

**Why it matters.** A screen reader announces a field with no label as "edit text", so a blind visitor cannot tell what to type. Accessibility audits fail it.

**Likely fix.** Give each field a \<label for="its id"\> \(each id used once on the page\), or an aria-label.

<details open>
<summary>4 form fields</summary>

- `<input type="email">`: a label is shown beside it but not tied to it, on 3 pages: /trial, /contact, /ebook
- `<input type="text">`: a label is shown beside it but not tied to it, on 2 pages: /trial, /contact
- `<textarea class="input-field">`: a label is shown beside it but not tied to it, on 2 pages: /trial, /contact
- `<select class="input-field">`: a label is shown beside it but not tied to it, on 1 page: /trial

Each line stands for every field of that kind: in all, 9 fields on /trial, 5 on /contact and 1 on /ebook.

</details>

## Major · SITE-33: 1 link to another site leads nowhere: the page is gone

**Why it matters.** Sites move and close: a visitor who follows one of these links meets an error page, or nothing at all, on someone else's site, reached from this one.

**Likely fix.** Point each link at where the page lives now, or take it out. The suite's link report asks every one again on each run, and fails when one that answered stops.

<details open>
<summary>1 link</summary>

- `https://cabforum.org/2025/04/11/ballot-sc-081v3-introduce-schedule-of-reducing-validity-and-data-reuse-periods/` answered 404; linked from /quantum-assurance/post-quantum-migration-roadmap

</details>

## Minor · SITE-21: The site's own scripts throw 3 recoverable hydration errors on 46 pages

**Why it matters.** React found that the page the server sent did not match what the browser rendered \(it was hydrating the page\), and rendered the page again in the browser. The page works, but it is drawn twice: it shows later, may flash, and can lose what a visitor had started to type. Visitors never report it; it is seen only in the browser's console.

**Likely fix.** Find what differs between the server's render and the browser's: a date or time, a random value, code that reads the browser \(window, localStorage\) while rendering, or markup a browser corrects \(a div inside a p\). React's development build names the element that differs.

<details open>
<summary>3 recoverable hydration errors</summary>

- Minified React error `#425` (full message: https://react.dev/errors/425), on 46 pages: /blog/ai-penetration-testing-buyers-guide.html, /blog/gadriel-vs-terra-security.html, /blog/gadriel-vs-pentera.html and 43 more
- Minified React error `#418` (full message: https://react.dev/errors/418), on 46 pages: /blog/ai-penetration-testing-buyers-guide.html, /blog/gadriel-vs-terra-security.html, /blog/gadriel-vs-pentera.html and 43 more
- Minified React error `#423` (full message: https://react.dev/errors/423), on 46 pages: /blog/ai-penetration-testing-buyers-guide.html, /blog/gadriel-vs-terra-security.html, /blog/gadriel-vs-pentera.html and 43 more

Each error is counted once above, however often a page threw it: /blog/ai-penetration-testing-buyers-guide.html logged 5 of these errors in all; /blog/gadriel-vs-terra-security.html logged 5 of these errors in all; /blog/gadriel-vs-pentera.html logged 5 of these errors in all; and 43 more pages.

</details>

## Minor · SITE-05: Missing pages answer 200 instead of 404

**Why it matters.** Search engines index missing addresses as pages \(a "soft 404"\), and a link that breaks is never reported as broken.

**Likely fix.** Answer 404 for an address the site has no page for, while still showing a friendly not-found message.

An address with no page, such as /no-such-page, answers 200 with the site's app, which then shows its own "not found" message. (A made-up `.html` address under /blog or /docs does answer 404.)

## Minor · SITE-35: Requests to 1 host of another site fail on every page

**Why it matters.** A script on every page asks a third party's tracking service for data and gets an error, so the snippet loads on each visit and records nothing. Each failed call also shows as an error in the browser's console.

**Likely fix.** Renew the tracking service's plan if the site still wants it, or remove its snippet from the site.

<details open>
<summary>1 host</summary>

- `aplo-evnt.com` (a visitor-tracking service): 97 pages asked it for data and the request failed (400). Checked again on 2026-12-18 from an ordinary browser: the request still fails with 400, and the tracking service's response says its credits are used up (`{"message":"Buy more credits to continue tracking"}`), so it fails for every visitor, not only for the crawler.

</details>

## Minor · SITE-24: 2 security headers no page sends

**Why it matters.** Each header closes off one way the site could be misused \(a script slipped in, the site framed in another to trick a click\). A missing one is a weaker defence, not a sign the site has been attacked; security reviews ask for them, and each costs a line of server configuration.

**Likely fix.** Add the missing headers in the web server or the CDN \(one setting each\), starting with Content-Security-Policy.

<details open>
<summary>2 missing headers</summary>

- No page of the site sends Content-Security-Policy \(without it, nothing limits which scripts a page may run\)
- No page of the site sends X-Frame-Options or frame-ancestors \(without it, another site can frame the page to trick a click\)

</details>

## Minor · SITE-29: The site publishes no security.txt, the file that tells security researchers whom to contact

**Why it matters.** Researchers who find a security problem look for /.well-known/security.txt to know whom to tell \(RFC 9116\); without it they may not report it, or report it publicly.

**Likely fix.** Publish /.well-known/security.txt with a Contact line \(an email address or a form\) and an Expires line.

<details open>
<summary>1 address</summary>

- `/.well-known/security.txt` answered 404

</details>

Read by Suite Builder's crawler, which identifies itself in its User-Agent and obeys robots.txt.
