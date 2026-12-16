# Week 1: Foundations of Digital Humanities, Spatial Narratives & Web Data Collection

**Dates:** Thursday, 16 Mehr & Friday, 17 Mehr 1405  
**Program:** Allameh Tabataba'i University Digital Humanities Boot-camp (عاد)  
**Uploaded Materials:** `معرفی_عاد.pdf`, `هاله_حاج_یاسینی_علوم_انسانی_دیجیتال،_فضا_و_روایت_های_دیداری.pdf`, `استخراج_داده_از_وب_و_شبکه_های_اجتماعی.pdf`

## Schedule Overview

| Day | Time | Session Title | Instructor | Materials |
| :--- | :--- | :--- | :--- | :--- |
| Thu, 16 Mehr | 14:00–14:10 | Opening | — | None |
| Thu, 16 Mehr | 14:10–14:20 | Vice-President for Education Remarks | Dr. Morteza Taheri | None |
| Thu, 16 Mehr | 14:30–15:00 | Introduction to Digital Humanities & Its History | Dr. Azadeh Mirzaei | `معرفی_عاد.pdf` |
| Thu, 16 Mehr | 15:00–15:30 | DH: Space & Visual Narratives | Dr. Haleh Haj-Yasini | `هاله_حاج_یاسینی_...pdf` |
| Thu, 16 Mehr | 15:30–16:00 | DH & Interdisciplinary Approaches | Dr. Alireza Haddadi | *Not uploaded* |
| Fri, 17 Mehr | 14:00–17:00 | Web & Social Media Data Extraction | Majid Pourkashani | `استخراج_داده_از_وب_...pdf` |

## Learning Objectives

- Distinguish Digital Humanities (DH) from mere digitization or software training.
- Trace the historical and methodological evolution of DH from early computational linguistics to generative AI.
- Understand how spatial humanities, historical GIS, 3D modeling, and visual archives transform architectural and urban research.
- Master the conceptual and technical workflow for web and social media data collection, including API interception, HTML scraping, and ethical/methodological safeguards.

## Session 1: Introduction to Digital Humanities & Its History

**Instructor:** Dr. Azadeh Mirzaei

### What Digital Humanities Is *Not* vs. What It *Is*
- **Not** merely adding technology to traditional humanities research.
- **Not** equivalent to big data or mass digitization alone.
- **Not** replacing human interpretation with computation, nor turning humanists into software engineers.
- **What it is:** A fundamental shift in the way we **ask, see, and know** in the humanities.

### Historical Evolution
- **Technological trajectory:** Punch cards (Busa project) -> Mainframes -> Personal computers -> Internet -> World Wide Web -> Big data -> Machine learning -> Generative AI.
- **Methodological trajectory:** Computational humanities -> Text encoding and standardization -> Digital archives and databases -> GIS and spatial humanities -> Network analysis and visualization -> Large-scale corpus research -> Machine learning -> Generative AI.

### Six Illustrative DH Domains
1. **Space & Place:** Mapping narrative geography in the *Shahnameh*.
2. **Text & Language:** Tracking long-term media discourse trends.
3. **Data & Visualization:** Accounting and financial dashboards.
4. **Networks & Relations:** Mapping political actors and party connections.
5. **Heritage & Archives:** Linking historical manuscripts and metadata.
6. **AI & Machine Learning:** Multivariate modeling in psychology.

## Session 2: Digital Humanities, Space & Visual Narratives (Architecture & the City)

**Instructor:** Dr. Haleh Haj-Yasini

Digital methods allow architectural and urban historians to move from isolated single-source readings to linked corpora spanning thousands of texts, photographs, maps, buildings, people, and historical events.

### Core Methods Mapped to Architecture & Urban Research
- **OCR / HTR:** Making historical manuscripts, inscriptions, and archival documents machine-readable.
- **Text Analysis:** Extracting themes, terms, and spatial references from travelogues and chronicles.
- **Databases:** Structuring relational metadata across buildings, patrons, architects, and dates.
- **GIS:** Georeferencing historical maps and plotting spatial distributions.
- **Network Analysis:** Mapping relationships among builders, pilgrims, photographers, and conservators.
- **Visualization:** Communicating spatial, temporal, and relational arguments interactively.

### Eight Capabilities & Case Studies
1. **Digitization & Linked Data:** [ArchNet](https://www.google.com/search?q=https%3A%2F%2Fwww.archnet.org%2F), [Khamseen](https://www.google.com/search?q=https%3A%2F%2Fsites.lsa.umich.edu%2Fkhamseen%2F), [Ketabkhaneh](https://www.google.com/search?q=https%3A%2F%2Fketabkhaneh.org%2Fen%2F), and the [Nowruzgan Travelogue Project](https://www.google.com/search?q=https%3A%2F%2Fnowruzgan.com%2Ftravelogue%2F).
2. **Visual & Image Analysis:** Conservation photography (e.g., Adel Farhangi's archive on Nowruzgan) and [Negarestan](https://www.google.com/search?q=http%3A%2F%2Fwww.negarestandoc.ir).
3. **Spatial Humanities & Mapping:** Geotagging places and routes in Nowruzgan travelogues.
4. **Temporal Mapping & Historical GIS:** [Digital Samos](https://www.google.com/search?q=https%3A%2F%2Fdigitalsamos.udc.es) and [Mapping Gothic France](https://www.google.com/search?q=https%3A%2F%2Fmcid.mcah.columbia.edu%2Fmapping-gothic).
5. **3D Modeling, HBIM & Photogrammetry as Analytical Tools:** Hossein Nakhaei's reassessment of [Emamzadeh Yahya Varamin](https://www.google.com/search?q=https%3A%2F%2Fkhamseen-emamzadeh-yahya-varamin.hart.lsa.umich.edu%2F).
6. **Actor Network Analysis:** Tracing connections among pilgrims, photographers, and restorers.
7. **Interactive Narratives & Virtual Exhibitions:** Online exhibitions (Emamzadeh Yahya) and historical game environments (*Assassin's Creed Mirage* / [Digital Lab for Islamic Visual Culture](https://www.google.com/search?q=https%3A%2F%2Fwww.digitallabivcc.com%2F)).
8. **Public & Pedagogical Research Environments:** Open teaching worksheets and lesson plans (Khamseen).

## Session 3: DH & Interdisciplinary Approaches

**Instructor:** Dr. Alireza Haddadi  
*Note: Slides for this session were not included in the uploaded course materials.*

## Session 4: Web & Social Media Data Extraction

**Instructor:** Majid Pourkashani

### Golden Rules of Data Collection
1. Define the **research question first**, then choose the **data source**, and only then select the **extraction method**.
2. **Big data does not equal good data**—sampling design, bias awareness, and reproducibility matter more than volume.

### Web Architecture Fundamentals
- **Frontend stack:** HTML / DOM structure, CSS selectors, and JavaScript (dynamic rendering).
- **HTTP methods:** `GET`, `POST`, `PUT`, `DELETE`.
- **Browser DevTools:** Inspecting markup in the **Elements** tab and monitoring XHR/fetch requests in the **Network** tab.

### Passive vs. Active Extraction Workflows
1. **API Interception (4-Step Workflow):**
   - Inspect live requests in browser **DevTools (Network tab)**.
   - Replicate and test endpoints in **Postman**.
   - Tweak query parameters (pagination, date ranges, filters).
   - Automate collection in Python using `requests`, `json`, and `pandas`.
2. **HTML Scraping:** Extracting structured fields with CSS selectors or no-code tools such as the **Web Scraper** browser extension.
3. **Browser Simulation:** Automating JavaScript-heavy pages with headless browsers (e.g., Playwright).

### Social Media Extraction Tools Comparison

| Platform | Tools & Services Covered |
| :--- | :--- |
| **X (Twitter)** | X Official API, `twscrape`, Apify, Bright Data, Tweet Harvest |
| **Instagram** | Official API, `Instaloader`, `Instagrapi`, Bright Data, Apify, HikerAPI |
| **Telegram / Bale** | Official Bot API, `python-bale-bot` |

### Ethics, Reproducibility & the Role of LLMs
- Account for platform biases, user privacy, and Terms of Service (ToS).
- Practice responsible rate-limiting rather than aggressive scraping.
- Record extraction metadata (timestamps, query parameters, tool versions) for reproducibility.
- **AI / LLMs & MCP:** Treat AI as an orchestration or analysis layer *above* extraction—LLMs alone are unreliable for direct, reproducible web scraping.

## Key Takeaways & Reflection Prompts

- **Methodology over tooling:** Every project in Week 1—from architectural 3D models to API scraping—starts with a clearly articulated humanities question.
- **Exercise:** Pick a humanities topic of interest, write one focused research question, identify a public web or archival source, and inspect its page structure in browser DevTools (Elements and Network tabs) to determine whether data is best accessed via an API or HTML parsing.
