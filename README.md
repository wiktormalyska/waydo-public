# Waydo — Road Trip Planner

Plan multi-day road trips with an interactive map, smart routing, and shareable itineraries.

🌍 **Live:** https://waydo.app

## Features

- 🗺️ Interactive Google Maps with multi-day route planning
- 📍 Place search with autocomplete (street + house number)
- 🛣️ Alternative routes and multiple travel modes
- 📸 Photos for each stop
- 🔗 Shareable trip links
- 🌐 Multi-language UI — Polish, English, German, French
- 🌓 Light/dark theme with smooth view transitions
- 💳 Premium subscriptions via Stripe (extended day limits, sharing, and more)
- 📊 Conversion analytics + Google Cloud Monitoring of Maps API usage
- 🔐 User accounts (JWT) with trips persisted server-side

## Tech stack

- **Frontend:** React · TypeScript · Vite · MUI Joy UI · @vis.gl/react-google-maps · Framer Motion
- **Backend:** Python · FastAPI · MariaDB
- **Payments:** Stripe
- **Infra:** Docker · Caddy · Cloudflare · Jenkins CI
