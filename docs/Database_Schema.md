# 🗄️ Database Schema: Aesthetic Book Tracker & Reading Journal

---

## Primary Database: Books

| Property Name | Type | Purpose |
| --- | --- | --- |
| **Title** | `Title` | Book title. |
| **Author** | `Text` | Author's full name. |
| **Genre** | `Select` | `Fiction`, `Non-Fiction`, `Self-Help`, `Fantasy`, `Biography`, `Sci-Fi`, `Business`. |
| **Status** | `Select` | `📥 Want to Read`, `📖 Reading`, `✅ Finished`, `⏸️ Paused`. |
| **Rating** | `Select` | `⭐`, `⭐⭐`, `⭐⭐⭐`, `⭐⭐⭐⭐`, `⭐⭐⭐⭐⭐`. |
| **Pages Read** | `Number` | Current page you're on. |
| **Total Pages** | `Number` | Total pages in the book. |
| **Reading Progress** | `Formula` | Visual progress bar. |
| **Start Date** | `Date` | When you started reading. |
| **Finish Date** | `Date` | When you finished (or target date). |
| **Days Reading** | `Formula` | Days since you started. |
| **Cover URL** | `URL` | Link to book cover image (e.g., from Goodreads). |
| **My Review** | `Text` | Personal notes, highlights, or review. |
| **Recommended By** | `Text` | Who suggested this book. |

## Formula 2.0 Logic — Reading Progress Bar
```javascript
if(
  empty(prop("Total Pages")) or prop("Total Pages") == 0,
  "📚 Not Started",
  slice("▓▓▓▓▓▓▓▓▓▓", 0, round((prop("Pages Read") / prop("Total Pages")) * 10)) +
  slice("░░░░░░░░░░", 0, 10 - round((prop("Pages Read") / prop("Total Pages")) * 10)) +
  " " + format(round((prop("Pages Read") / prop("Total Pages")) * 100)) + "%"
)
```

## Formula 2.0 Logic — Days Reading
```javascript
if(
  empty(prop("Start Date")),
  "Not started",
  format(dateBetween(now(), prop("Start Date"), "days")) + " days"
)
```

## Architectural Notes
- **Vault Method:** Books database resides in `[DB] Backend`. Dashboard uses a Gallery Linked View for visual book covers.
- **Recommended Views:** Gallery (book covers), `📖 Currently Reading` (filtered by Status = Reading), `✅ Finished` (filtered by Status = Finished, sorted by Finish Date).
