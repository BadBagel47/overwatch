# BACKLOG

IDs: one running series with prefixes B- (bug), F- (feature), D- (planning/design). Priority: High, Medium, Low.
Data source details for each layer: [DATA-SOURCES.md](DATA-SOURCES.md).

## Proposed runs
None yet.

## Open

### Planning and design
- **D-001** – High – Choose the globe engine: CesiumJS (+ Cesium ion free plan) or a lighter MapLibre globe. Question for the user.
- **D-002** – High – Small server/cache (e.g. a Cloudflare Worker) that fetches each source once, caches it briefly and serves all visitors. Keeps keys out of the browser and keeps us under rate limits. Needed for AISStream, FIRMS, OpenSky and Trafiklab/Trafikverket.
- **D-019** – Medium – Licences and attribution: show credits for each source in the app (CC BY 4.0: Open-Meteo, SMHI; ODbL: adsb.lol; RainViewer, Cesium etc. require visible credit). Most free tiers are non-commercial only; recheck if the project ever earns money. If the app later uses the visitor's location (GDPR) or stores settings (cookies/local storage), flag it first.

### Features
- **F-003** – High – Base globe with zoom, rotation and a layer menu to turn layers on/off.
- **F-004** – High – Cloud layer from NASA GIBS satellite imagery.
- **F-005** – Medium – Precipitation radar: RainViewer (global) and SMHI (Sweden).
- **F-006** – Medium – Weather and wind from Open-Meteo (wind arrows, temperature, clouds per point).
- **F-007** – High – Live aircraft from adsb.lol (OpenSky as backup).
- **F-008** – Medium – Live ships from AISStream (needs D-002).
- **F-009** – High – Earthquakes from USGS feeds, live updates via EMSC.
- **F-010** – Medium – Active wildfires from NASA FIRMS (free key, needs D-002).
- **F-011** – Low – Lightning strikes in Sweden from SMHI.
- **F-012** – Medium – Satellites and ISS in orbit (CelesTrak + satellite.js).
- **F-013** – Low – Aurora forecast over the poles (NOAA SWPC).
- **F-014** – Low – Natural events from NASA EONET (volcanoes, storms, icebergs).
- **F-015** – Low – Upcoming rocket launches (Launch Library 2).
- **F-016** – Medium – Day/night terminator, computed locally.
- **F-017** – Low – Swedish extras: public transport live (Trafiklab), road conditions and traffic cameras (Trafikverket).
- **F-018** – Low – Animated wind streams like earth.nullschool.net, from NOAA GFS data. Larger job; after F-006.

## Done
None yet.
