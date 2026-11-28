# Saaf Hawa: Urban Air Quality Assistant (Smog Sandbox)

An interactive web assistant that helps families handle winter smog. Instead of a static list of tips, you see your home's air change as you act: close windows, run a purifier, cook with an exhaust fan, and watch the indoor AQI fall.

**Live demo:** `<paste your GitHub Pages link here>`
**Demo video:** `<paste your unlisted YouTube / Drive link here>`

## Smog Sandbox: interactive features

- **Animated home scene.** A cross-section of a house under a sky whose haze, sun and skyline change with the AQI. Smog particles drift outside and move inside the home depending on its state.
- **Tap to change your home.** Tap the windows or the purifier in the scene. A HEPA purifier visibly pulls particles in.
- **Six levers with measured impact.** Close windows, seal gaps, HEPA purifier, exhaust fan while cooking, wet-mop, no incense or candles. Each shows how many AQI points it saves, which updates as other levers change.
- **Outside vs inside readout.** Live outdoor AQI and the estimated indoor AQI ("62% cleaner than outside").
- **Family cards.** Adult, child, grandparent, and asthma/heart/pregnancy profiles, each with an exposure ring, a suggested outdoor time for today, and mask advice.
- **Best time of day.** A 24-hour bar chart of a typical winter-day pattern, with the best window to air the house or go out highlighted.
- **Lane pledges.** No idling, no burning, carpool or metro, vehicle servicing. Each thins the smog in the scene to show that small cuts add up.
- **Live air quality.** Uses browser location and the free Open-Meteo Air Quality API (PM2.5), converted to India's NAQI bands. Scenario buttons and a slider work offline.
- **Ask Saaf Hawa.** A rule-based Q&A on masks, windows, purifiers, children, exercise, cooking and winter smog. Answers depend on the current AQI.
- **Share the plan.** Copy a family-ready summary or send it on WhatsApp.

## How it works

1. **AQI bands** follow India's NAQI: Good 0–50, Satisfactory 51–100, Moderate 101–200, Poor 201–300, Very poor 301–400, Severe 401+.
2. **Indoor model.** `indoor()` multiplies the outdoor AQI by factors for windows (open, closed, sealed), purifier, wet-mopping and incense, then adds a cooking source that the exhaust fan reduces. **This model is illustrative:** it uses typical leakage and HEPA performance, and real homes vary.
3. **Suggested outdoor times** per person and AQI band are simple heuristics for guidance, not medical advice.
4. **Live AQI.** PM2.5 (µg/m³) is converted to NAQI by linear interpolation between PM2.5 breakpoints.
5. **Scene.** HTML canvas draws the sky, skyline, house and two particle systems (outdoor and indoor), with respect for `prefers-reduced-motion`.

No backend, no API keys, no tracking. Location is used only in the browser to request the AQI.

## Run locally

Open `index.html` in any browser. Nothing to install.

## Deploy

GitHub Pages: Settings → Pages → Deploy from branch → `main` / root.

## Limitations

- General health information, not medical advice.
- Live values are model estimates (CAMS), not ground-station readings.
- The hourly pattern is a typical winter shape, not local forecast data.
- The Q&A is rule-based. A next step is an LLM layer constrained to this rule base.

## Tech

Plain HTML, CSS and JavaScript in one file (about 22 KB). Fonts: Unbounded and DM Sans from Google Fonts.
