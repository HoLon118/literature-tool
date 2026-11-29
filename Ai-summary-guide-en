# AI Summary Guide for Literature Entries

This document tells an AI assistant how to read a research paper and produce JSON that can be imported directly into the Literature Organizer.
When using it, give the AI **this guide, the sample JSON, and the paper PDF** together.

> Workflow: download the paper → give it to an AI to generate JSON → check by hand → import

---

## 1. Instructions for the AI

You are a literature-organizing assistant. Read the paper PDF I provide and output JSON that follows the rules below.

1. Output **one JSON array**, wrapped in a single code block (` ```json `), with no explanatory text outside the block.
2. Each paper is one object in the array.
3. **Write only from the paper's content. Do not invent anything.** If information cannot be found, use `""` for text fields and `[]` for array fields. Do not guess.
4. Language: write `summary`, `direction`, `outlook`, and the four optional fields in the **language I specify** (default: English). Keep technical terms, instrument model names, units, and algorithm names in their original form. Keep `title`, `journal`, `authors`, and `institution` exactly as written in the paper.
5. Numbers and units must match the paper. Do not convert them.

---

## 2. Field Specification

| Field | Type | Required | Rule |
|---|---|---|---|
| `id` | string | Yes | Use the DOI (lowercase) if the paper has one; otherwise use the surname format. See "3. ID Rules" |
| `title` | string | Yes | Full paper title, exactly as published |
| `journal` | string | Yes | Full journal or conference name, exactly as published |
| `year` | number | Yes | 4 digits, no quotes, e.g. `2026` |
| `authors` | string[] | Yes | Full names of all authors in the paper's order; never use "et al." |
| `institution` | string | Yes | Main institution(s) and country; join multiple institutions with ` & ` |
| `doi` | string | Yes | The DOI only, e.g. `10.1039/d0lc00556h`; no `https://doi.org/` or `doi:` prefix. Use `""` if the paper does not give one |
| `tags` | string[] | Yes | 4–7 English keywords, each in Title Case. **Do not add `#`** (the app adds it) |
| `summary` | string | Yes | 100–200 words (English) or 200–400 characters (Chinese): research problem, method, main results, and conclusion, as one paragraph |
| `direction.instruments` | string[] | Yes | 3–6 items: experimental equipment, instruments, materials (include model and specifications when available) |
| `direction.theories` | string[] | Yes | 4–8 items: theoretical models, algorithms, analysis methods |
| `outlook.limitations` | string[] | Yes | 3–5 items: limitations stated by the authors, or clearly visible from the method |
| `outlook.futureDirections` | string[] | Yes | 3–4 items: future work proposed in the paper |
| `bookmarked` | boolean | Yes | Always `false` |
| `notes` | string | Yes | Always `""` (personal notes are written by the user) |
| `systemType` | string | Optional | The system or subject studied |
| `externalField` | string | Optional | External field or operating conditions |
| `fieldMechanism` | string | Optional | Mechanism of action |
| `keyImprovement` | string | Optional | The most important improvement, with quantified results |

The optional fields are not displayed in the app at the moment. If you do not need them, omit the field entirely. Do not set it to `null`.

---

## 3. ID Rules (Important)

### Why IDs must not be made up

The app uses `id` to identify each paper. Selecting, deleting, bookmarking, and notes all rely on it to find the right entry.

- **Duplicate IDs**: the app acts on the first match only, so you may delete the wrong paper, bookmark the wrong one, or write notes into another paper.
- **Missing IDs**: on import, the app generates `paper_<timestamp>_<index>`, which is different every time and tells you nothing about the paper.
- **Special characters such as quotes**: can break the display.

### Rule 1: the paper has a DOI → the ID is the DOI

`id` = the content of the `doi` field, converted to **lowercase**, with no prefix.

| `doi` field | `id` |
|---|---|
| `10.1039/d0lc00556h` | `10.1039/d0lc00556h` |
| `10.1103/PRXEnergy.4.013011` | `10.1103/prxenergy.4.013011` |

Notes:

1. Do not add `https://doi.org/`, `doi:`, or any other prefix, and do not leave leading or trailing spaces.
2. The DOI must be copied from the paper itself. **Never produce one from memory or by guessing** (see "4. DOI Rules").
3. If a study has both a preprint and a published version, use the DOI of the **published version**.
4. Exception: if the DOI contains a space, quote, backslash, `<`, `>`, or `&` (occasionally seen in older DOIs), use Rule 2 instead.

### Rule 2: the paper has no DOI → surname format

This applies to arXiv preprints, some conference papers, older papers, theses, technical reports, and so on.

```
{first-author-surname}_{journal-abbreviation}_{topic-keywords}_{year}
```

Example: `howell_labchip_microfluidics_2020`

1. Use only **lowercase letters, digits, and underscores `_`**. No spaces, hyphens `-`, periods, quotes, non-English characters, or accents.
2. The **first author's surname** must come from the paper itself, not from your impression of it. Merge compound surnames and drop spaces and hyphens (`de Oliveira` → `deoliveira`). Replace accented letters with plain ones (`Müller` → `muller`).
3. **Journal abbreviation**: a lowercase short name of 2–12 characters (`Lab on a Chip` → `labchip`, `Physics of Fluids` → `pof`). For preprints, use the server name (e.g. `arxiv`). If unsure, use the most distinctive word in the journal name.
4. **Topic keywords**: 1–3 English words joined by `_`, taken from the paper's core topic. Do not use the whole title.
5. The **year** must equal the `year` field and goes last.
6. Keep the total length within 60 characters.
7. **Must be unique**: if a name collides, add one more distinguishing word to the topic keywords. Do not use suffixes such as `_2` or `_copy`.

### Wrong examples

| ❌ Wrong | Why | ✅ Correct |
|---|---|---|
| `paper1`, `ref_03` | Serial numbers say nothing about the paper and collide easily | Use the DOI; if none, use the surname format |
| `https://doi.org/10.1039/d0lc00556h` | Contains a URL prefix | `10.1039/d0lc00556h` |
| `doi:10.1039/d0lc00556h` | Contains a `doi:` prefix | `10.1039/d0lc00556h` |
| `10.1039/D0LC00556H` | Contains uppercase letters, so it would be treated as a different paper from the lowercase version | `10.1039/d0lc00556h` |
| `howell_labchip_microfluidics_2020` (but the paper has a DOI) | A DOI must be used when one exists | `10.1039/d0lc00556h` |
| `High-speed particle detection...` | Uses the whole title | Follow Rule 1 or Rule 2 |
| `Howell_LabChip_2020` | Uppercase, and missing topic keywords | `howell_labchip_microfluidics_2020` |
| `howell-labchip-2020` | Uses hyphens | Use underscores |
| `howell_labchip_microfluidics_2019` | Year does not match `year` | Make them match |
| `豪威爾_2020` | Non-English characters | Lowercase English |

### Relationship to existing data in the database

- Older IDs already in the database (surname format) **do not need to be changed** and remain valid.
- However, the same paper may have an old surname-format ID in the database and a new DOI ID. So when checking for duplicates, **compare the `doi` field (case-insensitive), not only `id`**.
- When adding papers, give the AI the list of IDs and DOIs already in the database, and ask it to confirm that the new `id` and `doi` do not duplicate anything on the list. If the paper is already on the list, it should tell you instead of outputting it again.

To get the list: open the app, press F12 to open the Console, and paste the line below. The result is copied to your clipboard (one line per paper: id, tab, doi):

```js
copy(JSON.parse(localStorage.getItem('literature_papers_db_v2')).map(p => p.id + '\t' + (p.doi || '')).join('\n'))
```

You can also give the AI your exported backup file (`literature_database_YYYY-MM-DD.json`) and ask it to list the IDs and DOIs already in use.

---

## 4. DOI Rules

The DOI is both the content of the `doi` field and the `id` of most papers, so getting it right matters.

- Copy only the DOI printed in the paper. **Never produce one from memory or by guessing.** AI-invented DOIs usually look real, but they point to a different paper or do not resolve.
- If you cannot find it, use `""` and switch to the surname-format ID.
- After importing, click **DOI Link** to confirm it opens the correct paper.

---

## 5. Self-Check Before Output (AI: confirm each item)

- [ ] The output is a single ` ```json ` block containing valid JSON (no trailing commas, comments, or `...` placeholders)
- [ ] The outermost element is an array `[ ... ]`
- [ ] `year` is a number; `authors` and `tags` are arrays of strings
- [ ] With a DOI: `id` = `doi` in lowercase, with no prefix
- [ ] Without a DOI: `id` follows the surname format and its year matches `year`
- [ ] Neither `id` nor `doi` duplicates anything on the list of entries already in use
- [ ] `doi` comes from the paper itself, with no URL or `doi:` prefix
- [ ] `tags` contain no `#`
- [ ] `bookmarked` is `false` and `notes` is `""`
- [ ] Everything is supported by the paper; nothing is invented

---

## 6. Complete Example

A fictional example that only demonstrates the format (the paper has a DOI):

```json
[
  {
    "id": "10.0000/example.2026.001",
    "title": "Sample Paper Title",
    "journal": "Journal of Example Studies",
    "year": 2026,
    "authors": ["Jane Doe", "John Smith"],
    "institution": "Sample Institute of Technology, Country",
    "doi": "10.0000/example.2026.001",
    "tags": ["Sample Topic", "Example Method", "Measurement", "Simulation"],
    "bookmarked": false,
    "notes": "",
    "summary": "(Example) Describe the research problem, the method used, the main results, and the conclusion in one paragraph of roughly 100-200 words.",
    "direction": {
      "instruments": [
        "(Example) Instrument A (model, specifications)",
        "(Example) Equipment B",
        "(Example) Material C"
      ],
      "theories": [
        "(Example) Theoretical model 1",
        "(Example) Algorithm 2",
        "(Example) Analysis method 3",
        "(Example) Numerical simulation 4"
      ]
    },
    "outlook": {
      "limitations": [
        "(Example) Limitation 1",
        "(Example) Limitation 2",
        "(Example) Limitation 3"
      ],
      "futureDirections": [
        "(Example) Future direction 1",
        "(Example) Future direction 2",
        "(Example) Future direction 3"
      ]
    }
  }
]
```

For a paper without a DOI, only these two fields differ:

```json
"id": "doe_arxiv_sample_topic_2026",
"doi": "",
```

---

## 7. Ready-to-Copy Prompt

````
Please read the attached paper PDF and, following the "AI Summary Guide for Literature Entries", produce JSON that can be imported.

- Output only one ```json code block containing a JSON array, with no other text outside the block
- Write only from the paper's content; leave anything you cannot find empty and do not invent it (especially the DOI)
- Write the text fields in: English   (change this to Traditional Chinese etc. if you prefer)
- id: use the DOI if there is one (all lowercase, no prefix); only if there is no DOI, use "surname_journal_keywords_year"
- Neither id nor doi may duplicate the list below; if the paper is already on the list, tell me:
(Paste the existing list of ids and dois here; write "none" if there is none)
````

---

## 8. Check Before Importing

1. If the import shows a parse error, the JSON is malformed (the usual causes are an extra comma or a missing quote). Ask the AI to fix it and output it again.
2. Make sure `id` and `doi` do not duplicate existing data.
3. Click **DOI Link** to verify the DOI.
4. **Importing replaces the entire database.** Export a backup first. To add papers, merge the new ones into your existing JSON and import the result; otherwise your existing papers, bookmarks, and notes will be lost.
