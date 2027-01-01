# SHC v2 — Hard Presentation Rules

These rules apply strictly to **all** presentations inside `v2/`. Always preserve original approved content, branding, colors, logo, and full-screen layout when applying updates.

## 1. Progressive Reveal Order
- **Image ALWAYS before text:** On every slide that contains an image, the image card/photo must reveal **first**, before any right-side panel, card, or body text.
- **No premature container reveals:** Never let an empty card or parent text panel appear before its image or before its turn. Never use `.reveal:has(.reveal) { opacity: 1 !important }` — parent cards with child `.reveal` items must stay hidden (`opacity: 0`) until their own reveal step.
- **No dead/empty swipes:** Every tap/swipe/arrow press must visibly reveal a new element. Do not filter out parent `.reveal` panels that are intended to appear on a step.
- **Card-by-card reveals:** Multi-card slides (e.g., comparison cards) must reveal one complete card at a time (image + text together inside the card), left to right.
- **Directional sequence:** Elements always appear **left → right** and **top → bottom**, one by one.

## 2. Layout, Alignment & Spacing
- **Consistent left alignment:** Every slide's `.content` and layout containers must start at the exact same left edge (`margin-left: 0; padding-left: 0; width: 100%`). No random horizontal shifting between slides.
- **Bottom callouts/insights:** Takeaway lines (e.g., `.bottom-insight`) belong **below** the cards, aligned **flush left** with clean breathing room above them — never pushed to the right side.
- **Tight image card framing:** Image containers must tightly fit their image (`padding: 0; overflow: hidden; background: transparent; object-fit: cover;`) with no awkward empty space around the image and no distortion of the image's purpose.
- **Camera safe zone:** Preserve the bottom-right `v2` camera safe zone (`.webcam-safe`) without overlapping footers or content.

## 3. Imagery & Content Hygiene
- **Unique images only:** Avoid reusing the same image across different slides within the same presentation.
- **Relevant imagery:** Every image must match the exact topic of its slide (e.g., a phone slide shows a phone, not a laptop).
- **No unnecessary meta/book slides:** Omit book-list/reference slides when not required, and keep all slide counters and `#status` accurate after adding or removing slides.
