# TravelMate AI

A responsive, premium-light travel planning PWA starter with:
- Home dashboard
- Trip planner with editable saved trip outlines
- Explore Asia destination cards and filters
- Route planner using public OpenStreetMap Nominatim + OSRM services (coverage varies)
- Budget calculator
- My Trips, local persistence, export and print-to-PDF
- Assistant interface with built-in guidance and an optional secure backend endpoint
- PWA installability and Capacitor Android wrapper configuration

## Run locally

This is a static web app. From this folder, run any static server, for example:

```bash
python -m http.server 5173
```

Then open http://localhost:5173.

Do not open `index.html` directly as a file if you want PWA/service-worker features.

## Install on Android / iOS

Deploy the web app over HTTPS and use the browser's **Add to Home Screen / Install app** option. This installs the PWA.

For a native Android wrapper, Capacitor configuration is included. To create an Android project in your own development environment:

```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```

You need Android Studio and the Android SDK to build/sign an APK or AAB. The source package does not include a signed Android binary.

## Live services and important limitations

- Google Maps: The app offers Google Maps handoff links. A production embedded Google Maps integration needs a Google Maps Platform key, billing, API restrictions and a secure deployment configuration.
- Route preview: Uses public Nominatim geocoding and OSRM routing endpoints. Public endpoints have usage policies, rate limits and incomplete coverage. Do not treat results as live traffic or official border/road guidance.
- AI: The chat has local fallback guidance. To connect a real AI model, deploy a server endpoint and set its URL in Settings. The server must hold the AI API key; never expose that key in frontend code. The app sends `{ message, context }` and expects JSON `{ "reply": "..." }`.
- Destination directory: Includes a starter curated selection and country list, not every Asian attraction. Expand it with a licensed places/destination data provider. Search/filter is currently over the bundled curated destinations.
- Budget: Values are user-editable planning estimates, not supplier quotes. Currency selection changes the symbol only; connect a live FX provider before treating conversions as current exchange rates.
- Visa, safety, border and entry requirements must be checked against official government sources.

## Files

- `index.html` — application shell and screen markup
- `styles.css` — responsive premium light UI
- `app.js` — navigation, planning, budget, route and assistant logic
- `manifest.webmanifest`, `sw.js`, `icon.svg` — PWA files
- `capacitor.config.ts`, `package.json` — Android wrapper starting point

## Production hardening

Before public launch, add user authentication, cloud database sync, server-side AI proxy, rate limiting, privacy policy, accessibility review, monitoring, verified destination data, official travel-information sources, and API-key restrictions.
