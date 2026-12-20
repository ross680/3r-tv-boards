# 3r-tv-boards: setup notes

Everything needed to put the new TV boards online. Saved 2026-12-20.

## 1. Create the repo
1. github.com/new
2. Name: `3r-tv-boards`. Public. Leave README, .gitignore and license unchecked.
3. Upload every file and folder in this zip (or ask Claude to load them once the repo exists).
4. Repo Settings > Pages > Branch: main, folder: / (root) > Save.

## 2. Links for each TV (after Pages is on)
Base: https://ross680.github.io/3r-tv-boards/

| Screen | Link ending |
| --- | --- |
| Shop TV, left (company score) | `?tv=left` |
| Shop TV, right (people) | `?tv=right` |
| Field manager | `boards.html?b=field` |
| Phones | `boards.html?b=phones` |
| Office manager | `boards.html?b=office` |
| Owner (3 rotating screens) | `boards.html?b=owner&sheet=103nN36Ptil-NEJwB5cG3gvwVuLL1nzH_A0oecEsrqyY` |

Add `&sec=30` to an office board link to change how long each screen stays up (default 20 seconds).

## 3. Sheets the boards read
- KPI sheet `1iqIdyLC6tR_iZ5in0dEswGsgjMfZVRLQ9IY8pybkLOA` (3R_Rotating_KPI_Board): tabs `Board_Field`, `Board_Phones`, `Board_Office`, plus every tab the original rotating board already reads.
- Owner sheet `103nN36Ptil-NEJwB5cG3gvwVuLL1nzH_A0oecEsrqyY` (3R_Owner_Board): tab `Board_Owner`.
  - Type the five current numbers into C2:C6 (cash, revenue this month, gross margin, revenue year to date, receivables over 90 days).
  - The owner screen cannot read this sheet until it is shared "anyone with the link can view". Anyone with that link could then see the cash figure. Not turned on yet.

## 4. What is separate from the old board
- The original repo `ross680/3r-KPI-Board-Rotating` and its TV are not changed. Pull request 25 against it was closed without merging.
- The two shop screens here are a copy of that board's code from 2026-12-20 with the left/right option added. Later fixes to the original are not in this copy unless copied over.

## 5. Still typed in, not automatic
- Owner board: cash, revenue this month, gross margin, year to date, receivables.
- Field board: labor efficiency, discounts, callbacks tiles.
- Office board: receivables over 90 days and the This week list.
