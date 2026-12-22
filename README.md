# PINNACLE-HACKATHON
TEAM : JALRAKSHAK                      
MEMBERS :                             ROLE:
          1)SIJAN PANTHI               LEADER/CODER : Builds the app,live APIs,map,and AI/ML model.
          2)BISHAL GAIHRE              DOMAIN EXPERT: Supplies nepal flood,climate,and census insights to keep data accurate.
          3)DIGDARSHAN BHATTARAI       DESIGNER     : Create the logo,theme,layout,and clear visuals.
          4)PRASHANT SAH               PROJECT MANAGER : Keeps task,testing,docs,and the pitch on track.  

# FloodGuard Copilot — *We Save Lives*

**A Team JalRakshak Project · Nepal Climate Resilience & Flood Mitigation Platform**

FloodGuard Copilot is a lightweight, browser-based climate resilience platform designed to help Nepali municipalities, local leaders, and communities move from reactive disaster response to proactive flood preparedness. As extreme monsoon rainfall and cascading Himalayan hazards intensify across Nepal, decision-makers often struggle with fragmented forecast data and limited budgets for protecting high-density urban and valley settlements. FloodGuard Copilot unifies official demographic data, live weather and air-quality observations, in-browser machine learning, early-warning broadcasts, and budget optimization inside a single **5-phase guided web application**.

---

## Key Features

- **Phase 1 — Area Selector (Nepal Census 2021):** Opens with a national snapshot (29,164,578 total population across 7 provinces, 77 districts, and 753 local bodies) and lets users filter 16 major municipalities by province or search any city, town, or village in Nepal via OpenStreetMap Nominatim.
- **Phase 2 — Live Risk, Weather, AQI & Early Warnings:** Combines real-time temperature, feels-like temp, humidity, wind, weather conditions, and **US AQI / PM2.5 / PM10** readings with an interactive **Leaflet** topographic map featuring 4 non-overlapping quadrant sub-zones fitted to the searched area's footprint (plus a `Sub-Zone Quadrants` / `Risk Intensity` layer toggle). Includes an adjustable **7-day rainfall alert trigger** (`15–120 mm/day`), a **bilingual English + Nepali warning composer** (SMS, radio/siren, WhatsApp), and a Nepal-specific **GLOF & mountain-slope hazard notice**.
- **Phase 3 — Mitigation Budget Optimizer (NPR):** Uses a greedy efficiency algorithm to rank sub-zones by estimated people protected per Nepalese rupee (`करोड / लाख`) spent, paired with an interactive budget slider and a funding-efficiency bar chart.
- **Phase 4 — Action Plan & Transparency Matrix:** Generates a shareable, printable municipal brief with weighted risk breakdowns, recommended mitigation interventions, and a judge-facing transparency table separating official/live data from screening estimates.
- **Phase 5 — Climate News Hub (Daily / Weekly / Monthly):** Delivers strictly recent climate change and global warming updates (no all-time archive), highlighting **Nepal** stories first ahead of **worldwide** COP31, WMO, and UN reports, with timeframe tabs, search, and live headline refresh.
- **Floating AI Copilot Assistant:** A context-aware chat drawer (`Ask AI Copilot`) grounded in the active city's census total, live weather/AQI, ML flood probability, budget allocation, and bilingual warning drafts.

---

## AI & Machine Learning

To go beyond static risk rules, FloodGuard Copilot includes a real **in-browser Logistic Regression classifier** trained live via gradient descent on an **80/20 train-test split**:

- **Features Used:** 7-day cumulative rainfall, peak daily rainfall spike, low-elevation exposure, and social vulnerability.
- **Live Evaluation Metrics:** Displays real-time **Accuracy, Precision, Recall, and F1 Score** alongside a learned feature-importance chart.
- **What-If Monsoon Simulator:** Adjustable `0.5×` to `3.0×` rainfall multiplier lets users test extreme cloudburst scenarios and watch flood probability and early-warning triggers update immediately.
- **Live CSV Retraining:** Supports uploading custom historical rainfall/flood CSV files (`rain7d,peakDay,lowElev,vuln,flooded`) to retrain the model directly in the browser without a server.

> *Note:* The default training dataset consists of 120 calibrated synthetic Nepal monsoon scenarios for demonstration. Replace it with official historical DHM Nepal station records for production deployment.

---

## Technologies & Languages Used

FloodGuard Copilot runs as a **zero-install, single-file web application** with no backend or build step required:

- **Languages:** HTML5, CSS3, and vanilla JavaScript (ES6+)
- **Mapping & Visualization:** Leaflet `1.9.4` (ArcGIS `World_Topo_Map` tiles) and Chart.js `4.4.1`
- **Live Data APIs:** Open-Meteo Weather & Forecast API, Open-Meteo Air Quality API (US AQI, PM2.5, PM10), OpenStreetMap Nominatim Geocoding API, and public climate news feeds
- **Demographics:** Official Nepal National Population and Housing Census 2021 (CBS / National Statistics Office)

---

## Data Transparency & Disclaimer

Official national, provincial, and municipal populations come from the **2021 Nepal Census (CBS/NSO)**, while temperature, weather, 7-day rainfall forecasts, and AQI readings are fetched live from **Open-Meteo**. Sub-zone population splits, vulnerability assumptions, and mitigation cost bands (converted at `1 USD = NPR 148.128`) are **illustrative screening estimates**, not engineering quotes. Automated rainfall advisories and ML probabilities are **decision-support indicators only**—always verify official public warnings with **DHM Nepal** (`dhm.gov.np`), **hydrology.gov.np**, and **ICIMOD**.

---

## Future Roadmap

