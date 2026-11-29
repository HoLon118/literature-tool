# Literature Organizer

A lightweight, front-end-only web tool for organizing research literature. No installation required: just open it in your browser.

🔗 **Live app:** https://holon118.github.io/literature-tool/

![Overview](images/01-overview.jpg)

## Features
- Search by title, author, keyword, or equipment
- Keyword tag filter with paper counts
- Sort by year (newest first) with a paper counter
- Switch between papers with the ← / → arrow keys
- Summary / abstract view with year, DOI link, and copy-citation (beta)
- Bookmark references to build your own reading list
- Delete unwanted references
- Add your own notes at the bottom of each reference page
- Dark mode

## Quick Start (Import References)
1. Open the app. The start screen shows the sample references.
2. Click the **Import JSON** button at the top right.

   ![Import button](images/02-import-button.jpg)

3. Upload a `.json` file (such as `sample-reference.json`) or paste JSON text directly.

   ![Import dialog](images/03-import-dialog.jpg)

> [!WARNING]
> **Importing replaces your entire database.** It does not add to your existing references. Anything that is not in the imported JSON, including your bookmarks and notes, will be removed.
>
> - To **add** papers: export a backup first, merge the new papers into the exported JSON, then import the merged file.
> - To **restore** a backup: import your latest `literature_database_YYYY-MM-DD.json`.

## Make Your Own reference.json
Ask an AI assistant (Gemini, ChatGPT, Claude, etc.). Attach the sample JSON and the paper PDF, then use a prompt like:

> Could you please write the JSON file following the format of the sample reference, and wrap it in a code block?


Copy the generated code block into a `.json` file, then import it as described above.

### How to merge new papers into your database
The exported backup is a JSON array: `[ {...}, {...} ]`.
1. Export a backup.
2. Open the exported file in a text editor.
3. Paste the new paper object(s) before the final `]`, with a comma after the previous last object.
4. Import the merged file.

You can also give both JSON files to an AI and ask it to merge them into one array without changing any existing entries.

## Backup & Restore
- Click **Export** to download your whole database as `literature_database_YYYY-MM-DD.json` (e.g., `literature_database_2026-11-29.json`).
- If your data is ever lost (cleared browser data, new device, new browser), click **Import** and select that file to restore everything.
- Importing replaces the current database, so always use your **latest** backup file.

## Data & Privacy
- All data is stored locally in your own browser (localStorage). Nothing is uploaded to any server.
- Data does not sync across devices or browsers, and it will be lost if you clear your browser data. Please back up regularly.

## Known Issues
- Importing a JSON replaces the entire database instead of adding to it. This is fine for restoring a backup, but when adding new references, combine them with your existing data into one JSON file first (or export a backup before importing).

## To-Do
- [ ] Edit reference content
- [ ] Merge on import instead of replacing
- [ ] Cloud storage for shared data

## Run Locally
Download `index.html` and open it in your browser. An internet connection is required to load Tailwind CSS and the icon library from their CDNs.

## Changelog
- **2026/11/06**: Added bookmarks, reference deletion, and a notes section. Fixed several bugs.
