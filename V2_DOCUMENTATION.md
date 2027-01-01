# SHC v2 Presentations — Links & Work Log

This document lists all live GitHub Pages links for the `v2/` presentations and logs changes/actions made in this repository.

> **Rule:** Original presentations at the repository root are **not modified**. All work applies only to `v2/` copies or new documentation files.

---

## Live `v2/` Presentation Links

Base URL: `https://coachtusharraut.github.io/SHC/v2/`

### Day 01 (D01) — Core
| # | Deck | Live Link |
| --- | --- | --- |
| 1 | `D01_V01_Orientation.html` | https://coachtusharraut.github.io/SHC/v2/D01_V01_Orientation.html |
| 2 | `D01_V02_Six_Step_Health_Model.html` | https://coachtusharraut.github.io/SHC/v2/D01_V02_Six_Step_Health_Model.html |
| 3 | `D01_V03_Self_Discovery_Starting_Point.html` | https://coachtusharraut.github.io/SHC/v2/D01_V03_Self_Discovery_Starting_Point.html |
| 4 | `D01_V04_90_Day_Goal_Card.html` | https://coachtusharraut.github.io/SHC/v2/D01_V04_90_Day_Goal_Card.html |
| 5 | `D01_V05_Community_Rules_and_Commitment.html` | https://coachtusharraut.github.io/SHC/v2/D01_V05_Community_Rules_and_Commitment.html |

### Day 02 (D02) — Core
| # | Deck | Live Link |
| --- | --- | --- |
| 6 | `D02_V01_Six_Foundational_Capabilities.html` | https://coachtusharraut.github.io/SHC/v2/D02_V01_Six_Foundational_Capabilities.html |
| 7 | `D02_V02_What_You_Eat.html` | https://coachtusharraut.github.io/SHC/v2/D02_V02_What_You_Eat.html |
| 8 | `D02_V03_Break_the_Sitting_Cycle.html` | https://coachtusharraut.github.io/SHC/v2/D02_V03_Break_the_Sitting_Cycle.html |
| 9 | `D02_V04_Work_With_Your_Body_Clock.html` | https://coachtusharraut.github.io/SHC/v2/D02_V04_Work_With_Your_Body_Clock.html |
| 10 | `D02_V05_Six_Acceleration_Tips.html` | https://coachtusharraut.github.io/SHC/v2/D02_V05_Six_Acceleration_Tips.html |

### Day 03 (D03) — Core
| # | Deck | Live Link |
| --- | --- | --- |
| 11 | `D03_V01_Sleep.html` | https://coachtusharraut.github.io/SHC/v2/D03_V01_Sleep.html |
| 12 | `D03_V02_Emotions.html` | https://coachtusharraut.github.io/SHC/v2/D03_V02_Emotions.html |
| 13 | `D03_V03_Environment.html` | https://coachtusharraut.github.io/SHC/v2/D03_V03_Environment.html |
| 14 | `D03_V04_Growth_Stages.html` | https://coachtusharraut.github.io/SHC/v2/D03_V04_Growth_Stages.html |
| 15 | `D03_V05_Next_90_Days.html` | https://coachtusharraut.github.io/SHC/v2/D03_V05_Next_90_Days.html |

### Bonus 01 (B01) — Indian Food Blueprint
| # | Deck | Live Link |
| --- | --- | --- |
| 16 | `B01_V01_Intro.html` | https://coachtusharraut.github.io/SHC/v2/B01_V01_Intro.html |
| 17 | `B01_V02_Core_Content.html` | https://coachtusharraut.github.io/SHC/v2/B01_V02_Core_Content.html |
| 18 | `B01_V03_Implementation_Outro.html` | https://coachtusharraut.github.io/SHC/v2/B01_V03_Implementation_Outro.html |

### Bonus 02 (B02) — Food Labels & Grocery
| # | Deck | Live Link |
| --- | --- | --- |
| 19 | `B02_V01_Intro.html` | https://coachtusharraut.github.io/SHC/v2/B02_V01_Intro.html |
| 20 | `B02_V02_Decode_Food_Labels.html` | https://coachtusharraut.github.io/SHC/v2/B02_V02_Decode_Food_Labels.html |
| 21 | `B02_V03_Practical_Grocery_Shopping.html` | https://coachtusharraut.github.io/SHC/v2/B02_V03_Practical_Grocery_Shopping.html |

### Bonus 03 (B03) — Desk Job Movement
| # | Deck | Live Link |
| --- | --- | --- |
| 22 | `B03_V01_Desk_Job_Movement_Intro.html` | https://coachtusharraut.github.io/SHC/v2/B03_V01_Desk_Job_Movement_Intro.html |
| 23 | `B03_V02_Build_Your_Movement_Menu.html` | https://coachtusharraut.github.io/SHC/v2/B03_V02_Build_Your_Movement_Menu.html |
| 24 | `B03_V03_Make_It_a_Routine.html` | https://coachtusharraut.github.io/SHC/v2/B03_V03_Make_It_a_Routine.html |

---

## Work Log

### 2027-01-01
- **Analyzed `Coachtusharraut/SHC`:** Verified 24 original presentations (347 slides) and 24 `v2/` copies with bottom-right camera safe zone CSS override (`480px × 280px`).
- **Noted existing gaps:** No root `index.html`, no `README.md`, `D03_V05_Next_90_Days.html` lacks `.webcam-safe`, speaker notes missing in 9 of 15 `D01–D03` decks, `D01_V01` & `D01_V02` ~720 KB each due to 12 embedded `data:image/` URIs.
- **Created `V2_DOCUMENTATION.md`:** Documented all 24 live `v2/` GitHub Pages links and initialized this work log.
- **Originals untouched:** Zero modifications made to any root HTML presentation files.
- **Updated `v2/D01_V02_Six_Step_Health_Model.html` (content alignment):** Kept `.webcam-safe` at its full **`410px × 265px`** (`bottom: 18px; right: 18px`) without reducing the video area. Aligned `.slide:not(.cover) .content`, `.slide .footer`, and cover bottom elements to `right: 452px` (`max-width: 1388px`) so no text or cards overlap the lower-right video window. Headers/titles remain full width. All wording, colours, artwork, root originals (`v1`), and `v2/D01_V01_Orientation.html` left untouched.
- **Clean rebuild of all 24 `v2/` presentations from `v1` originals:** Deleted all `v2/*.html`, copied all 24 root `*.html` files fresh into `v2/` (leaving `v1` originals untouched and keeping `v2/shc-logo.jpg`). Applied **only** a single `<style id="shc-v2-clean-layout">` block to all 24 decks:
  - Lower-right video safe zone: `.webcam-safe` at `410px × 265px` (`bottom: 18px; right: 18px`).
  - Content & footer aligned cleanly left of the video (`right: 452px; max-width: 1388px`).
  - Consistent branding: `.brand-row .logo-box` fixed at `56px × 56px` with `object-fit: contain`, filled all **323** empty logo boxes with `shc-logo.jpg`, and added `<div class="webcam-safe" aria-hidden="true"></div>` to `v2/D03_V05_Next_90_Days.html`.
  - Verified **24/24** `v2/` decks pass checks with zero other changes.
- **Updated `v2/index.html`:** Added a **"Video Only · Presentation Not Required"** badge on the Day 03 (`D03`) section and subtly muted/dashed its 5 cards so it is clear no deck is needed (links remain intact).
- **Checked cover slide backgrounds:**
  - **Light / ivory covers:** `D01_V01–V03`, `D02_V01–V02`, `D02_V04–V05`, `D03_V04`, `B01_V01–V02`
  - **Dark / navy (`#0B2438`) covers:** `D01_V04–V05`, `D02_V03`, `B01_V03`, `B02_V01–V03`, `B03_V01–V03`
  - Left cover themes untouched to avoid contrast issues on nested white text/pills/SVGs inside the navy decks.
- **Restored original `v1` logo sizing across all 24 `v2/` decks:** Removed the **323** injected `<img src="shc-logo.jpg">` tags and removed the `56px × 56px` `.logo-box` CSS override inside `#shc-v2-clean-layout`. Every deck now uses its original top-left logo size (`142px–154px`). Lower-right video safe zone (`410px × 265px`) and `right: 452px` content/footer alignment remain intact.
