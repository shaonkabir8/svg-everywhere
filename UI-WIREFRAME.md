# svg-everywhere — UI Design Wireframe Plan (v0.1)

> **Status:** Planning document only. No code in this file. For review before implementation.
> **Scope:** SPA (`index.html`) — the Splash + Editor studio. FAQ page is a separate static file, already designed.
> **Companion docs:** `FEATURES.md`, `VERDICT.md`, `README.md`, `faq.html`

---

## 0. The Answer — How many pages?

# **2 pages.**

Not 5. Not 8. Not 12. **Two.**

| Page | Route | Purpose | Must exist? |
|------|-------|---------|-------------|
| **Splash** | `/` | The entry point. Two inputs. Demo. Terminal hint. | ✅ Yes |
| **Editor** | `/#v1.<b64>` | The workspace. Canvas + tools + layers + export. | ✅ Yes |

Everything else is an **overlay** — a surface that appears *on top of* the Editor, not a separate page. Overlays do not change the URL family; they append a suffix.

| Overlay | Trigger | Purpose | Route suffix |
|---------|---------|---------|--------------|
| Share | "Share" button | Generate & copy URL, QR, shorten | `&share` |
| Chat | "Chat" button | 1-hour P2P review with approvers | `&chat` |
| Export | "Download" button | Format, scale, metadata options | `&export` |
| Settings | Gear icon | Theme, storage, offline, about | `&settings` |
| Help | "?" icon | Shortcuts, about, link to FAQ | `&help` |
| Onboarding | First Editor visit | 3-step tooltip tour | *(memory only)* |

Plus **passive UI** that isn't a page or an overlay:

| Passive UI | When it appears |
|-----------|-----------------|
| Offline banner | Network lost |
| Export-failed banner | `canvas.toBlob` failed |
| Storage-full banner | Quota exceeded on all tiers |
| Invalid-input toast | Malformed SVG pasted |

**Total: 2 pages + 6 overlays + 4 passive banners.**

### Why not more?

| If you added a 3rd page… | Why it would break the philosophy |
|--------------------------|-----------------------------------|
| Landing page | The README *is* the landing. A second page is a maintenance burden. |
| Login page | There are no accounts. There is nothing to log in to. |
| Dashboard | There are no projects. The URL *is* the project. |
| Gallery | There is no server to host images. |
| Settings route | Settings is a preference, not a destination. Overlay is right. |
| Changelog page | GitHub Releases already does this. |
| Docs site | GitHub README + FEATURES.md already does this. |
| Pricing page | There is no pricing. Adding one contradicts "forever free." |

**Every extra page is a promise to maintain it. Two pages is the minimum that does the job.**

### What counts as a "page" outside the SPA?

| File | Type | Purpose |
|------|------|---------|
| `index.html` | Web page (SPA) | The studio — contains **2 routes** |
| `faq.html` | Web page (static) | The FAQ with Mermaid diagrams — **already built** |
| `README.md` | Markdown | GitHub landing |
| `FEATURES.md` | Markdown | Complete feature spec |
| `VERDICT.md` | Markdown | Architecture & scaling proof |

**Total "web pages" in the whole project: 2** (the SPA + the FAQ).

The FAQ is NOT a route of the SPA — it is a separate HTML file served by the same CDN. It has its own dependencies (Mermaid for diagrams), its own load profile, and it should stay separate.

---

## 1. URL Grammar & Information Architecture

### 1.1 URL Grammar

```
/                              → Splash (empty state, first load)
/#v1.<b64>                     → Editor, scene from fragment
/#v1.<b64>&share               → Editor + Share dialog open
/#v1.<b64>&chat                → Editor + Chat drawer open
/#v1.<b64>&export              → Editor + Export dialog open
/#v1.<b64>&settings            → Editor + Settings drawer open
/#v1.<b64>&help                → Editor + Help modal open
/#v1.<b64>&chat&share          → Editor + both open (combinable)
```

**`<b64>`** = `gzip(sceneJSON)` → `base64url`. Fragment-only — per HTTP spec, the fragment is **never sent to any server**. That is the entire security model for sharing.

**Version prefix** (`v1.`) enables future URL format evolution without breaking old links. See FAQ #23.

### 1.2 Information Architecture

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#5eead4','primaryTextColor':'#0a0e1a','primaryBorderColor':'#5eead4','lineColor':'#5eead4','secondaryColor':'#111827','tertiaryColor':'#0f172a','fontFamily':'ui-monospace,monospace','fontSize':'13px'}}}%%
flowchart TB
    subgraph Project["Project — 5 files"]
        direction LR
        F1["index.html<br/>SPA · 2 routes"]
        F2["faq.html<br/>static · Mermaid"]
        F3["README.md<br/>GitHub"]
        F4["FEATURES.md<br/>GitHub"]
        F5["VERDICT.md<br/>GitHub"]
    end

    subgraph SPA["index.html — 2 routes"]
        direction TB
        R1["Route 1<br/>/ — Splash"]
        R2["Route 2<br/>/#v1.b64 — Editor"]

        R1 -->|paste SVG<br/>drop PNG<br/>demo click| R2
        R2 -->|"New" button| R1

        subgraph Overlays["Overlays on Editor — no route change"]
            direction LR
            O1["Share<br/>#&share"]
            O2["Chat<br/>#&chat"]
            O3["Export<br/>#&export"]
            O4["Settings<br/>#&settings"]
            O5["Help<br/>#&help"]
        end

        R2 --> O1
        R2 --> O2
        R2 --> O3
        R2 --> O4
        R2 --> O5
    end

    F1 -.contains.- SPA
    F2 -.renders.- FAQ["FAQ — 30 questions<br/>with animated flowcharts"]

    classDef page fill:#0f172a,stroke:#5eead4,color:#5eead4
    classDef overlay fill:#111827,stroke:#38bdf8,color:#38bdf8
    classDef file fill:#111827,stroke:#94a3b8,color:#e2e8f0
    class R1,R2 page
    class O1,O2,O3,O4,O5 overlay
    class F1,F2,F3,F4,F5,FAQ file
```

### 1.3 Wireframe Legend

```
┌─ ┐      Box (border, zone)
[Text]    Button / interactive element
[____]    Text input
( ) (•)   Radio (unselected / selected)
[ ] [✓]   Checkbox (unchecked / checked)
▸ ▾       Collapsed / expanded section
•••       Continuation
← → ↑ ↓   Navigation
── label ──   Zone divider
$ text    Terminal command
```

---

## 2. Page 1 — Splash

### 2.1 Desktop wireframe (≥900px wide)

```
┌────────────────────────────────────────────────────────────────────────────┐
│  <svg-everywhere>   [zero dependency] [svg⇄png] [any file]                 │
│                                                    svg-everywhere.js.org   │
├────────────────────────────────────────────────────────────────────────────┤
│                                                                            │
│    Turn SVG into pixels.                                                   │
│    Turn pixels back into SVG.                                              │
│                                                                            │
│    A single-file, zero-dependency studio. Paste SVG, edit every            │
│    element on a real canvas, and export a PNG that still carries           │
│    its source — invisible to humans, readable by agents.                   │
│                                                                            │
│    ┌──────────────────────────────┐  ┌──────────────────────────────┐      │
│    │ 1 · WRITE / PASTE SVG        │  │ 2 · OPEN A GENERATED PNG     │      │
│    │                              │  │                              │      │
│    │ ┌──────────────────────────┐ │  │ ┌──────────────────────────┐ │      │
│    │ │                          │ │  │ │                          │ │      │
│    │ │ <svg>...</svg>           │ │  │ │  ┌───┐                   │ │      │
│    │ │                          │ │  │ │  │ + │  Drop a PNG here  │ │      │
│    │ │                          │ │  │ │  └───┘  or click to browse│ │      │
│    │ │                          │ │  │ │  embedded SVG restored    │ │      │
│    │ └──────────────────────────┘ │  │ └──────────────────────────┘ │      │
│    │                              │  │                              │      │
│    │   [ Generate PNG → ]         │  │   [ Load the demo cover ]    │      │
│    └──────────────────────────────┘  └──────────────────────────────┘      │
│                                                                            │
│    $ npx svg-everywhere --edit cover.png                                   │
│      — opens this studio with your file, live                              │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Mobile wireframe (<820px wide)

```
┌────────────────────────────┐
│ <svg-everywhere>           │
│ [zero dependency] [svg⇄png]│
├────────────────────────────┤
│                            │
│ Turn SVG into pixels.      │
│ Turn pixels back into SVG. │
│                            │
│ A single-file, zero-       │
│ dependency studio...       │
│                            │
│ ┌────────────────────────┐ │
│ │ 1 · WRITE / PASTE SVG  │ │
│ │ ┌────────────────────┐ │ │
│ │ │ <svg>...</svg>     │ │ │
│ │ └────────────────────┘ │ │
│ │ [ Generate PNG → ]     │ │
│ └────────────────────────┘ │
│                            │
│ ┌────────────────────────┐ │
│ │ 2 · OPEN A PNG         │ │
│ │ [drop zone]            │ │
│ │ [ Load the demo cover ]│ │
│ └────────────────────────┘ │
│                            │
│ $ npx svg-everywhere       │
│   --edit cover.png         │
└────────────────────────────┘
```

### 2.3 Splash element specification

| Zone | Element | Behaviour | Notes |
|------|---------|-----------|-------|
| Header | `<svg-everywhere>` brand | Static | Mono, teal `<>` brackets |
| Header | 3 pills | Static | `zero dependency`, `svg ⇄ png`, `any file` |
| Header | `svg-everywhere.js.org` | External link | Opens new tab |
| Hero | H1 | Static | Two lines, second line has `<em>` teal accent |
| Hero | Lede | Static | 660px max-width, muted |
| Card 1 | Textarea | Accepts paste, drop | `aria-label="SVG markup"` |
| Card 1 | `[Generate PNG →]` | On click → parses SVG → routes to Editor | Disabled when empty |
| Card 2 | Drop zone | Drag → drop → picks PNG | Accepts `.png` only |
| Card 2 | Drop zone | Click → opens file picker | Same behaviour |
| Card 2 | `[Load the demo cover]` | Loads hardcoded demo scene | One click → Editor |
| Terminal | `$ npx ...` | Static, styled as code | Hint about CLI |

### 2.4 Splash states

| State | Trigger | Visual change |
|-------|---------|---------------|
| **First-visit** | `localStorage.sve.v1.splash-seen` not set | Full-screen logo animation plays 3s, then fades |
| **Empty** | Normal state | Both cards visible, Generate button disabled |
| **Pasted content** | Textarea has non-empty content | Generate button enabled |
| **Invalid SVG** | Click Generate with malformed markup | Inline error toast, editor does NOT open |
| **Drag hover** | File dragged over drop zone | Border turns accent, scales 1.01 |
| **Loading PNG** | PNG dropped, parsing tEXt | Spinner in drop zone (200–800ms) |

### 2.5 Splash — accessibility

- Skip link: `Skip to paste area` (hidden until focus)
- Textarea labeled via `aria-label` (no visible `<label>` needed)
- Drop zone has `role="button"` + `aria-label`
- Terminal command is `<code>` in a `<pre>`, copyable
- Focus order: textarea → Generate → Drop zone → Demo → Terminal

### 2.6 Splash — what's deliberately missing

- No "Sign in" — no accounts
- No "Pricing" — no pricing
- No "Features" — that's `FEATURES.md`
- No "Docs" — that's the README
- No "Changelog" — that's GitHub Releases

**Every omitted link is a promise we did not make.**

---

## 3. Page 2 — Editor

### 3.1 Editor desktop wireframe — default state (no selection)

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ <sve> [zero-dep] [svg⇄png] [any file]                     svg-everywhere.js.org│
├──────────────────────────────────────────────────────────────────────────────┤
│ ↖ T ▭ ◯ ▣ │ ⤢ − 100% + │ ↶ ↷ │ ◧ ◨ │  Share  Chat  │ [PNG] [SVG] [Copy] │ ← │
├──────────────┬────────────────────────────────────────────┬──────────────────┤
│ ▾ TRANSFORM  │                                            │ LAYERS           │
│  X ___ Y ___ │                                            │ ┌──────────────┐ │
│  W ___ H ___ │                                            │ │▣ cover.png   │ │
│  rot __ op __│                                            │ │T Hello       │ │
│              │                    ┌────────────────┐      │ │▭ rect        │ │
│ ▸ TEXT       │                    │                │      │ │◯ ellipse     │ │
│              │                    │    CANVAS      │      │ │T more text   │ │
│ ▸ FILL       │                    │                │      │ └──────────────┘ │
│              │                    │   (SVG scene)  │      │                  │
│ ▸ STROKE     │                    │                │      │                  │
│              │                    │                │      │                  │
│ ▸ IMAGE      │                    │                │      │                  │
│              │                    │                │      │                  │
│ ▸ ARRANGE    │                    └────────────────┘      │                  │
│              │                                            │                  │
│ ── CANVAS ── │                                            │                  │
│  W ___ H ___ │                                            │                  │
│  bg [color]  │                                            │                  │
└──────────────┴────────────────────────────────────────────┴──────────────────┘
┌──────────────────────────────────────────────────────────────────────────────┐
│  [toast: "PNG downloaded — watermark embedded"]                       [×]    │
└──────────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Editor desktop wireframe — element selected (text)

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ ↖ T ▭ ◯ ▣ │ ⤢ − 100% + │ ↶ ↷ │ ◧ ◨ │  Share  Chat  │ [PNG] [SVG] [Copy] │ ← │
├──────────────┬────────────────────────────────────────────┬──────────────────┤
│ ▾ TRANSFORM  │                                            │ LAYERS           │
│  X 600 Y 146 │                                            │ ┌──────────────┐ │
│  W 480 H 60  │                                            │ │▣ cover.png   │ │
│  rot 0 op 1.0│                                            │ │T Hello       │ │◀sel│
│              │                    ┌────────────────┐      │ │▭ rect        │ │ │
│ ▾ TEXT       │                    │                │      │ └──────────────┘ │
│ ┌──────────┐ │        ┌────────────────────┐        │      │                  │
│ │Versions  │ │        │  ┌────────────────┐│        │      │                  │
│ │are meta- │ │        │  │Versions are   ║│        │      │                  │
│ │data.     │ │        │  │metadata.      ║│        │      │                  │
│ └──────────┘ │        │  └────────────────┘│        │      │                  │
│ 🇬🇧🇪🇸🇩🇪🇯🇵🇨🇳🇮🇱  │        │  ┌─┬─┬─┬─┬─┬─┬─┬─┐│        │      │                  │
│ size 48 wt 700│       │  │ │ │ │ │ │ │ │ ││        │      │                  │
│ lh 1.2 ls 0  │        │  └─┴─┴─┴─┴─┴─┴─┴─┘│        │      │                  │
│              │        │        ⟳ rot handle │        │      │                  │
│ ▾ FILL       │        └────────────────────┘        │      │                  │
│ [color] #64748B│      │                            │      │                  │
│              │        │    CANVAS (still)          │      │                  │
│ ▸ STROKE     │        │                            │      │                  │
│              │        │                            │      │                  │
│ ▸ ARRANGE    │        └────────────────┘            │      │                  │
│ [Front] [Back]│                                       │      │                  │
│ [Up] [Down]  │                                        │      │                  │
│ [Dup] [Del]  │                                        │      │                  │
└──────────────┴────────────────────────────────────────────┴──────────────────┘
```

### 3.3 Editor — empty state (no scene loaded)

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ ↖ T ▭ ◯ ▣ │ ⤢ − 100% + │ ↶ ↷ │ ◧ ◨ │  Share  Chat  │ [PNG] [SVG] [Copy] │ ← │
├──────────────┬────────────────────────────────────────────┬──────────────────┤
│              │                                            │ LAYERS           │
│              │                                            │                  │
│              │         ┌──────────────────────┐           │ Empty canvas.    │
│              │         │                      │           │ Use a tool above  │
│              │         │   Pick a tool above  │           │ to add elements. │
│              │         │   or paste SVG from  │           │                  │
│              │         │   the splash.        │           │                  │
│              │         │                      │           │                  │
│              │         │   [← Back to Splash] │           │                  │
│              │         │                      │           │                  │
│              │         └──────────────────────┘           │                  │
│              │                                            │                  │
└──────────────┴────────────────────────────────────────────┴──────────────────┘
```

### 3.4 Editor — toolbar elements

| Zone | Element | Behaviour | Shortcut |
|------|---------|-----------|----------|
| Tools | `↖` Select | Default tool | `V` |
| Tools | `T` Text | Click canvas → spawn text + inline edit | `T` |
| Tools | `▭` Rect | Click+drag → draw | `R` |
| Tools | `◯` Ellipse | Click+drag → draw | `O` |
| Tools | `▣` Image | Open file picker → place | `I` |
| Zoom | `⤢` Fit | Auto-fit canvas to stage | `0` |
| Zoom | `−` | Zoom out 15% | `-` |
| Zoom | `100%` | Display current zoom | — |
| Zoom | `+` | Zoom in 15% | `+` |
| History | `↶` Undo | Step back 60-step stack | `Ctrl+Z` |
| History | `↷` Redo | Step forward | `Ctrl+Shift+Z` |
| Sidebar | `◧` | Toggle props panel | — |
| Sidebar | `◨` | Toggle layers panel | — |
| Share | `Share` | Open Share overlay | — |
| Share | `Chat` | Open Chat overlay | — |
| Export | `PNG` | Open Export overlay | `Ctrl+S` |
| Export | `SVG` | Direct download SVG | — |
| Export | `Copy` | Copy PNG to clipboard | — |
| Nav | `← New` | Return to Splash | — |

### 3.5 Editor — props panel sections (each is a `<details>`)

| Section | Fields | Appears when |
|---------|--------|--------------|
| **Transform** | X, Y, W, H, Rot, Opacity | Always (element selected) |
| **Text** | Content textarea, Font flags, Search, Family, Size, Weight, Line-height, Letter-spacing | Text element selected |
| **Fill** | Color picker | Rect, ellipse, text |
| **Stroke** | Color, Width, Corner radius (rect only) | Rect, ellipse, text, line |
| **Image** | Info note | Image element |
| **Arrange** | Front/Back/Up/Down, Center-H/V, Duplicate, Delete | Always |
| **Canvas** | W, H, Background | Nothing selected |

### 3.6 Editor — layers panel

| Element | Behaviour |
|---------|-----------|
| Layer row | Click → select element |
| Layer row | Reverse z-order (top of list = front of canvas) |
| Layer row | Icon + label (T / ▭ / ◯ / ╱ / ▣ / ◆) |
| Layer row | Selected row = accent background |
| Empty state | "Empty canvas. Use a tool above to add elements." |

### 3.7 Editor — states

| State | Trigger | Visual change |
|-------|---------|---------------|
| **Empty** | No elements | Empty state card in canvas center |
| **Ready** | Elements present, no selection | Normal canvas, no overlay handles |
| **Selected** | Element clicked | Selection box + 8 handles + rotate handle + props panel populated |
| **Editing text** | Double-click text | Inline `contenteditable` overlay |
| **Dragging** | Pointer down on element | Cursor changes per handle, live update |
| **Zooming** | Ctrl+wheel | Canvas scales, overlay scales inversely |
| **First visit** | Scene loaded for first time | Onboarding tour (3 steps, dismissable) |
| **Offline** | `navigator.onLine === false` | Yellow banner at top of toolbar |
| **Updating** | SW found new version | Blue banner: "Update available — [reload]" |

### 3.8 Editor — responsive breakpoints

| Breakpoint | Layout | Props width | Layers |
|-----------|--------|-------------|--------|
| `≥1000px` | Full 3-column | 296px | 196px visible |
| `760–999px` | 3-column, compressed | 250px | 150px visible |
| `<760px` | Stacked: canvas full-width, props below | Full-width | Hidden (toggled via button) |
| `<560px` | Single column, tool bar wraps | Full-width drawer | Hidden |

---

## 4. Overlay 1 — Share

### 4.1 Wireframe

```
┌──────────────────────────────────────────────────────────┐
│  SHARE                                              [×]  │
│  ──────────────────────────────────────────────────────  │
│                                                          │
│  This URL contains your entire scene.                    │
│  Anyone with it can open and edit.                       │
│                                                          │
│  ┌──────────────────────────────────────────────────┐   │
│  │ https://sve.js.org/#v1.PHN2Zy...                │   │
│  └──────────────────────────────────────────────────┘   │
│  [Copy URL]  [Open in new tab]  [Download .url file]    │
│                                                          │
│  ────────────────────────────────────────────────────   │
│                                                          │
│  Size: 1.4 KB · 100% client-side · never leaves browser │
│                                                          │
│  ────────────────────────────────────────────────────   │
│                                                          │
│  SHORTEN (optional)                                      │
│  [is.gd]  [v.gd]  [TinyURL]                             │
│                                                          │
│  ────────────────────────────────────────────────────   │
│                                                          │
│  SHARE FOR REVIEW                                        │
│  [Start 1-hour chat]  → room ID: a7f3c...9d2e           │
│                                                          │
│  ────────────────────────────────────────────────────   │
│                                                          │
│  QR CODE                                                 │
│  ┌────────┐                                              │
│  │ ▓▓▓▓▓▓ │  Scan with phone to open                     │
│  │ ▓ ▓  ▓ │                                              │
│  │ ▓▓▓▓▓▓ │                                              │
│  └────────┘                                              │
│                                                          │
│                                   [Copy URL]    [Close]  │
└──────────────────────────────────────────────────────────┘
```

### 4.2 Share overlay — element specification

| Element | Behaviour | Notes |
|---------|-----------|-------|
| URL field | Read-only, auto-selected on open | Scrolls to show `#fragment` |
| `[Copy URL]` | `navigator.clipboard.writeText` | Toast: "URL copied" |
| `[Open in new tab]` | `window.open(url, '_blank')` | Tests the link locally |
| `[Download .url file]` | Creates `.url` file (Windows) | Optional convenience |
| Size indicator | Computed from URL length | "1.4 KB · 100% client-side" |
| `[is.gd]` | POST to is.gd API → returns short URL | Optional, free tier |
| `[v.gd]` | POST to v.gd API | Same |
| `[TinyURL]` | POST to tinyurl.com | Same |
| `[Start 1-hour chat]` | Opens Chat overlay, derives room ID | Room ID shown in success state |
| QR code | Rendered inline | Uses a lightweight JS QR library (~3KB) OR SVG path |
| `[Close]` | Closes overlay, URL suffix removed | — |

### 4.3 Share overlay — states

| State | Visual |
|-------|--------|
| **Default** | URL shown, shorten disabled (button greyed) |
| **Copying** | Copy button text → "Copied ✓" for 2s |
| **Shortening** | Shorten button → spinner → result replaces URL field |
| **Shorten failed** | Toast: "Shortener unavailable — use the original URL" |
| **Chat created** | Chat section expands: "Chat room ready. 1 hour timer started. [Copy room link]" |
| **URL too long** | Warning: "URL is 13 KB — some messengers truncate at 8 KB. Consider exporting the PNG instead." |

### 4.4 Share overlay — security notes

- **Fragment never sent to server.** URL as shown is safe to share.
- **Shortener sees the URL** (including fragment) — that is a trade-off. Warn user: "Shorteners see your scene."
- **Room ID = SHA-256(URL).** Anyone with the URL derives the same room ID. Anyone without the URL cannot join.

---

## 5. Overlay 2 — Chat (1-hour P2P Review)

### 5.1 Wireframe — connected state

```
┌──────────────────────────────────────────┐
│  REVIEW · 58:12 remaining        🟢 3  [×]│
│  ──────────────────────────────────────  │
│  Room: a7f3c9d2e4f1...9d2e               │
│  E2E encrypted · 1-hour TTL              │
│  ──────────────────────────────────────  │
│                                          │
│  👤 Alex  12:04                          │
│  ├ Change the headline to "Behavior..."  │
│  └ ┌────────────────────────────────┐    │
│    │ region: (600, 120, 480, 60)   │    │
│    └────────────────────────────────┘    │
│                                          │
│  👤 You   12:05                          │
│  ├ Done ✓                                │
│                                          │
│  👤 Sam   12:06                          │
│  ├ ✓ APPROVED                            │
│  └ [Download unlocked →]                 │
│                                          │
│  ──────────────────────────────────────  │
│  ┌────────────────────────────────────┐  │
│  │ Type a message...                  │  │
│  └────────────────────────────────────┘  │
│  [Approve & download] [Send] [Close]     │
└──────────────────────────────────────────┘
```

### 5.2 Chat — connecting state

```
┌──────────────────────────────────────────┐
│  REVIEW · connecting...          🟡 1  [×]│
│  ──────────────────────────────────────  │
│  Deriving room ID from URL...            │
│  ▓▓▓▓▓▓▓▓▓░░░░░░░░░ 40%                  │
│                                          │
│  Waiting for peers to join...            │
│                                          │
│  Share this URL with your reviewer:      │
│  ┌────────────────────────────────────┐  │
│  │ https://sve.js.org/#v1.PHN2...     │  │
│  └────────────────────────────────────┘  │
│  [Copy URL]                              │
│                                          │
│  ──────────────────────────────────────  │
│  Tip: chat expires 1 hour after first    │
│  message. Approve to unlock download.    │
│                                          │
│  [Cancel]                                │
└──────────────────────────────────────────┘
```

### 5.3 Chat — element specification

| Element | Behaviour | Notes |
|---------|-----------|-------|
| Header timer | Countdown from 1:00:00 | `sessionStorage` + `setInterval` |
| Peer count | Green dot = connected, count = active peers | Real-time via WebRTC |
| Room ID | First 8 chars shown, hover reveals full | Copyable |
| Message list | Auto-scroll to newest | Reverse-render for perf |
| Message types | `comment`, `request-change`, `approve`, `download` | Colored by type |
| Region highlight | On hover, briefly highlights that region on canvas | Ghost overlay |
| `[Download unlocked →]` | Appears after `approve` message | Click → Export overlay |
| Input box | Auto-grow textarea | Enter = send, Shift+Enter = newline |
| `[Approve & download]` | Sends `approve` message, opens Export | Green button when unlocked |
| `[Close]` | Closes drawer, does not end chat | Chat persists in state |

### 5.4 Chat — approval flow

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#5eead4','primaryTextColor':'#0a0e1a','primaryBorderColor':'#5eead4','lineColor':'#5eead4','secondaryColor':'#111827','tertiaryColor':'#0f172a','fontFamily':'ui-monospace,monospace','fontSize':'13px'}}}%%
sequenceDiagram
    autonumber
    participant D as Designer
    participant R as Reviewer
    participant C as Chat (P2P)

    D->>C: Share overlay → [Start chat]
    C->>D: Room ID derived: a7f3...9d2e
    D->>R: Send URL (via chat, email, SMS)
    R->>C: Opens URL → joins room
    Note over D,R: WebRTC Data Channel established
    R->>C: comment: "Change the headline"
    C->>D: P2P message arrives
    D->>C: comment: "Done"
    R->>C: comment: "Try bold"
    D->>C: comment: "Bold added"
    R->>C: approve: "✓ Look good"
    C->>D: Approve message
    Note over D,R: Download unlocked for both
    D->>D: [Download unlocked →] → Export
    R->>R: [Download unlocked →] → Export
    Note over D,R: Chat expires at 1 hour
    Note over D,R: sessionStorage cleared on tab close
```

### 5.5 Chat — security notes

| Concern | Solution |
|---------|----------|
| Who can join? | Anyone with the exact URL. Room ID = SHA-256(URL). |
| Can messages be read by server? | No — WebRTC Data Channels are DTLS-SRTP encrypted. |
| Can messages be replayed? | No — PeerJS signaling, then direct P2P. Once connected, server is gone. |
| Can reviewers download without approval? | No — `approve` message is required to unlock the export button. |
| How is history stored? | `sessionStorage` only — cleared on tab close. Not `localStorage`. |
| What if PeerJS is down? | Fallback: `BroadcastChannel` (same device) + manual relay (paste message → send). |
| What about malicious messages? | Sanitized — no HTML injection, plain text only. |
| What about revocation? | Not possible — the URL is the capability. If leaked, generate a new share URL (new room). |

---

## 6. Overlay 3 — Export

### 6.1 Wireframe

```
┌──────────────────────────────────────────┐
│  EXPORT                           [×]    │
│  ──────────────────────────────────────  │
│                                          │
│  FORMAT                                  │
│  (•) PNG      ( ) SVG      ( ) JSON      │
│                                          │
│  ──────────────────────────────────────  │
│                                          │
│  SCALE (PNG only)                        │
│  (•) 1×   ( ) 2×   ( ) 3×                │
│                                          │
│  ──────────────────────────────────────  │
│                                          │
│  OPTIONS                                 │
│  [✓] Embed scene metadata (tEXt chunks)  │
│  [✓] Visible watermark (svg-everywhere)  │
│  [ ] Include copyright notice            │
│                                          │
│  ──────────────────────────────────────  │
│                                          │
│  ESTIMATED SIZE                          │
│  cover_image.png · 1200×630 · ~84 KB     │
│                                          │
│  ──────────────────────────────────────  │
│                                          │
│  ┌───────────────────────────────────┐   │
│  │  ▓▓▓▓▓▓▓▓▓▓▓░░░░░░░░ 67%          │   │
│  │  Rendering PNG...                 │   │
│  └───────────────────────────────────┘   │
│                                          │
│  [Download PNG]  [Copy PNG]  [Close]     │
└──────────────────────────────────────────┘
```

### 6.2 Export — states

| State | Visual |
|-------|--------|
| **Idle** | Format default = PNG, scale = 1×, both toggles on |
| **Rendering** | Progress bar (0–100%), Download disabled |
| **Ready** | Progress bar gone, Download enabled |
| **Copying** | "Copying..." → "Copied ✓" |
| **Error** | Inline red banner: "PNG export failed — try SVG" |

### 6.3 Export — metadata contract

Every PNG export **always** embeds:

| tEXt chunk | Value | Always? |
|-----------|-------|---------|
| `Software` | `svg-everywhere` | ✅ Yes |
| `Comment` | `https://svg-everywhere.js.org` | ✅ Yes |
| `Copyright` | `MIT — svg-everywhere contributors` | ⚪ Only if checkbox |
| `svg-everywhere` | `base64(SVG source)` | ✅ If checkbox 1 |
| `svg-everywhere-scene` | `base64(scene JSON)` | ✅ If checkbox 1 |

The "Embed scene metadata" toggle controls the last two. The "Copyright notice" toggle adds attribution. The "Visible watermark" toggle renders a small svg-everywhere mark in the bottom-right corner.

---

## 7. Overlay 4 — Settings

### 7.1 Wireframe

```
┌──────────────────────────────────────────┐
│  SETTINGS                         [×]    │
│  ──────────────────────────────────────  │
│                                          │
│  APPEARANCE                              │
│  (•) Dark    ( ) Light                   │
│                                          │
│  ──────────────────────────────────────  │
│                                          │
│  STORAGE                                 │
│  Scene in localStorage                   │
│  ████████░░░░░░░░░░  2.4 MB / 5 MB       │
│                                          │
│  Scene in IndexedDB                      │
│  ██░░░░░░░░░░░░░░░░  12 KB / 50% disk    │
│                                          │
│  SW cache: sve-v1.0.1 · 14 KB            │
│                                          │
│  ──────────────────────────────────────  │
│                                          │
│  NETWORK                                 │
│  Status: 🟢 Online                       │
│  CDN: Cloudflare                         │
│  Version: v1.0.1 (latest)                │
│                                          │
│  ──────────────────────────────────────  │
│                                          │
│  DATA                                    │
│  [Export scene as .svg]                  │
│  [Export scene as .json]                 │
│  [Import .svg file]                      │
│  [Import .json file]                     │
│                                          │
│  [Clear all local data] ← red button     │
│                                          │
│  ──────────────────────────────────────  │
│                                          │
│  ABOUT                                   │
│  svg-everywhere v1.0.1                   │
│  MIT license                             │
│  https://svg-everywhere.js.org           │
│                                          │
│  [Close]                                 │
└──────────────────────────────────────────┘
```

### 7.2 Settings — element specification

| Section | Field | Behaviour | Notes |
|---------|-------|-----------|-------|
| Appearance | Dark / Light | Toggle `data-theme` on `<html>` | Persists to `localStorage` |
| Storage | localStorage bar | Visual + numeric | Updates on every edit |
| Storage | IndexedDB bar | Visual | Async read |
| Storage | SW cache info | Display only | Version shown |
| Network | Online/offline | Live status | Uses `navigator.onLine` |
| Network | CDN | Display only | Fetched from `/* cdn header */` |
| Network | Version | Display only | `APP_VERSION` constant |
| Data | Export SVG / JSON | Direct download | Same as toolbar SVG |
| Data | Import SVG / JSON | File picker | Same as Splash field 1 |
| Data | Clear all | Confirm modal → wipe storage → reload | Destructive |
| About | Version + license | Static | Link opens external |

---

## 8. Overlay 5 — Help

### 8.1 Wireframe

```
┌──────────────────────────────────────────┐
│  HELP                             [×]    │
│  ──────────────────────────────────────  │
│                                          │
│  KEYBOARD SHORTCUTS                      │
│  ┌────────────────────────────────────┐  │
│  │ V         Select tool              │  │
│  │ T         Text tool                │  │
│  │ R         Rectangle tool           │  │
│  │ O         Ellipse tool             │  │
│  │ I         Image tool               │  │
│  │ 0         Fit canvas               │  │
│  │ + / -     Zoom in / out            │  │
│  │ Ctrl+Z    Undo                     │  │
│  │ Ctrl+⇧+Z  Redo                     │  │
│  │ Ctrl+D    Duplicate selected       │  │
│  │ Ctrl+S    Export PNG               │  │
│  │ Delete    Delete selected          │  │
│  │ Esc       Deselect / close overlay │  │
│  └────────────────────────────────────┘  │
│                                          │
│  ──────────────────────────────────────  │
│                                          │
│  LINKS                                   │
│  [Full FAQ →]  faq.html                  │
│  [GitHub →]    github.com/svg-everywhere │
│  [Website →]   svg-everywhere.js.org     │
│                                          │
│  ──────────────────────────────────────  │
│                                          │
│  ABOUT                                   │
│  svg-everywhere v1.0.1 · MIT license     │
│  Made by humans and their editors.       │
│                                          │
│  [Close]                                 │
└──────────────────────────────────────────┘
```

---

## 9. Overlay 6 — Onboarding (first Editor visit only)

### 9.1 Wireframe — Step 1 of 3

```
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│       ┌────────────────────────────────────────────┐        │
│       │                                            │        │
│       │   Step 1 of 3                              │        │
│       │   ─────────────────────                    │        │
│       │                                            │        │
│       │   Pick a tool from the toolbar above      │        │
│       │   Then click on the canvas to place it.   │        │
│       │                                            │        │
│       │   Or double-click any text to edit it     │        │
│       │   inline.                                  │        │
│       │                                            │        │
│       │   [ Skip tour ]          [ Next → ]        │        │
│       └────────────────────────────────────────────┘        │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 9.2 Onboarding steps

| Step | Target | Message |
|------|--------|---------|
| 1 | Toolbar tools | "Pick a tool. Click the canvas. Or double-click any text to edit inline." |
| 2 | Props panel | "The left panel edits the selected element. Sections collapse — click the arrow." |
| 3 | Share button | "Share the URL. Anyone with it can edit. Or start a 1-hour chat to review." |

**Dismissable:** `Skip tour` at any step, or `Esc`.
**Persists:** `localStorage.sve.v1.onboarding-seen` = true after dismissal.
**Never shown again** unless settings clears it.

---

## 10. Passive UI — Banners & Toasts

### 10.1 Offline banner

```
┌──────────────────────────────────────────────────────────────┐
│  ⚠ You are offline. Edits are saved locally and will sync    │
│     when the network returns.                              [×]│
└──────────────────────────────────────────────────────────────┘
```

- Appears at the top of the Editor, below the toolbar
- Auto-dismisses when `navigator.onLine` returns true
- Yellow background, dark text

### 10.2 Export-failed banner

```
┌──────────────────────────────────────────────────────────────┐
│  ⚠ PNG export failed: canvas.toBlob returned null.           │
│     Try SVG export instead.                        [Try SVG] │
└──────────────────────────────────────────────────────────────┘
```

- Appears inline in the Export overlay
- Red accent
- "Try SVG" button switches format

### 10.3 Storage-full banner

```
┌──────────────────────────────────────────────────────────────┐
│  ⚠ localStorage is full (5 MB). Falling back to IndexedDB.   │
│     All data is safe.                                      [×]│
└──────────────────────────────────────────────────────────────┘
```

- Appears once when the first-tier write fails
- Auto-dismisses after 8 seconds or manual close

### 10.4 Invalid-input toast

```
┌──────────────────────────────────────────────────────────────┐
│  ✗ Could not parse SVG: expected <svg> root element.         │
└──────────────────────────────────────────────────────────────┘
```

- Appears at bottom-center of the Splash
- Red accent
- Fades after 4 seconds

### 10.5 Confirm modal — Clear all data

```
┌──────────────────────────────────────────┐
│  Clear all local data?            [×]    │
│  ──────────────────────────────────────  │
│                                          │
│  This will permanently delete:           │
│  · Current scene (localStorage)          │
│  · Backup (IndexedDB)                    │
│  · Service Worker cache                  │
│                                          │
│  This cannot be undone.                  │
│                                          │
│  [Cancel]         [Clear everything]     │
└──────────────────────────────────────────┘
```

---

## 11. Component Inventory

| Component | Reused in | Notes |
|-----------|-----------|-------|
| `<Button>` | Everywhere | primary / ghost / small variants |
| `<IconButton>` | Toolbar | 34×32px, no label, tooltip |
| `<Textarea>` | Splash, Text prop | Auto-resize, mono in code contexts |
| `<DropZone>` | Splash | Drag hover state |
| `<Modal>` | Share, Export, Settings, Help, Confirm | Centered, max 500px |
| `<Drawer>` | Chat | Right-side, 400px |
| `<Overlay>` | All overlays | Backdrop blur, click-outside-to-close |
| `<Toast>` | Everywhere | Bottom-center, 4s fade |
| `<Banner>` | Editor top | Warn/danger/info variants |
| `<ColorInput>` | Fill, Stroke, Canvas | Native `<input type="color">` wrapped |
| `<NumberInput>` | Props | Step-aware |
| `<DetailsSection>` | Props panel | Native `<details>`, styled |
| `<LayerRow>` | Layers panel | Icon + label + selected state |
| `<FontPicker>` | Text prop | Flag tabs + search + list |
| `<ProgressBar>` | Export, Chat connect | Determinate + indeterminate |
| `<Spinner>` | Drop zone, buttons | 200ms min duration |
| `<KeyValue>` | Settings, Help | Mono label + value |
| `<EmptyState>` | Editor, Layers | Icon + message + optional CTA |
| `<SplitPane>` | Editor body | Resizable props/canvas/layers |
| `<Timer>` | Chat | HH:MM:SS countdown |

---

## 12. Interaction State Machine

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#5eead4','primaryTextColor':'#0a0e1a','primaryBorderColor':'#5eead4','lineColor':'#5eead4','secondaryColor':'#111827','tertiaryColor':'#0f172a','fontFamily':'ui-monospace,monospace','fontSize':'13px'}}}%%
stateDiagram-v2
    [*] --> SPLASH_FIRST: cold load, first visit
    [*] --> SPLASH: cold load, seen before

    SPLASH_FIRST --> SPLASH: 3s elapsed
    SPLASH --> EDITOR_READY: paste SVG / drop PNG / demo
    SPLASH --> SPLASH: invalid SVG (toast, stay)

    EDITOR_READY --> EDITOR_SELECTED: click element
    EDITOR_SELECTED --> EDITOR_READY: click canvas / Esc
    EDITOR_READY --> EDITOR_EMPTY: delete last element
    EDITOR_EMPTY --> EDITOR_READY: add first element

    EDITOR_READY --> EDITOR_SHARE: click Share
    EDITOR_READY --> EDITOR_CHAT: click Chat
    EDITOR_READY --> EDITOR_EXPORT: click PNG / Ctrl+S
    EDITOR_READY --> EDITOR_SETTINGS: click gear
    EDITOR_READY --> EDITOR_HELP: click ?
    EDITOR_READY --> SPLASH: click New

    EDITOR_SHARE --> EDITOR_READY: close
    EDITOR_CHAT --> EDITOR_READY: close
    EDITOR_EXPORT --> EDITOR_READY: close
    EDITOR_SETTINGS --> EDITOR_READY: close
    EDITOR_HELP --> EDITOR_READY: close

    EDITOR_SHARE --> EDITOR_CHAT: [Start chat]
    EDITOR_CHAT --> EDITOR_EXPORT: [Download unlocked]

    EDITOR_READY --> EDITOR_ONBOARDING: first visit, no flag
    EDITOR_ONBOARDING --> EDITOR_READY: skip / finish

    state OFFLINE {
        [*] --> OFFLINE_ON
        OFFLINE_ON --> OFFLINE_OFF: network returns
    }

    EDITOR_READY --> OFFLINE: network lost
    EDITOR_SELECTED --> OFFLINE: network lost
    EDITOR_CHAT --> OFFLINE: network lost
    OFFLINE --> EDITOR_READY: network returns
```

---

## 13. Responsive Breakpoints

| Breakpoint | Splash | Editor |
|-----------|--------|--------|
| `≥1200px` | 2 cards side-by-side, 1080px max | 3-column, props 296 / layers 196 |
| `1000–1199px` | 2 cards, 900px max | Props 250 / layers 150 |
| `820–999px` | 2 cards, tight | Props 250 / layers 150 |
| `760–819px` | 1 card stacked | Props 250 / layers hidden |
| `560–759px` | 1 card, 16px padding | Canvas top, props below, layers drawer |
| `<560px` | Full-width, minimal | Full-width, toolbar wraps, mobile-optimized |

**On mobile (<760px):** The editor becomes "tap to select, tap again to edit" — no drag. Long-press to drag. Tap-to-edit is the primary interaction. Export buttons move to a bottom bar.

---

## 14. Guardrails — What NOT to Build

| Thing | Why not |
|-------|---------|
| **Landing page** | README is the landing. |
| **Login / accounts** | No server. No accounts. |
| **Dashboard / projects list** | The URL *is* the project. |
| **Settings route** | Overlay is enough. |
| **Changelog page** | GitHub Releases. |
| **Roadmap page** | FEATURES.md §6. |
| **Pricing page** | No pricing. Contradicts "free forever". |
| **Gallery / showcase** | No server to host images. |
| **Version history UI** | Undo/redo (60-step) is enough. |
| **Team management** | P2P chat only. No org accounts. |
| **Plugin marketplace** | Single file, no plugin system (until v2.0). |
| **Cloud sync** | Local-first. The URL is the sync. |
| **Analytics dashboard** | No analytics. Ever. |
| **Ads** | No ads. Contradicts the pitch. |
| **Cookie banner** | No cookies. No banner needed. |
| **Terms of Service** | MIT license is the terms. |
| **Privacy Policy** | No data collected. One-line policy: "We don't collect anything." |
| **Support ticket system** | GitHub Issues. |
| **Onboarding wizard with 5+ steps** | 3 steps. Then skip forever. |
| **Themes gallery** | Dark + light. That's it. |
| **AI features** | No. Adding one contradicts "14 KB". |
| **Comments anywhere else** | Chat is the comment system. |

**If a feature needs more than 2 KB gzipped, it needs a compelling reason.**
**If a feature needs a server, it does not ship.**

---

## 15. Design Tokens

### 15.1 Colors (dark default, matching shipped studio)

| Token | Value | Used for |
|-------|-------|----------|
| `--bg` | `#0a0e1a` | Page background |
| `--panel` | `#111827` | Sidebar, cards |
| `--panel-2` | `#0f172a` | Nested panels |
| `--panel-3` | `#0b1220` | Inputs |
| `--border` | `#1e293b` | All 1px borders |
| `--text` | `#e2e8f0` | Body text |
| `--muted` | `#94a3b8` | Secondary text |
| `--dim` | `#64748b` | Tertiary text |
| `--accent` | `#5eead4` | Primary action, selection |
| `--danger` | `#f87171` | Destructive, errors |
| `--warn` | `#fbbf24` | Warnings |
| `--success` | `#34d399` | Positive confirmations |

**Light theme (optional, v1.2):**
- `--bg: #ffffff`, `--text: #0a0a0a` etc. — mirror of dark, inverted.

### 15.2 Typography

| Role | Family | Size | Weight | Line-height |
|------|--------|------|--------|-------------|
| UI body | `system-ui, -apple-system, ...` | 14px | 400 | 1.5 |
| UI label | same | 12.5px | 500 | 1.4 |
| UI heading | same | 16px | 700 | 1.3 |
| Code / mono | `ui-monospace, "SF Mono", Menlo, ...` | 12.5px | 400 | 1.55 |
| Brand | mono | 15px | 700 | 1 |
| Display (Splash H1) | system-ui | `clamp(28px, 4.2vw, 46px)` | 800 | 1.1 |

### 15.3 Spacing

| Scale | Value | Used for |
|-------|-------|----------|
| `xs` | 4px | Inline gaps |
| `sm` | 8px | Element padding |
| `md` | 12px | Card padding |
| `lg` | 16px | Section padding |
| `xl` | 24px | Container padding |
| `2xl` | 56px | Splash top/bottom |

### 15.4 Radii & Shadows

| Token | Value |
|-------|-------|
| `--radius-sm` | 8px |
| `--radius-md` | 12px |
| `--radius-lg` | 16px |
| `--shadow-card` | `0 18px 50px -30px rgba(0,0,0,.9)` |
| `--shadow-canvas` | `0 24px 70px -20px rgba(0,0,0,.85)` |

### 15.5 Motion

| Token | Value |
|-------|-------|
| `--ease` | `cubic-bezier(.2, .8, .3, 1)` |
| `--duration-sm` | `140ms` |
| `--duration-md` | `200ms` |
| `--duration-lg` | `320ms` |

**All motion respects `prefers-reduced-motion`.**

---

## 16. Open Questions — Need Decisions Before Code

| # | Question | Options | Recommendation |
|---|----------|---------|----------------|
| 1 | QR code in Share — how? | (a) Inline SVG generator ~2KB, (b) tiny qrcode lib ~3KB, (c) link to external service | **(a) inline** — keeps zero-dependency promise |
| 2 | Chat persistence across reload | (a) sessionStorage only (cleared on close), (b) localStorage (persists), (c) URL-encoded (huge) | **(a)** — ephemeral by design |
| 3 | Shortener — which to offer? | is.gd, v.gd, TinyURL | **is.gd** (fast, no auth, no expiry) |
| 4 | Settings — overlay or route? | (a) overlay, (b) `#settings` route | **(a) overlay** — no separate page |
| 5 | Onboarding — modal or tooltips? | (a) modal with text, (b) positioned tooltips | **(a) modal** — simpler, works everywhere |
| 6 | Chat drawer — right side or bottom? | (a) right drawer, (b) bottom panel | **(a) right drawer** — matches layer panel idiom |
| 7 | Multi-select — when? | v1.0, v1.2 | **v1.2** — not needed for MVP |
| 8 | Theme toggle — when? | v1.0, v1.2 | **v1.2** — dark is brand, light is optional |
| 9 | Chat "approve" — per-message or global? | (a) approve per change, (b) approve whole scene | **(b) whole scene** — simpler, matches "Approve + Download" |
| 10 | Chat message types — how strict? | (a) free text, (b) typed messages | **(b) typed** — enables the approve/unlock flow |
| 11 | Share URL with `&share` suffix — deep link? | (a) yes, opens overlay on load, (b) no, overlay is memory-only | **(a) yes** — enables "open this link to see share options" |
| 12 | P2P chat fallback when PeerJS down | (a) BroadcastChannel, (b) manual relay, (c) both | **(c) both** — BC for same-device, manual as last resort |
| 13 | Export — separate PNG/SVG buttons or one Export overlay? | (a) one Export overlay, (b) two direct buttons | **(a) overlay** — offers options (scale, metadata) |
| 14 | Undo/redo — persist across reload? | (a) yes (adds to localStorage), (b) no (session only) | **(b) no** — keeps storage lean |
| 15 | Keyboard shortcuts — remappable? | (a) yes, (b) no | **(b) no** — 15 shortcuts is enough |
| 16 | Settings "Clear data" — confirm dialog or one-click? | (a) confirm, (b) one-click | **(a) confirm** — destructive |
| 17 | Error banner — auto-dismiss or persistent? | (a) persistent, (b) auto-dismiss | **(a) persistent** for offline, **(b) auto-dismiss** for one-off errors |
| 18 | Onboarding — localStorage flag or always show? | (a) flag (show once), (b) always | **(a) flag** — respect returning users |
| 19 | Settings "Version" — pull from where? | (a) constant in JS, (b) fetch from `/version.json` | **(a) constant** — no server, no fetch |
| 20 | Chat — what if two reviewers conflict? | (a) last-write-wins, (b) show both, (c) block | **(b) show both** — no auto-merge, human decides |

**Resolve these 20 before writing line 1 of code.**

---

## 17. Summary — The Plan in One Table

| Deliverable | Pages | Overlays | Effort |
|-------------|-------|----------|--------|
| **v1.0 (shipped)** | Splash + Editor | — | ✅ Done |
| **v1.0+ (from VERDICT)** | — | Share, Chat | ~2 weeks |
| **v1.1** | — | Export, Settings | ~1 week |
| **v1.2** | — | Help, Onboarding | ~1 week |
| **v1.3** | — | Theme, Multi-select | ~2 weeks |

**Total: 2 pages, 6 overlays, 4 banners, 1 confirm modal.** That is the complete UI surface. Anything else is out of scope.

---

**End of UI wireframe plan v0.1.**
**Next steps:** resolve 20 open questions → freeze wireframes → write the actual code in `index.html` and `faq.html`.