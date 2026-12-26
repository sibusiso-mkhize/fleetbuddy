# FleetBuddy

A phone-first web app for fuel and toll slips and vehicle trip checks. It uses AI to read slips and odometer photos, then syncs records to Google Sheets and Drive.

**Live app:** https://sibusiso-mkhize.github.io/fleetbuddy/ (sign-in is limited to approved test users)

## What it does

- Captures fuel and toll slips per vehicle
- Reads the station, amount, date and odometer from a photo
- Runs a trip checklist with an eight-angle photo walkaround
- Suggests a damage code from a photo of a defect
- Writes each month's slips to a Google Sheet, sorted by date

## How it's built

Plain JavaScript in one HTML file, hosted on GitHub Pages. It shares a Cloudflare Worker ([reconeasy-worker](https://github.com/sibusiso-mkhize/reconeasy-worker)) with ReconEasy.

The vehicles and budget codes in this repo are samples.

Built by Sibusiso Mkhize.
