# Changelog

Keep a Changelog format. Semantic Versioning.

## [Unreleased]

### Added

- CONTRIBUTING.md
- SECURITY.md
- CHANGELOG.md
- FEATURES.md
- VERDICT.md
- UI-WIREFRAME.md

## [1.0.0] - 2025-01-20

### Added

- Single-file index.html studio (~14 KB gzipped)
- Splash screen with two inputs (SVG paste, PNG drop)
- Editor with SVG canvas, 8 resize handles, rotate handle
- 60-step undo/redo
- Property panel with 7 collapsible sections
- Font picker with 10 language flags and search
- Layer panel with reverse z-order
- PNG export with embedded tEXt chunks
- SVG export with metadata element
- Lossless PNG to scene round-trip
- localStorage persistence with cross-tab sync
- 18-measure security layer
- Splash logo animation (first visit only)
- Responsive layout down to 560px

### Security

- Strict mode and IIFE isolation
- Content-Security-Policy meta tag
- X-Content-Type-Options, X-Frame-Options, Referrer-Policy, Permissions-Policy
- SVG sanitiser
- href whitelist
- No eval, no new Function
- Clipboard payload whitelist
- Blob-URL-only downloads
- User-gesture gate on exports
- Frame-busting check
- PNG chunk name validation
- Namespaced sve.v1.* storage keys
- try/catch around every JSON.parse
- Quota-safe storage writes
- Copyright embedded in every export

## [Unreleased] Planned

### v1.1

- Node CLI (--edit, --export, --inspect, --to-url)
- Export overlay with format, scale, metadata options
- Settings overlay
- Cross-device P2P chat
- QR code in Share overlay

### v1.2

- Multi-select, alignment guides, copy/paste
- Group/ungroup, text on path
- Help overlay, onboarding tour
- Theme toggle (dark/light)

### v1.3

- SVG filter effects panel
- Gradient editor
- Pattern fill
- Masking with clip paths

### v1.4

- VSCode extension
- Figma plugin
- GitHub Actions template
- Obsidian plugin

### v2.0

- Multi-page documents
- Sandboxed plugin API
- WASM SVG optimiser
- Opt-in CRDT collaboration
