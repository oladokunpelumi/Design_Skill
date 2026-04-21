# Advanced Text Layout Reference

## Table of Contents
1. The Text Measurement Problem
2. Pretext Library — Core Concepts
3. API Reference
4. Integration Patterns
5. Use Case Implementations
6. Caveats and Gotchas
7. When to Use What

---

## 1. The Text Measurement Problem

### Why CSS Text Layout Breaks Down

The browser's text rendering pipeline was designed for static documents:
1. Load font → shape glyphs → measure combined width
2. Determine line breaks → position lines vertically
3. Each step requires the rendering engine's internal layout tree
4. Every measurement triggers synchronous layout reflow

**The performance cost:**
- Measuring one text block = recalculating positions of ALL elements on the page
- Measuring 500 text blocks in sequence = 500 full layout passes
- This is called "layout thrashing" — the single largest source of jank on the web
- Chrome DevTools flags it with red bars; Lighthouse docks your performance score

**What CSS cannot do:**
- Know the height of text before rendering it to the DOM
- Size a container to the tightest possible width that preserves line count (shrinkwrap)
- Measure thousands of variable-height items for virtualization without rendering them
- Flow text across multiple columns with dynamic, responsive rebalancing at 120fps

### Traditional Workarounds (and their costs)

| Technique | Problem |
|-----------|---------|
| `getBoundingClientRect()` | Triggers synchronous reflow every call |
| `offsetHeight` / `scrollHeight` | Same — forces layout recalculation |
| Hidden measuring div | Still requires DOM insert + reflow + remove |
| Estimated heights | Causes visible jumps when real content renders |
| `ResizeObserver` | Fires asynchronously, always at least one frame late |
| `IntersectionObserver` | Reports visibility, not dimensions |
| `content-visibility: auto` | Helps with rendering cost but breaks scroll position |

---

## 2. Pretext Library — Core Concepts

**What it is:** A pure TypeScript library that implements text measurement in userland using Canvas `measureText` as the font engine, bypassing the DOM entirely.

**Install:**
```bash
npm install @chenglou/pretext
# or
bun install @chenglou/pretext
```

**Key properties:**
- Few KBs in size
- Zero DOM reads in the hot path (scroll, resize)
- Supports all languages: Latin, CJK, Arabic (RTL), Korean, mixed-direction, emoji
- Renders to DOM, Canvas, SVG, and (eventually) server-side
- Handles browser quirks (emoji width differences between Chrome/Firefox/Safari)

**Performance benchmarks** (from the checked-in repo snapshot):
- `prepare()` — ~19ms for a 500-text batch (the one-time expensive step)
- `layout()` — ~0.09ms for that same 500-text batch (the hot path)

### Architecture — Two Tiers

Pretext has two levels of API based on what you need:

**Tier 1: Height-only (fast path)**
```
Input Text → prepare() → PreparedText → layout() → { lineCount, height }
```
Use when you only need dimensions — virtualization, scroll anchoring, height prediction.

**Tier 2: Rich layout (manual rendering)**
```
Input Text → prepareWithSegments() → PreparedTextWithSegments
  → layoutWithLines()     → Full line data with text strings
  → walkLineRanges()      → Streaming line widths/cursors (no string allocation)
  → layoutNextLine()      → One line at a time with per-line width control
  → measureNaturalWidth() → Widest forced line (intrinsic width)
```
Use when you need to render text yourself (Canvas, SVG, WebGL) or need per-line control (text around floats, balanced columns, shrinkwrap sizing).

**Critical distinction:** `prepare()` returns an opaque handle for `layout()` only. The rich APIs (`layoutWithLines`, `walkLineRanges`, `layoutNextLine`, `measureNaturalWidth`) require `prepareWithSegments()` output.

---

## 3. API Reference

### prepare(text, font, options?)

Prepares text for measurement. This is the expensive step — do it once, reuse across multiple `layout()` calls. On resize, only rerun `layout()`, never `prepare()`.

```typescript
import { prepare } from '@chenglou/pretext'

const prepared = prepare(
  'Your text content here. Supports all languages: 你好世界 مرحبا 🚀',
  '16px Inter',  // CSS font shorthand — must match your CSS font declaration
  {
    whiteSpace: 'normal', // default: collapses whitespace, wraps normally
  }
)
```

The `font` parameter uses the same format as `myCanvasContext.font` — e.g. `'16px Inter'`, `'bold 18px "Helvetica Neue"'`, `'500 17px Inter'`.

**`whiteSpace: 'pre-wrap'` mode** (added v0.0.2): Preserves ordinary spaces, `\t` tabs, and `\n` hard breaks — textarea-like behavior. The other wrapping defaults stay the same (`word-break: normal`, `overflow-wrap: break-word`, `line-break: auto`).

```typescript
const prepared = prepare(textareaValue, '16px Inter', { whiteSpace: 'pre-wrap' })
const { height } = layout(prepared, textareaWidth, 20)
```

### layout(prepared, maxWidth, lineHeight)

Fast path — returns just dimensions. Use this in resize handlers, virtualization, and anywhere you need height prediction without line-by-line data.

```typescript
import { prepare, layout } from '@chenglou/pretext'

const prepared = prepare('Hello world, this is a test', '16px Inter')
const result = layout(prepared, 300, 24)
// result = { height: 48, lineCount: 2 }
```

Make sure `lineHeight` matches your CSS `line-height` declaration for the text you're measuring.

### prepareWithSegments(text, font, options?)

Same preparation as `prepare()`, but returns a richer structure needed by the manual layout APIs. Use this instead of `prepare()` when you need `layoutWithLines`, `walkLineRanges`, `layoutNextLine`, or `measureNaturalWidth`.

```typescript
import { prepareWithSegments } from '@chenglou/pretext'

const prepared = prepareWithSegments(
  'AGI 春天到了. بدأت الرحلة 🚀',
  '18px "Helvetica Neue"'
)
```

### layoutWithLines(prepared, maxWidth, lineHeight)

Returns full line data including text content, measured widths, and cursor positions. Accepts `PreparedTextWithSegments` from `prepareWithSegments()`.

```typescript
import { prepareWithSegments, layoutWithLines } from '@chenglou/pretext'

const prepared = prepareWithSegments('Hello world, this is longer text', '16px Inter')
const { height, lineCount, lines } = layoutWithLines(prepared, 200, 24)

for (let i = 0; i < lines.length; i++) {
  console.log(lines[i].text)   // 'Hello world, this'
  console.log(lines[i].width)  // 142.5
  // lines[i].start → LayoutCursor { segmentIndex, graphemeIndex }
  // lines[i].end   → LayoutCursor
}

// Canvas rendering:
for (let i = 0; i < lines.length; i++) {
  ctx.fillText(lines[i].text, 0, i * 24)
}
```

### walkLineRanges(prepared, maxWidth, onLine)

Low-level line walker — calls `onLine` once per line with its measured width and start/end cursors, without building text strings. Returns the total number of lines.

This is the workhorse for speculative layout — binary-search a width to find the "nicest" height, check if text overflows at a given width, or find the tightest container width.

```typescript
import { prepareWithSegments, walkLineRanges } from '@chenglou/pretext'

const prepared = prepareWithSegments(longText, '16px Inter')

// Find the widest line — the tightest "shrinkwrap" container width
let maxW = 0
walkLineRanges(prepared, 320, line => {
  if (line.width > maxW) maxW = line.width
})
// maxW is now the tightest width that still fits the text
```

**Note:** `walkLineRanges` uses a callback pattern, not an iterator. The callback receives `LayoutLineRange` objects with `{ width, start, end }` (no `text` property — that's `LayoutLine` from `layoutWithLines`).

### layoutNextLine(prepared, start, maxWidth)

Iterator-style API for laying out each line with a **different width**. Returns a `LayoutLine` or `null` when the paragraph is exhausted. Pass the previous line's `end` cursor as the next `start`.

This is uniquely powerful — it enables text flowing around floated elements:

```typescript
import { prepareWithSegments, layoutNextLine } from '@chenglou/pretext'

const prepared = prepareWithSegments(articleText, '16px Georgia')
let cursor = { segmentIndex: 0, graphemeIndex: 0 }
let y = 0

// Flow text around a floated image: lines beside the image are narrower
while (true) {
  const width = y < image.bottom ? columnWidth - image.width : columnWidth
  const line = layoutNextLine(prepared, cursor, width)
  if (line === null) break
  ctx.fillText(line.text, 0, y)
  cursor = line.end
  y += 26
}
```

### measureNaturalWidth(prepared)

Returns the widest forced line when width itself is not causing wraps — the intrinsic/natural width of the text. Useful for sizing containers to content.

```typescript
import { prepareWithSegments, measureNaturalWidth } from '@chenglou/pretext'

const prepared = prepareWithSegments('Short line\nAnother longer line here', '16px Inter', { whiteSpace: 'pre-wrap' })
const naturalWidth = measureNaturalWidth(prepared)
// naturalWidth = width of "Another longer line here" (the widest forced line)
```

### Inline-Flow Sidecar (Experimental)

For mixed inline runs — different fonts, atomic pills/chips, boundary whitespace collapse. Import from `@chenglou/pretext/inline-flow`.

This is intentionally narrow in scope: raw text in, caller-owned `extraWidth` for padding/border chrome, `break: 'never'` for atomic items. No nested markup tree, no `pre-wrap`, no attempt to be a general CSS inline formatting engine.

```typescript
import { prepareInlineFlow, walkInlineFlowLines } from '@chenglou/pretext/inline-flow'

const prepared = prepareInlineFlow([
  { text: 'Ship ', font: '500 17px Inter' },
  { text: '@maya', font: '700 12px Inter', break: 'never', extraWidth: 22 },
  { text: "'s rich-note", font: '500 17px Inter' },
])

walkInlineFlowLines(prepared, 320, line => {
  // line.fragments — each keeps: itemIndex, text, gapBefore, occupiedWidth, start, end
  // line.width — total line width
})
```

Additional inline-flow APIs:
- `layoutNextInlineFlowLine(prepared, maxWidth, start?)` — stream one line at a time
- `measureInlineFlow(prepared, maxWidth, lineHeight)` — returns `{ height, lineCount }`

**When to use inline-flow:**
- Chat messages with @mentions rendered as chips
- Rich-text editors with inline styled runs
- Tag/pill layouts that need word-wrap awareness

### Utility APIs

```typescript
import { clearCache, setLocale } from '@chenglou/pretext'

// Clear internal measurement caches. Useful if your app cycles through
// many different fonts and you want to release accumulated cache memory.
clearCache()

// Set locale for future prepare()/prepareWithSegments() calls.
// Internally also calls clearCache(). Does not mutate existing prepared states.
// By default uses the current browser locale.
setLocale('ja-JP')
```

### Type Reference

```typescript
type LayoutLine = {
  text: string           // Full text of this line, e.g. 'hello world'
  width: number          // Measured pixel width, e.g. 87.5
  start: LayoutCursor    // Inclusive start in prepared segments/graphemes
  end: LayoutCursor      // Exclusive end in prepared segments/graphemes
}

type LayoutLineRange = {
  width: number          // Measured pixel width (no text string — lighter weight)
  start: LayoutCursor
  end: LayoutCursor
}

type LayoutCursor = {
  segmentIndex: number   // Segment index in prepareWithSegments' output
  graphemeIndex: number  // Grapheme index within that segment; 0 at boundaries
}

type InlineFlowItem = {
  text: string           // Raw author text, including boundary spaces
  font: string           // Canvas font shorthand
  break?: 'normal' | 'never'  // 'never' keeps item atomic (chip behavior)
  extraWidth?: number    // Horizontal chrome: padding + border width
}

type InlineFlowFragment = {
  itemIndex: number      // Index back into original InlineFlowItem array
  text: string
  gapBefore: number      // Collapsed boundary gap before this fragment
  occupiedWidth: number  // Text width + extraWidth
  start: LayoutCursor
  end: LayoutCursor
}

type InlineFlowLine = {
  fragments: InlineFlowFragment[]
  width: number
  end: InlineFlowCursor
}
```

---

## 4. Integration Patterns

### Vanilla JavaScript — Virtualized List

```javascript
import { prepare, layout } from '@chenglou/pretext'

class VirtualizedTextList {
  constructor(container, items, font, lineHeight) {
    this.container = container
    this.items = items
    this.font = font
    this.lineHeight = lineHeight
    this.containerWidth = container.clientWidth

    // Pre-measure all items (fast — no DOM needed)
    this.prepared = items.map(text => prepare(text, font))
    this.heights = this.prepared.map(p =>
      layout(p, this.containerWidth, lineHeight).height + 32 // + padding
    )

    // Build cumulative offset index for binary search
    this.offsets = [0]
    for (let i = 0; i < this.heights.length; i++) {
      this.offsets.push(this.offsets[i] + this.heights[i])
    }

    this.totalHeight = this.offsets[this.offsets.length - 1]
    this.render()
    this.setupScrollHandler()
    this.setupResizeHandler()
  }

  getVisibleRange(scrollTop, viewportHeight) {
    let start = this.binarySearch(scrollTop)
    let end = this.binarySearch(scrollTop + viewportHeight)
    return { start: Math.max(0, start - 2), end: Math.min(this.items.length, end + 2) }
  }

  binarySearch(offset) {
    let low = 0, high = this.offsets.length - 1
    while (low < high) {
      const mid = (low + high) >>> 1
      if (this.offsets[mid] < offset) low = mid + 1
      else high = mid
    }
    return low
  }

  render() {
    const scrollTop = this.container.scrollTop
    const { start, end } = this.getVisibleRange(scrollTop, this.container.clientHeight)

    const fragment = document.createDocumentFragment()
    for (let i = start; i < end; i++) {
      const el = document.createElement('div')
      el.textContent = this.items[i]
      el.style.cssText = `
        position: absolute;
        top: ${this.offsets[i]}px;
        height: ${this.heights[i]}px;
        width: 100%;
        padding: 16px;
        box-sizing: border-box;
      `
      fragment.appendChild(el)
    }

    this.content.innerHTML = ''
    this.content.appendChild(fragment)
  }

  setupResizeHandler() {
    const ro = new ResizeObserver(() => {
      const newWidth = this.container.clientWidth
      if (newWidth !== this.containerWidth) {
        this.containerWidth = newWidth
        // Re-layout only — no re-prepare needed (that's the whole point)
        this.heights = this.prepared.map(p =>
          layout(p, newWidth, this.lineHeight).height + 32
        )
        this.offsets = [0]
        for (let i = 0; i < this.heights.length; i++) {
          this.offsets.push(this.offsets[i] + this.heights[i])
        }
        this.totalHeight = this.offsets[this.offsets.length - 1]
        this.render()
      }
    })
    if (this.container) ro.observe(this.container)
  }
}
```

### React — Chat Bubble with Shrinkwrap

Uses `walkLineRanges` to find the tightest container width that preserves line count — zero wasted pixels.

```jsx
import { useMemo } from 'react'
import { prepareWithSegments, layout, walkLineRanges } from '@chenglou/pretext'

function ChatBubble({ text, maxWidth = 400, font = '15px -apple-system, sans-serif' }) {
  const { width, height } = useMemo(() => {
    const prepared = prepareWithSegments(text, font)
    const fullLayout = layout(prepared, maxWidth, 20)

    // Find the widest actual line — that's the tightest container width
    let tightestWidth = 0
    walkLineRanges(prepared, maxWidth, line => {
      if (line.width > tightestWidth) tightestWidth = line.width
    })

    return {
      width: Math.ceil(tightestWidth),
      height: fullLayout.height
    }
  }, [text, maxWidth, font])

  return (
    <div
      style={{
        width: width + 24, // + horizontal padding
        minHeight: height + 16, // + vertical padding
        padding: '8px 12px',
        borderRadius: 16,
        background: '#0b93f6',
        color: 'white',
        fontSize: 15,
        lineHeight: '20px',
      }}
    >
      {text}
    </div>
  )
}
```

**Advanced shrinkwrap** — binary search for the narrowest width that keeps the same line count:

```javascript
import { prepareWithSegments, walkLineRanges } from '@chenglou/pretext'

function shrinkwrapWidth(text, font, maxWidth, lineHeight) {
  const prepared = prepareWithSegments(text, font)

  // Get baseline line count at full width
  let baselineCount = 0
  walkLineRanges(prepared, maxWidth, () => { baselineCount++ })

  // Binary search: find the narrowest width that preserves that count
  let lo = 0, hi = maxWidth
  while (hi - lo > 1) {
    const mid = (lo + hi) / 2
    let count = 0
    walkLineRanges(prepared, mid, () => { count++ })
    if (count === baselineCount) hi = mid
    else lo = mid
  }

  return Math.ceil(hi)
}
```

### React — Masonry Grid with Pretext Heights

```jsx
import { useMemo, useState, useEffect, useRef } from 'react'
import { prepare, layout } from '@chenglou/pretext'

function MasonryGrid({ items, columns = 3, gap = 16, font = '16px Inter' }) {
  const containerRef = useRef(null)
  const [containerWidth, setContainerWidth] = useState(900)

  useEffect(() => {
    const ro = new ResizeObserver(([entry]) => {
      setContainerWidth(entry.contentRect.width)
    })
    if (containerRef.current) ro.observe(containerRef.current)
    return () => ro.disconnect()
  }, [])

  // prepare() once per item, layout() recalculates on width change
  const preparedItems = useMemo(() =>
    items.map(item => ({ ...item, prepared: prepare(item.text, font) })),
    [items, font]
  )

  const positions = useMemo(() => {
    const colWidth = (containerWidth - gap * (columns - 1)) / columns
    const colHeights = new Array(columns).fill(0)
    const padding = 32

    return preparedItems.map(item => {
      const textHeight = layout(item.prepared, colWidth - padding, 24).height
      const cardHeight = (item.imageHeight || 0) + textHeight + padding

      const col = colHeights.indexOf(Math.min(...colHeights))
      const x = col * (colWidth + gap)
      const y = colHeights[col]

      colHeights[col] += cardHeight + gap

      return { x, y, width: colWidth, height: cardHeight }
    })
  }, [preparedItems, columns, gap, containerWidth])

  return (
    <div ref={containerRef} style={{ position: 'relative', height: Math.max(...positions.map(p => p.y + p.height)) }}>
      {preparedItems.map((item, i) => (
        <div
          key={item.id}
          style={{
            position: 'absolute',
            left: positions[i].x,
            top: positions[i].y,
            width: positions[i].width,
            height: positions[i].height,
          }}
        >
          {/* Card content */}
        </div>
      ))}
    </div>
  )
}
```

### Text Flowing Around a Float

The `layoutNextLine` API lets each line have a different available width — the missing piece for CSS `float`-like behavior in JS layouts:

```javascript
import { prepareWithSegments, layoutNextLine } from '@chenglou/pretext'

function renderTextAroundImage(ctx, text, font, lineHeight, columnWidth, image) {
  const prepared = prepareWithSegments(text, font)
  let cursor = { segmentIndex: 0, graphemeIndex: 0 }
  let y = 0

  while (true) {
    // Lines next to the image get narrower
    const availableWidth = y < image.bottom
      ? columnWidth - image.width - image.marginLeft
      : columnWidth
    const xOffset = y < image.bottom ? image.width + image.marginLeft : 0

    const line = layoutNextLine(prepared, cursor, availableWidth)
    if (line === null) break

    ctx.fillText(line.text, xOffset, y)
    cursor = line.end
    y += lineHeight
  }
}
```

### Accordion with Exact Height Animation

```javascript
import { prepare, layout } from '@chenglou/pretext'

function setupAccordion(container, font = '16px Inter', lineHeight = 24) {
  const sections = container.querySelectorAll('.accordion-section')
  const padding = 32

  // Pre-prepare all section texts once
  const preparedSections = Array.from(sections).map(section => ({
    section,
    trigger: section.querySelector('.accordion-trigger'),
    content: section.querySelector('.accordion-content'),
    prepared: prepare(section.querySelector('.accordion-content').textContent, font),
  }))

  preparedSections.forEach(({ section, trigger, content, prepared }) => {
    trigger.addEventListener('click', () => {
      const contentWidth = content.clientWidth - padding
      const { height } = layout(prepared, contentWidth, lineHeight)
      const expandedHeight = height + padding

      if (section.classList.contains('open')) {
        content.style.maxHeight = '0px'
        section.classList.remove('open')
      } else {
        content.style.maxHeight = expandedHeight + 'px'
        section.classList.add('open')
      }
    })
  })
}
```

```css
.accordion-content {
  max-height: 0;
  overflow: hidden;
  transition: max-height 300ms cubic-bezier(0.16, 1, 0.3, 1);
}
```

### Inline Flow — Chat with @Mention Chips

```typescript
import { prepareInlineFlow, measureInlineFlow, walkInlineFlowLines } from '@chenglou/pretext/inline-flow'

function measureChatMessage(segments, maxWidth, lineHeight) {
  // Convert chat message segments to inline flow items
  const items = segments.map(seg => {
    if (seg.type === 'mention') {
      return {
        text: seg.displayName,
        font: '700 13px Inter',
        break: 'never',       // don't break inside the chip
        extraWidth: 20,        // padding + border of the chip element
      }
    }
    return { text: seg.text, font: '400 15px Inter' }
  })

  const prepared = prepareInlineFlow(items)
  const { height, lineCount } = measureInlineFlow(prepared, maxWidth, lineHeight)

  return { height, lineCount, prepared }
}
```

---

## 5. Use Case Implementations

### Dynamic Magazine Layout — Balanced Columns

Multi-column text that reflows responsively, balanced across columns:

```javascript
import { prepareWithSegments, walkLineRanges, layoutWithLines } from '@chenglou/pretext'

function balanceColumns(text, totalWidth, columnCount, gap, font, lineHeight) {
  const colWidth = (totalWidth - gap * (columnCount - 1)) / columnCount
  const prepared = prepareWithSegments(text, font)

  // Count total lines
  let totalLines = 0
  walkLineRanges(prepared, colWidth, () => { totalLines++ })

  // Target lines per column
  const targetPerColumn = Math.ceil(totalLines / columnCount)

  // Get actual line data for rendering
  const { lines } = layoutWithLines(prepared, colWidth, lineHeight)

  // Distribute lines across columns
  const columns = Array.from({ length: columnCount }, () => [])
  let currentCol = 0
  let linesInCol = 0

  for (const line of lines) {
    columns[currentCol].push(line)
    linesInCol++
    if (linesInCol >= targetPerColumn && currentCol < columnCount - 1) {
      currentCol++
      linesInCol = 0
    }
  }

  return columns.map(col => ({
    lines: col,
    height: col.length * lineHeight
  }))
}
```

### Auto-sizing Textarea

Use `pre-wrap` mode to measure textarea content height without touching the DOM:

```javascript
import { prepare, layout } from '@chenglou/pretext'

function autoSizeTextarea(textarea, font, lineHeight, maxHeight = 300) {
  let prepared = null

  const measure = () => {
    prepared = prepare(textarea.value, font, { whiteSpace: 'pre-wrap' })
    const { height } = layout(prepared, textarea.clientWidth, lineHeight)
    const targetHeight = Math.min(height + 16, maxHeight) // + padding
    textarea.style.height = targetHeight + 'px'
    textarea.style.overflowY = height + 16 > maxHeight ? 'auto' : 'hidden'
  }

  textarea.addEventListener('input', measure)
  window.addEventListener('resize', () => {
    if (prepared) {
      // On resize, re-prepare since textarea width changed and we need new layout
      measure()
    }
  })
  measure() // initial size
}
```

### Development-Time Label Overflow Detection

Use Pretext during development (or in CI) to verify that labels on buttons, tabs, and badges won't overflow to the next line — without needing a browser:

```typescript
import { prepare, layout } from '@chenglou/pretext'

function checkLabelOverflow(labels, font, maxWidths) {
  const issues = []
  for (const { text, containerName, maxWidth } of labels) {
    const prepared = prepare(text, font)
    const { lineCount } = layout(prepared, maxWidth, 20)
    if (lineCount > 1) {
      issues.push(`Label "${text}" overflows in ${containerName} (${lineCount} lines at ${maxWidth}px)`)
    }
  }
  return issues
}
```

### Scroll Anchor Preservation

When new text loads above the viewport (chat apps, infinite scroll), re-anchor scroll position without layout thrashing:

```javascript
import { prepare, layout } from '@chenglou/pretext'

function insertMessagesAbove(container, newMessages, font, lineHeight) {
  const scrollBefore = container.scrollTop

  // Measure total height of new content without rendering
  let addedHeight = 0
  const prepared = newMessages.map(msg => {
    const p = prepare(msg.text, font)
    const { height } = layout(p, container.clientWidth - 32, lineHeight)
    addedHeight += height + 16 // + gap
    return { msg, prepared: p, height }
  })

  // Render new messages
  renderMessages(container, prepared)

  // Restore scroll position — no flash, no jump
  container.scrollTop = scrollBefore + addedHeight
}
```

---

## 6. Caveats and Gotchas

### system-ui Font Warning

`system-ui` is **unsafe for `layout()` accuracy on macOS**. The system-ui font resolves to different optical variants than what Canvas `measureText` sees, causing measurement drift. Always use a named font — `'16px Inter'`, `'16px "SF Pro Text"'`, etc.

### Supported CSS Defaults

Pretext currently targets this specific CSS text configuration:
- `white-space: normal` (default) or `pre-wrap` (opt-in)
- `word-break: normal`
- `overflow-wrap: break-word`
- `line-break: auto`
- Default `tab-size: 8` in `pre-wrap` mode

If your CSS differs from these defaults, Pretext's measurements won't match. This covers the vast majority of web text, but niche configurations (e.g., `word-break: break-all`, `white-space: pre`) are not currently supported.

### Narrow Width Word Breaking

Because the default target includes `overflow-wrap: break-word`, very narrow container widths can still break inside words — but only at grapheme boundaries. This matches browser behavior.

### prepare() Cost

`prepare()` is the expensive call. Never call it in a loop, inside a render function, or on every keystroke without debouncing. The pattern is:
1. `prepare()` once when the text content changes
2. `layout()` as many times as needed (on resize, scroll, width changes)

### Font Loading

If you call `prepare()` before the font has loaded, Canvas `measureText` will use a fallback font and produce incorrect widths. Make sure fonts are loaded first:

```javascript
await document.fonts.load('16px Inter')
const prepared = prepare(text, '16px Inter')
```

---

## 7. When to Use What

| Scenario | Solution |
|----------|----------|
| Static blog post, article | Standard CSS — no measurement needed |
| Simple card grid with fixed content | CSS Grid — heights don't depend on text |
| Chat interface with variable-length messages | **Pretext** — shrinkwrap + virtualization |
| Infinite scroll feed with text content | **Pretext** — pre-measure heights for virtualization |
| Masonry layout with text-heavy cards | **Pretext** — calculate card heights without DOM |
| Accordion with smooth height animation | **Pretext** — know exact expanded height before animating |
| Magazine-style multi-column layout | **Pretext** — balance text across columns dynamically |
| Dashboard with resizable panels containing text | **Pretext** — recalculate heights on resize without reflow |
| Text flowing around images/floats in JS | **Pretext `layoutNextLine`** — per-line width control |
| Chat with inline @mention chips | **Pretext inline-flow** — mixed-font inline runs |
| Auto-sizing textarea | **Pretext** with `pre-wrap` — measure without DOM |
| Development-time label overflow checks | **Pretext** — browser-free verification |
| Scroll anchor after content insert | **Pretext** — measure inserted height before rendering |
| Static marketing landing page | Standard CSS — content is fixed and known |
| Form with dynamic validation messages | CSS — messages are short, reflow cost is trivial |

**Decision rule:** If you need text height BEFORE rendering, or if you measure text height in a loop (resize, scroll, virtualization), use Pretext. For everything else, CSS is sufficient.
