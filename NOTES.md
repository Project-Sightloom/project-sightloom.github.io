# Website maintenance notes

## Checklist

- [x] Inspect existing website repository and preserve root app-ads.txt.
- [x] Inspect Sightloom README, changelog and maritime intelligence documentation before writing public claims.
- [x] Confirmed 123 Markdown maritime topic packs in the inspected Sightloom main-branch tree (124 Markdown files including the knowledge README).
- [x] Replace placeholder homepage with responsive product overview.
- [x] Add accessible navigation, reduced-motion support, responsive layouts, page metadata and social sharing metadata.
- [x] Link existing privacy policy and root app-ads.txt.
- [x] Add custom SVG favicon.
- [x] Keep private source code, credentials, signing information, internal notes and dormant prototypes off the public website.
- [ ] Verify deployed homepage on desktop and mobile browsers.
- [ ] Verify privacy-policy and app-ads.txt links after deployment.
- [ ] Review all public feature claims against the current Play release before announcing availability.

## Decisions

- Website is a public product/marketing overview, not a source-code mirror.
- No Google Play download button is shown because the inspected README/changelog describes a release candidate and does not establish a public production listing.
- Navyrix Bot is described as deterministic offline retrieval over bundled knowledge, not as a generative LLM.
- Navigation safety disclaimer is visible on the homepage.
- No third-party JavaScript, analytics, trackers, fonts, or paid hosting added.

## Changes

- Replaced the temporary one-card landing page with a full responsive SIGHTLOOM product site.
- Added feature sections for celestial learning, navigation study, sight practice, local logbook, Star Finder Camera and watch modes.
- Added Navyrix Bot section with the verified 123-pack count.
- Added offline-first, local-data and optional-connectivity explanations.
- Added privacy and safety sections, social metadata, favicon and navigation links.

## Tests and tool choices

- GitHub repository content was read before updating.
- Sightloom public-facing source basis: README.md, CHANGELOG.md, M8-NAVYRIX-INTELLIGENCE.md, M9-100-MARITIME-PACKS.md, PHASE4-MARITIME-INTELLIGENCE.md and ORIGINALITY.md.
- Parsed the recursive main-branch Git tree and counted 123 topic Markdown files plus the knowledge README.
- Updated index.html using the existing blob SHA; GitHub returned commit SHA for the update.
- Added favicon.svg and documentation files through GitHub contents API.
- Browser rendering, accessibility audit, HTML validation and deployed-site checks: UNVERIFIED.

## Risks / next steps

- Repository source and feature state can change; re-check claims before every public launch.
- Some features may be under development or not available in every distributed build. Do not imply release availability without checking Play Console.
- Verify public site deployment and mobile rendering. Preserve app-ads.txt at the domain root.
- Cost: ₹0.
