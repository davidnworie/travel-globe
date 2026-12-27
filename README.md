# Travel globe

Mark the countries, cities and states you have visited on a spinning globe, then turn your travels into a poster.

- Countries, about 630 popular cities, and any other place you pin yourself
- State maps for the United States, Nigeria and Brazil
- Wish list, airport layovers, and a journey you can play back
- Eight image designs in three shapes, for all time or a single year

## Put it online with GitHub Pages

1. Put these files at the top level of a repository, on the `main` branch.
2. Open **Settings**, then **Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`, and save.
4. After a minute or two the site is live at `https://YOUR-NAME.github.io/REPOSITORY/`.

There is nothing to build or install.

## Run it on your computer

The page loads its city list as a module, so open it through a small web server:

    python3 -m http.server

Then visit <http://localhost:8000>.

## Where places are saved

Each visitor's places stay in their own browser. Nothing is sent to a server, and places do not follow a visitor to another device.
**Back up** saves a file, and **Restore** loads it in another browser. Do not commit your own backup file to a public repository.

## Files

| File | What it holds |
|---|---|
| `index.html` | The whole app |
| `cities.js` | City names and approximate positions |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Credits

- Map shapes: [amCharts 5 geodata](https://www.amcharts.com/), under its free license, which asks you to keep the amCharts credit. Check its terms before commercial use.
- [D3](https://d3js.org/) (ISC license)
- DM Sans and Playfair Display, from Google Fonts (SIL Open Font License)

D3, the fonts and the map shapes load from public CDNs, so the site needs an internet connection.
