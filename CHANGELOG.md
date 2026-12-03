# Changelog

All notable changes to this website. Newest first.
Versions follow `vMAJOR.MINOR.PATCH` (see docs/deployment.md).

## [1.3.2] - 2026-12-03
### Added
- GoLocal Wheels teaser links to golocalwheels.com.
- Sharp 512px app icon (`icon-512.png`) and an app manifest (`site.webmanifest`), so the icon is clear when the site is added to the Dock or a phone home screen.

### Changed
- Site icon is sharper and slightly zoomed out.

## [1.3.1] - 2026-11-26
### Changed
- Site icon is now my photo (maroon shirt), as real image files (`favicon.ico`, `favicon-48.png`, `icon-192.png`, `apple-touch-icon.png`) that Google can read. Google showed a plain globe before.
- Added `og:site_name` and a site name in the structured data, so Google shows "Jean Kevin D" instead of "Vercel" above the result.

## [1.3.0] - 2026-11-26
### Added
- My profile photo (`me.jpg`, the one already on the page) is marked as my photo in the structured data and listed in the sitemap, so Google can show it for searches of my name. Nothing visible changes.

## [1.2.1] - 2026-11-25
### Added
- Google Search Console verification file. Do not delete it, or Search Console stops working.

## [1.2.0] - 2026-11-25
### Added
- Search engine basics: `sitemap.xml`, `robots.txt`, and structured data that tells Google who the site belongs to (with links to GitHub and LinkedIn) and marks the case studies as articles.
- Tests for the sitemap, robots.txt, canonical links and structured data.

## [1.1.0] - 2026-11-25
### Added
- Case study page for Brainy Blooms Student Assessment, linked from its project card.
- The live-site check now also opens the new case study page.

## [1.0.0] - 2026-11-22
### Added
- Project standard setup: CI on every pull request (lint, secrets check, build check, tests).
- Automatic live-site check after every merge to main (waits for Vercel, then opens the site).
- Tests for projects, certificates, skills, images and links.
- `.gitignore` that blocks `.env` files, `.env.example`, `.vscode` settings.
- README, this CHANGELOG, and docs (requirements, architecture, deployment).

### Already live before this version
- BLOCK CITY design with the 3D block background, night mode and certificate viewer.
- Projects: Teambull Fuel House, Brainy Blooms Work Tracker (with case study), Brainy Blooms Student Assessment, ProAuth IQ.
- "Next project" teaser (GoLocal Wheels).
- 10 certificates, resume download, contact links.
