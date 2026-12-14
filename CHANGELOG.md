# Changelog

All notable changes to this skill. Format follows [Keep a Changelog](https://keepachangelog.com), versions follow [semver](https://semver.org).

## [1.0.1] - 2026-12-14

### Changed
- `SKILL.md`: fixed the micro-animations intro, which read as the opposite of what was meant. It now says to prefer original, domain-specific motion over effects copied from other sites.
- `SKILL.md`: removed wording addressed to a single user ("they have pushed back", "things this user rejected") and stated those points as general rules.
- `references/lessons.md`: rewritten as a general list of common mistakes to check before finishing; every check is kept.
- README: version, tag example and file descriptions updated.
- Removed `push-to-github.bat` from the repository: it was a maintainer tool, not something users of the skill need.

## [1.0.0] - 2026-10-20

First public release.

### Added
- Core rule: reproduce the provided design exactly; fill gaps only where something is missing and report every addition.
- Cursor choreography: move, hover, press, result; in-window cursor clamped to the visible area; scenes hand over after the slowest story; slide-out-left / enter-from-right scene change.
- Page micro-animations: reveal on scroll, count-up on view, sliding indicators, multi-state cross-fade with step chips; reduced-motion support.
- `scripts/figma_to_html.mjs`: converts Figma responses into scoped static HTML and CSS.
- `assets/`: story runner, cursor and scene-swap styles, scaled screen copy, count-up and cross-fade components.
- `references/`: scene engine, Figma conversion notes, browser verification notes, list of past mistakes.
- `evals/evals.json`: sample requests (not yet run through a formal benchmark).
