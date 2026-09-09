# 📘 AS91908: Big Data Considerations & AI Overlap (Wildfire Sensing Context)

> **Context:** Wildfire & Environmental Sensing in New Zealand  
> **Target Audience:** Year 13 NCEA Digital Technologies (Standard 91908)  

---

## 📌 Part 1: Student Revision Notes

### 1. Big Data Considerations: Privacy, Ethics & Governance

When deploying massive sensor networks, satellite feeds, and drone tracking systems across regional New Zealand, managing the data responsibly is just as critical as analyzing it.

#### 🔒 Privacy (The Individual)
* **The Challenge:** High-resolution thermal cameras on drones, citizen science app uploads, or mobile phone telemetry can inadvertently capture private property, residential backyards, or personal location movements.
* **Key Principles:**
  * **Privacy Act 2020 (NZ):** Organizations must collect only the personal information necessary for a lawful purpose (e.g., public safety during a wildfire).
  * **Anonymization & Redaction:** Automated algorithms must strip metadata, obscure facial details, or blur residential land in drone feeds before storing or publishing data.

#### ⚖️ Ethics (The Society)
* **Algorithmic Bias in Evacuations:** If historical training data primarily comes from populated urban/suburban regions, predictive models might underestimate fire spread rates in remote rural farming communities or iwi-managed land.
* **Proportionality & Data Ownership:** Collecting data continuously on private farmland (e.g., soil moisture, water usage) creates tension between public safety overrides and landowner property rights.

#### 🏛️ Governance (The System & Māori Data Sovereignty)
* **Data Lifecycle & Access Controls:** Who controls the fire data lake? Fire and Emergency NZ (FENZ), local councils, or private forestry companies? Strict role-based access controls (RBAC) ensure raw feeds are protected from unauthorized access or commercial exploitation.
* **Māori Data Sovereignty (Taonga):** Environmental data collected over ancestral land (whenua), indigenous forests (ngahere), and native species is considered *taonga* (treasured possession). Under Treaty of Waitangi principles, iwi must have authority over how environmental data about their traditional lands is collected, stored, and shared.

---

### 2. Overlap with Artificial Intelligence (AI)

Big Data and AI have a symbiotic relationship: **Big Data provides the raw fuel (volume, variety, velocity), while AI provides the engine to extract predictive value.**

* **RAW BIG DATA INFLOW:** IoT Weather Sensors, Thermal Satellite Imagery, Historical Wind Logs
* **MACHINE LEARNING / AI:** Computer Vision (Drone Video), Predictive Neural Networks, Anomaly Detection Models
* **ACTIONABLE OUTCOME:** Early Smoke Detection, Evacuation Alerts, Risk Heatmaps

#### 🔍 How AI Processes Environmental Big Data
* **Computer Vision (CV) on Unstructured Media:** Human operators cannot monitor thousands of live video feeds from mountain cameras or drones 24/7. Convolutional Neural Networks (CNNs) process streaming video frames to detect smoke plumes or thermal hotspots within milliseconds.
* **Predictive Modeling (Machine Learning):** AI models analyze high-velocity streams of humidity, wind, and soil moisture against decades of historical batch data to forecast where a wildfire will travel over the next 6 hours.
* **Automated Decision-Making & Human-in-the-Loop:** While AI can automatically trigger regional alert thresholds, critical real-world decisions (e.g., ordering a mandatory community evacuation) usually retain a "human-in-the-loop" to verify accuracy and prevent false alarms.

---

## 📌 Part 2: Student Activities (10–15 Minutes)

### 🧪 Activity 1: Ethics & Privacy Dilemma (7 minutes)

**Scenario:** During a major wildfire threat in Canterbury, FENZ deploys autonomous high-altitude drones equipped with high-resolution thermal imaging cameras. The drones fly over private high-country sheep stations to map fire lines.

#### 📝 Questions to Answer:

1. **Privacy vs. Safety:** The drone feed records private landowners' homes, farm vehicles, and daily routines. What specific step should the data engineering team take *before* saving this footage into a public access data lake?


2. **Māori Data Sovereignty:** The sensor network is expanded onto DOC land that forms part of a local iwi's ancestral territory. Under Māori Data Sovereignty principles, what rights should local iwi have regarding the data collected on their whenua?


3. **Bias Check:** An AI alert system was trained using 20 years of weather data from coastal towns. Why might this AI model give inaccurate or dangerous predictions when applied to inland alpine valleys?


---

### 🧪 Activity 2: The Big Data + AI Pipeline (8 minutes)

**Instructions:** Match the appropriate **Big Data Concept**, **AI Technique**, and **Real-World Wildfire Application** by completing the table below.

#### Concepts & Technologies:
* **Data Layer:** Unstructured 4K Aerial Video Feed
* **AI Layer:** Computer Vision / Object Detection Algorithm
* **Big Data Challenge:** Ingesting High-Velocity & High-Volume Data in Real Time

#### 📝 Complete the Scenario Matrix:

| Operational Step | Big Data Feature | AI Technique Used | System Output / Decision |
| :--- | :--- | :--- | :--- |
| **Step 1: Smoke Spotting** | Unstructured Video Streams (*Variety*) | Computer Vision (Pattern Recognition) | *Example: Instant hotspot alert sent to control room* |
| **Step 2: Spread Prediction** | High-Volume Time-Series Sensor Logs (*Velocity*) | _____________________________________ | _____________________________________ |
| **Step 3: False Alarm Filtering** | Multi-Sensor Veracity Checks (*Veracity*) | Anomaly Detection Model | _____________________________________ |

#### 📝 Reflection Question:
> Why is Big Data essential for AI fire models to work? What would happen to an AI model's accuracy if it was trained on a small, low-variety dataset (e.g., only 1 week of weather data from 1 station)?
> 
