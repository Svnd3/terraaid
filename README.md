# TerraAid — Environmental Intelligence Platform

> Real-time satellite monitoring for forest encroachment, wildfires, droughts, floods, and rainfall anomalies.

---

## Overview

TerraAid is a web-based environmental monitoring platform built for governments, NGOs, conservation bodies, and research institutions. It fuses satellite imagery, IoT sensor data, and AI-driven analysis into a single geospatial interface — enabling faster detection and response to ecological threats at scale.

---

## Features

| Module | Description | Status |
|---|---|---|
| 🌳 Forest Encroachment Detection | NDVI change detection against historical baselines | Live |
| 🔥 Wildfire Detection & Spread | Thermal IR + wind modeling for fire tracking | Live |
| 🌧 Rainfall Anomaly Mapping | GPM IMERG fusion, 10km resolution, 14-day forecast | Live |
| ☀️ Drought Analysis (SPI/VHI) | Standardized Precipitation & Vegetation Health Index | Live |
| 🌊 Flood Inundation Modeling | DEM-based hydrological simulation with radar input | Beta |
| 🧬 Biodiversity Risk Indexing | IUCN threat scoring against habitat corridors | Beta |
| 📡 IoT Sensor Integration | Soil, weather, stream gauge, and air quality feeds | Live |
| 🤖 AI Prediction Engine | 30-day forecasting using transformer-based models | Live |
| ⚡ Instant Alert System | SMS, email, and webhook alerts with audit trail | Live |

---

## Tech Stack

- **Frontend** — Vanilla HTML5, CSS3, JavaScript (ES6+)
- **Maps** — [Leaflet.js](https://leafletjs.com/) v1.9.4 with CartoDB Dark basemap tiles
- **Fonts** — [Syne](https://fonts.google.com/specimen/Syne) (display) + [Instrument Sans](https://fonts.google.com/specimen/Instrument+Sans) (body) via Google Fonts
- **Data Sources** — Sentinel-2, Landsat-9, MODIS, GPM IMERG, ground IoT sensors
- **Charts** — Custom Canvas 2D sparklines
- **Styling** — CSS custom properties, CSS Grid, responsive layout

No build tools or frameworks required. Single-file deployment.

---

## Getting Started

### 1. Clone or Download

```bash
git clone https://github.com/your-org/terraaid.git
cd terraaid
```

Or simply download `terraaid.html` directly.

### 2. Open in Browser

```bash
open terraaid.html
# or serve locally:
npx serve .
```

The platform runs entirely in the browser. No backend or API keys are required for the base interface.

### 3. Connect Live Data (Optional)

To connect real satellite and sensor data, configure the data endpoints in the `<script>` section:

```javascript
// Replace mock data with your API endpoints
const API_BASE = 'https://your-api.terraaid.io/v1';

async function fetchAlerts() {
  const res = await fetch(`${API_BASE}/alerts?region=africa&limit=20`);
  return res.json();
}
```

---

## Project Structure

```
terraaid/
├── terraaid.html          # Main platform file (self-contained)
├── README.md              # This file
├── assets/                # (optional) icons, images
│   └── logo.svg
└── docs/
    ├── data-sources.md    # Satellite & sensor data documentation
    ├── api-reference.md   # REST API integration guide
    └── alert-config.md    # Alert thresholds and webhook setup
```

---

## Map Integration

The platform uses Leaflet.js with CartoDB Dark basemap tiles. Threat markers are plotted as `CircleMarker` layers with color coding:

| Color | Threat Type |
|---|---|
| 🔴 `#e8423a` | Active wildfire |
| 🟡 `#f0a500` | Forest encroachment / drought |
| 🔵 `#3a8ef0` | Flood risk |
| 🩵 `#00d4c8` | Rainfall anomaly |

To add your own markers:

```javascript
L.circleMarker([lat, lng], {
  radius: 10,
  fillColor: '#e8423a',
  color: '#e8423a',
  weight: 2,
  fillOpacity: 0.35
}).addTo(map).bindPopup('Your event description');
```

---

## Dashboard Views

The Live Threat Map supports three regional views switchable via the pill tabs:

| View | Center | Zoom |
|---|---|---|
| Africa | `0°N, 20°E` | 3 |
| Global | `20°N, 10°E` | 2 |
| Amazon | `5°S, 60°W` | 4 |

Add custom views by extending the `views` object in the script:

```javascript
const views = {
  africa: { lat: 0, lng: 20, zoom: 3 },
  global: { lat: 20, lng: 10, zoom: 2 },
  amazon: { lat: -5, lng: -60, zoom: 4 },
  southeast_asia: { lat: 5, lng: 110, zoom: 4 } // custom
};
```

---

## Alert System

Alerts are displayed in the real-time feed with three severity levels:

- **Critical** — Immediate response required (e.g., expanding wildfire, Level 4 flood)
- **Moderate** — Monitor closely (e.g., encroachment detected, drought index elevated)
- **Low** — Informational (e.g., minor rainfall anomaly)

To wire up live alerts from a webhook or WebSocket:

```javascript
const socket = new WebSocket('wss://alerts.terraaid.io/stream');
socket.onmessage = (event) => {
  const alert = JSON.parse(event.data);
  renderAlert(alert); // inject into the alert feed DOM
};
```

---

## Customisation

### Changing the Monitored Region

Update the default map center in both map initialisations:

```javascript
// Hero map
const heroMap = L.map('hero-map').setView([YOUR_LAT, YOUR_LNG], ZOOM);

// Dashboard map
const dashMap = L.map('dash-map').setView([YOUR_LAT, YOUR_LNG], ZOOM);
```

### Adjusting Color Theme

All colors are defined as CSS custom properties at the top of the `<style>` block:

```css
:root {
  --green: #2ecc7a;   /* primary accent */
  --red:   #e8423a;   /* fire / critical */
  --amber: #f0a500;   /* encroachment / warning */
  --blue:  #3a8ef0;   /* flood */
  --cyan:  #00d4c8;   /* rainfall */
}
```

### Adding New Feature Cards

Copy and paste a feature card block inside `.features-grid` in the HTML, updating the icon class (`green`, `amber`, `red`, `blue`, `cyan`, `purple`) and content.

---

## Data Sources

| Source | Type | Resolution | Cadence |
|---|---|---|---|
| Sentinel-2 (ESA) | Multispectral imagery | 10m | 5 days |
| Landsat-9 (USGS) | Multispectral + thermal | 30m | 16 days |
| MODIS (NASA) | Thermal anomalies | 500m | Daily |
| GPM IMERG (NASA) | Precipitation | 10km | 30 min |
| Ground IoT Network | Soil / weather / hydrology | Point | Real-time |

---

## Browser Support

| Browser | Support |
|---|---|
| Chrome 90+ | ✅ Full |
| Firefox 88+ | ✅ Full |
| Safari 14+ | ✅ Full |
| Edge 90+ | ✅ Full |
| Mobile (iOS/Android) | ✅ Responsive |

---

## Roadmap

- [ ] Backend API with PostgreSQL + PostGIS spatial database
- [ ] User authentication and organisation workspaces
- [ ] Configurable alert thresholds per region
- [ ] PDF/CSV incident report export
- [ ] Time-lapse satellite imagery viewer
- [ ] Integration with FIRMS (NASA Fire Information)
- [ ] Mobile app (React Native)
- [ ] Multi-language support (Swahili, French, Portuguese)

---

## Contributing

Pull requests are welcome. For major feature proposals, please open an issue first to discuss the scope.

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/flood-model-v2`
3. Commit your changes: `git commit -m 'Add improved flood inundation model'`
4. Push and open a Pull Request

---

## License

MIT License — free to use, modify, and distribute with attribution.

---

## Contact

Built with purpose. For partnerships, data access, or enterprise licensing:

- **Email:** hello@terraaid.io
- **Website:** [terraaid.io](https://terraaid.io)
- **Twitter/X:** [@TerraAid](https://x.com/terraaid)

---

*TerraAid — Monitoring the Earth, one pixel at a time.*
