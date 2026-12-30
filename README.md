# Radar Map

Vehicle counts from an HLK-LD2451 24 GHz radar on Cedar Street, Waterdown,
Ontario — plotted on a street map.

**Live: https://www.hazaras.ca/Radar-map/**

One radar, one road. The page draws the radar's beam (±20° detection, ±11°
half-power), its 100 m range and the count line, then every vehicle the radar
counted as a dot coloured by speed. A panel gives the count, mean, 85th
percentile and share over the 50 km/h limit, with an hourly histogram and
filters by time window and direction.

It is a static page: Leaflet, the tiles and the data are all in this repository,
so nothing is fetched from anywhere else and there is no backend.

## What is in here

| Path | What it is |
|---|---|
| `index.html` | the whole page — Leaflet plus the map logic |
| `site.json` | the radar's position and bearing, the road, the beam and counter settings |
| `data/vehicles.csv` | the detections |
| `tiles/{z}/{x}/{y}.png` | OpenStreetMap tiles around the site, zoom 15–19 |
| `assets/leaflet/` | Leaflet 1.9.4 |

`data/vehicles.csv`:

```
epoch,dir,kmh,dist_m,snr,angle,batch
```

- `epoch` — Unix time of the crossing
- `dir` — `approach` or `depart`
- `kmh` — speed as the radar reported it
- `dist_m` — distance at the crossing
- `snr` — signal to noise
- `angle` — degrees from the boresight (positive = right of it)
- `batch` — the upload file the row came from

The radar faces 38.7° (north-east, along the street towards Main Street North),
so a vehicle's radial speed is its true speed and the counts are per crossing.

## How the data gets here

A radar at 10 Cedar Street reports to an ESP32 running ESPHome, which uploads
batches of crossings over HTTPS. They are merged into a master table and copied
into `data/vehicles.csv`, then pushed here. The page itself only ever reads the
CSV.

## Credits and licence

- Map tiles © OpenStreetMap contributors, ODbL.
- [Leaflet](https://leafletjs.com) 1.9.4, BSD-2-Clause.
- Counts and speeds only — no images, no plates, no identifiers.
