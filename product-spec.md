# Product Spec — Double Materiality Matrix 2025 – The Corporate

**Version:** 1.0
**Date:** 12 November 2026
**Author:** Researcher (name not provided during the interview — see Section 15)
**Status:** Confirmed
> The Tool Architect sets this to **Confirmed** when the builder confirms the Phase 10 summary. The Project Governor will not accept a spec in any other status.

---

> **How to use this template**
> Fill in every section that applies to your tool. Sections marked **CONDITIONAL** can be skipped if the condition does not apply. Text in `[brackets]` is a placeholder — replace it. When complete, this document is handed to the Project Governor skill to produce a CLAUDE.md. For Tier 2 and Tier 3 tools, Claude Code builds all Supabase infrastructure via MCP during the build session using the information in this spec. A Supabase QA skill can be used after the build to verify the setup.

---

## Section 1 — Tool Summary

**Tool name:** Double Materiality Matrix 2025 – The Corporate

**What it does:** Displays The Corporate's 16 material ESG topics as dots on a two-axis matrix (Financial Materiality horizontal, Impact Materiality vertical, both 1.0–5.0) over four colour-coded background zones (Highly Material, Material, Watch List, Not Material). Three buttons filter the dots by category (Environmental, Social, Governance), and a button downloads the chart as an image.

**Who uses it:** One person only — the builder, a researcher working on The Corporate's 2025 Double Materiality Assessment. It is opened from a hosted link and used for training purposes.

**Why it exists:** The Corporate has already completed its assessment: the strategy, thresholds, 16 material topics and aggregated stakeholder scores are all final. The matrix is the one missing deliverable, turning the aggregated scores into a single clear picture of which topics fall into which materiality zone.

**Build status:** First build — no prior version.

---

## Section 2 — Classification

This section defines the architecture of the tool. Every downstream decision follows from this.

### Data Model

**Decision:** D1

| Label | What it means | This tool? |
|-------|--------------|-----------|
| D1 — Hardcoded | All data is written into the code by the developer. Users cannot input anything that persists. The tool displays what the developer put in. | Yes |
| D2 — Session | Data enters the tool during use and disappears when the tab closes. No database. Covers both uploaded files and form inputs. | No |
| D3 — Persisted | Data is written to a database and survives after the session ends. Supabase is required. | No |

**Reason:** The 16 topics and their scores are final and fixed; they are written into the tool by the builder and users never enter or save anything.

**D3 is triggered if any of the following are true — check all that apply:**
- [ ] Data must be retrievable after the session ends
- [ ] Multiple sessions contribute to the same dataset
- [ ] An audit trail or history is needed
- [ ] Data submitted by one person must be visible to another
- [ ] Results must be accessible via a URL after the session ends
- [ ] Files uploaded by users must be stored and retrievable later

(None apply. The hosted link serves the same fixed page; no user-generated data is stored.)

---

### Access Model

**Decision:** A1

| Label | What it means | This tool? |
|-------|--------------|-----------|
| A1 — Public | Anyone with the URL can use it. No login, no account required. | Yes |
| A2 — Authentication | Users must log in. All logged-in users see the same thing and have the same permissions. | No |
| A3 — Authorization | Users must log in and have different roles. Different roles see different data or have different permissions. | No |

**Reason:** No login is required; anyone with the link can open it. The builder confirmed this is acceptable because the tool is for training purposes, even though the source documents are marked "Confidential | 2025".

> **Promotion rule:** Auth requires a database. If the access model is A2 or A3, the data model is D3 — even when all displayed content is fixed. D1/D2 combined with A2/A3 are not valid classifications; they resolve to D3.

---

### Tier

**Tier:** 1

| Tier | D+A combination | Stack | Deployment |
|------|----------------|-------|------------|
| 1 | D1+A1 or D2+A1 | Netlify only | Netlify |
| 2 | D3+A1 | Netlify + Supabase (no auth) | Netlify |
| 3 | D3+A2 or D3+A3 | Netlify + Supabase (auth + RLS) | Netlify |

---

### Standalone or Stack

**This tool is:** Standalone — it does not share a database with any other tool.

---

## Section 3 — Arms

Arms are capabilities added to the tool. They do not change the tier.

---

### AI API Arm

**Active:** No

---

### Export Arm

**Active:** Yes

| Detail | Answer |
|--------|--------|
| Format | PNG image only (no CSV, no PDF) |
| What is exported | A "Download image" button saves the matrix as a PNG. The image contains: the header (The Corporate / Double Materiality 2025), the chart exactly as currently displayed (zones, axes, and only the dots of the categories currently switched on), the zone legend, and the numbered key (01–16) so that the numbers inside the dots can be read without the page. The key shows only the topics of the categories currently switched on. File name: `double-materiality-matrix-2025.png`. Rendered at 2x resolution for sharp use in slides and reports, on a solid white background (no transparency). The export runs entirely in the browser; nothing is sent to a server. |
| PDF design intent | Not applicable — PDF is not exported. |

---

### Email Arm

**Active:** No

---

### Scheduled Automation Arm

**Active:** No

---

## Section 4 — Stack and Deployment

### All Tiers

| Detail | Answer |
|--------|--------|
| Frontend framework | HTML/CSS/JS (simple, single-view, minimal interaction). One page, no build step, no external libraries or CDN links. The chart is drawn as inline SVG by JavaScript so the PNG export (SVG → canvas → PNG) is reliable. Use a system font stack so fonts render identically in the exported image. |
| Deployment target | Netlify (all tiers) |
| Netlify MCP | Not active — deployment will be done manually. The builder deploys by dragging and dropping the project folder onto Netlify. The folder must therefore be self-contained, with `index.html` at its root and every other file referenced by relative path. |

**GitHub — pre-build requirement for all Tier 1, 2, and 3 tools:**
The user creates the GitHub repo before the first Claude Code session. The product-spec.md, CLAUDE.md, and PROGRESS.md must be uploaded to the repo root before Claude Code opens. Claude Code assumes the repo exists, commits changes regularly, and pushes to main. It does not create or configure the repo.

(The builder's chosen route to the live link is manual drag-and-drop deployment of the finished folder, not a GitHub-to-Netlify connection. Claude Code must keep the finished site folder drag-and-drop ready.)

---

## Section 5 — Data Architecture

Not applicable — Data Model is D1 (no database). The fixed dataset embedded in the tool is listed below.

**Embedded dataset (16 topics) — source: `Materiality_Aggregated_Scores.xlsx`, sheet "Aggregated"; numbering from `ESG_Material_Topics_The_Corporate.docx`.** The values must be copied exactly as given and displayed to two decimal places.

| # | Topic | Category | Financial score (x) | Impact score (y) |
|---|-------|----------|--------------------|------------------|
| 01 | GHG Emissions (Scopes 1, 2, 3) | E | 4.26 | 4.10 |
| 02 | Energy Management & Renewable Transition | E | 3.45 | 3.29 |
| 03 | Water Stewardship | E | 2.91 | 2.69 |
| 04 | Hazardous Materials & Chemical Management | E | 3.80 | 3.35 |
| 05 | Waste Generation & Circular Economy | E | 2.85 | 2.65 |
| 06 | Upstream Supply Chain Emissions (Scope 3 Cat. 1) | E | 4.31 | 4.16 |
| 07 | Air Quality & Process Emissions | E | 2.50 | 2.55 |
| 08 | Product End-of-Life & E-Waste | E | 3.61 | 3.30 |
| 09 | Occupational Health & Safety | S | 3.61 | 3.34 |
| 10 | Labor Rights & Working Conditions | S | 3.64 | 3.41 |
| 11 | Responsible Minerals Sourcing | S | 4.44 | 4.35 |
| 12 | Community Impact & Local Employment | S | 1.93 | 1.91 |
| 13 | Workforce Development & Skills | S | 2.54 | 2.64 |
| 14 | Diversity, Equity & Inclusion | S | 1.87 | 1.89 |
| 15 | ESG Governance & Board Accountability | G | 2.80 | 2.69 |
| 16 | Multi-Jurisdictional Regulatory Compliance & Ethics | G | 4.36 | 4.06 |

Category counts: 8 Environmental, 6 Social, 2 Governance = 16.

---

## Section 6 — Access and Permissions

Not applicable — Access Model is A1 (no login, no roles).

---

## Section 7 — GDPR

Not applicable — this section is mandatory only for D3 tools. This tool is D1: it has no database and collects no personal data through forms or uploads.

---

## Section 8 — Screen and UI Structure

### Double Materiality Matrix (the only view)

- **Purpose:** Show where each of the 16 material topics falls on the double materiality matrix and in which zone, with category filters and an image download.
- **What is visible:**
  - **Header:** "The Corporate" (company name) and the chart title "Double Materiality 2025". Clean and professional: white background, dark navy text, thin divider line below. No logo file is available, so no logo is shown.
  - **Filter buttons** above the chart: three toggle buttons, Environmental, Social, Governance. Each shows its category colour (dark green, dark amber/gold, dark red) as a small swatch or dot and a clear on/off state (on = filled, off = outlined/greyed). All three start ON.
  - **Download button:** "Download image".
  - **The chart:**
    - Horizontal axis: "Financial Materiality" (scale 1.0 to 5.0). Vertical axis: "Impact Materiality" (scale 1.0 to 5.0). Gridlines and tick labels at each whole number, plus the threshold values 2.0, 3.0 and 3.5 marked so the zone boundaries can be read.
    - Four background zones, drawn as light, soft tints so the dots stay clearly visible: **Highly Material** (light red), **Material** (light orange), **Watch List** (light gray), **Not Material** (gray, slightly darker than Watch List). Each zone carries its name as a label placed where it does not cover dots (e.g. at the outer corner or edge of the zone).
    - Zone shapes: Highly Material is the top-right square (x ≥ 3.5 and y ≥ 3.5). Material is the L-shaped band of x ≥ 3.0 or y ≥ 3.0 that is not Highly Material. Watch List is the L-shaped band of everything else except Not Material. Not Material is the bottom-left square (x < 2.0 and y < 2.0). Zone drawing must follow Section 9 exactly.
    - 16 dots at their true (x, y) positions: very dark colours with a white outline, so they stay readable on every zone. Dark green = Environmental, dark amber/gold = Social, dark red = Governance. The topic number (01–16) is shown inside each dot in white.
  - **Zone legend:** the four zones with their colours and threshold rules in short form (e.g. "Highly Material: both axes ≥ 3.5").
  - **Category legend:** E = Environmental, S = Social, G = Governance with colour swatches (can be combined with the filter buttons).
  - **Numbered key** beside the chart (below it on narrow screens): the 16 topics numbered 01–16, grouped under Environmental, Social and Governance, each with its colour swatch, number and full topic name.
- **User actions:**
  - Click a category button to hide or show all dots of that category. The axes and zones never change when filtering. Hidden categories are also dimmed or hidden in the numbered key.
  - Hover over a dot to see a tooltip with: topic number and full name, category, Financial score, Impact score, and its zone (e.g. "Highly Material"). The hovered dot is brought to the front and slightly enlarged.
  - Hover over a row in the numbered key to highlight the matching dot on the chart (see Section 15, item 2).
  - Click "Download image" to save the PNG (see Section 3, Export Arm).
- **What happens next:** Nothing leaves the page. Filtering and hovering change only what is displayed. If all three categories are switched off, the chart shows the empty zones with a short message: "Select a category to show topics." The image download is still available and exports the empty chart.

**Overlapping dots (known, intended behaviour):** Several topics have almost identical scores (for example 08 and 09 at 3.61 / 3.30 and 3.61 / 3.34; 03 and 05; 07 and 13; 12 and 14). Dots must always be drawn at their true coordinates and never moved to avoid overlap. To keep them readable: use a modest dot size (about 8–9 px radius on a plot at least ~700 px wide), a white outline, and the hover/front-bring behaviour above. Claude Code must not alter any score or position to reduce overlap.

---

## Section 9 — Logic and Calculations

**What is calculated or scored:** The zone (classification) of each topic, derived from its Financial and Impact scores according to the Materiality Threshold Definitions approved by the Double Materiality Working Group on 2 April 2026. The scores themselves are already final and are not recalculated.

**Inputs:** For each topic, `financial_score` (x) and `impact_score` (y), on a 1.0–5.0 scale.

**Formula or rules:** Evaluate top-down. The first matching classification applies (the priority rule: a strong score on one axis cannot be overridden by a weak score on the other).

1. **Highly Material** — financial ≥ 3.5 AND impact ≥ 3.5.
2. **Material** — financial ≥ 3.0 OR impact ≥ 3.0 (and not Highly Material).
3. **Watch List** — neither score reaches 3.0, and at least one score is in the range 2.0–2.9 (i.e. at least one score ≥ 2.0).
4. **Not Material** — both scores below 2.0.

All comparisons use the stored value with "greater than or equal" at the boundary (a score of exactly 3.5 counts as at or above 3.5). The zone is always computed in code from the scores, never typed in by hand, and is used for the dot tooltip. The background zone drawing must use the same boundaries (2.0, 3.0, 3.5).

**Worked example from the strategy document:** Financial 3.3, Impact 2.5 → Material, because the Financial score clears 3.0.

**Output:** One classification per topic (Highly Material / Material / Watch List / Not Material), shown in the tooltip, and the visible zone each dot sits in. Expected results with the data in Section 5:

| Zone | Count | Topics |
|------|-------|--------|
| Highly Material | 4 | 01 GHG Emissions; 06 Upstream Supply Chain Emissions; 11 Responsible Minerals Sourcing; 16 Multi-Jurisdictional Regulatory Compliance & Ethics |
| Material | 5 | 02 Energy Management; 04 Hazardous Materials; 08 Product End-of-Life; 09 Occupational Health & Safety; 10 Labor Rights |
| Watch List | 5 | 03 Water Stewardship; 05 Waste Generation; 07 Air Quality; 13 Workforce Development; 15 ESG Governance |
| Not Material | 2 | 12 Community Impact & Local Employment; 14 Diversity, Equity & Inclusion |

Total: 4 + 5 + 5 + 2 = 16.

**Edge cases:**
- Scores outside the 1.0–5.0 range are not expected. If one is ever entered, the tool must not silently clip it: it must show a visible error rather than drawing a dot in the wrong place.
- A score of 1.0–1.99 on one axis with the other in 2.0–2.99 is Watch List (at least one axis scores 2.0 or above and neither reaches 3.0).
- Filtering never changes a topic's classification, the axes or the zones.
- All categories off: see Section 8.

---

## Section 10 — Brand and Visual Direction

**Brand reference:** No brand file — described below.

- **Primary colour:** Dark navy for header text and headings (suggested `#14213D`).
- **Secondary colour:** None. No brand colours were provided.
- **Font:** System sans-serif font stack (also keeps the PNG export consistent).
- **Logo:** Not available. The company name "The Corporate" appears as text in the header.

**Visual feel:** Clean, professional and corporate. White page, generous spacing, thin lines, no decoration. The chart is the focus.

**Colours specified by the builder:**
- Zones (soft tints so the dots stay visible): Highly Material = light red, Material = light orange, Watch List = light gray, Not Material = gray (distinguishable from Watch List). Suggested values: `#F6C9C4`, `#FBD9B3`, `#EEF0F2`, `#CDD2D8`.
- Dots (very dark, on the light zones): Environmental = dark green, Social = dark amber/gold (a dark yellow), Governance = dark red. Suggested values: `#14532D`, `#A16207`, `#991B1B`. These may be adjusted slightly, but they must stay very dark, clearly distinguishable from each other, and carry a white outline and white number so they read on every zone.

**Reference or inspiration:** None provided.

---

## Section 11 — API and Credentials

No external services. The tool makes no API calls and needs no keys, accounts or environment variables.

| Service | What it does in this tool | Key required | Where key is stored |
|---------|--------------------------|-------------|-------------------|
| None | — | None | — |

> **Security rule — no exceptions:** No API key, token, password, or credential may appear in any HTML file, any JavaScript file, or any file committed to GitHub. Claude Code must enforce this regardless of tier or context.

**Credentials readiness:** No credentials are needed for any arm.

---

## Section 12 — Out of Scope — Phase 2

Claude Code will not build anything listed here.

| Deferred feature | Reason it is deferred |
|-----------------|----------------------|
| Login or password protection | Not needed: the tool is for training purposes and the builder accepts an open link |
| Editing scores or topics on the page, or uploading data | Scores are final; changing them means editing the tool's data, not a user feature |
| CSV or PDF export | Only a PNG image download was requested |
| Per-stakeholder views (employees, suppliers, investors, customers) | Only the final blended scores are provided; not needed to validate the matrix |
| Database, user accounts, saving state | No persistence needed (D1 tool) |
| Brand styling (logo, brand colours, brand font) | No brand assets provided yet; a neutral professional style is used |
| Automatic Netlify deployment (Netlify MCP) | Builder deploys manually by drag and drop for now |

---

## Section 13 — Acceptance Criteria

| # | What to verify | Expected result | Done? |
|---|---------------|-----------------|-------|
| 1 | Page loads from `index.html` with no network access or external libraries | Header, filter buttons, chart, legends and numbered key all render | [ ] |
| 2 | Header | Shows "The Corporate" and "Double Materiality 2025" | [ ] |
| 3 | Axes | Horizontal "Financial Materiality" and vertical "Impact Materiality", both 1.0–5.0, with ticks at whole numbers and at 2.0, 3.0 and 3.5 | [ ] |
| 4 | Zones | Four zones with the shapes in Section 8 and the boundaries 2.0 / 3.0 / 3.5, each labelled; colours red, orange, light gray and gray as specified | [ ] |
| 5 | Data | Exactly 16 dots at the Section 5 coordinates (spot-check: 11 Responsible Minerals at 4.44 / 4.35; 14 DEI at 1.87 / 1.89) | [ ] |
| 6 | Dot colours | 8 dark green (E), 6 dark amber/gold (S), 2 dark red (G), each with a white outline and the topic number inside | [ ] |
| 7 | Zone classification | Tooltip zones match the Section 9 table: 4 Highly Material, 5 Material, 5 Watch List, 2 Not Material | [ ] |
| 8 | Filter buttons | Clicking Environmental, Social or Governance hides/shows exactly that category's dots; axes and zones do not move; all three start on; at all three off, the "Select a category" message appears | [ ] |
| 9 | Tooltip | Hovering a dot shows number, full name, category, both scores and zone | [ ] |
| 10 | Numbered key and legends | Key lists topics 01–16 grouped E/S/G with full names; zone legend and category legend are present; hovering a key row highlights its dot | [ ] |
| 11 | Overlapping dots | Close dots (e.g. 08 and 09) stay at true positions, are distinguishable by outline, and the hovered dot comes to the front | [ ] |
| 12 | Image download | Button saves `double-materiality-matrix-2025.png` at 2x, white background, containing header, chart, zone legend and key, and reflecting the current filter state | [ ] |
| 13 | Readability | Dark dots and white numbers read clearly on every zone color | [ ] |
| 14 | Layout | Works on a normal desktop browser window with no horizontal scrolling; the key moves below the chart on narrow screens | [ ] |
| 15 | Deployment | The site folder (with `index.html` at its root) is ready for drag-and-drop deployment to Netlify, and the live link loads correctly | [ ] |
| 16 | No credentials | No keys, tokens or secrets in any file | [ ] |

---

## Section 14 — Build Path

**This tool's tier:** Tier 1

---

### Pre-build steps — complete these before opening Claude Code

These steps apply to all tiers. Do not open Claude Code until every applicable item is checked.

- [ ] Tool Architect skill — interview complete, this spec is written and confirmed by the builder
- [ ] Project Governor skill — CLAUDE.md and PROGRESS.md produced from this spec
- [ ] GitHub repo created by the builder
- [ ] product-spec.md uploaded to the GitHub repo root
- [ ] CLAUDE.md uploaded to the GitHub repo root
- [ ] PROGRESS.md uploaded to the GitHub repo root
- [ ] Brand skill file uploaded to the GitHub repo root (not applicable — no brand file)
- [ ] Netlify connected to the GitHub repo (not applicable — Netlify MCP is not active and the builder deploys by drag and drop)
- [ ] All credentials identified and ready (not applicable — none needed)
- [ ] Source files kept available for reference: `Materiality_Aggregated_Scores.xlsx`, `ESG_Material_Topics_The_Corporate.docx`, `Stakeholder_Engagement_Strategy_The_Corporate.docx`

> Claude Code organizes these files into the correct folder structure (docs/, .claude/skills/) automatically at the start of the first session.

---

### Tier 1 — build session

- [ ] Open Claude Code in the project folder
- [ ] Claude Code runs First Session Setup: creates docs/, moves reference files (no brand skill to install)
- [ ] Claude Code reads product-spec.md, CLAUDE.md, and PROGRESS.md
- [ ] Claude Code builds the tool
- [ ] Test locally before deploying (check every row of Section 13)
- [ ] **Netlify MCP not active:** the builder deploys manually by dragging and dropping the finished site folder onto Netlify; no environment variables are needed

---

## Section 15 — Open Questions

| Question | Who answers it | Blocking? |
|----------|---------------|-----------|
| Author name: the builder did not give a name during the interview. Replace "Researcher" in the header of this spec. | Builder | No — can resolve during build |
| Two small details were added by the architect and not explicitly confirmed: (1) hovering a row in the numbered key highlights its dot; (2) the PNG includes the numbered key and respects the active filter. Keep or remove. | Builder | No — can resolve during build |
| Overlapping dots: five groups of topics sit almost on top of each other at true coordinates (e.g. 08/09, 03/05, 07/13, 12/14). If hover and outlines are not enough once built, the builder may want a larger plot or a zoom option (currently out of scope). | Builder, after first look at the build | No — can resolve during build |

---

## Section 16 — Tool Version History

| Version | Date | What changed in the tool |
|---------|------|--------------------------|
| v1.0 | 12 November 2026 | Initial build |

---

*This spec is written for Claude Code. It assumes zero prior context. Every decision, rule, and requirement must be explicit enough that the builder can hand this document to Claude Code without a single verbal explanation.*
