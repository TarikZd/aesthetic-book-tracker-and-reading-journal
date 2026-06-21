# 📋 Free Templates: Active Tasks — Aesthetic Book Tracker & Reading Journal

This document tracks all development tasks for this template, strictly adhering to the `AGENTS.md` protocol.

- `[ ]` uncompleted | `[/]` in progress | `[x]` completed

---

## 🏃 Current Sprint

### Local Filesystem Initialization
- [x] **T0: [DESIGN] Create Local Directory Structure and Apply Logo** — *(completed 2026-06-18 by Antigravity)*
  - **Changed:** Created subdirectories and copied `moorish_dev_logo.png` into `assets/`.
  - **Gotchas/Next Steps:** Proceed to T0.01.

### 🛠️ Refactoring & Build
- [ ] **[REFACTOR] | T0.01 | ⚡CRITICAL — Build Book Tracker Notion Template**
  - **Impact:** `/Aesthetic Book Tracker and Reading Journal/notion_screenshots/`, `/docs/`
  - **Details:**
    1. **[ARCHITECTURE]** Create `[DB] Backend`. Move `Books` database inside. Create Linked View on dashboard. Use a Gallery view for visual book covers.
    2. **[FORMULA]** Add `Reading Progress` property: `slice("▓▓▓▓▓▓▓▓▓▓", 0, round((prop("Pages Read") / prop("Total Pages")) * 10))`. Add `Days Since Started`: `dateBetween(now(), prop("Start Date"), "days") + " days"`.
    3. **[NAVIGATION]** Synced Block at top for Navigation Menu.
    4. **[FOOTER]** Synced Block at bottom (Traffic Footer) with Moorish Dev brand mention.
    5. **[SEO]** Toggle titled `[Admin] SEO Metadata` with SEO Title, Meta Description, 10 Keywords.
    6. **[BUTTON]** Add Button: "📖 Add Book".
    7. **[CALLOUT]** Gray Callout "How to Use": (1. Duplicate, 2. Add Books, 3. Log Reading Progress).
  - **Affiliate Check:** N/A

### 📄 Documentation
- [ ] **[CONTENT] | D5.01 | 🔴 HIGH — Populate `docs/Database_Schema.md`**
- [ ] **[CONTENT] | D5.02 | ⚠️ MEDIUM — Populate `marketing/Launch_Copy.md`**
- [ ] **[CONTENT] | D5.03 | ⚠️ MEDIUM — Populate `setup_guide/Setup_Guide.md`**

### 🚀 Launch
- [ ] **[MARKETING] | L5.01 | 🟢 LOW — Publish to Notion Template Gallery**

---

## Summary

| Phase | Tasks | Done | Remaining |
|-------|-------|------|-----------|
| Init & Structure | 1 | 1 | 0 |
| Build & Refactor | 1 | 0 | 1 |
| Documentation | 3 | 0 | 3 |
| Launch | 1 | 0 | 1 |
| **TOTAL** | **6** | **1** | **5** |

> **Priority Order**: T0.01 → D5.01 → D5.02 → D5.03 → L5.01
