# Il mondo al voto

**La democrazia nel mondo: dai dati alla conoscenza.**

An interactive atlas of elections, parties and democracy, built on V-Dem and V-Party data. The interface is in English and Italian.

<!-- Add your link: [Open the website](https://USERNAME.github.io/REPOSITORY/) -->

## What you can do

- **Explore the world map.** Choose an area and an indicator, and hover over a country to read its value.
- **Travel through time.** Move the timeline, or play it at normal or double speed.
- **Compare.** Open the world figures and the country comparison panels.
- **Read a country's story.** Click a country to see:
  - its regime, head of state and head of government;
  - how its regime changed over time;
  - the latest election, party positions and the themes that divide parties;
  - government and electorate positions;
  - anti-pluralism alongside liberal democracy;
  - a scatter plot for exploring correlations;
  - indicators by category, with a glossary.

A guided tour explains the interface on the first visit. The ships, planes and satellites on the map are decorative and do not represent real data.

## Files

| File | Content |
|---|---|
| `index.html` | The whole website |
| `world_country_year.csv` | Country indicators by year |
| `world_countries.csv` | Country list and regions |
| `vparty_party_election.csv` | Parties by election |
| `vdem_heads.csv` | Heads of state and government (optional) |

## Run it locally

In the project folder:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>. An internet connection is needed for the libraries and fonts.

## Data and licence

### V-Dem

The [V-Dem Dataset](https://v-dem.net/data/the-v-dem-dataset/) is published under the [Creative Commons Attribution-ShareAlike 4.0 licence (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/).

> Coppedge, Michael, John Gerring, Carl Henrik Knutsen, Staffan I. Lindberg, Jan Teorell, David Altman, Fabio Angiolillo, Michael Bernhard, Agnes Cornell, M. Steven Fish, Linnea Fox, Lisa Gastaldi, Haakon Gjerløw, Adam Glynn, Ana Good God, Allen Hicken, Katrin Kinzelbach, Joshua Krusell, Kyle L. Marquardt, Kelly McMann, Valeriya Mechkova, Juraj Medzihorsky, Anja Neundorf, Pamela Paxton, Daniel Pemstein, Josefine Pernes, Johannes von Römer, Brigitte Seim, Rachel Sigman, Svend-Erik Skaaning, Jeffrey Staton, Aksel Sundström, Marcus Tannenberg, Eitan Tzelgov, Yi-ting Wang, Tore Wig, Steven Wilson and Daniel Ziblatt. 2026. "V-Dem [Country-Year/Country-Date] Dataset v16". Varieties of Democracy (V-Dem) Project. https://doi.org/10.23696/vdemds26

### V-Party

> Lindberg, Staffan I., Nils Düpont, Masaaki Higashijima, Yaman Berker Kavasoglu, Kyle L. Marquardt, Michael Bernhard, Holger Döring, Allen Hicken, Melis Laebens, Juraj Medzihorsky, Anja Neundorf, Ora John Reuter, Saskia Ruth-Lovell, Keith R. Weghorst, Nina Wiesehomeier, Joseph Wright, Nazifa Alizada, Paul Bederke, Lisa Gastaldi, Sandra Grahn, Garry Hindle, Nina Ilchenko, Johannes von Römer, Steven Wilson, Daniel Pemstein and Brigitte Seim. 2022. "Varieties of Party Identity and Organization (V-Party) Dataset V2". Varieties of Democracy (V-Dem) Project. https://doi.org/10.23696/vpartydsv2

V-Party's expert-coded data cover 1970–2019.

### Changes to the data

The CSV files in this repository are extracts of the original datasets: selected variables, reorganised for this website. These adapted data are shared under CC BY-SA 4.0.

This project is independent. It is not affiliated with or endorsed by the V-Dem Institute.

## Built with

React, htm, D3 and TopoJSON. Fonts: Elms Sans and Instrument Serif, from Google Fonts.
