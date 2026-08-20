# 91908 Big Data Interpretation, Representation & Visualisation
## Interpretation, Representation & Visualisation

---

### Overview & Context

Once Big Data has been collected, stored, and processed, it must be transformed into a format that humans can understand. Raw environmental datasets consisting of millions of sensor rows are useless to a firefighter or emergency manager during a crisis. 

This section covers **how raw data is formatted, visually represented, and interpreted** to support decision-making, while addressing the human factors and potential biases involved in visualising data.

> 🌲 **Our Core Scenario:** Fire and Emergency New Zealand (FENZ) incident commanders are monitoring a wildfire in the high country. They need real-time dashboards showing fire spread, atmospheric conditions, and population density to make life-saving evacuation decisions.

---

<details>
<summary><b>1. Data Representation Formats (Click to expand)</b></summary>

<br>

<details>
<summary><b>A. Structured, Semi-Structured & Unstructured Data Formats</b></summary>

<br>

Before data can be rendered on a visual dashboard, it exists in various digital formats.

| Format Type | Description | Wildfire Scenario Example |
| :--- | :--- | :--- |
| **Structured** | Highly organized data in fixed rows and columns with defined data types (e.g., Relational SQL databases, CSVs). | A tabular log of weather station readings containing explicit columns: `Timestamp`, `Sensor_ID`, `Temperature_C`, `Humidity_Pct`. |
| **Semi-Structured** | Data that does not conform to a rigid table structure but uses tags or markers to separate data elements (e.g., JSON, XML). | A JSON payload from an IoT sensor API: <br>`{"sensor_id": "NZ-904", "readings": {"temp": 38.2, "wind_speed": 45}}` |
| **Unstructured** | Data with no predefined conceptual model or organization (e.g., images, video, plain text). | Satellite infrared aerial photographs, social media posts, or audio recordings of 111 emergency phone calls. |

```mermaid
flowchart TD
    subgraph INPUTS["Raw Data Streams"]
        A["SQL / CSV Tables<br>(Structured)"]
        B["JSON / XML Payloads<br>(Semi-Structured)"]
        C["Thermal Images / Posts<br>(Unstructured)"]
    end

    subgraph PARSER["Data Transformation & Parsing Layer"]
        D["Data Normalisation & Structuring"]
    end

    subgraph OUTPUT["Visualisation Dashboard"]
        E["📊 GIS Heatmaps & Live Dashboards"]
    end

    A --> D
    B --> D
    C --> D
    D --> E
```

</details>

<details>
<summary><b>B. Data Cleaning & Preprocessing for Visualisation</b></summary>

<br>

Visualisations are only as reliable as the underlying data. Showing incorrect data during an emergency can cost lives.

* **Missing Values:** A broken weather sensor might transmit `NULL` or `-999` for temperature. Visualisation tools must handle missing data without skewing averages or breaking map layers.
* **Outliers & Sensor Noise:** A faulty thermistor might briefly register `999°C`. Preprocessing algorithms must filter out physical impossibilities before rendering charts.
* **Data Aggregation:** Displaying 10 million raw sensor points on a map causes browser lag and visual clutter. Data must be aggregated (e.g., averaged per 5-minute window or grouped by geographical grid sector) before rendering.

</details>

</details>

---

<details>
<summary><b>2. Data Visualisation Techniques & Tools (Click to expand)</b></summary>

<br>

<details>
<summary><b>A. Matching Visualisations to Communication Goals</b></summary>

<br>

Choosing the wrong chart type can obscure critical insights or lead to misinterpretation.

* **Geospatial Maps / Heatmaps:** Best for geographic distribution and spatial intensity (e.g., displaying fire hotspot density and smoke plume dispersion across Canterbury).
* **Line Graphs / Time-Series:** Best for displaying changes over time and tracking trends (e.g., tracking rate of ground temperature rise over a 12-hour period).
* **Bar Charts / Histograms:** Best for comparing categorical data or frequency distributions (e.g., comparing current water storage levels across different fire response districts).
* **Gauge / Metric Cards:** Best for real-time status display (e.g., a color-coded gauge showing current Danger Level: *Low*, *Moderate*, *Extreme*).

</details>

<details>
<summary><b>B. Interactive Dashboards & Real-Time Monitoring</b></summary>

<br>

In Big Data systems, static graphs are replaced by **interactive, real-time dashboards** (e.g., built using tools like Grafana, PowerBI, or GIS software).

* **Drill-Down Capability:** Users can click on an entire region on a map to zoom in and inspect individual sensor nodes.
* **Filtering & Layering:** Commanders can toggle different data layers on/off (e.g., hide social media noise, overlay live wind direction vectors over power grid maps).
* **Automated Thresholds & Alerts:** Dashboards highlight critical areas using visual cues (e.g., flashing red borders when humidity drops below 10% and wind speeds exceed 60 km/h).

</details>

</details>

---

<details>
<summary><b>3. Interpretation, Perception & Human Factors (Click to expand)</b></summary>

<br>

<details>
<summary><b>A. Cognitive Load & Human Information Processing</b></summary>

<br>

```mermaid
flowchart LR
    subgraph ANALYTICS["Visual Interpretation Pipeline"]
        direction LR
        A["Raw Visual Display<br>(Complex Maps & Charts)"] --> B["Human Perception<br>(Pre-attentive Processing)"]
        B --> C["Cognitive Interpretation<br>(Decision Making)"]
        C --> D["Action Executed<br>(Evacuation Order Issued)"]
    end
```

* **Cognitive Load:** The total amount of mental effort being used in working memory. During high-stress emergencies, cluttered or over-complicated dashboards cause visual fatigue and delay decision-making.
* **Pre-attentive Processing:** Using visual elements (such as color, size, and spatial grouping) that the human brain processes automatically in milliseconds before conscious thought:
  * *Color Coding:* Red instantly signifies high risk/danger, green signifies safe operational status.
  * *Size:* Larger markers on a map draw immediate attention to major fire outbreaks versus minor spot fires.

</details>

<details>
<summary><b>B. Misleading Visualisations & Bias</b></summary>

<br>

Visualisations can unintentionally or intentionally mislead viewers if designed poorly:

> ⚠️ **Common Visualisation Errors:**
> * **Truncated Y-Axes:** Starting a graph's y-axis at 30°C instead of 0°C makes a 2°C temperature rise look like a massive, catastrophic leap, creating unnecessary panic.
> * **Cherry-Picking Timeframes:** Showing only a 10-minute window of dropping temperatures to claim a fire risk has passed, ignoring a 24-hour upward trend.
> * **Inappropriate Color Scales:** Using smooth gradient colors where sharp, contrasting thresholds (e.g., clear distinction between *Safe* and *Unsafe*) are needed for emergency action.

</details>

</details>

---

<details>
<summary><b>4. Key Summary & NZQA Exam Tips (AS91908) (Click to expand)</b></summary>

<br>

To achieve **Merit** or **Excellence** in AS91908, you must move beyond describing what a graph looks like. You must **evaluate how visual design choices impact human interpretation and decision-making**.

| Concept | High-Level Understanding (Achieved) | In-Depth Explanation & Context (Merit/Excellence) |
| :--- | :--- | :--- |
| **Data Formats** | "Sensors output JSON data which gets turned into a map." | "Unstructured satellite imagery and semi-structured JSON sensor streams must be parsed, cleaned, and aggregated before visual rendering to ensure low-latency dashboard updates during critical emergency response." |
| **Visual Representation** | "Heatmaps are used to show fire locations using red colors." | "Geospatial heatmaps leverage pre-attentive visual processing, allowing incident commanders to reduce cognitive load and identify danger zones in milliseconds without manually reading tabular numerical logs." |
| **Interpretation & Bias** | "Graphs can be misleading if the axis doesn't start at zero." | "Inappropriate visual scaling or truncated axes can distort risk perception, leading decision-makers to either over-allocate emergency resources or fail to evacuate populations due to misrepresented trend severity." |

</details>

---

### Quick Revision Questions
1. Why is semi-structured data (like JSON) commonly used for streaming IoT weather sensor feeds instead of traditional relational database tables?
2. Explain how pre-attentive visual processing principles (color, size) help an emergency manager make faster decisions during a wildfire event.
3. How can a poorly chosen scale or truncated axis on a temperature graph lead to misinterpretation and bad decision-making in a public health or safety context?
4. Contrast a **static visual chart** with an **interactive real-time dashboard** in terms of how they support Big Data interpretation.