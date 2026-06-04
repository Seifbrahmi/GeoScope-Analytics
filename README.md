
# 🌍 GeoScope Analytics

GeoScope Analytics is an interactive WebGIS platform developed for the analysis of wildfire impacts on lake water quality using multi-source Earth Observation data.

The platform integrates wildfire, climate, atmospheric, and water-quality datasets into a unified geospatial environment, allowing users to explore environmental dynamics at both lake and catchment scales through interactive maps, charts, statistics, and downloadable results.

---

# 🚀 Features

## 🗺️ Interactive Lake and Catchment Analysis

* Select lakes directly from the interactive map
* Automatic identification of the corresponding catchment
* Dynamic lake and catchment visualization
* Lake-to-catchment spatial linkage

## 🔥 Wildfire Monitoring

* Burned area analysis using ESA FireCCI products
* Catchment-scale wildfire statistics
* Burned area spatial overlays
* Temporal wildfire trend analysis

## 🌧️ Climate Analysis

* Rainfall analysis using ERA5 reanalysis data
* Temperature analysis using ERA5 temperature products
* Multi-temporal environmental monitoring

## 🌫️ Atmospheric Monitoring

* Aerosol Optical Depth (AOD) analysis
* Spatial and temporal visualization of atmospheric conditions

## 💧 Lake Water Quality Analysis

Using ESA LakeCCI products:

* Chlorophyll-a (CHLA)
* Lake Surface Water Temperature (LSWT)
* Turbidity Proxy (TSM)

## 📊 Interactive Dashboard

* KPI Cards

  * Mean
  * Median
  * Standard Deviation

* Interactive Time-Series Charts

* Detailed Data Tables

* Statistical Summary Tables

## ⏳ Multi-Temporal Analysis

The platform supports:

* Monthly aggregation
* Weekly aggregation
* 10-Day (Decadal) aggregation

## 📁 Data Export

* Export analysis results as CSV

---

# 🛰️ Data Sources

The platform integrates multiple Earth Observation datasets:

| Dataset                     | Purpose                  |
| --------------------------- | ------------------------ |
| ESA FireCCI                 | Burned Area Monitoring   |
| ERA5 Climate Reanalysis     | Rainfall and Temperature |
| Aerosol Optical Depth (AOD) | Atmospheric Conditions   |
| ESA LakeCCI                 | Water Quality Indicators |
| Catchment & Lake Boundaries | Spatial Analysis         |

---

# 🛠️ Technologies

## Backend

* Python
* Flask
* GeoPandas
* Rasterio
* NumPy
* Pandas
* Shapely
* Pillow

## Frontend

* JavaScript
* Leaflet
* Chart.js
* HTML5
* CSS3

---

# 📂 Repository Structure

```text
GeoScope-Analytics/
│
├── backend/
│   ├── api.py
│   └── outputs/
│       └── final_dataset.csv
│
├── frontend/
│   ├── index.html
│   ├── script.js
│   ├── style.css
│   └── data/
│       ├── aoi.geojson
│       ├── catchments_aoi.geojson
│       └── catchment-id-map.json
│
├── data/
│   ├── AOI.geojson
│   ├── LakesOI.geojson
│   ├── firecci/
│   ├── ERA5_Temperature/
│   ├── AOD_Exports/
│   └── lake_cci/
│
└── README.md
```

---

# 📥 Download Runtime Data

Due to GitHub storage limitations, the runtime datasets are not included in this repository.

Download the required runtime data from:

**Google Drive:**

https://drive.google.com/drive/folders/1eMI1XEMK9CmEjISjxoaz9LHOBLjpR1Uf?usp=drive_link

---

# 📂 Data Installation

After downloading the files from Google Drive, place them in the following locations:

## Backend

Place:

```text
final_dataset.csv
```

inside:

```text
backend/outputs/
```

---

## Frontend

Place:

```text
aoi.geojson
catchments_aoi.geojson
catchment-id-map.json
```

inside:

```text
frontend/data/
```

---

## Data Directory

Place:

```text
AOI.geojson
LakesOI.geojson
```

inside:

```text
data/
```

Place the following folders inside:

```text
data/
```

```text
firecci/
ERA5_Temperature/
AOD_Exports/
lake_cci/
```

---

# ⚙️ Installation

## 1. Clone the Repository

```bash
git clone https://github.com/Seifbrahmi/GeoScope-Analytics.git

cd GeoScope-Analytics
```

---

## 2. Create a Virtual Environment

### Windows

```bash
python -m venv .venv

.venv\Scripts\activate
```

### Linux / macOS

```bash
python3 -m venv .venv

source .venv/bin/activate
```

---

## 3. Install Dependencies

### Option A (Recommended)

```bash
pip install -r backend/requirements.txt
```

### Option B (Manual)

```bash
pip install flask flask-cors geopandas rasterio shapely pillow numpy pandas
```

---

## 4. Verify Folder Structure

Before running the application, ensure the structure matches:

```text
backend/outputs/final_dataset.csv

frontend/data/aoi.geojson
frontend/data/catchments_aoi.geojson
frontend/data/catchment-id-map.json

data/AOI.geojson
data/LakesOI.geojson

data/firecci/
data/ERA5_Temperature/
data/AOD_Exports/
data/lake_cci/
```

---

# ▶️ Running the Application

## Start Backend

```bash
cd backend

python api.py
```

Backend runs on:

```text
http://127.0.0.1:5000
```

---

## Start Frontend

Open a second terminal:

```bash
cd frontend

python -m http.server 8000
```

Frontend runs on:

```text
http://localhost:8000
```

Open your browser and navigate to:

```text
http://localhost:8000
```

---

# 🔗 Main API Endpoints

## `/query`

Retrieve analysis results.

Parameters:

* catchment_id
* start_date
* end_date
* aggregation
* variables

Returns:

* Time-series data
* KPI statistics
* Overlay information
* Analysis summaries

---

## `/lakes-overview`

Returns all lakes displayed on the map.

---

## `/lake-selection`

Returns the catchment corresponding to a selected lake.

---

## `/lakes`

Returns lakes within the selected catchment.

---

## `/land-cover`

Returns dominant land cover information for the selected catchment.

---

# 🧠 Processing Logic

### Spatial Analysis

* Lake selection automatically identifies the corresponding catchment.
* Catchment-scale statistics are computed from integrated environmental datasets.

### Temporal Analysis

Data can be analyzed at:

* Monthly
* Weekly
* 10-Day (Decadal)

aggregation levels.

### Spatial Overlays

The platform dynamically generates thematic overlays for:

* Burned Area
* Temperature
* AOD
* Chlorophyll-a
* LSWT
* Turbidity Proxy

---

# 🎯 Use Cases

GeoScope Analytics can be used for:

* Wildfire impact assessment
* Lake water quality monitoring
* Climate and hydrological analysis
* Environmental research
* Geospatial decision support
* Earth Observation data exploration

---

# 👨‍💻 Authors

**Seif Brahmi**
Geoinformatics Engineer

**Yousif Osama Yousif Ali**
Geoinformatics Engineer

---

Developed as part of the project:

**"Development of a Multi-Source Dataset for Assessing Wildfire Impacts on Lake Water Quality"**.
