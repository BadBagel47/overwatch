# Data sources

Open APIs and data sources for the globe's live layers. Researched 2026-12-08; terms change often, so check each source's terms again before building on it.

Most free tiers are for **non-commercial use only**, which fits a hobby project. Many require visible attribution.

General approach: let a small server (e.g. a Cloudflare Worker) fetch each source once, cache it briefly and hand it to all visitors. That keeps us under rate limits and keeps keys out of the browser (see D-002).

## Globe
| Source | What | Key | Notes |
|---|---|---|---|
| [CesiumJS](https://cesium.com/platform/cesiumjs/) + [Cesium ion](https://cesium.com/platform/cesium-ion/pricing/) | 3D globe, terrain, imagery | Free ion account | Community plan: free, personal and non-commercial use. Includes Google Photorealistic 3D Tiles, but only ~1,000 root tile requests/month (enough for testing). |
| MapLibre GL (globe view) | Lighter 2D/3D globe | No | Alternative if CesiumJS is too heavy. |

## Clouds, radar and satellite imagery
| Source | What | Key | Notes |
|---|---|---|---|
| [NASA GIBS](https://nasa-gibs.github.io/gibs-api-docs/) | Global satellite imagery as map tiles (clouds, night lights, aerosols …) | No | Many layers available within ~3.5 h of observation. Standard WMTS tiles. |
| [RainViewer](https://www.rainviewer.com/api.html) | Global precipitation radar + infrared satellite | No | Last 2 h of radar + 30 min nowcast. Personal/educational use only. Since 2026-01-01: max 100 requests/min per IP and zoom level 7. Attribution required. |
| [SMHI radar](https://opendata.smhi.se/apidocs/radar) | Radar composite for Sweden | No | New image about every 5 minutes. CC BY 4.0, credit SMHI. |

## Weather and wind
| Source | What | Key | Notes |
|---|---|---|---|
| [Open-Meteo](https://open-meteo.com/) | Temperature, wind, clouds, air quality for any point | No | Free non-commercial: <10,000 calls/day, 5,000/h, 600/min. CC BY 4.0. Can feed wind arrows over a grid of points. |
| NOAA GFS model data | Global wind fields | No | For animated wind streams like earth.nullschool.net. More work; later step. |

## Aircraft
| Source | What | Key | Notes |
|---|---|---|---|
| [adsb.lol](https://api.adsb.lol/docs) | Live aircraft positions | No (may require one later, obtained by feeding data) | ODbL data licence. Rate limits vary with server load. Compatible with the ADS-B Exchange API format. |
| [OpenSky Network](https://openskynetwork.github.io/opensky-api/rest.html) | Live aircraft positions | OAuth2 client credentials | Credits/day: 400 anonymous, 4,000 with account, 8,000 for active feeders. Non-commercial/research use. |

## Ships
| Source | What | Key | Notes |
|---|---|---|---|
| [AISStream](https://aisstream.io/) | Live AIS ship positions worldwide (WebSocket) | Free key | Beta, no SLA. They ask that the key stays on a server, not in the web page → needs D-002. |

## Earthquakes
| Source | What | Key | Notes |
|---|---|---|---|
| [USGS GeoJSON feeds](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php) | Earthquakes last hour/day/week | No | Ready-made GeoJSON. |
| [EMSC](https://www.seismicportal.eu/realtime.html) | European real-time feed (WebSocket) | No | Pushes new quakes as they happen. |

## Wildfires
| Source | What | Key | Notes |
|---|---|---|---|
| [NASA FIRMS](https://firms.modaps.eosdis.nasa.gov/api/) | Active fires from satellite (MODIS/VIIRS) | Free MAP_KEY (sent by email) | Usually within ~3 h of observation. |

## More ideas
| Source | What | Key | Notes |
|---|---|---|---|
| [SMHI lightning](https://opendata.smhi.se/apidocs/lightning) | Lightning strikes in Sweden | No (archive) / basic auth (live push) | Also a live push service for each strike. CC BY 4.0. |
| [CelesTrak](https://celestrak.org/) + satellite.js | Satellite and ISS orbits | No | Orbits computed in the browser. |
| [NOAA SWPC](https://services.swpc.noaa.gov/json/) | Aurora forecast | No | Layer over the poles. |
| [NASA EONET](https://eonet.gsfc.nasa.gov/) | Natural events: volcanoes, storms, icebergs | No | One combined feed. |
| [Launch Library 2](https://thespacedevs.com/llapi) | Upcoming rocket launches and sites | No (free tier is rate-limited) | |
| Computed locally | Day/night terminator | — | No API needed. |
| [Trafiklab](https://www.trafiklab.se/) | Swedish public transport live | Free key | GTFS-RT. |
| [Trafikverket](https://api.trafikinfo.trafikverket.se/) | Road conditions, traffic cameras | Free key | |

## Why terms have tightened (background, 2026-12-08)
- RainViewer limited its API to focus on its own apps (a business decision, not AI-related).
- OpenSky moved to OAuth2 for security.
- AISStream wants keys kept server-side.
- In general, AI training crawlers have overloaded many open data services since 2025, so more sources add rate limits, keys and bot protection. None of the sources above cite AI-built apps as the reason.
