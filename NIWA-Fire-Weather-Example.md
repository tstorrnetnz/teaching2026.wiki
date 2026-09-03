# 📊 Case Study Analysis: NIWA Fire Weather Portal (Mid-South Canterbury Region)

> **Context:** [NIWA Fire Weather Portal – Mid-South Canterbury](https://fireweather.niwa.co.nz/region/Mid-South-Canterbury)  


---

## 1. Data Generation & Collection (The Source)

The NIWA Fire Weather site relies on automated, high-density data ingestion across rural New Zealand, including the Mid-South Canterbury region (e.g., Timaru, Waimate, Fairlie, Lake Tekapo).

* **Continuous IoT Automated Weather Stations (AWS):** Ground stations transmit readings every 10–60 minutes.
  * **Structured Numerical Feeds:** Dry-bulb temperature (°C), relative humidity (%), 10-minute average wind speed (km/h), wind direction, and 24-hour cumulative rainfall (mm).
* **Ingestion Protocols:** Real-time stream processing and automated API polling ingest these feeds into NIWA’s central database servers.
* **Derived Index Calculation:** Raw environmental variables are immediately passed into software models to compute standard **Fire Weather Index (FWI)** components:
  * **FFMC (Fine Fuel Moisture Code):** Reflects ease of ignition in surface litter.
  * **DMC / DC (Duff Moisture Code & Drought Code):** Reflects moisture deep in organic soil layers.
  * **BUI (Buildup Index):** Total amount of fuel available for combustion.
  * **ISI (Initial Spread Index):** Expected rate of fire spread based on wind and fine fuel moisture.
<img width="1293" height="909" alt="Screenshot from 2026-09-04 11-34-57" src="https://github.com/user-attachments/assets/c8ad1349-b6f3-4c8e-87f4-ebdbb399bc1d" />

---

## 2. Storage & Processing Paradigms

| Technical Layer | Implementation on NIWA Fire Weather |
| :--- | :--- |
| **Data Types** | **Structured Data:** Time-series tables of temperatures, rainfall, and calculated FWI metrics.<br>**Semi-Structured / Spatial Data:** GeoJSON/GIS layers for region boundaries and weather station coordinates. |
| **Storage Strategy** | Time-series databases (optimized for historical lookup and trend plotting) paired with GIS spatial data stores. |
| **Processing Modes** | **Real-Time Stream Processing:** Station updates refresh hourly to update current fire risk indicators.<br>**Batch Processing:** Overnight runs compile historical 30-year averages, calculate daily maximums, and generate 3–5 day predictive forecast models. |

---

## 3. Data Interpretation & Representation (How Decisions Are Made)

Raw numbers (`Temp: 31.2°C`, `Wind: 45 km/h`, `RH: 18%`) are difficult for human emergency managers to evaluate rapidly. The NIWA portal translates complex, multi-variable Big Data into intuitive, actionable visual representations.

### A. Color-Coded Categorical Risk Scales
* **Visual Encoding:** FWI values are mapped directly to a 5-tier color scale (**Low [Green]**, **Moderate [Yellow]**, **High [Orange]**, **Very High [Red]**, **Extreme [Purple]**).
* **NCEA Insight:** This abstracts complex mathematical models into an instant visual signal for public safety and fire permit controllers (e.g., Fire and Emergency NZ).

<img width="1255" height="545" alt="Screenshot from 2026-09-04 11-35-36" src="https://github.com/user-attachments/assets/af8818b4-b786-4a98-8420-ab62e62734cb" />

<img width="1373" height="952" alt="Screenshot from 2026-09-04 11-36-13" src="https://github.com/user-attachments/assets/aa2d7f97-e9a2-4e52-8c8b-e2ff4c307dbf" />


### B. Geographic & Spatial Visualization
* **Interactive Map Layer:** Displays regional weather stations across Mid-South Canterbury overlaid on top of terrain maps.
* **Spatial Interpolation:** Users can view heatmaps showing how fire danger shifts across microclimates (e.g., comparing coastal Timaru to inland high-country Mackenzie Basin).

### C. Time-Series & Trend Visualizations
* **Line Graphs & Dual-Axis Plots:** Plots today's live readings against **Historical Normals (30-year averages)** and **All-Time Record Extremes**.
* **NCEA Insight:** This allows analysts to conduct **Exploratory Data Analysis (EDA)**—instantly spotting anomalies (e.g., *"Is Canterbury drier this November than the 30-year average?"*).
<img width="1344" height="670" alt="Screenshot from 2026-09-04 11-36-34" src="https://github.com/user-attachments/assets/828ead65-676b-42c8-9044-999fd1858442" />

---

## 💡 NCEA Student Discussion Questions (5-Minute Classroom Prompt)

1. **Variety & Veracity:** What happens to the Fire Weather Index calculation if a weather station sensor fails or reports a negative humidity reading due to a bug? How must NIWA handle data cleaning (Veracity) before displaying the map?
2. **Representation Choice:** Why does Fire and Emergency NZ use color-coded gauges (**Low** to **Extreme**) on public roadside signs rather than publishing raw **BUI** or **ISI** numbers?
3. **Stream vs. Batch:** Which feature on the NIWA site relies on *Stream Processing* (real-time updates), and which feature relies on *Batch Processing* (historical comparisons)?