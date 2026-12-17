# Location-Aware GeoAI, Satellite Earth Observation & Spatial RAG Platform

**Role:** MS Computer Science Thesis Researcher & Lead Developer (Virtual University of Pakistan, 2025–2026)  
**Published Preprint:** [EarthArXiv — DOI: 10.31223/X5DN93](https://doi.org/10.31223/X5DN93) *(December 2026)*  
**MSCS Thesis Title:** *AI Chatbot for Organic Land Preparation and Certification in Pakistan Using Retrieval-Augmented Generation (RAG)*  
**Supervisor:** Dr. Asma Batool, Assistant Professor, Department of Computer Science

<div class="geo-btn-row">
  <a class="geo-btn geo-btn-primary" href="https://doi.org/10.31223/X5DN93" target="_blank">Read Preprint on EarthArXiv (DOI)</a>
  <a class="geo-btn geo-btn-outline" href="https://ai-chat-bot-for-organic-farming.streamlit.app/" target="_blank">Launch Live App</a>
  <a class="geo-btn geo-btn-outline" href="https://www.youtube.com/watch?v=flic3z-mBps" target="_blank">Video Walkthrough</a>
  <a class="geo-btn geo-btn-outline" href="https://github.com/Hussnainaliresearcher/AI-chatbot-for-organic-farming" target="_blank">GitHub Repository</a>
</div>

*(Note: The live application is hosted on Streamlit Community Cloud; if sleeping, it wakes automatically within ~30 seconds.)*

!!! tip "Published EarthArXiv Preprint & Citation"
    **Ali, H.**, & Batool, A. (2026). *Location-Aware Spatial Retrieval-Augmented Generation and Multi-Sensor Earth Observation for Sustainable Organic Agriculture Across Pakistan's Agro-Ecological Zones*. EarthArXiv [Preprint]. [https://doi.org/10.31223/X5DN93](https://doi.org/10.31223/X5DN93)

---

## Video Walkthrough

<div class="geo-video-wrap">
  <iframe src="https://www.youtube.com/embed/flic3z-mBps" title="Location-Aware GeoAI & Satellite Earth Observation Platform Demo" allowfullscreen></iframe>
</div>

---

<div class="cv-justified" markdown="1">

## 1. Research Problem

Agriculture employs ~38% of Pakistan's workforce (21–25% of national GDP), yet generic Large Language Models hallucinate or ignore the country's **10 distinct agro-ecological zones**, while formal organic certification remains scarce despite over 1.51 million hectares of naturally organic farmland. This platform fuses **custom GIS digitization**, **location-aware Spatial RAG**, **live meteorology**, **multimodal visual learning**, and a **post-thesis multi-sensor satellite Earth Observation extension** into a grounded, farm-specific decision-support system.

---

## 2. Core Validated System Architecture (MSCS Thesis)
![Validated 10-Zone Agro-Ecological GeoJSON Map](../assets/images/jason.png)
![Location-Aware Spatial RAG Architecture](../assets/images/RAG.png)


* **Custom GIS Digitization & Spatial Localization:** Georeferenced the **Pakistan Agricultural Research Council (PARC)** 10-zone agro-ecological raster map in **QGIS (EPSG:4326)**, manually digitized vector polygons, validated geometry integrity in `geojson.io`, and integrated browser Geolocation API capture, Nominatim reverse geocoding, and **GeoPandas** point-in-polygon spatial joins with interactive **Folium** maps.
* **Location-Aware Spatial RAG Pipeline:** Curated regional agronomic and organic certification knowledge bases from **PARC, FAO, peer-reviewed literature, and the Pakistan Organic Association (POA)**. Engineered a modular **LangChain + OpenAI Embeddings + FAISS** pipeline (`RecursiveCharacterTextSplitter`, `chunk_size=600`, `overlap=80`, similarity search `top-k=6`) with `GPT-4o-mini` (`temperature=0.0`, `max_tokens=500`) and strict grounding prompts dynamically routing queries across Location-Based, Agro-Zone-Wise, District-Wise, Weather Forecast, and All-Pakistan modes.
* **Live Meteorology & Multimodal Visual Retrieval:** Integrated real-time **OpenWeatherMap API** temperature, humidity, wind, and 5-day rain forecasts driven by user GPS coordinates, alongside an automated YouTube tutorial retrieval layer embedding curated practical demonstrations when semantic relevance exceeds the configured threshold.

---

## 3. Empirical Validation & Benchmark Results

### A. Domain Expert Panel Certification (Pakistan Organic Association)
Formally evaluated and certified on **October 21, 2025** by a **5-member agricultural expert panel** chaired by **Dr. Hassan Ali Mughal** (Founder & CEO, Pakistan Organic Association), achieving an overall rating of **4.6 / 5.0 ("Excellent")**:

| Evaluation Criterion | Panel Score |
| :--- | :---: |
| **Location Detection** | **4.8 / 5.0** |
| **Scientific Correctness** | **4.7 / 5.0** |
| **Reliability & Timeliness** | **4.6 / 5.0** |
| **Contextual Relevancy** | **4.5 / 5.0** |
| **Completeness** | **4.4 / 5.0** |
| **Overall Certified Rating** | **4.6 / 5.0 (Excellent)** |

### B. Automated RAGAS Benchmarking (20 Domain Queries vs. Vanilla Baseline)

| Metric | Spatial RAG Platform | Vanilla GPT Baseline | Measurable Gain |
| :--- | :---: | :---: | :---: |
| **Context Precision** | **1.000** | — | Perfect retrieval precision |
| **Context Recall** | **1.000** | — | Perfect retrieval recall |
| **Semantic Similarity** | **0.880** | 0.733 | **+20.0%** |
| **Factual Completeness** | **0.925** | 0.438 | **+111.0%** |
| **FAISS Retrieval Faithfulness** | **0.608** | — | Grounded citation tracking |

---

## 4. Post-Thesis Multi-Sensor Satellite Earth Observation Extension

Following thesis completion, the platform was independently extended with a **Google Earth Engine (GEE)** satellite telemetry module (documented transparently in Section 4 of the EarthArXiv preprint). Accepting field polygons via GeoJSON upload, corner-plus-dimensions, or four-corner coordinates, the module fuses four orbital data streams:

* **Sentinel-2 (`S2_SR_HARMONIZED`):** Cloud-filtered 10m **NDVI** (vegetation vigor), **NDMI** (canopy moisture), true-color RGB, and downloadable 4-band (R, G, B, NIR) 10m **GeoTIFF** exports for QGIS.
* **NASA SMAP Level-4 (`SPL4SMGP/008`):** Surface topsoil moisture (%).
* **MODIS (`MOD11A1`):** Daytime Land Surface Temperature (°C).
* **USGS SRTM (`SRTMGL1_003`):** 30m terrain elevation (m) and slope (°).

Telemetry is synthesized into a weighted **Field Health Score (0–100)** (45% NDVI, 30% NDMI, 25% SMAP soil moisture), interactive Folium overlays, automated plain-language Field Briefings, and interactive telemetry Q&A.

---

## 5. BibTeX Citation

```bibtex
@misc{ali2026spatialrag,
  author       = {Ali, Hussnain and Batool, Asma},
  title        = {Location-Aware Spatial Retrieval-Augmented Generation and Multi-Sensor Earth Observation for Sustainable Organic Agriculture Across Pakistan's Agro-Ecological Zones},
  year         = {2026},
  month        = dec,
  publisher    = {EarthArXiv},
  doi          = {10.31223/X5DN93},
  url          = {[https://doi.org/10.31223/X5DN93](https://doi.org/10.31223/X5DN93)}
}
