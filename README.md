# Fight Poster Studio — Boxing Promotional Poster Generator

A browser-based boxing poster design tool for creating promotional fight-night graphics with fighter details, image cut-outs, custom layouts and high-resolution PNG export.
## 🥊 Poster Showcase

<p align="center">
  <img src="IMG_6451.jpeg" alt="High Speed Chess poster" width="48%">
  <img src="IMG_6448.jpeg" alt="Final Showdown poster" width="48%">
</p>

*Sample promotional designs created using Fight Poster Studio.*
## Live application

https://silver-rugelach-5194e4.netlify.app

## Features

- Event name, date, venue, weight class and round selection
- Two fighter profiles with names, records and nicknames
- Upload fighter photographs and clear backgrounds in-browser
- Photo zoom and horizontal/vertical positioning
- Five poster layouts: face-off, split screen, champion feature, diagonal clash and stacked showdown
- Five background effects and multiple colour themes
- Typography selection and headline sizing
- Live poster preview
- 2× PNG export (1200 × 1500 canvas source; exported at high resolution)
- Responsive desktop and mobile interface

## Technology

- HTML5
- CSS3
- Vanilla JavaScript
- HTML Canvas API
- `@imgly/background-removal` loaded from esm.sh
- Netlify static hosting

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern browser, preferably through a local HTTP server.
3. For example, run `python -m http.server 8000` from the project folder.
4. Visit `http://localhost:8000`.

An internet connection is required to load the background-removal module and its model assets.

## Deployment

This is a static front-end application. Upload `index.html` to Netlify or another HTTPS static host. No database or user account is required.

## Privacy

Fighter photos are processed in the browser by the background-removal library. The app does not require an application database or account. Do not upload images unless you have the right to use them.

## Project structure

```text
fight-poster-studio/
├── index.html
└── README.md
```
