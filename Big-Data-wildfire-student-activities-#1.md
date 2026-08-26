# 🧪 Student Activities: Big Data in Wildfire & Environmental Sensing

> **Prerequisites:** Basic knowledge of the 3 Vs (Volume, Velocity, Variety).  
> **Estimated Time:** 5–10 minutes per activity.

---

## 📌 Activity 1: Data Generation & Ingestion Sorter
**Goal:** Distinguish between how big data is *generated* (sources) and how it is *collected* (ingestion methods).  
**Time:** 5–7 minutes

### Instructions
Look at the list of raw data feeds from a bushfire monitoring system. Categorize each item into its **Data Type** (*Structured, Semi-Structured, or Unstructured*) AND match it to the most appropriate **Ingestion Method** (*Real-Time Stream, API/Batch Upload, or Edge Processing*).

#### Scenario Items:
1. **Live Thermal Drone Feed:** A continuous 4K video stream scanning the tree line for heat hotspots.
2. **IoT Weather Station Payload:** Hourly JSON logs sent from a backcountry sensor:  
   `{"station_id": "WS04", "temp": 32.5, "humidity": 12}`
3. **Historical Fire Log:** An archived 10-year CSV spreadsheet containing past forest fire locations and dates.
4. **Crowdsourced Photo Upload:** A geotagged smartphone photo of smoke uploaded to an app by a local tramper.

### 📝 Student Worksheet

#### Question 1: Complete the Matrix
| Item | Data Type (*Structured / Semi / Unstructured*) | Ingestion Method |
| :--- | :--- | :--- |
| **1. Drone Video** | | |
| **2. Weather JSON** | | |
| **3. Historical CSV** | | |
| **4. Tramper Photo** | | |

#### Question 2: Quick Challenge
> Why would a regional fire command center use **Real-Time Streaming** for Item #2 instead of a **Batch Upload** at the end of the day?

---

## 📌 Activity 2: The Storage Dilemma (Data Lake vs. Database)
**Goal:** Understand why traditional relational databases struggle with Big Data and when a Data Lake is required.  
**Time:** 8–10 minutes

### Scenario
You are the Lead Data Architect for *Fire and Emergency NZ*. Your platform receives **50 Terabytes** of mixed data daily, including high-definition satellite imagery, numeric soil sensor pings, emergency 111 audio calls, and public social media updates.

### 📝 Questions

#### Question 1: Database Failure Analysis
If you attempt to force all 50 Terabytes of mixed incoming data directly into a traditional relational database (SQL tables with fixed rows and columns) as soon as it arrives, what will happen? State **two** major technical issues that will occur.

1. ___________________________________________________________________________________
2. ___________________________________________________________________________________

#### Question 2: Storage Matching
Match each **Data Asset** to its ideal **Storage Paradigm**:

* **Storage Options:** 
  * `[A] SQL Relational Database`
  * `[B] NoSQL / Document Store`
  * `[C] Cloud Object Storage (Data Lake / Blob)`

* **Data Assets:**
  * `___` **1.** Raw, unprocessed 4K thermal footage files uploaded from reconnaissance drones.
  * `___` **2.** A master directory of registered firefighter IDs, active contact numbers, and assigned stations.
  * `___` **3.** Flexible JSON telemetry feeds that frequently add new sensor fields (e.g., adding air quality indices).

---

## 📌 Activity 3: Stream vs. Batch Processing Race
**Goal:** Differentiate between **Real-Time Stream Processing** and **Batch Processing** in time-critical scenarios.  
**Time:** 5–8 minutes

### Instructions
Read the two real-world operational tasks below. Identify whether each task requires **Batch Processing** or **Real-Time Stream Processing**, and justify your decision based on **Latency** and **Velocity**.

* **Task A: Immediate Threat Warning**
  * *Goal:* Triggering automatic emergency SMS alerts to nearby residents when forest sensors record temperatures over 40°C combined with wind spikes exceeding 60 km/h.
  * *Choice:* (Batch OR Stream?)
  * *Justification:* ___________________________________________________________________

* **Task B: Seasonal Risk Modeling**
  * *Goal:* Analyzing 50 years of regional rainfall deficits across Canterbury to update next summer’s fire permit regulations.
  * *Choice:* (Batch OR Stream?)
  * *Justification:* ___________________________________________________________________

---

## 📌 Activity 4: Exploratory Data Analysis (EDA) & Representation
**Goal:** Practice interpreting raw environmental logs to create meaningful data representations for decision-makers.  
**Time:** 8–10 minutes

### Raw Environmental Log Snippet
* `[10:00 AM] -> Sensor_A: Temp 22°C, Humidity 70%, Moisture 85% | Status: NORMAL`
* `[01:00 PM] -> Sensor_A: Temp 31°C, Humidity 40%, Moisture 40% | Status: WARNING`
* `[04:00 PM] -> Sensor_A: Temp 38°C, Humidity 15%, Moisture 12% | Status: CRITICAL`
* `[04:01 PM] -> Drone_01: Infrared Image #8832 -> Hotspot detected in Sector 4`

### 📝 Questions

#### Question 1: Trend Interpretation
What relationship or correlation do you observe between **Temperature**, **Humidity**, and **Fire Risk** as the day progresses?

#### Question 2: Representation Selection
How should this data be represented on a command control center screen for incident commanders? Select the best option and justify your choice:

* **[ ] Option A:** Display raw text log output line-by-line in real time on a command terminal.
* **[ ] Option B:** An interactive geographic map showing Sector 4 glowing red alongside a live line chart tracking soil moisture drop.
* **[ ] Option C:** A monthly summarized spreadsheet emailed to leadership at the end of the week.

* **Justification:** ___________________________________________________________________

#### Question 3: Hypothesis Generation
Based on the log snippet above, write a one-sentence testable hypothesis that an AI predictive fire model could use to evaluate risk automatically.

> *Example format: "If [sensor metric X] drops below Y% while [sensor metric Z] exceeds W°C, then..."*