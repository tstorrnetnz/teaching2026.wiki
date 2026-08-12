
# AS91908: Big Data Teaching Scenarios & Framework



## Part 1: Context Scenarios

### Scenario 1: Wildfire & Environmental Sensing (Te Waipounamu Network)
<img src="https://encrypted-tbn1.gstatic.com/licensed-image?q=tbn:ANd9GcQfiHnkBpgZtzN7WK3_CAR4IPPm1XoaPctzK_pFOo0WZkJoDL94XHKstr3FbNyKYYEEwLMbZcMX1lfTzjQ" alt="Satellite wildfire monitoring" width="450" />

* **Context:** Fire and Emergency NZ (FENZ), regional councils, and NIWA operate an environmental monitoring network across Te Waipounamu (the South Island). The system covers bushland, conservation estates, and rural agricultural zones.
* **Purpose:** The primary objective is to detect rural wildfire ignitions, predict real-time fire spread based on atmospheric conditions, and update long-term regional fire danger ratings.
* **Rationale:** Traditional localized weather stations and manual inspections cannot provide continuous coverage across vast geographic areas. High-frequency telemetry and imagery are needed to automate immediate hazard detection and maintain long-term climate records.
* **Technical Details:**
  * **Data Ingest:** 12,000 solar-powered IoT stations broadcast telemetry every 10 seconds, logging air temperature, humidity, soil moisture, 3D wind speed, and particulate densities ($PM_{2.5}$ / $PM_{10}$). Geostationary satellites stream 4K multispectral thermal tiles every 5 minutes. A mobile app ingests public emergency reports with geo-tagged photos and text notes.
  * **Data Formats:** Structured numeric metrics, semi-structured JSON app payloads with metadata tags, and unstructured high-resolution satellite/photo imagery.
  * **Scale & Throughput:** ~1.72 billion sensor records per day (~250 GB/day) alongside ~1.8 TB of daily satellite imagery. Peak app usage during wildfire events reaches 45,000 concurrent active sessions.
  * **Processing Infrastructure:** A distributed storage cluster ingests streaming data through an event pipeline. Real-time stream processing triggers alerts when localized thresholds are breached, while batch processing jobs execute nightly against a 1.5-Petabyte historical dataset.

---

### Scenario 2: Smart Card Ticketing & Urban Mobility (Metlink / AT Hop Network)

<img src="https://encrypted-tbn3.gstatic.com/licensed-image?q=tbn:ANd9GcT0R8NyZhrzGbqmIAK5BBPs7xSWrQZTaRxKNGrk8mIJn3F3IUmovCtkQOi7J6NeQ0AIIEpB9eS4qRGpxU4" alt="Public transport validator terminal" width="300" />

* **Context:** A regional public transport authority operates an integrated ticketing and transit monitoring system across metropolitan bus, suburban rail, and harbor ferry networks.
* **Purpose:** The system manages passenger fare collection, updates real-time passenger information displays at stops and in mobile apps, and provides travel pattern data for transport network planning.
* **Rationale:** Manual ticket counting and static timetables cannot handle dynamic passenger volumes or reflect real-world traffic delays. Continuous tracking of card taps and vehicle movements is required to keep passenger information accurate and allocate transit resources effectively.
* **Technical Details:**
  * **Data Ingest:** 4,200 onboard and station validator terminals process contactless smart card "tap-on / tap-off" events. 1,600 active transit vehicles stream GPS coordinates, velocity, door status, and automated passenger count estimates every 3 seconds. The public mobile app ingests route searches and balance check requests.
  * **Data Formats:** Structured financial and terminal transaction tables, semi-structured vehicle telemetry logs (JSON/XML), and unstructured user feedback/support text.
  * **Scale & Throughput:** 2.8 million daily passenger card transactions and 46 million vehicle GPS traces daily (~45 GB/day), generating a rolling 5-year database of ~82 Terabytes. App query traffic peaks at 12,000 requests per second during morning peak hours.
  * **Processing Infrastructure:** Ingestion occurs via distributed low-latency key-value stores. Stream processing updates real-time vehicle arrival estimates, while distributed batch processing runs off-peak to generate regional origin-destination matrices.

---

### Scenario 3: Precision Agriculture & Dairy Operations

<img src="https://encrypted-tbn3.gstatic.com/licensed-image?q=tbn:ANd9GcQbA9TaAA7LSvN_ULE2msao2xJGxdumvvg1v2Ny8Fkwm7XCUykhIWwrlGCPYbVhKnL98BgqKFkD5hf7Gy4" alt="Dairy cow with smart ear tag" width="400" />

* **Context:** A national dairy cooperative operates an automated livestock and pasture management system across 1,100 commercial farms comprising 800,000 dairy cows.
* **Purpose:** The system monitors individual animal health, automates feed allocation during milking, and measures pasture growth to optimize farm productivity and animal welfare.
* **Rationale:** Manual inspection of individual cows and pastures across large herds is labor-intensive and often detects health issues only after physical symptoms appear. Automated, continuous telemetry enables early intervention and precise resource management.
* **Technical Details:**
  * **Data Ingest:** Every cow wears a smart ear-tag/collar containing a 3-axis accelerometer and temperature sensor that broadcasts data every 60 seconds. Milking sheds capture volumetric yield, fat/protein ratios, and milk conductivity twice daily per cow. Autonomous drones capture multispectral pasture images weekly across 350,000 hectares.
  * **Data Formats:** Structured milk composition and yield records, semi-structured sensor telemetry streams, and unstructured multispectral drone imagery files.
  * **Scale & Throughput:** Ear-tags generate 1.15 billion data points daily (~180 GB/day). Milking sheds record 1.6 million structured yield entries daily, and drone surveys add ~12 Terabytes of raw image data weekly.
  * **Processing Infrastructure:** Local edge devices in milking sheds execute sub-second calculations to dispense custom feed mixes as cows enter bails. Centralized cloud infrastructure runs machine learning models on the aggregated telemetry to identify abnormal health patterns.

---

### Scenario 4: National E-Commerce & Retail Personalization

<img src="https://encrypted-tbn0.gstatic.com/licensed-image?q=tbn:ANd9GcR1t0GSCXuHxrStOGFirvhQHfEuT9QCfFt6SsgNUSj_pU1T8AzgNEndaaXQe0eboadQitz-we7w8KTcWBM" alt="E-commerce clickstream diagram" width="400" />

* **Context:** A national omnichannel retailer operates a high-traffic e-commerce platform linked to 90 physical department stores and 4 regional distribution fulfillment centers.
* **Purpose:** The system dynamically adjusts web search results, serves personalized product recommendations, manages real-time inventory synchronization across physical and digital storefronts, and optimizes restocking schedules.
* **Rationale:** Tracking completed transactions alone does not reveal customer browsing intent or site navigation friction. Collecting end-to-end clickstream interaction data allows the platform to tailor the user experience and maintain precise inventory levels across all sales channels.
* **Technical Details:**
  * **Data Ingest:** Web and mobile applications log user clickstreams, including page views, search terms, filter toggles, product hovers, cart additions, and abandoned items. Physical point-of-sale (POS) registers and warehouse management systems stream real-time inventory adjustments. Customer reviews and chat interaction logs are also ingested.
  * **Data Formats:** Structured inventory relational tables, semi-structured JSON clickstream event streams, and unstructured customer review text and chat logs.
  * **Scale & Throughput:** 14 million daily user sessions generate ~850 million interaction events per day. Data ingestion peaks at 35,000 events per second during major promotional sales events. Inventory systems process ~8 million stock ledger updates daily.
  * **Processing Infrastructure:** Stream processing engines process clickstream data to update recommendations within 100 milliseconds of user actions. Distributed batch analytical clusters run nightly to calculate inventory reorder thresholds across a 120-Terabyte historical database.

---

## Part 2: Generic Assessment Specification Framework

*Use this core question framework across any of the scenarios below to help students prepare for short and extended exam responses.*

### 1. Characteristics of Big Data (The Vs & Formats)
* **Identifying the Vs:** How does this system exhibit **Volume**, **Velocity**, and **Variety**? Which V creates the largest technical bottleneck for system engineers?
* **Data Classification:** Identify specific data points in the scenario that fall into:
  * **Structured** (e.g., fixed tables, relational database fields)
  * **Semi-structured** (e.g., JSON payloads, XML, tagged log files)
  * **Unstructured** (e.g., raw video, audio, free text, binary sensor blobs)
* **Veracity & Value:** What noise, missing data, or sensor/user errors could compromise the dataset's **veracity**? What actionable **value** does the organization gain from processing this data?

### 2. Infrastructure, Generation & Processing
* **Storage Systems:** Why would a traditional single-server relational database (SQL) fail in this scenario? How do **Distributed File Systems (HDFS)** or **NoSQL databases** solve this?
* **Batch vs. Stream Processing:**
  * Identify elements of the scenario requiring **Stream Processing** (real-time, immediate response).
  * Identify elements suited for **Batch Processing** (scheduled, historical, aggregate reporting).
* **Parallel Computing:** How does a distributed framework (e.g., **MapReduce**) break down computational tasks across multiple nodes to process this dataset?

### 3. Representation, Bias & Misrepresentation
* **Sampling Bias:** How could the collection method lead to **sampling bias**? Which demographic groups, geographical regions, or edge cases risk being under-represented or excluded?
* **Display & Visual Misrepresentation:** If this data is displayed on an executive dashboard or public map, how could visual design choices (e.g., truncated axes, aggressive data smoothing, inappropriate color scales) misinform decisions?
* **Correlation vs. Causation:** Identify a potential statistical correlation the system might uncover. Why is assuming **causation** dangerous in this context?

### 4. Ethics, Governance, Privacy & AI Overlap
* **Privacy & Re-identification:** If the dataset is released as "anonymized" open data, how could external datasets be cross-referenced to perform a **re-identification attack**?
* **Data Governance & Laws:** What responsibilities does the organization have under the **NZ Privacy Act 2020** regarding consent, purpose of collection, and storage security?
* **Overlap with Artificial Intelligence (AI):**
  * How does the Big Data pipeline provide the foundation for training AI/Machine Learning models in this context?
  * How does AI automate data processing or decision-making within the system?

---

## Part 3: Assessment Specification Alignment Matrix

| Specification Topic | Scenario 1 (Wildfire) | Scenario 2 (Transport) | Scenario 3 (Dairy) | Scenario 4 (Retail) |
| :--- | :---: | :---: | :---: | :---: |
| **3 Vs (Volume, Velocity, Variety)** | ★★★ | ★★★ | ★★☆ | ★★★ |
| **Data Formats (Structured/Unstructured)** | ★★★ | ★★☆ | ★★☆ | ★★★ |
| **Storage & Processing (HDFS/NoSQL)** | ★★☆ | ★★★ | ★★☆ | ★★★ |
| **Batch vs. Stream Processing** | ★★★ | ★★☆ | ★★☆ | ★★☆ |
| **Bias & Visual Misrepresentation** | ★★★ | ★★★ | ★☆☆ | ★★☆ |
| **Privacy, Ethics & Governance** | ★☆☆ | ★★★ | ★☆☆ | ★★★ |
| **Overlap with AI / Machine Learning** | ★☆☆ | ★☆☆ | ★★★ | ★★☆ |
| **Veracity & Data Quality** | ★★☆ | ★☆☆ | ★★★ | ★★☆ |
