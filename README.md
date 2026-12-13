# Moviestan

A movie and TV browsing page built as the final project of the Kodluyoruz Front-end Bootcamp (2021). It uses plain JavaScript and Sass, with data from the [OMDb API](https://www.omdbapi.com/).

## Features

- Grid of movie and series posters
- Featured title with its type, genre, plot and a star rating based on the IMDb score
- Click any poster to feature it
- Search by title

## Tech stack

JavaScript (Fetch API, async/await), Sass with BEM class names, and the Parcel bundler.

## Run it

Get a free [OMDb API key](https://www.omdbapi.com/apikey.aspx) and set `API_KEY` in `src/assets/js/main.js`, then:

```bash
npm install
npx parcel src/index.html
```

The page calls OMDb over `http://`, so browsers block the requests if it is hosted on an `https://` site.

## Structure

```
src/
├── index.html
└── assets/
    ├── js/main.js     # API calls, rendering and search
    └── scss/          # Styles for each section
```
