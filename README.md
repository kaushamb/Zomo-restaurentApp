# Zomo — Restaurant Finder with Google Maps

A React app that searches restaurants in a city using the Zomato API and plots their locations on Google Maps, with info windows for each restaurant.

![React](https://img.shields.io/badge/React-16-61DAFB?logo=react&logoColor=white) ![Google Maps](https://img.shields.io/badge/Google_Maps-4285F4?logo=googlemaps&logoColor=white) ![Zomato API](https://img.shields.io/badge/API-Zomato-E23744)

## Features

- **City search:** look up a city, then fetch its restaurants.
- **Map view:** restaurants shown as markers on Google Maps (`google-maps-react`).
- **Info windows:** click a marker to see the restaurant's name.
- Map re-centres when new results arrive.

> Note: Zomato has since closed its public API, so the search needs a replacement data source (for example the Google Places API) to run today.

## Tech stack

React 16 · google-maps-react · Zomato API · Fetch API · Create React App

## Getting started

```bash
npm install
npm start
```

Open http://localhost:3000. You'll need your own Google Maps API key and a restaurant data API key.

## Project structure

```
src/
├── App.js                # API calls and state
└── components/
    ├── api.js            # City search form
    └── map.js            # Google Map with markers and info windows
```

---

Built by [Kaushamb Tiwari](https://github.com/kaushamb) · [LinkedIn](https://www.linkedin.com/in/kaushamb-tiwari-167004129/)
