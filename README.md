# eds_project
# Hyderabad Healthcare Facilities: Data Collection, Cleaning & Spatial Analysis

An end-to-end project that builds a dataset of healthcare facilities in Hyderabad, India, and analyses how they are distributed across the city. It has two stages, each in its own Google Colab notebook:

| Notebook | Stage | What it does |
|---|---|---|
| `webscrapping.ipynb` | **1. Collect & enrich** | Pulls hospitals from OpenStreetMap, enriches them with Google Places data, and draws an interactive map |
| `Untitled1.ipynb` | **2. Clean & analyse** | Audits and cleans the merged dataset, then runs spatial analysis (density, clustering, nearest neighbour, coverage, hubs, reach) |

```
OpenStreetMap (Overpass API)
        │  osm_hospitals.csv
        ▼
Google Places API (New)  ──►  hospitals_enriched*.csv
        │
        │  (merge step, done outside these notebooks)
        ▼
hospitals_all_merged.csv ──► Stage 2: audit → clean → analyse
                                   │
                                   ▼
              hyderabad_healthcare_analysis_ready.csv + maps, charts, CSV results
```

---

## Stage 1: `webscrapping.ipynb`

### 1. OSM download (cell 0)
- Queries the **Overpass API** for every `amenity=hospital` (nodes, ways and relations) in the bounding box `17.20–17.65 N, 78.20–78.70 E`.
- The box is split into **4 tiles** so each request is small and less likely to time out. Results are de-duplicated by OSM type and ID.
- Rotates across three public Overpass mirrors with retries and back-off.
- Output: `osm_hospitals.csv` with `osm_id, name, lat, lon, operator_type, beds, emergency, opening_hours, suburb`.

### 2. Google Places enrichment (cell 2)
A command-line script (`enrich_hospitals_google.py`) that matches each OSM row to a Google place:
1. **Named rows** use Text Search on the name, biased to a 500 m circle around the OSM point.
2. **Unnamed rows**, or named rows with no result, use Nearby Search for `hospital`, `doctor` and `medical_clinic`.
3. The best candidate is kept only if it is within **400 m** of the OSM point. The score is name similarity minus distance, so a wrong hospital is not attached.

The output adds `g_*` columns (address, locality, postal code, phone, website, rating, review count, opening hours, 24-hour flag, wheelchair access and more) plus `match_distance_m`, `match_name_similarity` and `match_status` (`matched` or `no_match`). It saves progress every 25 rows and resumes if re-run.

Arguments: `--input`, `--output`, `--limit N` (test on N rows), `--mode auto|name|latlon`.

### 3. Interactive map (cells 4–5)
Builds `hyderabad_hospitals_map.html` with Folium from `hospitals_all_merged.csv`. It has:
- Layers by facility type (hospital, clinic/doctor, dental, other), each with marker clustering
- A density heatmap, an OSM/satellite base-map switch, a minimap and a fullscreen button
- Popups with name, area, 24-hour status, phone and a Google Maps link

> **Notebook issues to fix**
> - **Cell 1** runs `enrich_hospitals_google.py`, but the script is only defined in cell 2, so it fails with "No such file or directory". Save cell 2 as a `.py` file first (for example with `%%writefile enrich_hospitals_google.py`), then run it.
> - The merge into `hospitals_all_merged.csv` is **not in either notebook**. Add it or document it.

---

## Stage 2: `Untitled1.ipynb`

Expects `hospitals_all_merged.csv` (upload it in Colab).

### A. Data audit
- Row and column counts, missing values per column (table and bar chart)
- Exact duplicates, repeated names, and repeated name + coordinate groups, traced back to their OSM ID and source
- Coordinate range checks and a category distribution
- A list of suspicious categories: community centre, store, bus stop, college, government office and others

### B. Cleaning (Stage 6 in the notebook)
Nothing is deleted. Records are flagged so every decision can be traced:

| Column added | Purpose |
|---|---|
| `original_category` | Keeps the category before any correction |
| `include_in_analysis` | `False` for records that are not healthcare facilities (for example a community hall or a trust office) |
| `manual_review`, `review_reason` | Ambiguous records that need a human check (for example `Kamineni`, `Ayaan Institute of Medical Sciences`) |
| `valid_coordinates` | Latitude and longitude within valid ranges |
| `possible_duplicate` | Same name + lat + lon |

Categories are also standardised (stripped, title-cased, apostrophes fixed) and the missing or wrong ones are corrected manually (for example Maternity Hospital, Dental Clinic).

**Analysis set** = included **and** not flagged for review **and** has a category **and** has valid coordinates.

### C. Spatial analysis (on the analysis-ready set)

| Analysis | Method | Output |
|---|---|---|
| **Grid density** | 1, 2 and 3 km square grids in UTM 44N (EPSG:32644), facility count per cell | Choropleth PNGs |
| **Locality ranking** | Facilities per locality, top 20 and category mix of the top 10 | Bar charts, CSV |
| **Nearest neighbour** | BallTree with haversine distance to the closest other facility | Histogram, map with connecting lines, CSV |
| **DBSCAN clustering** | Haversine DBSCAN (1 km radius, min 5 points) | Scatter plot, map, CSV |
| **Cluster sensitivity** | Radius sweep of 0.25–2 km, with and without possible duplicates | Clusters and noise vs radius |
| **Coverage curve** | Share of facilities within increasing distance of the dataset centre | Curve, CSV |
| **Correlation** | Pearson correlation of rating, reviews, beds and coordinates | Heatmap, CSV |
| **Healthcare hubs** | Facilities with the most neighbours within 1 km, plus 0–0.5, 0.5–1, 1–2 and 2–5 km rings | Bar chart, map, CSVs |
| **Reach area** | Merged buffers of 0.5, 1, 2 and 5 km around all facilities, with total area in km² | Maps, growth curve, CSV |
| **Category analysis** | Distribution overall and by locality, plus a per-category cluster map | CSV, charts, map |

---

## Outputs

| File | Description |
|---|---|
| `osm_hospitals.csv` | Raw OSM hospitals |
| `hospitals_enriched*.csv` | OSM rows enriched with Google data |
| `hospitals_all_merged.csv` | Merged input for Stage 2 |
| `hyderabad_hospitals_map.html` | Interactive map (Stage 1) |
| `hyderabad_healthcare_cleaned_master.csv` | All records with review flags |
| `hyderabad_healthcare_analysis_ready.csv` | Cleaned analysis set |
| `hyderabad_*_counts / results / curve / matrix / hubs / ring_counts.csv` | Analysis tables |
| `hyderabad_*.png` | Charts and maps |

## Setup

Python 3.10+ (developed on Google Colab).

```bash
pip install requests pandas folium geopandas shapely pyproj scikit-learn matplotlib seaborn
```

**Google API key:** enable *Places API (New)* with billing on your Google Cloud project, then set the key as an environment variable. **Do not hard-code it.**

```bash
export GOOGLE_MAPS_API_KEY="your-key"
```

In the script, read it with `API_KEY = os.environ["GOOGLE_MAPS_API_KEY"]`. In Colab, use the Secrets panel (`google.colab.userdata`).

> **Security warning:** the notebook currently contains a live Google API key in plain text. Revoke or rotate it in Google Cloud Console and remove it from the notebook before sharing or publishing the project, for example on GitHub.

## How to run

1. Run `webscrapping.ipynb` cell 0 to get `osm_hospitals.csv`.
2. Test the enrichment on a few rows: `python enrich_hospitals_google.py --limit 20`. Then run it on the full file.
3. Merge the enriched outputs into `hospitals_all_merged.csv`.
4. Run `Untitled1.ipynb` top to bottom. Cells 95 and 97 are repeats of earlier cells and can be skipped.

## Notes and limitations

- **Google Places fields set the billing tier.** The `FIELD_MASK` includes reviews and photos, so trim it if you don't need them.
- **OSM and Google data are crowd-sourced or commercial.** Names, categories and coverage vary, so this dataset is a sample of facilities, not a complete registry.
- **Coverage and hub analyses measure geographic spread, not capacity or access.** The dataset has no beds or staffing for most records.
- **Some notebook cells are duplicated.** Examples are the repeated coverage and grid plots, and the repeated pip installs.

## Data sources

- OpenStreetMap contributors, via the Overpass API (ODbL licence)
- Google Places API (New)
