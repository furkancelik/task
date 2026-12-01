# task

**English** · [Türkçe](README.tr.md)

A single static mobile screen built with React and styled-components in one afternoon in May 2019.

> **Status:** Archived. Prototype from 2019, kept for reference; no longer maintained.

This was a short UI task for a job interview: one phone-sized page with an expected-earnings banner, a row of
weekday boxes and a morning list of people with addresses, built from small styled components.
All data is hard-coded and the buttons have no actions.

## Features
- Header with menu and chat icon buttons (Font Awesome).
- Banner with a background image and an expected-earnings amount.
- Five day boxes (Mon–Fri); the first one is highlighted as "TODAY".
- "MORNING (7AM - 12PM)" section with six rows: avatar, name, address and a map-marker button.

## Tech stack
- React 16.8, Create React App (react-scripts 3.0.1)
- styled-components 4.2 (colors switch on an `active` prop in `DateBoxItem`)
- Font Awesome 5 (`@fortawesome/react-fontawesome`), Roboto from Google Fonts

## Project structure
```text
src/
├── App.js                # page layout and the five day boxes
├── index.js
└── components/
    ├── Header.js         # menu and chat buttons
    ├── Slide.js          # banner with the background image
    ├── DateBoxItem.js    # one day box, styled by the `active` prop
    ├── Content.js        # "Morning" section with the hard-coded rows
    └── UserItem.js       # avatar, name, address, map button
public/images/            # banner background and avatar images
```

## Running locally
```bash
yarn install    # or npm install
yarn start      # http://localhost:3000
yarn build
```

> Written for Create React App 3 and React 16.8 in 2019; it will likely need updates to run on current versions.

## Related projects
- [react-admin-v0.1](https://github.com/furkancelik/react-admin-v0.1) — a React admin panel I started later in 2019
