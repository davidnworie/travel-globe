# Travel globe

**See everywhere you've been, on one spinning globe.**

Travel globe is a free web app for travelers. Mark the countries, cities and regions you have visited, watch them light up, and turn your travels into a poster you can share.

### [Open the app](https://davidnworie.github.io/travel-globe/)

There is no account and nothing to install. It works on phones and computers.

## What you can do

- **Spin the globe** or switch to a flat map, and tap a country to mark it.
- **Add cities.** Search about 630 popular ones, or pin any other place yourself.
- **Go deeper.** Color in the states, provinces or regions of most countries.
- **Keep a wish list** of places you want to go.
- **Mark layovers**, so airport stops don't inflate your count.
- **Replay your journey.** Add dates, and the globe flies from stop to stop.
- **Track your progress** through 195 countries and seven continents.

## Make a poster of your travels

Tap **Turn my stats into images** and choose from ten designs: Atlas, World share, Flag wall, Passport, States, World map, Globe, Continents, Journey and Flags. Each comes in post, story and wide shapes, for all time or a single year.

## How to start

1. Open the app and type your name, if you want it on your posters.
2. Search for a place, or type several at once: `France, Japan, Peru`.
3. Open a country to mark its cities, or the **States** tab to color its regions.
4. Tap **Turn my stats into images** and save your poster.

Just looking? Tap **See an example journey** first.

## Your privacy

Your places stay in your own browser. They are not sent to a server, and no one else can see them. They also don't move between devices by themselves, so use **Back up** to save a file and **Restore** to load it somewhere else. Clearing your browser data erases your places.

## Good to know

- The 195 countries are the 193 UN members and two observer states. Territories and other places are counted separately.
- Map outlines are simplified and city positions are approximate. Borders come from the map source and are not a political statement.
- The app needs an internet connection to load its maps.

## Credits

Made by [David Nworie](https://github.com/davidnworie), with [Claude](https://claude.ai).

- Map shapes: [amCharts](https://www.amcharts.com/), under its free license, which requires credit
- Globe drawing: [D3](https://d3js.org/)
- Fonts: DM Sans and Playfair Display

The app's own code is under the MIT license in [LICENSE](LICENSE). The maps, D3 and fonts keep their own licenses.

<details>
<summary>Run your own copy</summary>

Fork this repository, then open **Settings**, **Pages**, choose **Deploy from a branch**, and pick `main` and `/ (root)`. There is no build step.

To run it on your computer, start `python3 -m http.server` in this folder and visit <http://localhost:8000>.

- `index.html` is the whole app
- `cities.js` is the city list

Keep personal backup files out of a public repository.

</details>
