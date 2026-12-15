![Big Business Journal — Website](images/site.png)

# Big Business Journal

Archived website reconstruction based on the January 2022 Wayback Machine extraction.

**Click <a href="https://adevnameddell.github.io/bigbusinessjournal.com/" target="_blank" rel="noopener noreferrer">here</a> to see the site online**

The aim is to retain the original presentation, content, imagery, navigation, and overall layout while keeping recovered assets available locally where possible.

## Files

- `index.html` — main website page
- `penissize.htm` — archived secondary page
- `search.htm` — archived search page
- `images/` — recovered image assets
- `preservation/original-extraction/` — retained source files and extraction metadata

## Or Run locally

From this directory, run:

```bash
python -m http.server 8000
```

Then open http://localhost:8000/.

## Change made

The main page's fixed-width layout is now horizontally centered using CSS. The outer layout table width was aligned with the 1000-pixel title section so the page is centered as a whole. The search page's table is also centered; the secondary size page already used centered alignment.

## Preservation notice

This is an unofficial archival reconstruction for preservation and educational purposes. It is not affiliated with or endorsed by the original website or its creator. All original names, text, images, design elements, and other materials remain the property of their respective rights holders. Site design and layout credit in the recovered source is attributed to Aaron Drake.
