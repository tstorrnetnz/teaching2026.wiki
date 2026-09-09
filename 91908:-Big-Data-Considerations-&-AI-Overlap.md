# 📘 AS91908: Big Data Considerations & AI Overlap (Wildfire Sensing Context)

> **Context:** Wildfire & Environmental Sensing in New Zealand  
> **Target Audience:** Year 13 NCEA Digital Technologies (Standard 91908)  

---

## 📌 Part 1: Student Revision Notes

### 1. Big Data Considerations: Privacy, Ethics & Governance

When deploying massive sensor networks, satellite feeds, and drone tracking systems across regional New Zealand, managing the data responsibly is just as critical as analyzing it.

#### 🔒 Privacy (The Individual)
* **The Challenge:** High-resolution thermal cameras on drones, citizen science app uploads, or mobile phone telemetry can inadvertently capture private private property, residential backyards, or personal location movements.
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