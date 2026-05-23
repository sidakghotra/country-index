# Country Explorer

A web app for looking up information on any country in the world. Search by name and get a full breakdown of stats, languages, currencies, borders, and more. All data comes from a free public API so no key needed.

## What it does

- Search any country by name with live autocomplete suggestions
- Displays population, area, capital, calling code, languages, currency, timezones, and driving side
- Shows bordering countries and alternate name spellings
- Quick-access grid of popular countries on the home screen
- Works entirely in the browser, no setup needed

## How to use it

Download the files and open index.html in your browser. Type any country name in the search bar and either click a suggestion or hit Enter. That is all there is to it.

## Stack

HTML, CSS, and vanilla JavaScript. Uses the REST Countries API (restcountries.com) which is free and requires no API key.

## Notes

Requires an internet connection since it pulls live data from the REST Countries API. The autocomplete suggestions load from a full country list that gets cached after the first request so subsequent searches are instant.
