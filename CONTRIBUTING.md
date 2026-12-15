# Contributing to svg-everywhere

Thanks for wanting to help.

## Ground rules

1. No new dependencies
2. No build tools - index.html must run from file://
3. Respect the 18 security measures
4. Max 2 KB gzipped per PR
5. Open an issue first for anything larger than a typo

## Commit messages

Use Conventional Commits: feat, fix, docs, style, refactor, perf, chore.

Example:
  docs: add CONTRIBUTING.md
  fix: prevent crash on missing tEXt chunk

## PR checklist

- [ ] Works in Chrome, Firefox, Safari
- [ ] Opens from file://
- [ ] No new dependencies
- [ ] Security layer intact
- [ ] Docs updated
- [ ] Changelog entry added

## Code style

- Vanilla JS only
- IIFE wrapper
- const by default, let if reassigned, never var
- Comments explain "why", not "what"
- Native details element for collapsible UI

## Good first issues

- Add a font to the catalogue
- Translate a UI string
- Add an example SVG
- Improve a diagram
