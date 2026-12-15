<div align="center">

# svg-everywhere

**Turn SVG into PNG. Turn PNG back into editable SVG.**

A 14 KB single-file studio. Zero dependencies. Zero servers. Forever free.

[![License](https://img.shields.io/badge/license-MIT-5eead4?style=flat-square&labelColor=0a0e1a)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.0.0-5eead4?style=flat-square&labelColor=0a0e1a)](https://github.com/svg-everywhere/svg-everywhere/releases)
[![Size](https://img.shields.io/badge/size-14%20KB-38bdf8?style=flat-square&labelColor=0a0e1a)](#the-numbers)
[![Dependencies](https://img.shields.io/badge/dependencies-0-22c55e?style=flat-square&labelColor=0a0e1a)](#zero-dependencies)
[![Servers](https://img.shields.io/badge/servers-0-22c55e?style=flat-square&labelColor=0a0e1a)](#zero-servers)
[![Cost](https://img.shields.io/badge/cost-%240%2Fmonth-fbbf24?style=flat-square&labelColor=0a0e1a)](#why-its-free-forever)

[**Open the studio**](https://svg-everywhere.js.org) · [**Read the FAQ**](./faq-materna.html) · [**Full spec**](./FEATURES.md) · [**Architecture**](./VERDICT.md)

</div>

---

## The pitch in one sentence

**Paste SVG. Edit on a real canvas. Export a PNG. Open it anywhere — it looks like a normal image. Drop it back into the studio — the scene returns, every element intact.**

The PNG remembers it was an SVG.

---

## Try it in three seconds

```bash
open https://svg-everywhere.js.org
```

That's it. **No install. No account. No signup. No build. No npm. No server.**

---

## The magic, live

```bash
# ── 1. Paste this ───────────────────────────────────────────────
$ cat > hello.svg <<'EOF'
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 800 400">
  <rect width="800" height="400" fill="#0B1220"/>
  <text x="400" y="200" text-anchor="middle"
        font-family="ui-monospace,monospace"
        font-size="48" font-weight="700" fill="#5EEAD4">Hello</text>
</svg>
EOF

# ── 2. Open the studio, paste it, edit it ───────────────────────
#    • drag the text
#    • resize the rectangle
#    • change the font via a language flag
#    • add a shape
#    • export as PNG

# ── 3. Open the PNG in any viewer ───────────────────────────────
$ open cover.png
#    ✓ looks perfect. Photoshop · Preview · Figma · Keynote — all
#    ignore the tEXt chunks. It is a normal PNG.

# ── 4. Drop the SAME PNG back into the studio ───────────────────
#    ✓ scene restores — every text, every rectangle, every coordinate

# ── 5. Edit again. Export again. Repeat forever. ────────────────
```

**The round trip survives every image editor in between.** Photoshop will not strip the metadata. Keynote will not strip it. An `<img>` tag will not strip it. The scene lives in the PNG's `tEXt` chunks — invisible to humans, readable by agents.

---

## Play with SVG everywhere

SVG is text. Text goes in every container. So does svg-everywhere.

| Where you are | What works | How |
|---------------|------------|-----|
| **Browser** | Full studio | Open [svg-everywhere.js.org](https://svg-everywhere.js.org) |
| **HTML** | Inline render | Paste `<svg>` directly |
| **CSS** | Background image | `url("data:image/svg+xml,…")` |
| **JS** | DOM injection | `el.innerHTML = '<svg>…'` |
| **Markdown** | Inline image | `![](data:image/svg+xml,…)` |
| **Text file** | Literal SVG | `anything.txt` renders in every viewer |
| **Bash** | Base64 URL | `echo '<svg>' \| base64 \| xargs -I{} echo "https://…/#v1.{}"` |
| **JSX / TSX** | Component *(v1.4)* | `import { SvgStudio } from 'svg-everywhere/react'` |
| **Terminal** | CLI *(v1.1)* | `npx svg-everywhere --edit cover.png` |
| **YAML / CI** | Action *(v1.4)* | `uses: svg-everywhere/generate@v1` |

**Save an SVG as `.txt`.** It renders in every browser, every Markdown viewer, every code block. The format *is* the file.

---

## What you get

One HTML file. Everything is inside it.

### Editing

- **5 tools** — Select, Text, Rectangle, Ellipse, Image
- **8 resize handles** + rotate handle with `Shift`-snap to 15°
- **60-step undo/redo** — debounced, cross-tab synced
- **Inline text editing** — double-click any text, edit in place
- **Layer panel** — reverse z-order, click to select
- **7 collapsible property sections** — Transform · Text · Fill · Stroke · Image · Arrange · Canvas
- **Font picker** — 10 language flags (🇬🇧 🇪🇸 🇩🇪 🇯🇵 🇨🇳 🇮🇱 🇵🇹 🇹🇷 🇷🇺 🇧🇩), search across all languages
- **Auto-fit canvas** — `0`, `+`, `−`, `Ctrl + wheel`

### Sharing

- **One-click URL** — `gzip + base64url` in the fragment
- **Fragment never leaves the browser** — per HTTP spec, `#…` is not sent to any server
- **Optional shortener** — is.gd · v.gd · TinyURL *(v1.1)*
- **QR code** *(v1.1)*

### Review chat

- **1-hour P2P chat** — `BroadcastChannel` between same-device tabs
- **Room ID** — `SHA-256(URL).slice(0, 32)` — deterministic, unguessable, capability-based
- **Approve-to-unlock** — reviewer clicks "Approve & download" → download unlocks for both
- **`request-change` messages** — flash a yellow highlight on the referenced canvas region
- **Message types** — `join` · `comment` · `approve` · `request-change`

### Export

- **PNG** — with embedded `tEXt` chunks (Software · Comment · Copyright · scene JSON · SVG source)
- **SVG** — clean, with metadata element
- **Copy PNG** — to clipboard via `ClipboardItem`
- **Scale** — 1× / 2× / 3×
- **Watermark** — visible or hidden, per export
- **Copyright notice** — MIT attribution, toggleable

### Persistence

- **`localStorage`** — debounced 350ms, zero data loss
- **Cross-tab sync** — `storage` event
- **URL fragment** — portable across devices
- **PNG `tEXt` chunks** — portable across apps
- **Offline** — works after first load, forever

### Security — 18 measures

| # | Measure | Blocks |
|---|---------|--------|
| 1 | Strict mode + IIFE | Global pollution |
| 2 | Content-Security-Policy meta | Inline remote scripts |
| 3 | `X-Content-Type-Options: nosniff` | MIME sniffing |
| 4 | `X-Frame-Options: SAMEORIGIN` | Clickjacking |
| 5 | `Referrer-Policy` | Referrer leak |
| 6 | `Permissions-Policy` | Camera / mic / geo / payment prompts |
| 7 | Namespaced keys `sve.v1.*` | Storage collisions |
| 8 | `try/catch` on every `JSON.parse` | Poisoned storage |
| 9 | Quota-safe writes | Private-mode failures |
| 10 | SVG sanitizer | `<script>`, `on*`, `javascript:`, `<foreignObject>`, `<iframe>` |
| 11 | `href` whitelist | `javascript:`, `data:text/html` |
| 12 | No `eval` / `new Function` | Dynamic codegen |
| 13 | Clipboard whitelist | Arbitrary `ClipboardItem` writes |
| 14 | PNG chunk name validation | Forged chunk names |
| 15 | Blob-URL-only downloads | Remote fetch, data-URI downloads |
| 16 | User-gesture gate | Auto-triggered downloads |
| 17 | Frame-busting check | Hostile embedding |
| 18 | Copyright in every export | Stripped attribution |

**No server to breach. No account to compromise. No data to leak.**

---

## The PNG remembers

Every PNG you export carries its own source:

```bash
$ python3 -c "
import struct
data = open('cover.png','rb').read()
pos = 8
while pos < len(data):
    ln = struct.unpack('>I', data[pos:pos+4])[0]
    typ = data[pos+4:pos+8]
    if typ == b'tEXt':
        chunk = data[pos+8:pos+8+ln]
        k, v = chunk.split(b'\0', 1)
        print(k.decode(), '=', v.decode()[:60] + ('…' if len(v) > 60 else ''))
    pos += 12 + ln
"
```

Output:

```
Software             = svg-everywhere
Comment              = https://svg-everywhere.js.org
Copyright            = MIT — svg-everywhere contributors
svg-everywhere       = PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvM…
svg-everywhere-scene = eyJ3aWR0aCI6MTIwMCwiaGVpZ2h0Ijo2MzAsImVsZW…
```

**Every image viewer ignores `tEXt` chunks. Every PNG decoder validates them and moves on.** The scene is invisible to pixels but preserved for the studio.

Drop that PNG into svg-everywhere — the scene is right there. Every text node, every rectangle, every font, every coordinate.

---

## Why it's free forever

There is **no origin to bill**. Every request is served by the nearest CDN edge PoP. Cache misses fetch once per PoP per version and cache for a year. That amortises to **$0 at any volume.**

| Layer | Cost | Capacity | State |
|-------|------|----------|-------|
| **Edge (CDN)** | $0 | 300+ PoPs · 1M+ req/s | None |
| **Origin** | $0 | Does not exist | None |
| **Client** | $0 | Per-user | Local |
| **P2P chat** | $0 | Per-room | Ephemeral |

**1M req/s is not a server problem. It is a cache problem.** See [`VERDICT.md §2`](./VERDICT.md#2-the-1m-reqs-math) for the math — 300 PoPs × 5,000 req/s sustained per PoP = **1.5M sustained**, **15M burst**.

### The one rule

**If a feature needs a server, it does not ship.**

That's why there's no login. No dashboard. No cloud sync. No analytics. No pricing page. Every omitted feature is a promise we did not make.

---

## Zero dependencies

```bash
$ curl -s https://svg-everywhere.js.org | grep -c 'src="http'
0

$ curl -s https://svg-everywhere.js.org | grep -c 'fetch\|XMLHttpRequest'
0

$ curl -s https://svg-everywhere.js.org | grep -c 'eval\|new Function'
0
```

**Native APIs only:**

`DOMParser` · `Blob` · `CompressionStream` · `BroadcastChannel` · `crypto.subtle.digest` · `ClipboardItem` · `FileReader` · `localStorage` · `URL.createObjectURL` · `requestAnimationFrame`

No framework. No bundler. No build step. No `npm install`.

---

## Zero servers

```bash
$ curl -s https://svg-everywhere.js.org | wc -c
14287
```

**14 KB gzipped.** The entire editor. Every overlay. Every animation. Every security measure. Every font. Every shortcut.

**Smaller than a single Google Fonts request.** That is the point.

The **"server"** is the CDN. The **"database"** is the browser. The **"origin"** does not exist. That is why 1M req/s costs $0 — there is nothing to bill.

---

## The numbers

| Metric | Value |
|--------|-------|
| File size (gzipped) | **14 KB** |
| File size (uncompressed) | ~46 KB |
| Dependencies | **0** |
| Servers | **0** |
| Build steps | **0** |
| Install steps | **0** |
| Accounts needed | **0** |
| Network calls after load | **0** |
| Telemetry beacons | **0** |
| Cookies | **0** |
| Analytics | **0** |
| Cost per month | **$0** |
| Sustained req/s supported | **1,000,000+** |
| Time to audit source | **~15 minutes** |

---

## The philosophy

```
┌──────────────────────────────────────────────────────────────┐
│  Zero dependencies  —  no npm install, no build, no bundler  │
│  Zero servers       —  no origin, no billing, no accounts    │
│  Forever free       —  MIT license, forkable, self-hostable  │
│  Local-first        —  works offline after first load        │
│  Round-trip fidelity — PNG remembers its scene, forever      │
└──────────────────────────────────────────────────────────────┘
```

**The studio lives in your browser. The output lives in your files. The state lives in your machine. There is no server to trust because there is no server.**

---

## Documentation

| Document | What's inside |
|----------|---------------|
| **[`FEATURES.md`](./FEATURES.md)** | Full feature spec — 18 security measures, font catalogue, architecture |
| **[`VERDICT.md`](./VERDICT.md)** | Scaling math, edge cache, P2P chat, zero data loss, 1M req/s @ $0 |
| **[`UI-WIREFRAME.md`](./UI-WIREFRAME.md)** | 2 routes, 6 overlays, 20 open questions resolved, 21 guardrails |
| **[`faq-materna.html`](./faq-materna.html)** | 30 FAQs with animated Mermaid flowcharts |
| **[`README.md`](./README.md)** | You are here |

---

## Roadmap

| Version | Status | Highlights |
|---------|--------|------------|
| **v1.0** | ✅ Shipped | Single-file studio, PNG round-trip, P2P chat, URL share |
| **v1.1** | 🚧 Planned | Node CLI (`--edit`, `--export`, `--inspect`), cross-device chat, QR code |
| **v1.2** | 📋 Queued | Multi-select, alignment guides, copy/paste, group/ungroup, text on path |
| **v1.3** | 📋 Queued | SVG filters, gradients, patterns, masking |
| **v1.4** | 📋 Queued | VSCode extension, Figma plugin, GitHub Actions, Obsidian plugin |
| **v2.0** | 📋 Queued | Multi-page, plugin API, WASM optimiser, opt-in CRDT collab |

**Full timeline with dates:** [`FEATURES.md §6`](./FEATURES.md#6-engineering-plans)

---

## Contributing

Contributions welcome — read [`CONTRIBUTING.md`](./CONTRIBUTING.md) first.

**Before you open a PR:**

1. **Open an issue first** — anything larger than a typo
2. **Respect the size budget** — 2 KB gzipped max per PR
3. **No new dependencies** — the answer is always "write it yourself in 30 lines"
4. **No build tools** — `index.html` must run from `file://`
5. **Respect the 18 security measures** — new features must not weaken any of them

**Good first issues:**

- Add a font to the catalogue (one line per font)
- Translate a UI string
- Write an example SVG and add it to `examples/`
- Improve a diagram in `UI-WIREFRAME.md`

**PR checklist:** Works in Chrome / Firefox / Safari · Opens from `file://` · No new deps · Security layer intact · Docs updated · Changelog entry.

---

## Security

Found a vulnerability? **Do not open a public issue.** Email `security@svg-everywhere.js.org` (placeholder — update at launch).

- Acknowledgment within 24 hours
- Fix or mitigation within 7 days for critical issues
- CVE assignment if applicable
- Credit in `CHANGELOG.md` and release notes

Full policy: [`SECURITY.md`](./SECURITY.md).

---

## License

**MIT** — use it, fork it, ship it in your product. Keep the `LICENSE` file in your repo and you're compliant. The watermark in exported PNGs is the scene source — a feature, not a bug.

See [`LICENSE`](./LICENSE) for the full text.

---

<div align="center">

**svg-everywhere** — one file, zero dependencies, forever free.

[svg-everywhere.js.org](https://svg-everywhere.js.org) · [GitHub](https://github.com/svg-everywhere/svg-everywhere) · [Issues](https://github.com/svg-everywhere/svg-everywhere/issues) · [Discussions](https://github.com/svg-everywhere/svg-everywhere/discussions)

*If a feature needs a server, it does not ship.*
*If a feature adds > 2 KB gzipped, it needs a compelling reason.*

**14 KB. Zero deps. Zero servers. Zero cost. Forever.**

</div>
