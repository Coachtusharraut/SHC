# Smart Health Club (SHC) v2 — Locked Presentation Template & Rules

> **Master Reference:** `v2/B02V02.html` (locked as the official SHC v2 design & structure standard).  
> Every future presentation created by any AI or collaborator **must** follow these exact rules.

---

## 1. File Naming & URL Rules
- **Code-only filenames only** — never put course names inside URLs or filenames.
- Format: `D01V01.html` … `D03V05.html`, `B01V01.html` … `B03V03.html`.
- Hub index: `v2/index.html` (always keep slide counts and section headings synced).
- Assets folder: `v2/assets/` (unique, descriptive filenames like `b03_normal_reports.jpg`).

---

## 2. Core Layout & Branding (Exact `B02V02.html` Shell)
- **Stage:** `1920 × 1080` (`16:9`), scaled responsively with swipe left/right + keyboard navigation.
- **Colors:**
  - Navy: `#0B2438`
  - Green: `#2F6B3B`
  - Gold: `#D49A28`
  - Ivory background: `#F6F8F5`
  - Ink text: `#17212B`
- **Logo & Header:** Exact `.brand-row` (`logo-box` + `SMART HEALTH CLUB` / `THINK SMART. LIVE HEALTHY.`) at `left: 74px; top: 36px; height: 120px`.
- **Bottom-Right Presenter Safe Zone:** Keep lower-right corner free of critical text using `.b2-safe` (`padding-right: 260px`) on full-width slides.
- **Heading Alignment (Consistent on EVERY slide):**
  - Always place the kicker, heading, and subtitle **full-width, left-aligned at `top: 206px`** (`.b2-body { justify-content: flex-start; }`).
  - **Never** vertically center headings on transition or cover slides — keep them at the exact same position below the logo.
- **Step-by-step Reveals:** Every major element/card/arrow uses `.reveal` so presenters step through one element at a time.

---

## 3. Two-Column Image + Content Rules
- **Order:** Heading stays **full-width at the top**; below the heading:
  - **Left column:** Image / SVG (appears **first**).
  - **Right column:** Text / cards / bullet points (sit snugly next to the image).
- **Grid CSS:**
  ```css
  .b2-grid2 {
    display: grid;
    grid-template-columns: auto 1fr;
    gap: 28px;
    align-items: start;
    margin-top: 8px;
  }
  ```
- **Image Styling (NEVER crop, NEVER letterbox, ALWAYS rounded corners):**
  ```css
  .b2-img {
    display: block;
    width: auto;
    height: auto;
    max-width: 640px;
    max-height: 470px;
    border-radius: 22px;
    box-shadow: 0 14px 34px rgba(11,36,56,.14);
  }
  ```
  - **Do NOT** combine `width: 100%` + `max-height` + `object-fit: contain` (causes sharp corners inside an invisible box).
  - For portraits/people, use `object-position: center top` if any cropping is ever unavoidable.
- **Zero Duplicate Images:** Every image inside a single deck should be used **only once**.

---

## 4. Image Sourcing Rule (Mandatory)
- **NEVER generate AI images unless the user explicitly asks you to generate one.**
- Always prefer **free, real, royalty-free online images** (Unsplash, Pexels, Wikimedia Commons) downloaded into `v2/assets/`.
- Match the **emotional mood** of the slide (never put a vibrant happy photo on a negative-emotion slide).

---

## 5. Content & Tone Rules
- **Audience-facing language only:** Never write presenter meta-notes (*"I will show you your worst future"*) on visible slides.
- **Natural step/stage counts:** Never force "5 steps" or "5 stages" — use 3, 4, or whatever genuinely fits the content.
- **Curiosity before answers:** Intro videos (`V01`) only tease topics — never spoil answers.
- **No forbidden mentions:**
  - Never name third-party books/authors when keeping learners inside the SHC ecosystem (e.g., Bonus 2).
  - Never use the word `prompt` or `L3 Certification` in bonus outros/CTAs.
- **Gold & Diamond Consistency:**
  - Always reuse the exact `<div class="tier-kicker gold-kicker">GOLD MEMBERSHIP</div>` + SVG `.trophy-badge` and `<div class="tier-kicker diamond-kicker">DIAMOND MEMBERSHIP</div>` + SVG `.trophy-badge` from `D03V05.html`.
  - In core videos (`V02`), keep Gold/Diamond **short and tied directly to the topic** (*Gold = self-paced, Diamond = personalized*).
  - In outro videos (`V03`), include the **exact 4 Gold & Diamond slides** from `D03V05.html` + warm, non-pushy *Limited Seats / Limited-Time* CTA.

---

## 6. Bonus 3-Video Structure
- **`BxxV01.html` (7 slides — Intro):** Dark cover (image left) → Welcome → Overview → Prerequisite (*Health Reset Formula*) → Curiosity preview → One-sitting rule → Video 2 handoff.
- **`BxxV02.html` (Core Content):** Deep dive with real-life examples, scientific proof *before* the solution, clear visuals, and short Gold/Diamond bridge.
- **`BxxV03.html` (8 slides — Outro):** Congratulations cover → Pause & share biggest learning → Upgrade bridge → Exact 4 Gold & Diamond slides from `D03V05.html` → Final CTA.
