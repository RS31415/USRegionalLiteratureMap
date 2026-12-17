# BLUEPRINT — Story Atlas: Read Beyond Your Region

## Purpose
A book map that helps high school students (grades 9–12) who love one region's stories find books from other U.S. regions with a similar reading level and style.

## Users & flow
- **Users:** high school students (grades 9–12), on their own or in an ELA class; teachers who demo it or edit the catalog.
- **Device:** laptop or desktop browser.
- **Flow:**
  1. Search or filter a built-in catalog of 189 American books (every region has at least ¾ as many books as the largest) (popular curriculum titles, frequently challenged books, and special picks) and check off the ones the student has read and enjoyed.
  2. A map shows where each story takes place (● dots, colored by region).
  3. A tally shows "You've explored X of 10 regions."
  4. Suggestions show the best-matching book from each region the student *hasn't* read yet (★ on the map), with:
     - why it matches (shared style tags plus the reading level compared to a book they liked)
     - that region's "hallmarks," meaning what makes its literature distinctive
  5. Category buttons switch the suggestions between **Best matches**, **💎 Hidden Treasures** (acclaimed but less-read), **⚡ Page-Turners** (fun, fast-paced), and **🎓 Next Level** (a step above high school reading). Every region has at least two picks in each category.
  6. **Create Region and Reading Profile!** (button under the reading list) shows: books read, regions explored, usual reading level, favorite styles, the home region (most-read, ties shown), the regions with no books yet, and a 5-book **Where To Go Next** list with at least one Next Level, one Hidden Treasure, and one Page-Turner, spread across different regions with unexplored regions first. The profile can be printed.
  7. Buttons: "Show on map," "Another pick from this region," and "I've read this."
- **What students walk away with:** a short, personal "next reads" list from new regions.
- **Memory between visits:** none in v1. Nothing is saved or sent anywhere.

## Pathway
A single `index.html` (HTML/CSS/JS) published on GitHub Pages.
- Map: the free Leaflet library plus the free OpenStreetMap map background, with credit shown on the map. No API key is needed.
- If the map can't load (for example, offline), the lists and suggestions still work.

## How matching works (simple and editable)
- Each book has: setting, latitude/longitude, region, level (1 Accessible / 2 Moderate / 3 Challenging / 4 Advanced), form, and 2–5 style tags.
- Similarity is the share of style tags two books have in common, minus a small penalty for each step of difference in reading level.
- Category membership lives in the `CATEGORIES` lists (by exact title). Next Level books are automatically treated as Advanced, and their level gap isn't penalized.
- Only books from regions the student hasn't read yet are suggested. Once every region is covered, it suggests from anywhere.

## v1 must-haves
- Catalog with search, region filter, sample reader, and clear button
- Map with read books and suggestions
- Region tally
- Suggestion cards with explanations and region hallmarks
- Keyboard-usable, readable contrast, text labels (not color alone)

## Later ideas
- "Stretch me" reading-level control
- Printable "reading passport"
- Teacher-editable catalog loaded from a spreadsheet/CSV
- Shaded region outlines on the map
- Optional save-on-this-device (localStorage)

## Look & feel
Clean and warm: paper-colored background, white cards, one color per region (always paired with the region's name). Plain-language labels.

## Privacy
- No logins, no student data, no tracking.
- The catalog is built in.
- The only outside requests are for the map library and map images.

## Test plan
1. Click **Try a sample** → 3 Southern books show on the map. The tally says 1 of 10. Suggestions come only from the other 9 regions.
2. Check a book from a new region → that region disappears from the suggestions and the tally goes up.
3. Click **Another pick** → a different book from the same region appears.
4. Click **Show on map** → the map shows that book's ★ marker.
5. Use only the keyboard (Tab/Space/Enter) → you can check books and use every button.
6. Turn off Wi-Fi and reload → the map shows a friendly message and suggestions still work.
