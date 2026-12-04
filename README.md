# Canadian Country Tracker

A one-page dashboard of Canadian country music artists, from the legends who built the genre to the young artists coming up now.

**Live site:** https://gabrielfolk.github.io/remote-project-1/

## What's on the page

- **Summary:** how many legends and rising artists are listed, how many provinces they come from, and which province has the most.
- **Tiles:** artist counts per tier, the earliest debut in each tier, the newest debut, and the number of provinces.
- **Filter:** Everyone / Legends / Rising. It changes the charts and the table.
- **Debut years:** a timeline from the 1930s to now, one dot per artist. Point at a dot to see who it is.
- **Where they're from:** a bar chart of artists by home province.
- **The roster:** a table of every artist with tier, hometown, province, debut year and signature song.

All of it is worked out from one file, `data/artists.json`. There are no counts typed into the page.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The whole page: layout, styles and chart code. Charts use [d3](https://d3js.org) v7.9.0, loaded from cdnjs. |
| `data/artists.json` | The artist list the page reads. |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are, without a Jekyll build. |

## Editing the artist list

Each artist is one entry in `data/artists.json`:

```json
{"artist": "Tenille Townes", "tier": "Rising", "province": "AB", "hometown": "Grande Prairie", "debut": 2018, "signature_song": "Somebody's Daughter"}
```

| Field | Meaning |
| --- | --- |
| `artist` | Name as it should appear. Must be unique. |
| `tier` | `Legend` or `Rising`. Anything else is counted as Rising. |
| `province` | Two-letter code: `AB`, `BC`, `MB`, `NB`, `NL`, `NS`, `ON`, `PE`, `QC`, `SK`, `NT`, `NU` or `YT`. |
| `hometown` | Town or city the artist is most associated with. |
| `debut` | Year of their first major release, as a number. The timeline covers 1930 to 2026. |
| `signature_song` | One song they're best known for. |

The file must stay valid JSON: entries separated by commas, no comma after the last one, double quotes only. You can edit it directly on GitHub (open the file, click the pencil icon, commit). The order of entries doesn't matter; the page sorts them.

**About the current data:** the list has 32 artists, added in two rounds.

- **The first 21** (the 12 legends plus MacKenzie Porter through Cameron Whitcomb) were written from memory as a sample, not taken from charts, streaming data or official bios. Some debut years are approximate.
- **11 prairie rising artists** from Saskatchewan, Manitoba and Alberta (Josh Stumpf through Nice Horse) were checked in December 2026 against news coverage, artist sites and provincial country music award listings. For these, `debut` is the artist's first release (single, EP or album), and `signature_song` is a well-known or award-winning track. For a few of them, such as Boy Golden and Jake Vaadeland, sources didn't agree on a single best-known song.

Where an artist was born and raised in different places, only one hometown is listed. Check entries before relying on them.

## Publishing changes

The site is served by GitHub Pages from the `main` branch, root folder. Any commit to `main` redeploys it automatically, usually within a minute or two. You can watch progress in the repo's **Actions** tab under "pages build and deployment". If the live page looks out of date, do a hard refresh.

## Running it locally

The page loads its data with `fetch`, so it needs a web server. Opening `index.html` straight from disk won't load the artist list.

```sh
python3 -m http.server
```

Then open http://localhost:8000.
