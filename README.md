# Canadian Country Tracker

A one-page dashboard of Canadian country music artists: legends and young up-and-comers, with their debut years, home provinces and signature songs.

- `index.html`: the page (charts drawn with d3, loaded from cdnjs)
- `data/artists.json`: the artist list. Edit it to add, remove or correct artists. Each entry needs `artist`, `tier` (`Legend` or `Rising`), `province` (two-letter code), `hometown`, `debut` (year) and `signature_song`.

The starting list was written from memory as a sample, so check the details before relying on them.

## Run it locally

```sh
python3 -m http.server
```

Then open http://localhost:8000. Opening `index.html` directly from disk won't load the data file.

## Host it on GitHub Pages

In the repository's **Settings → Pages**, set **Source** to "Deploy from a branch", pick `main` and `/ (root)`, and save. The site appears at `https://<owner>.github.io/<repo>/` within a minute or two.
