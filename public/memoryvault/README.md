# MemoryVault AI — browser-local prototype

MemoryVault is a small notebook for ideas and journal entries. The sample vault lets reviewers try the same editor and filters with fictional data. The browser prototype runs as a static site and makes no model or backend requests.

## Run locally

With Python 3 installed, run this command from this directory.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Visit `http://127.0.0.1:8000/#demo` for sample data or `http://127.0.0.1:8000/#vault` to use browser storage.

## Screenshot

![MemoryVault sample vault](demo.webp)

## Architecture

```mermaid
flowchart TD
  A[Hash route] --> B{Vault mode}
  B -->|Demo| C[Sample array in memory]
  B -->|Personal| D[Versioned localStorage]
  D <-->|Validate and merge by entry ID| E[JSON backup]
  C --> F[Editor, search and favorites]
  D --> F
  F --> G[Render notes as text]
```

| File | Responsibility |
| --- | --- |
| `index.html` | Landing page, vault views, and native editor dialog |
| `app.js` | Routing, CRUD, search, filtering, demo state, backup validation, and rendering |
| `styles.css` | Responsive layout, focus styles, and reduced-motion support |
| `memory-orb.webp` | Landing page artwork |

## Engineering decisions

- Demo edits stay in memory and reset on reload. Personal edits persist in the current browser and origin.
- The editor validates required fields. Imported entries are checked before any write. A repeated import skips entries with IDs already in the vault.
- Notes are inserted using text DOM APIs so HTML entered as a note displays as text.
- Updating records reads the latest saved data first. Browser storage still lacks transactions across tabs, so overlapping writes may race.
- Notes and backups are unencrypted. There is no login, cloud synchronization, or AI inference in this implementation.

## Reviewer walkthrough

1. Open the sample vault. Search for “coast”, then switch to Favorites.
2. Add a note, edit its category, and delete it. Reload to reset sample data.
3. In the personal vault, add a disposable note and reload to check persistence.
4. Export a JSON backup and import it again to check that the duplicate is skipped.
5. Delete the disposable note and import the backup to restore it.

The [case study](case-study.html) describes the prototype's scope and trade-offs.
