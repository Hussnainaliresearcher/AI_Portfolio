# Academic Curriculum Vitae

**Hussnain Ali**  
Narowal, Punjab, Pakistan · [hussnainaliresearcher@gmail.com](mailto:hussnainaliresearcher@gmail.com) · +92 306 6890938  
**ORCID:** [0009-0000-6113-1651](https://orcid.org/0009-0000-6113-1651) · [Research Paper (DOI)](https://doi.org/10.31223/X5DN93) · [GitHub](https://github.com/Hussnainaliresearcher) · [LinkedIn](https://www.linkedin.com/in/hussnain-ali-7162b2344/) · [Demo Playlist](https://www.youtube.com/playlist?list=PLbX9P98o6A1m-nxZt6LSuUJl22zov_a68) · [Kaggle](https://www.kaggle.com/hussnainali92)

<!-- Optional: Copy your universal PDF CV to docs/assets/cv/Hussnain_Ali_CV.pdf and uncomment the line below -->
<div class="geo-btn-row"><a class="geo-btn geo-btn-primary" href="../assets/cv/Hussnain_Ali_CV.pdf" target="_blank">Download Full Academic CV (PDF)</a></div>

---

<div class="cv-justified" markdown="1">

## Research Profile

Computer Science graduate (**MSCS, September 2026**) and published preprint author (**EarthArXiv, DOI: [10.31223/X5DN93](https://doi.org/10.31223/X5DN93)**) specializing in **GeoAI, Multi-Sensor Satellite Earth Observation (SAR & Optical), and Grounded Decision-Support Systems** for sustainable agriculture and environmental compliance. Combines hands-on geospatial pipeline engineering (**Google Earth Engine, Sentinel-1/2, NASA SMAP, QGIS**) with production cloud AI systems (**Spatial/Legal RAG, CNN commodity verification, FastAPI, Docker, AWS**) and eight years of academic teaching and institutional leadership. Seeking funded doctoral research and applied GeoAI opportunities investigating **uncertainty-aware geospatial AI, multi-sensor remote sensing fusion, and climate-resilient smallholder agricultural monitoring**.

---

## Publications & Research Papers

<div class="geo-preprint-card">
  <div class="geo-preprint-meta">
    <span class="geo-preprint-badge">Published Research Paper (Preprint) · Dec 2026</span>
    <a class="geo-doi-pill" href="https://doi.org/10.31223/X5DN93" target="_blank">DOI: 10.31223/X5DN93</a>
  </div>
  <h3>Location-Aware Spatial Retrieval-Augmented Generation and Multi-Sensor Earth Observation for Sustainable Organic Agriculture Across Pakistan's Agro-Ecological Zones</h3>
  <div class="geo-preprint-authors"><strong>Ali, H.</strong>, &amp; Batool, A. (2026) · <em>EarthArXiv</em> · Department of Computer Science, Virtual University of Pakistan</div>
  <p>
    Original applied GeoAI research paper presenting a validated spatial advisory platform combining custom QGIS digitization of Pakistan's 10 PARC agro-ecological zones (EPSG:4326), GeoPandas GPS spatial routing, deterministic FAISS Spatial RAG, live meteorological forecasting, and a post-thesis Google Earth Engine satellite extension (10m Sentinel-2 NDVI/NDMI/GeoTIFF, NASA SMAP L4 topsoil moisture, MODIS LST, and 30m USGS SRTM). Certified <strong>4.6 / 5.0 ("Excellent")</strong> by a 5-member Pakistan Organic Association expert panel and benchmarked on RAGAS with <strong>1.000 Context Precision/Recall</strong>, <strong>+20.0% Semantic Similarity</strong>, and <strong>+111.0% Factual Completeness</strong> over a vanilla GPT baseline.
  </p>
  <div class="geo-btn-row">
    <a class="geo-btn geo-btn-primary" href="https://doi.org/10.31223/X5DN93" target="_blank">Read Full Research Paper (DOI)</a>
    <a class="geo-btn geo-btn-outline" href="https://github.com/Hussnainaliresearcher/AI-chatbot-for-organic-farming" target="_blank">Source Code &amp; GeoJSON</a>
    <a class="geo-btn geo-btn-outline" href="https://ai-chat-bot-for-organic-farming.streamlit.app/" target="_blank">Live Web App</a>
  </div>
</div>

---

## Education

**09/2021 – 09/2026 | Master of Science in Computer Science (MSCS)** — *Virtual University of Pakistan*

* **CGPA:** 3.02 / 4.00 · **Medium of Instruction:** English
* **Thesis:** *"AI Chatbot for Organic Land Preparation and Certification in Pakistan Using Retrieval-Augmented Generation (RAG)"* — Supervised by Dr. Asma Batool, Assistant Professor, Department of Computer Science. Distilled and published as an open-access research paper on EarthArXiv ([DOI: 10.31223/X5DN93](https://doi.org/10.31223/X5DN93)).

**2013 – 2017 | Bachelor of Science in Computer Science (BSCS)** — *COMSATS Institute of Information and Technology, Islamabad*

* **CGPA:** 3.33 / 4.00 · **Medium of Instruction:** English
* **Final Year Project (*ImageCom*):** Designed a camera-based optical file-transfer protocol encoding binary documents into four-corner color-coded visual frames for RF-free environments, building early proficiency in image encoding, computer vision decoding, and signal reliability.

---

## Research & Engineering Projects

### 1. Multi-Sensor GeoAI & Legal RAG Platform for EUDR Compliance *(2026)*
[Case Study](projects/eudr_geoai.md) · [Video Demo](https://www.youtube.com/watch?v=HUVxpAgYKeI) · *AWS instance spun up on request; private repo available on request*

* Engineered and deployed an end-to-end Earth Observation and legal risk-triage platform supporting **Regulation (EU) 2023/1115 (EUDR)** due diligence using Python, FastAPI, Streamlit, Docker, Redis, PostgreSQL/Supabase, Google Earth Engine, and AWS EC2/ECR with GitHub Actions CI/CD.
* Built a cross-sensor verification pipeline fusing **10m weekly Sentinel-1 SAR alerts (RADD)** with **30m Hansen GFC** optical tree-cover loss, **JRC Tropical Moist Forest (TMF)** degradation baselines, **ETH Zürich 2020 10m LiDAR canopy height**, **ESA WorldCover**, **WDPA** protected areas, and **10m Forest Data Partnership CNN commodity models** paired with before/after Sentinel-2 RGB inspection.
* Developed a hybrid deterministic/MMR **FAISS Legal RAG** engine indexed over EUDR Articles 2, 3, 9–12, and 29 with automated citation verification, source PDF highlighting, 1-click **EU TRACES-NT GeoJSON** export, and cryptographic **SHA-256 QR** report integrity stamps.
* Diagnosed key operational bottlenecks—primary humid forest mask limits in SAR alerting and false-positive/false-negative uncertainty in shaded smallholder agroforestry—shaping a clear doctoral research direction in cloud-resilient SAR/optical fusion.

### 2. Location-Aware GeoAI, Satellite EO & Spatial RAG Platform *(MSCS Thesis & Published Paper, 2025–2026)*
[Case Study](projects/chatbot.md) · [Research Paper (DOI)](https://doi.org/10.31223/X5DN93) · [Live App](https://ai-chat-bot-for-organic-farming.streamlit.app/) · [GitHub](https://github.com/Hussnainaliresearcher/AI-chatbot-for-organic-farming) · [Video Demo](https://www.youtube.com/watch?v=flic3z-mBps)

* Georeferenced and manually digitized the **PARC 10 agro-ecological zones** map in **QGIS (EPSG:4326)** into a production GeoJSON layer integrated with browser GPS capture, Nominatim reverse geocoding, GeoPandas spatial joins, and interactive Folium map visualization.
* Engineered a **Google Earth Engine** multi-sensor farm telemetry module integrating **Sentinel-2 (10m NDVI/NDMI, 4-band GeoTIFF exports)**, **NASA SMAP Level-4** topsoil moisture, **MODIS LST**, and **USGS SRTM (30m)** elevation/slope into a weighted **Field Health Score (0–100)**, live weather forecasts, and automated AI field briefings.
* **Empirical Validation:** Formally certified **4.6 / 5.0 ("Excellent")** by a 5-member **Pakistan Organic Association** expert panel (Location Detection: 4.8/5.0; Scientific Correctness: 4.7/5.0). Outperformed a vanilla GPT baseline on **RAGAS** evaluation across 20 queries with **1.000 Context Precision**, **1.000 Context Recall**, **+20.0% Semantic Similarity**, and **+111.0% Factual Completeness**.

### 3. Interactive AutoML & Exploratory Data Analysis Studio *(2026)*
[Overview](projects/automl_studio.md)

* Built a self-service machine learning web application enabling users to upload custom tabular datasets, execute automated Exploratory Data Analysis (EDA), benchmark and train multiple supervised ML algorithms, evaluate performance metrics, and export trained results.

---

## Teaching & Academic Leadership Experience

**Government Higher Secondary School Rayya Khas** — *Narowal, Punjab, Pakistan*

* **2022 – Present | In-charge Principal & Higher Secondary Computer Science Educator:** Direct daily academic operations, faculty coordination, curriculum scheduling, and institutional administration for secondary and higher secondary cohorts while teaching Grades 11–12 Computer Science (programming fundamentals, data structures, databases, and applied project mentorship).
* **2018 – 2022 | Secondary School Educator (SSE) – Computer Science:** Taught Computer Science across secondary classes, designing structured laboratory exercises, standardized assessments, and applied technical instruction for four consecutive academic years prior to appointment as In-charge Principal.

---

## External Validation & Languages

* **2026 — Published Research Paper on EarthArXiv (`10.31223/X5DN93`):** Open-access preprint indexed with a permanent Crossref DOI, linked to ORCID (`0009-0000-6113-1651`), with public source code and digitized GeoJSON data.
* **2025 — Domain Expert Panel Certification (4.6 / 5.0, "Excellent"):** Formally evaluated and certified (Oct 21, 2025) by a 5-member agricultural expert panel of the **Pakistan Organic Association (POA)**, chaired by Dr. Hassan Ali Mughal.
* **Languages:** **English** — Fluent (Reading, Writing, Technical Presentation; Official Medium of Instruction for BSCS & MSCS) · **Urdu** — Native.

</div>

---

## Academic References

* **Dr. Asma Batool** — Assistant Professor, Department of Computer Science, Virtual University of Pakistan *(MSCS Thesis Supervisor)* · `asmabatool@vu.edu.pk`
* **Dr. Muhammad Salman Bashir** — Assistant Professor, Department of Computer Science, Virtual University of Pakistan · `salmanbashir@vu.edu.pk`
