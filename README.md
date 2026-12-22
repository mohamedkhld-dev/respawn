# Respawn

PlayStation lounge website and booking flow for a gaming lounge in Hurghada, Egypt.

Live site: https://mohamedkhld-dev.github.io/respawn/

## What it is

A single-page site for a PlayStation lounge. Visitors see the rooms and hourly
prices, check the game library and the tournament schedule, and send a booking
request. The interface is Arabic first, with an English toggle.

## Features

- Bilingual Arabic / English UI, with the layout switching to RTL automatically
- Rooms and hourly pricing: single, duo, and a four-controller room with a 65" screen
- Session packages and a membership card
- Tournaments: schedule, entry fee, prize, and player registration
- Booking form that hands off to WhatsApp with a prefilled message and an order number
- Admin panel for prices, packages, tournaments, games, contact details and incoming
  bookings; edits are kept in the browser and can be exported as JSON
- Responsive from 360px up

## Tech

Plain HTML, CSS and JavaScript in one file (`index.html`). No build step, no
framework, no external requests: fonts and icons come from the browser, so the
site also works offline.

Hash routing keeps every page inside that one file (`#/rooms`, `#/booking`,
`#/admin`).

## Run locally

Open `index.html` in a browser. That is the whole setup.

## Deploy

Push the file and enable GitHub Pages, or upload `index.html` to any static host.

## Admin panel

Open `#/admin` and sign in with the passcode. Set your own passcode from the
Settings tab before publishing.

## Notes

The owner's operating notes are in Arabic: [docs/notes-ar.md](docs/notes-ar.md).
