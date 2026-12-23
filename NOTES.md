# Website maintenance notes

## Checklist

- [x] Inspect existing website repository and preserve root app-ads.txt.
- [x] Inspect Sightloom README, changelog and maritime intelligence documentation before writing public claims.
- [x] Confirmed 123 Markdown maritime topic packs in the inspected Sightloom main-branch tree (124 Markdown files including the knowledge README).
- [x] Build a responsive public product website, not a source-code mirror.
- [x] Use actual Sightloom brand assets from the app repository: emblem, day/night world map, compass rose and Navyrix Bot artwork.
- [x] Apply a restrained editorial design system: navy, sea-glass teal, brass and warm paper; clear typography; consistent spacing; strong contrast; responsive layouts.
- [x] Add accessible navigation, semantic sections, keyboard focus states, reduced-motion support and social metadata.
- [x] Link existing privacy policy and root app-ads.txt.
- [x] Keep private source code, credentials, signing information, internal notes and dormant prototypes off the public website.
- [ ] Verify deployed homepage and image assets on desktop and mobile browsers.
- [ ] Verify privacy-policy and app-ads.txt links after deployment.
- [ ] Review all public feature claims against the current Play release before announcing availability.

## Decisions

- Website is a public product/marketing overview, not a source-code mirror.
- No Google Play download button is shown because the inspected README/changelog does not establish a public production listing.
- Navyrix Bot is described as deterministic offline retrieval over bundled knowledge, not as a generative LLM.
- Navigation safety disclaimer is visible on the homepage.
- App repository imagery is loaded from its public raw GitHub asset URLs to avoid duplicating binaries.
- No third-party JavaScript, analytics, trackers, external fonts or paid hosting added.

## Changes

- Replaced the generic gradient-heavy landing design with a more restrained, editorial maritime identity.
- Added real Sightloom emblem in header/footer and favicon.
- Added real day/night world map, compass rose and Navyrix Bot imagery from the app repository.
- Refined content hierarchy, nav, buttons, spacing, color palette, card grid, dark/light section rhythm and mobile breakpoints.
- Added feature sections for celestial learning, navigation study, sight practice, local logbook, Star Finder Camera and watch modes.
- Added Navyrix Bot section with the verified 123-pack count.
- Added offline-first, local-data and optional-connectivity explanations.
- Kept privacy, AdMob app-ads.txt and safety information accessible.

## Tests and tool choices

- GitHub repository content was read before updating.
- Sightloom public-facing source basis: README.md, CHANGELOG.md, M8-NAVYRIX-INTELLIGENCE.md, M9-100-MARITIME-PACKS.md, PHASE4-MARITIME-INTELLIGENCE.md and ORIGINALITY.md.
- Parsed the recursive main-branch Git tree and counted 123 topic Markdown files plus the knowledge README.
- Confirmed the referenced image asset paths exist in the Sightloom main-branch tree.
- Updated index.html using its current blob SHA. GitHub returned website commit: 1426384ba89ee1e88bb005c88d071536d121f500.
- Browser rendering, HTML validation, accessibility audit and live Pages deployment: UNVERIFIED. Web page open attempt was inaccessible to the browser tool; GitHub content commit succeeded.
- No app source files were changed.

## Risks / next steps

- Remote raw GitHub images depend on the public Sightloom app repository and those paths remaining available.
- Some app features may be under development or unavailable in every distributed build. Do not imply release availability without checking Play Console.
- Verify public site deployment and mobile rendering. Preserve app-ads.txt at the domain root.
- Cost: ₹0.

## UI/UX Pro Max homepage redesign — 21 Dec 2026

### Checklist
- [x] Read the UI UX Pro Max design intelligence skill from its public GitHub repository.
- [x] Apply its high-priority guidance: clear visual hierarchy, consistent design tokens, semantic HTML, keyboard focus, reduced-motion support, responsive mobile layout and no emoji icons.
- [x] Replace the previous sparse hero presentation with a complete, sectioned product homepage.
- [x] Preserve the existing privacy-policy destination and root-level `/app-ads.txt` link/file.
- [x] Correct Navyrix Bot artwork path to the verified Android repository location `res/drawable/navyrix_bot_01.png`.
- [ ] Verify the live page in desktop and mobile browsers after GitHub Pages deployment.

### Design decisions
- Visual direction: maritime observatory / editorial navigation journal; deep ocean navy, sea-glass teal, restrained brass and warm chart-paper sections.
- Hero: custom inline SVG celestial globe and star field; no external image or JS dependency.
- Content flow: toolkit overview, instrument/study section, Navyrix Bot, offline-first principles, safety note, privacy CTA and footer.
- Responsive layout: two-column hero and editorial splits on wide screens; single-column cards and mobile navigation on narrow screens.
- Accessibility: semantic landmarks, meaningful image alternatives, visible focus, reduced-motion preference, readable type sizes and native anchor navigation.
- No external fonts, trackers, analytics, third-party JavaScript or paid assets added.
- No Play Store download button added because a verified public listing URL was not supplied.

### Changes
- Replaced the complete homepage with the new design system and content hierarchy.
- Added six illustrated toolkit modules, clearer navigation, product storytelling, responsive grids and stronger CTA hierarchy.
- Fixed the Navyrix Bot image URL. The previous path under `drawable-nodpi` did not exist; the verified image is under `res/drawable`.
- Preserved all existing app-ads.txt and privacy-policy destinations.

### Tool choices and tests
- GitHub connector: fetched current `index.html`, `NOTES.md`, repository tree and relevant Sightloom asset paths before editing.
- UI/UX reference: read `nextlevelbuilder/ui-ux-pro-max-skill` design skill, style, typography and color data directly from GitHub; used the UX priorities as design constraints.
- Sightloom asset tree check: emblem, world map and compass rose paths exist; Navyrix Bot path verified as `res/drawable/navyrix_bot_01.png`.
- GitHub update: homepage commit `112ef1fa4a9b234b3163a1dd37512a9ba3987930`.
- Static source review: responsive breakpoints, reduced-motion rule, focus-visible rule, nav anchors, six toolkit sections, privacy links and app-ads.txt link present.
- HTML validator, screen-reader test, browser visual test and deployed image rendering: UNVERIFIED (no browser rendering session available).
- GitHub Pages deployment for the new homepage commit: pending verification.

### Risks / next steps
- Wait for GitHub Pages deployment to complete, then inspect the live URL in a real desktop and mobile browser.
- If the browser still shows the previous page after a successful deployment, hard-refresh and inspect Pages deployment source/cache before changing content again.
- Review all app feature claims against the current production build before launch.
- Cost: ₹0.


## Broken image repair — 21 Dec 2026

- [x] Investigated user screenshots: browser showed broken-image icons for the header brand mark and Navyrix Bot artwork.
- [x] Confirmed image files existed in the Android repository but were being hotlinked from raw.githubusercontent.com; live browser rendering showed those remote images failing.
- [x] Copied the verified brand emblem, compass rose and Navyrix Bot PNG assets into this website repository under `/assets/`.
- [x] Changed homepage image URLs to same-origin `/assets/...` paths so rendering no longer depends on cross-repository raw-image hotlinks.
- [x] Kept the SVG celestial hero self-contained.
- [ ] Verify all three same-origin image URLs and rendered page after Pages deployment.
- [ ] Verify on narrow mobile viewport.

### Tool choices and verification
- GitHub repository tree and file-content APIs used to verify source paths and transfer exact binary assets.
- Binary source files: `res/drawable-nodpi/sightloom_emblem.png`, `res/drawable-nodpi/sightloom_compass_rose.png`, `res/drawable/navyrix_bot_01.png`.
- Static source check: no remaining remote raw GitHub image URLs expected after homepage update.
- Deployment and browser rendering: UNVERIFIED until Pages workflow completes.
- Cost: ₹0.


## Homepage image URL and cache correction — 21 Dec 2026

- [x] Confirmed with the user that the direct public URLs for the compass rose and Navyrix Bot PNGs load correctly.
- [x] Changed homepage image references from root-absolute `/assets/...` paths to relative `assets/...` paths.
- [x] Added a version query string to the three image URLs (header/footer emblem, compass rose, Navyrix Bot) to bypass stale browser/CDN image cache.
- [x] Preserved image assets, page layout, privacy-policy link and root `app-ads.txt`.
- [ ] Verify the newly deployed homepage visually on desktop and mobile in the user's browser.
- [ ] Verify the three images render in-page after a hard refresh.

### Tool choices and tests
- GitHub connector: fetched the current `index.html` and `NOTES.md` before editing.
- Direct asset availability: user confirmed the compass rose and Navyrix Bot direct URLs display correctly.
- Homepage source check: all three local image references updated to relative paths with cache version `20261221-2`.
- Website commit: 6c2184bba9243d0bcc72e6a819db60b743b507ac.
- Browser visual rendering: UNVERIFIED; user confirmation still required after Pages deployment.
- Android app: unchanged.
- Cost: ₹0.

### Remaining risk
- If images still fail after deployment and hard refresh, inspect browser Network/Console for the actual request URL and status before making further changes.


## Google Search Console HTML ownership verification — 22 Dec 2026

### Checklist
- [x] Inspect the uploaded Google verification file and preserve its exact token content.
- [x] Confirm the verification file is at the root of the public website repository on `main`.
- [x] Confirm the file is committed and retrievable through the GitHub contents API.
- [x] Check the GitHub Pages build-and-deployment workflow for the exact verification commit.
- [ ] Confirm the deployed public URL returns the token in a live browser and complete Google Search Console verification.

### Changes
- Added `googlef67eaeee709a1294.html` at repository root with exact content: `google-site-verification: googlef67eaeee709a1294.html`.
- Commit: `d692db160368144fa8dd4ec13acf924053a14118`.

### Tool choices and tests
- GitHub repository contents API: verified the file exists on `main`, root path, exact content, 53 bytes.
- GitHub Actions API: Pages build-and-deployment run `51020751662` for the exact commit completed with conclusion `success` at `2026-12-22T09:21:22Z`.
- Live public URL/browser fetch and Google verification: UNVERIFIED from this environment; earlier browser access attempt was inaccessible. User reported 404 before the successful Pages run completed.

### Risks / next steps
- Deployment workflow success confirms the Pages build/deploy job completed, but does not independently prove the public edge URL is serving the new file.
- Open `https://project-sightloom.github.io/googlef67eaeee709a1294.html` after deployment, then click VERIFY in Search Console.
- Keep the verification file in the root permanently.
- No website homepage, Android app code, app logic, data or assets changed for this task.
- Cost: ₹0.


## Sitemap update — 22 Dec 2026

### Checklist
- [x] Inspect existing root-level `sitemap.xml` before editing.
- [x] Preserve the existing sextant sight-reduction page URL.
- [x] Add `lastmod` date `2026-12-22` for the homepage.
- [x] Keep the standard Sitemap Protocol namespace.
- [x] Commit sitemap update to `main`.
- [ ] Submit or resubmit the sitemap in Google Search Console and confirm Google's read status.

### Changes and tests
- Updated `sitemap.xml` at the repository root; it already existed, so no duplicate was created.
- Retained both the homepage and `sextant-sight-reduction.html` URLs.
- Used the standard namespace `http://www.sitemaps.org/schemas/sitemap/0.9`; the shorter namespace in the supplied example was not used because the standard protocol namespace is required.
- GitHub commit: `61f0bef20ad295fa9712abf4a277d99b511d8df0`.
- Re-fetched the committed sitemap to verify its contents.
- Google Search Console sitemap submission/status: UNVERIFIED; this requires the user's Search Console session.
- Cost: ₹0.


## Search visibility and internal linking — 22 Dec 2026

### Checklist
- [x] Inspect current homepage and sextant lesson metadata before editing.
- [x] Improve homepage description to accurately cover celestial-navigation learning, almanac, star finder, twilight planning and the worked lesson.
- [x] Add explicit index/follow directives, theme color, locale and social sharing title/description metadata.
- [x] Add a crawlable homepage footer link to the sextant sight-reduction lesson.
- [x] Improve the lesson description and social sharing metadata using the actual lesson content.
- [x] Preserve canonical URLs, existing JSON-LD, visual design, privacy destination, app-ads.txt and Google verification file.
- [ ] Verify the public URLs and rendered metadata after GitHub Pages deployment.
- [ ] Submit sitemap in Google Search Console and confirm Google reports it as successfully read.
- [ ] Add the website URL to the GitHub profile, repository About website field, YouTube demo description and the legacy NAVYRIX website when those account/repository edit surfaces are available.

### Changes
- Updated `index.html` search description, robots directive, theme color, locale and Twitter title/description. Added a direct internal link to `sextant-sight-reduction.html`.
- Updated `sextant-sight-reduction.html` search description, robots directive, theme color, locale and Twitter title/description. Kept its canonical URL and article content.
- Homepage commit: 487506723f1fb6d14d2f32bd3baf29a74f254a4a.
- Sextant lesson commit: e4f5ca68b12d9234dba6edf50047bfff6a7813a8.
- No Android app source, application logic, privacy policy, ad configuration or user data changed.

### Tool choices and tests
- GitHub connector: fetched both HTML files and their current blob SHAs before edits; re-fetched the lesson after the homepage commit because GitHub content updates require the current file SHA.
- Static source review: metadata anchors and footer link verified in the fetched source before writes.
- Public live URL response, browser rendering, HTML validation, Google Search Console verification and sitemap submission: UNVERIFIED.
- GitHub profile, repository About, YouTube description and legacy website promotion: NOT CHANGED; these require account/repository edit permissions or the exact editable target and must not be claimed as published.
- Cost: ₹0.

### Risks / next steps
- Search metadata helps crawlers understand pages but does not guarantee indexing, ranking or a specific timeline.
- Complete the Google Search Console verification and sitemap submission in the signed-in Search Console account.
- Check the Pages workflow and live URLs after the latest commit.


## AdMob app-ads.txt diagnosis — 23 Dec 2026

### Checklist
- [x] Inspect repository root before changing files.
- [x] Confirm a root-level `app-ads.txt` already exists on `main`.
- [x] Verify its exact seller record against Google's documented AdMob format.
- [x] Confirm `robots.txt` allows all crawlers.
- [ ] Confirm the public GitHub Pages URL serves the file successfully from an external browser/network.
- [ ] Confirm the Google Play Store listing for the AdMob app has this exact developer website URL: `https://project-sightloom.github.io/`.
- [ ] After confirming the listing, allow up to 24 hours for AdMob to crawl, then recheck status.

### Findings
- Existing root file: `app-ads.txt` (59 bytes), content: `google.com, pub-9584007723732150, DIRECT, f08c47fec0942fa0`.
- Existing record follows Google's documented single-line publisher format; it was not overwritten because the publisher ID must not be guessed or changed.
- `robots.txt` contains `User-agent: *\nAllow: /\n`, so it does not block the AdMob crawler.
- Screenshot reports 100% of queries as no app-ads.txt found. The likely remaining cause is that the developer website in the app's Google Play listing is missing or points to a different hostname, or the public Pages deployment is not serving the root file yet. AdMob discovers the file using the developer website in the store listing, not merely because the file exists in GitHub.
- Screenshot's visible app identifier begins `com.navyrix...`; verify this is the intended app before assuming it is the Sightloom Android package.

### Tool choices and tests
- GitHub connector: fetched root directory, `app-ads.txt`, `robots.txt` and this notes file before editing.
- Google AdMob official Help: confirmed store listing developer website is required, crawler checks `/app-ads.txt` at that hostname, and changes can take up to 24 hours to be detected.
- External live URL check: UNVERIFIED; this environment could not resolve the public hostname. GitHub source presence is verified, but public Pages delivery is not.
- No app source, ad unit IDs, publisher IDs, website content or Android configuration changed.
- Cost: ₹0.

### Required next step / blocker
- In Play Console, open the correct app's Store presence / Store settings / Store listing contact details and set Developer website to `https://project-sightloom.github.io/`; save/publish the listing change. Verify the Developer Website link appears under App support on the public Play listing.
- Then open `https://project-sightloom.github.io/app-ads.txt` in a browser. If the exact seller line is visible, wait up to 24 hours and use AdMob's app-ads.txt status refresh/check flow.
- If the public URL does not show the line, investigate GitHub Pages deployment before changing the seller record.


## SIGHTLOOM AdMob follow-up — 23 Dec 2026

- [x] User confirmed the SIGHTLOOM Android app is already added in AdMob.
- [x] User confirmed the developer website was already configured in Play Console in the preceding troubleshooting discussion.
- [x] Rechecked latest GitHub Pages workflow after the diagnosis note commit: run 51278054369, commit 1b6b59ee95e5974d5066a4e18880978071e53ad7, completed successfully at 2026-12-23T07:39:59Z.
- [x] Reconfirmed root app-ads.txt seller record and robots.txt allow-all content from main.
- [x] Consulted official Google AdMob documentation: crawler checks the hostname root at /app-ads.txt, requires reachable HTTP 200, and allows up to 24 hours after store-listing changes; AdMob provides a per-app “Check for updates” action.
- [ ] Public endpoint HTTP response and redirects: UNVERIFIED because DNS resolution is unavailable in this execution environment.
- [ ] AdMob crawler result after user triggers “Check for updates”: pending user-side AdMob access.
- No website/app configuration changed in this follow-up. No publisher ID was modified.
- Cost: ₹0.

### Next diagnostic
- Since app registration and developer website setup are already done, do not ask the user to repeat them. Check the exact public URL `https://project-sightloom.github.io/app-ads.txt` in the user's browser; confirm it shows the seller line. Then use the AdMob row's expanded details and “Check for updates” after at least 24 hours from the listing update. If still failing, inspect the URL/status and crawl error shown in those details rather than changing the seller record blindly.
