# Publish This Wiki to GitHub

## Recommended Method: Dedicated Wiki Repository

GitHub stores wiki pages in a separate repository:
`<repo>.wiki.git`

## Steps

1. Enable Wiki in repository settings (if needed).
2. Clone the wiki repository:

```bash
git clone https://github.com/WhiiteRose/FoodSaver-AI.wiki.git
cd FoodSaver-AI.wiki
```

3. Copy your wiki pages into the wiki repository.
4. Commit and push:

```bash
git add .
git commit -m "docs: update wiki pages"
git push
```

## Notes

- `Home.md` is the wiki landing page.
- `_Sidebar.md` defines the left navigation menu.
- each markdown filename becomes a wiki page slug.
