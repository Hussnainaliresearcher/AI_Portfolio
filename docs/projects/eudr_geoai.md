# Multi-Sensor GeoAI & Legal RAG Platform for EUDR Compliance

**Role:** Independent Researcher & Full-Stack GeoAI Engineer (2026)  
**Domain:** Satellite Earth Observation (SAR + Optical), Deep Learning Commodity Mapping, Regulatory Legal RAG, Cloud MLOps

<div class="geo-btn-row">
  <a class="geo-btn geo-btn-primary" href="https://www.youtube.com/watch?v=HUVxpAgYKeI" target="_blank">▶ Watch Full Walkthrough (YouTube)</a>
  <a class="geo-btn geo-btn-outline" href="https://eudr-compliance.duckdns.org/" target="_blank">Live AWS Endpoint (Paused on Request)</a>
  <a class="geo-btn geo-btn-outline" href="../../contact/">Request Live Server / Repo Access</a>
</div>

!!! info "Live Server & Repository Note for Reviewers"
    To manage cloud compute costs responsibly between demonstrations, the AWS EC2 instance (`eudr-compliance.duckdns.org`) is paused when idle and can be **launched immediately upon request** for academic reviewers or PhD supervisors. Source code is maintained in a private repository and available for inspection upon request.

---

## Video Walkthrough

<div class="geo-video-wrap">
  <iframe src="https://www.youtube.com/embed/HUVxpAgYKeI" title="Multi-Sensor GeoAI & Legal RAG Platform for EUDR Compliance" allowfullscreen></iframe>
</div>

---

## 1. Problem Statement & Motivation

Under the **EU Deforestation Regulation (Regulation (EU) 2023/1115 — EUDR)**, operators placing high-risk commodities (cocoa, coffee, oil palm, rubber, soy, cattle, wood) on the EU market must verify that production plots are free of deforestation and forest degradation after **December 31, 2020**. Relying exclusively on annual optical tree-cover datasets introduces two critical operational failures:

1. **Persistent Tropical Cloud Cover:** Optical sensors suffer 6-to-16-month monitoring blind spots over humid equatorial regions.
2. **False Positives on Legal Land Use:** Generic tree-cover loss products flag vegetation taller than 5 meters, conflating legal replanting of established plantations with illegal deforestation.

---

## 2. Multi-Sensor Earth Observation & GeoAI Pipeline

Engineered on **Google Earth Engine (GEE)** with Python geospatial libraries (**GeoPandas, Rasterio, QGIS**), the platform executes multi-layered spatial triage for any uploaded polygon or country-level query:

| Layer / Module | Satellite & Geospatial Datasets | Analytical Function |
| :--- | :--- | :--- |
| **Global Live Watch** | Country boundaries, Hansen GFC (2021–2025), **WDPA** | Year-wise tree-cover loss filtering and Protected Area overlap screening |
| **Optical / SAR Cross-Verification** | **10m Sentinel-1 C-band SAR (RADD)** vs. **30m Hansen GFC** | Surfaces sensor agreement and divergence to separate live weekly clearing from historical or non-primary harvesting |
| **Degradation & 2020 Structural Baseline** | **EC JRC Tropical Moist Forest (TMF)** (1990–present) & **ETH Zürich 2020 10m LiDAR Canopy Height** | Tracks historical forest degradation (EUDR Art. 2(7)) and verifies pre-cutoff canopy structure |
| **Deep Learning Commodity Check** | **Forest Data Partnership 10m CNN** (Cocoa, Coffee, Oil Palm, Rubber), **ESA WorldCover**, Sentinel-2 RGB | 25% confidence threshold mismatch screening paired with before/after Sentinel-2 visual triage |

---

## 3. Legal RAG, Customs Interoperability & Report Integrity

* **Grounded Legal RAG Engine:** Hybrid deterministic and Maximal Marginal Relevance (**MMR**) **FAISS** vector retrieval indexed over **EUDR Articles 2, 3, 9–12, and 29**, featuring automated citation verification and source PDF highlighting.
* **EU TRACES-NT Compatibility:** 1-click export of validated farm polygons into **EU TRACES-NT compliant GeoJSON**.
* **Tamper-Evident Auditability:** Structured due diligence reports stamped with a cryptographic **SHA-256 hash** and scannable **QR verification code** to preserve post-generation integrity.

---

## 4. Production Cloud Architecture

* **Decoupled Services:** **FastAPI** REST backend paired with an interactive **Streamlit** geospatial dashboard.
* **Persistence & Caching:** **PostgreSQL / Supabase** for user and audit logging, plus **Redis** caching to reduce redundant Google Earth Engine queries.
* **DevOps:** Containerized with **Docker**, automated via **GitHub Actions CI/CD**, and deployed on **AWS EC2 / ECR** behind an HTTPS reverse proxy.

---

## 5. Methodological Honesty & Doctoral Research Agenda

Framing automated satellite alerts strictly as **first-pass risk triage**, building this platform exposed three open scientific bottlenecks that directly motivate my PhD research:

1. **Forest Mask Boundaries:** RADD SAR alerts are masked to primary humid tropical forests to avoid dry-season leaf-drop backscatter noise, leaving dry forests and secondary regrowth reliant on cloud-vulnerable optical layers. Investigating raw Sentinel-1 backscatter and interferometric coherence time-series outside primary masks is a key research direction.
2. **Shaded Agroforestry Uncertainty:** Multi-layered smallholder cocoa and coffee farms lack industrial plantation geometry, causing both false negatives (understory clearing under shade trees) and false positives (routine shade pruning). Calibrating uncertainty against ground-truthed smallholder parcels is essential to protect compliant farmers.
3. **Evidentiary Provenance:** True regulatory auditability requires binding per-alert dated imagery chips, sensor provenance, and statistically validated regional commission/omission error rates directly into compliance reports.