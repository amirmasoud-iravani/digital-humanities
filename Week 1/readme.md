# Week 1: Foundations of Digital Humanities, Spatial Narratives & Web Data Collection

This module introduces the epistemology and history of Digital Humanities (DH), explores how spatial and visual methods transform architectural and urban history, and builds a practical foundation for collecting research data from the web and social platforms.

## Learning Objectives

- Distinguish Digital Humanities from basic digitization, big-data hype, or software training.
- Trace the technological and methodological evolution of DH from early computational text projects to generative AI.
- Understand how linked archives, historical GIS, 3D modeling, and visual narratives expand spatial and cultural heritage research.
- Design a reproducible, question-driven workflow for web and social media data collection using APIs, HTML parsing, and browser automation.

## 1. What Is Digital Humanities?

Digital Humanities is **not** simply adding digital tools to traditional humanities scholarship, mass-digitizing physical archives, replacing human interpretation with algorithms, or turning humanists into software engineers. At its core, DH represents a shift in **how we ask, see, and know** across the humanities.

### Historical & Methodological Evolution
- **Technological trajectory:** Punch cards (Roberto Busa's *Index Thomisticus*) -> Mainframes -> Personal computers -> Internet -> World Wide Web -> Big data -> Machine learning -> Generative AI.
- **Methodological trajectory:** Computational humanities -> Text encoding and standardization -> Digital archives and relational databases -> GIS and spatial humanities -> Network analysis and visualization -> Large-scale corpus studies -> Machine learning -> Generative AI.

### Core Application Domains
1. **Space & Place:** Mapping narrative geography in classical literature (e.g., the *Shahnameh*).
2. **Text & Language:** Tracking long-term shifts in media and public discourse.
3. **Data & Visualization:** Building analytical dashboards for economic and institutional records.
4. **Networks & Relations:** Mapping connections among political actors, parties, and cultural figures.
5. **Heritage & Archives:** Linking dispersed historical manuscripts, artifacts, and metadata.
6. **AI & Machine Learning:** Multivariate modeling in behavioral and psychological research.

## 2. Space, Architecture & Visual Narratives

Digital methods enable architectural, urban, and art historians to move from isolated single-source readings to linked corpora combining thousands of texts, photographs, historical maps, buildings, people, and events.

### Core Spatial & Visual Methods
- **OCR / HTR:** Converting historical manuscripts, inscriptions, and printed records into searchable text.
- **Text Analysis:** Extracting place names, themes, and spatial descriptions from travelogues and chronicles.
- **Relational Databases:** Linking structures, patrons, architects, restorations, and dates.
- **Historical GIS:** Georeferencing historical maps and analyzing spatial change over time.
- **Network Analysis:** Tracing relationships among pilgrims, builders, photographers, and conservators.
- **3D Modeling & Photogrammetry (HBIM):** Using 3D reconstruction as an analytical tool to test structural and historical hypotheses, not merely for display.

### Selected Reference Projects

| Project | Focus & Method |
| :--- | :--- |
| [ArchNet](https://www.google.com/search?q=https%3A%2F%2Fwww.archnet.org%2F) | Open-access digital archive of Islamic architecture and urbanism |
| [Khamseen](https://www.google.com/search?q=https%3A%2F%2Fsites.lsa.umich.edu%2Fkhamseen%2F) | Islamic art history visual resources, virtual exhibitions, and open teaching worksheets |
| [Ketabkhaneh](https://www.google.com/search?q=https%3A%2F%2Fketabkhaneh.org%2Fen%2F) | Linked Persian cultural and textual heritage repository |
| [Nowruzgan Travelogue](https://www.google.com/search?q=https%3A%2F%2Fnowruzgan.com%2Ftravelogue%2F) | Geotagged historical travelogues and conservation photography archives |
| [Negarestan](https://www.google.com/search?q=http%3A%2F%2Fwww.negarestandoc.ir) | Visual documentation and historical image analysis |
| [Digital Samos](https://www.google.com/search?q=https%3A%2F%2Fdigitalsamos.udc.es) & [Mapping Gothic France](https://www.google.com/search?q=https%3A%2F%2Fmcid.mcah.columbia.edu%2Fmapping-gothic) | Temporal mapping and historical GIS |
| [Emamzadeh Yahya Varamin](https://www.google.com/search?q=https%3A%2F%2Fkhamseen-emamzadeh-yahya-varamin.hart.lsa.umich.edu%2F) | Analytical 3D/HBIM architectural reassessment and interactive online exhibition |
| [Digital Lab for Islamic Visual Culture](https://www.google.com/search?q=https%3A%2F%2Fwww.digitallabivcc.com%2F) | Interactive historical environments and heritage storytelling (including game-based reconstructions) |

## 3. Web & Social Media Data Collection

### Golden Rules of Data Collection
1. Start with the **research question**, then identify the **data source**, and only then select the **extraction method**.
2. **Big data is not automatically good data**—sampling logic, bias awareness, and documentation matter far more than raw volume.

### Web Architecture Essentials
- **Frontend stack:** HTML / DOM tree, CSS selectors, and JavaScript (client-side rendering).
- **HTTP methods:** `GET`, `POST`, `PUT`, `DELETE`.
- **Browser DevTools:** Inspecting document structure in the **Elements** tab and capturing live JSON/XHR endpoints in the **Network** tab.

### Extraction Strategies
1. **API Interception (4-Step Workflow):**
   - Monitor live requests in browser **DevTools (Network tab)**.
   - Replicate and inspect endpoints in **Postman**.
   - Adjust query parameters (pagination, filters, date ranges).
   - Automate collection in Python using `requests`, `json`, and `pandas`.
2. **HTML Scraping:** Parsing static pages with CSS selectors or browser-based tools such as the **Web Scraper** extension.
3. **Browser Simulation:** Handling dynamic, JavaScript-rendered pages with headless browser tools like **Playwright**.

### Platform Tooling Landscape

| Platform | Common Collection Tools & APIs |
| :--- | :--- |
| **X (Twitter)** | X Official API, `twscrape`, Apify, Bright Data, Tweet Harvest |
| **Instagram** | Official API, `Instaloader`, `Instagrapi`, Bright Data, Apify, HikerAPI |
| **Telegram / Bale** | Official Bot API, `python-bale-bot` |

### Responsible Collection & the Role of LLMs
- Respect user privacy, platform Terms of Service, and polite rate limits.
- Log extraction metadata (collection date, parameters, tool versions) to guarantee reproducibility.
- **LLMs & MCP:** Use language models as an analysis or orchestration layer *above* extraction rather than relying on them for direct, reproducible scraping.

## Hands-On Exercise

1. Formulate one focused humanities research question that requires public web or archival data.
2. Open a candidate public website or digital archive in your browser and inspect it using **DevTools** (`Elements` and `Network` tabs).
3. Document whether the site's data is best collected via an underlying JSON API, static HTML parsing, or browser automation, and note any potential sampling biases or ethical constraints.

*Module adapted from the Allameh Tabataba'i University Digital Humanities Boot-camp curriculum.*
