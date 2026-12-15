# Smart Home Monitoring & Control

A React Native (Expo) app that monitors and controls devices across a multi-floor smart home, synced in real time with a web hardware simulator through Supabase.

## Links

- **Demo video:** https://www.youtube.com/watch?v=_-a34O4Q9hs
- **Android APK:** https://drive.google.com/file/d/1y_0yCptKLpesVG1IxHRp9LoRMqSElEB-/view?usp=sharing
- **Hardware simulator (web):** https://smart-home-simulator-latest.onrender.com/
  — hosted on a free tier, so the first load can take up to a minute to wake up.

## Features

- **Authentication** — email/password sign-up and sign-in, with per-user data isolation enforced by row-level security.
- **Dashboard** — live overview of floors, active devices and current power draw.
- **Floor plans** — grid-based device mapping over a floor plan image, so each device sits where it physically is in the house.
- **Device controls** — outlets and multi-switch units (several independently switched circuits in one wall unit), each reporting `ON`, `OFF`, `ERROR` or `DISCONNECTED`.
- **Scheduling** — per-device on/off schedules, executed server-side so they fire whether or not the app is open.
- **Safety auto-cutoff** — high-power devices are cut off automatically when they exceed their configured threshold or runtime limit, and an alert is logged.
- **Real-time bidirectional sync** — a change made in the app appears in the simulator and vice versa, over Supabase Realtime.
- **Mock security camera** — a simulated multi-camera grid with live, recording and offline states.
- **Usage reports** — per-device and whole-home energy usage over time, from a logged usage history.

## Architecture

```mermaid
flowchart LR
    A["Mobile app<br/>React Native · Expo Router"] <--> B["Supabase<br/>Postgres · Auth · Realtime"]
    B <--> C["Hardware simulator<br/>React + Vite web app"]
```

Supabase is the single source of truth. Neither client talks to the other directly: the app writes a desired device state, the simulator applies it and writes back the actual state, and both sides observe the same tables through Realtime subscriptions. Scheduling and the safety cutoff run as SQL functions in the database (see [`supabase/`](supabase/)), so they keep working while no client is connected.

## Tech stack

| Layer | Technology |
| --- | --- |
| Mobile app | React Native 0.81, Expo SDK 54, Expo Router (file-based routing), TypeScript |
| State & data | React Context, `@supabase/supabase-js` |
| Backend | Supabase — PostgreSQL, Auth, Realtime, row-level security, SQL functions |
| Simulator | React, TypeScript, Vite, Docker (deployed on Render) |
| Tooling | ESLint (`eslint-config-expo`), TypeScript strict mode |

## Getting started

Requirements: Node.js 20+, npm, and the Expo Go app (or an Android/iOS emulator).

```bash
# 1. Install dependencies
npm install

# 2. Configure your Supabase project
cp .env.example .env
#    then fill in EXPO_PUBLIC_SUPABASE_URL and EXPO_PUBLIC_SUPABASE_ANON_KEY

# 3. Start the app
npx expo start
```

To set up the database, run the SQL in [`supabase/`](supabase/) in the Supabase SQL Editor, starting with `schema.sql`.

The web simulator lives in [`Simulation/`](Simulation/) and has its own README.

## Screenshots

_Screenshots to be added — drop them in [`docs/screenshots/`](docs/screenshots/) and link them here._

<!--
![Dashboard](docs/screenshots/dashboard.png)
![Floor plan](docs/screenshots/floor-plan.png)
![Device control](docs/screenshots/device.png)
-->

## Project layout

```
app/           screens and routes (Expo Router)
components/    reusable UI components
services/      Supabase client, auth, devices, schedules, energy, realtime
context/       app-wide React context (auth)
supabase/      database schema and SQL functions
Simulation/    web-based hardware simulator
docs/          implementation notes and technical documentation
```

## Documentation

Detailed implementation notes for each feature area live in [`docs/`](docs/), with the full write-up in [`docs/TECHNICAL_DOCUMENTATION.tex`](docs/TECHNICAL_DOCUMENTATION.tex).
