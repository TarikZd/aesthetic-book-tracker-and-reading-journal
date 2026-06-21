# 📖 Start Here: Aesthetic Book Tracker & Reading Journal

Welcome to the **Aesthetic Book Tracker & Reading Journal** by **Moorish Dev**. Add your first book in under 60 seconds.

---

## ⚡ Quick Start (60 Seconds)

1. **Duplicate this template** → Click `Duplicate` in the top-right corner.
2. **Add a book** → Click "📖 Add Book", enter the title, author, and total page count.
3. **Update your progress** → As you read, update `Pages Read`. The progress bar fills automatically.
4. **Rate & review** → When finished, set your ⭐ rating and write a quick review.

---

## 🏗️ Architecture Overview

| Location | What's Here |
| --- | --- |
| **Main Dashboard** | Gallery view of books + Linked Views by status |
| **`[DB] Backend`** | Raw `Books` database |

---

## ✍️ Manual Setup Steps (Required)

### Step 1: Verify the Reading Progress Formula
1. Open `[DB] Backend` → `Books` database.
2. Click `Reading Progress` → **Edit Property** → Verify type is `Formula`.
3. If not, paste:
```javascript
if(
  empty(prop("Total Pages")) or prop("Total Pages") == 0,
  "📚 Not Started",
  slice("▓▓▓▓▓▓▓▓▓▓", 0, round((prop("Pages Read") / prop("Total Pages")) * 10)) +
  " " + format(round((prop("Pages Read") / prop("Total Pages")) * 100)) + "%"
)
```

### Step 2: Set Up the Gallery View
1. On the main dashboard Linked View → `+ Add a view` → `Gallery`.
2. Set Card Preview to `Cover URL` (or Page Cover).
3. Name this view `📚 My Library`.

### Step 3: Create the Button Block
1. On the main dashboard, type `/button`.
2. Label it `📖 Add Book`. Configure it to add a new page in the Books database.

---

## 🎨 Customization Tips
- **Add book covers**: Paste the Amazon or Goodreads image URL into the `Cover URL` field.
- **Create a Reading Challenge**: Add a `Year` filter to count how many books you've read this year.
- **Export your list**: Share your "Finished" view publicly as a recommended reading list.

---

*Built by Moorish Dev | Last Updated: June 2026*
