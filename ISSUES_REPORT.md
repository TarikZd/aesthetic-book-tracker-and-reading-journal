# Template Audit & Friction Points — Aesthetic Book Tracker & Reading Journal

## 1. Logo Hosting Issue (Notion API)
- **Problem:** The Notion API does not support local file uploads for page icons.
- **Resolution:** Distribute `moorish_dev_logo.png` to `assets/`. User sets it as page icon manually.

## 2. Gallery View for Book Covers
- **Problem:** A Gallery view showing book cover images requires each book record to have a `Files & Media` property or a cover URL. The Notion API can create this property, but populating cover images requires manual upload per book or external URL.
- **Resolution:** Add a `Cover URL` (URL type) property to the Books database. Document in `setup_guide/Setup_Guide.md` that users should paste image URLs from Goodreads or Amazon.

## 3. Reading Progress Formula Division by Zero
- **Problem:** The progress bar formula `round((prop("Pages Read") / prop("Total Pages")) * 10)` will error if `Total Pages` is 0 or empty.
- **Resolution:** Guard with `if(empty(prop("Total Pages")) or prop("Total Pages") == 0, "📚 Not Started", ...)`.

## 4. Button Block API Limitation
- **Problem:** Notion's native Button blocks cannot be created via the public Notion API.
- **Resolution:** User must manually create the `📖 Add Book` button block.

## 5. Reading Streak Complexity
- **Problem:** Calculating a "consecutive reading days" streak requires filtering the database by date and checking for gaps — this is complex to automate fully via the API.
- **Resolution:** Provide a simplified "Last 7 Days" filter view as a proxy for streak tracking. Document advanced streak formula as a manual step.
