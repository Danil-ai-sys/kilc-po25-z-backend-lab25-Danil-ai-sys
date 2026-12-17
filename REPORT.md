# Report, lab 25

**Name: Sobar Danil**
**Group: PO 25-Z**

## PR

- My `search` PR:

## Numbers from `python bench.py`

| Request | Before: first id | After: rows | After: first id | After: ms |
|---|---|---|---|---|
| `?limit=20&offset=99000` | 99001 | 20 | 99001 | 6.2 |
| `?limit=20&after=99000` | 1 | 20 | 99001 | 4.0 |
| `?q=green&limit=20` | 1 | 20 | 11 | 5.0 |
| `?q=nothing&limit=20` | 1 | 0 | - | 19.4 |

`SQL only` lines after your changes:

| SQL only | ms | SQLite plan |
|---|---|---|
| `offset=99000` | 1.41 | SCAN lots |
| `after=99000` | 0.05 | SEARCH lots USING INTEGER PRIMARY KEY (rowid>?) |
| `q=nothing` | 18.16 | SCAN lots |

## Check

I searched for a Russian word in small letters. What I typed, what was in the item, and what I got:

Why? One sentence.

Page 1 was `?limit=3`. Then someone deleted one of those 3 items. Which item does `?limit=3&offset=3` never show? (Hint: `pages.html`.)

`q=green` and `q=nothing` both have the plan `SCAN`, but `q=nothing` is much slower. Why? One sentence.
