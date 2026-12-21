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
