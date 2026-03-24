# Exercise 5 Dynamic Mapping & Time-Machine Simulation

## Project Overview
This assignment builds a dynamic rainfall-risk mapping workflow for Week 5. The notebook supports both `LIVE` and `SIMULATION` modes, parses CWA-style rainfall JSON, converts stations into a GeoDataFrame, and overlays rainfall conditions with shelter locations to generate an interactive ARIA map.

The current submission uses the Typhoon Fung-wong simulation snapshot and produces a Taiwan-wide rainfall visualization with shelter risk overlays.

## Deliverables
- `Week5-Student.ipynb`
  Final notebook with the complete workflow.
- `ARIA_v3_Fungwong.html`
  Full interactive HTML map.
- `ARIA_v3_Fungwong_light.html`
  Lighter version of the map for browsers/environments that struggle with the full HTML.

## Data Sources
- Rainfall simulation snapshot:
  `fungwong_202511.json`
- Shelter point data:
  Week 3 shelter CSV dataset
- Live rainfall API target:
  CWA `O-A0002-001`

## Workflow Summary
1. Load environment settings and local data paths.
2. Read rainfall data from CWA API or simulation JSON.
3. Parse station coordinates and rainfall values (`1hr`, `3hr`, `24hr`).
4. Convert rainfall stations to `EPSG:4326` and shelters to `EPSG:3826`.
5. Build 5 km buffers around high-rainfall stations.
6. Use spatial join to identify shelters affected by nearby heavy rainfall.
7. Compute dynamic shelter risk:
   - `CRITICAL`: rainfall buffer `> 80 mm/hr`
   - `URGENT`: rainfall buffer `> 40 mm/hr` and terrain risk `HIGH`
   - `WARNING`: rainfall buffer `> 40 mm/hr` or terrain risk `HIGH`
   - `SAFE`: otherwise
8. Export interactive Folium maps as HTML.

## Key Outputs
- Rainfall station values:
  `rain_1hr`, `rain_3hr`, `rain_24hr`
- Nearest station attributes:
  `nearest_station_name`, `nearest_rain_1hr`, `nearest_rain_3hr`, `nearest_rain_24hr`
- Shelter dynamic risk classification:
  `SAFE`, `WARNING`, `URGENT`, `CRITICAL`

## Notes About HTML Viewing
The full HTML map is large because it contains many rainfall stations and shelter markers. If `ARIA_v3_Fungwong.html` is slow or fails to open in a previewer, use:

- `ARIA_v3_Fungwong_light.html`

This lighter version keeps all rainfall stations while reducing the number of shelter markers shown for display stability.

## AI Diagnostic Log
During development, several issues were encountered and resolved:

### 1. OSM / tile loading issue
The default map tiles initially triggered a blocked access error. The basemap was changed to `CartoDB Voyager` to improve compatibility.

### 2. Notebook preview issue
Large Folium outputs caused notebook preview problems in Windsurf. To reduce this, the notebook was updated to save maps as HTML and preview them with `IFrame` instead of embedding the full map object directly.

### 3. CRS mismatch risk
Spatial joins can silently fail when rainfall stations and shelters use different coordinate systems. The workflow explicitly reprojects rainfall stations to `EPSG:3826` before buffering and joining.

### 4. Duplicate shelter names
Using `shelter_name` as the deduplication key caused different shelters with the same name to collapse into one record. This was fixed by switching to a unique `shelter_id`.

### 5. Heavy HTML rendering
The full ARIA HTML contains thousands of markers and may be difficult to open in some preview environments. A lighter version was generated to improve usability without deleting the original full output.

## How To Run
Open `Week5-Student.ipynb`, restart the kernel, and run the cells in order. The generated maps will be written into the same folder as the notebook.
