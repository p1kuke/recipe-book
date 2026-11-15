# Recipe Book

A small, version-controlled collection of family recipes. Every recipe lives in its own Markdown file under [`recipes/`](recipes/), so changes can be reviewed and discussed in a pull request.

## Recipes

| # | Recipe | File | Time | Servings |
|---|--------|------|------|----------|
| 1 | Classic Borsch | [`recipes/borsch.md`](recipes/borsch.md) | 2 h | 6 |
| 2 | Borscht with Smoked Ribs | [`recipes/borscht.md`](recipes/borscht.md) | 2 h 30 min | 6 |
| 3 | Pelmeni | [`recipes/pelmeni.md`](recipes/pelmeni.md) | 1 h 30 min | 4 |

## Project structure

```text
recipe-book/
├── README.md          # this index
├── .gitignore         # OS, editor and local files that must not be committed
└── recipes/
    ├── borsch.md      # classic beetroot soup
    ├── borscht.md     # smoked-rib variant
    └── pelmeni.md     # filled dumplings
```

## How to add a recipe

1. Create a branch: `git switch -c recipe/<name>`.
2. Add `recipes/<name>.md` using the same headings as the existing recipes.
3. Add the recipe to the table above.
4. Commit, push and open a pull request.
5. After review and merge, delete the feature branch locally.

## Git workflow used in this project

- `main` always contains the reviewed version.
- Every recipe is prepared on a short-lived `recipe/<name>` branch.
- Changes reach `main` through a pull request, never by pushing directly.
- Merge conflicts are resolved manually and recorded in the commit history.
