# Location-Aware GeoAI, Satellite Earth Observation & Spatial RAG Platform

**Role:** MS Computer Science Thesis Researcher & Lead Developer (Virtual University of Pakistan, 2025–2026)  
**Thesis Title:** *AI Chatbot for Organic Land Preparation and Certification in Pakistan Using Retrieval-Augmented Generation (RAG)*  
**Supervisor:** Dr. Asma Batool, Assistant Professor, Department of Computer Science

<div class="geo-btn-row">
  <a class="geo-btn geo-btn-primary" href="https://ai-chat-bot-for-organic-farming.streamlit.app/" target="_blank">🚀 Launch Live Application</a>
  <a class="geo-btn geo-btn-outline" href="https://www.youtube.com/watch?v=flic3z-mBps" target="_blank">▶ Video Walkthrough</a>
  <a class="geo-btn geo-btn-outline" href="https://github.com/Hussnainaliresearcher/AI-chatbot-for-organic-farming" target="_blank">GitHub Repository</a>
</div>

*(Note: The live app is hosted on Streamlit Community Cloud; if sleeping, it wakes automatically within ~30 seconds.)*

---

## Video Walkthrough

<div class="geo-video-wrap">
  <iframe src="https://www.youtube.com/embed/flic3z-mBps" title="Location-Aware GeoAI & Satellite Earth Observation Platform Demo" allowfullscreen></iframe>
</div>

---

## 1. Research Problem

Agriculture employs ~38% of Pakistan's workforce (21–25% of GDP), yet generic Large Language Models hallucinate or ignore the country's **10 distinct agro-ecological zones**, while formal organic certification remains scarce despite extensive naturally organic farmland. This platform fuses **custom GIS digitization**, **Spatial RAG**, **multi-sensor satellite remote sensing**, and **live meteorology** into a grounded, farm-specific decision-support system.

---

## 2. Key Engineering & Earth Observation Components

* **Custom GIS Digitization & Spatial Localization:** Georeferenced the **Pakistan Agricultural Research Council (PARC)** 10-zone agro-ecological raster map in **QGIS (EPSG:4326)**, manually digitized vector polygons, validated the production GeoJSON, and integrated browser GPS capture, Nominatim reverse geocoding, and **GeoPandas** point-in-polygon spatial joins with interactive **Folium** maps.
* **Location-Aware Spatial RAG Architecture:** Curated regional agronomic and organic certification knowledge bases from **PARC, FAO, scientific literature, and the Pakistan Organic Association (POA)**. Engineered a modular **LangChain + OpenAI Embeddings + FAISS** pipeline (`chunk_size=600`, `overlap=80`, `top-k=6`) with `GPT-4o-mini` (`temperature=0.0`) and strict grounding prompts routing queries dynamically by agro-zone, district, or nationwide context.
* **Multi-Sensor Satellite Farm Insights (Google Earth Engine):** Accepts field polygons via GeoJSON upload, corner-plus-dimensions, or four-corner coordinates and fuses four EO streams:
  * **Sentinel-2 (`S2_SR_HARMONIZED`):** Cloud-filtered 10m **NDVI** (vegetation vigor), **NDMI** (canopy hydration), true-color RGB, and downloadable 4-band (R, G, B, NIR) 10m **GeoTIFF** exports for QGIS.
  * **NASA SMAP Level-4 (`SPL4SMGP/008`):** Surface topsoil moisture (%).
  * **MODIS (`MOD11A1`):** Daytime Land Surface Temperature (°C).
  * **USGS SRTM (`SRTMGL1_003`):** 30m terrain elevation (m) and slope (°).
  * Synthesizes telemetry into a weighted **Field Health Score (0–100)** (45% NDVI, 30% NDMI, 25% soil moisture), interactive Folium layers, automated plain-language Field Briefings, and interactive telemetry Q&A.
* **Multimodal Learning & Live Advisory Modules:** Zero-temperature `GPT-4o-mini` deterministic relevance judge (`max_tokens=10`) embedding curated farming video tutorials only on direct topical matches; real-time **OpenWeatherMap** forecasts; organic crop disease guides (Wheat, Rice, Potato, Sugarcane); and a 24-hour cached web-scraping RAG pipeline (`WebBaseLoader` + disk pickle fallback) for live organic input discovery.

---

## 3. Empirical Validation & Benchmark Results

### A. Domain Expert Panel Certification (Pakistan Organic Association)
Formally evaluated and certified by a **5-member agricultural expert panel** chaired by Dr. Hassan Ali Mughal, achieving an overall rating of **4.6 / 5.0 ("Excellent")**:

| Evaluation Criterion | Panel Score |
| :--- | :---: |
| **Location Detection** | **4.8 / 5.0** |
| **Scientific Correctness** | **4.7 / 5.0** |
| **Reliability & Timeliness** | **4.6 / 5.0** |
| **Contextual Relevancy** | **4.5 / 5.0** |
| **Completeness** | **4.4 / 5.0** |
| **Overall Certified Rating** | **4.6 / 5.0 (Excellent)** |

### B. Automated RAGAS Benchmarking (20 Domain Queries vs. Vanilla GPT Baseline)

| Metric | Spatial RAG Platform | Vanilla GPT Baseline | Gain |
| :--- | :---: | :---: | :---: |
| **Context Precision** | **1.000** | — | Perfect retrieval precision |
| **Context Recall** | **1.000** | — | Perfect retrieval recall |
| **Semantic Similarity** | **0.880** | 0.733 | **+20.0%** |
| **Factual Completeness** | **0.925** | 0.438 | **+111.0%** |
| **FAISS Retrieval Faithfulness** | **0.608** | — | Grounded citation tracking |

---

## 4. Future Research Trajectory

Extending the model-agnostic Spatial RAG pipeline toward **local open-source LLMs** for offline edge/Android deployment, multilingual two-way voice advisory for low-literacy smallholders, and **physics-informed multi-sensor EO + AI** crop stress and soil moisture forecasting.