# Week 3: Ontologies, Knowledge Modeling & Cultural Heritage in DH

This module examines how humanities knowledge is structured into formal ontologies, knowledge graphs, and relational heritage databases, alongside international and Iranian case studies demonstrating hypothesis-driven inquiry in cultural heritage.

## Learning Objectives

- Define the building blocks of a formal ontology (classes, individuals, object/data properties, and axioms).
- Differentiate basic archival digitization from analytical, question-driven Digital Humanities inquiry.
- Design relational schemas and knowledge models that connect dispersed texts, spaces, people, and cultural artifacts.

## 1. Ontologies & Knowledge Visualization

An ontology formalizes a domain's concepts and relationships so that both humans and machines can query, link, and reason over humanities knowledge.

### Core Building Blocks
- **Classes & Subclasses:** Hierarchical categories (e.g., *Person -> Hero*, *Place -> City* in epic literature like the *Shahnameh*).
- **Individuals:** Concrete instances belonging to classes.
- **Object Properties:** Typed relationships linking two individuals (e.g., `authoredBy`, `locatedIn`, `foughtIn`).
- **Data Properties:** Literal attributes attached to an individual (e.g., dates, dimensions, titles).
- **Axioms & Inference:** Logical constraints and rules enabling automated reasoning over the graph.

### Reference Ontologies & Knowledge Bases

| Project | Domain & Purpose |
| :--- | :--- |
| **WordNet / FarsNet** | Lexical databases organizing words into semantic synonym sets (synsets) |
| **OLiA** | Ontologies of Linguistic Annotation harmonizing tagsets across languages |
| **LiLa** | Linked knowledge base connecting Latin lemmas and lexical resources |
| **Europeana** | Cultural heritage data model integrating European museum and archive metadata |
| **Quranic Arabic Corpus** | Morphologically and syntactically annotated Quranic knowledge base |
| **Borhan / Forqan / QuranJoy** | Islamic sciences ontologies built in **Protégé** |
| **PERLING** | Bilingual Persian linguistic terminology ontology mapping grammatical concepts (e.g., *adverb / قید*) |

## 2. Inquiry in Cultural Heritage: Beyond Digitization

Scanning a manuscript or photographing a monument is **digitization**, not Digital Humanities. Cultural heritage DH uses structured digital representations to **detect patterns, simulate historical contexts, test hypotheses, and uncover hidden relationships**.

### International Case Studies
1. **Virtual St. Paul's Cathedral:** 3D architectural modeling combined with acoustic simulation to reconstruct how 1666 public sermons were heard across the churchyard.
2. **Svoboda Diaries:** Digitizing, transcribing, and indexing over 40 years (50 notebooks) of 19th-century Baghdad river-trade diaries.
3. **Battle of Hong Kong 1941:** Historical GIS and georeferenced military maps reconstructing wartime topography and troop movements.
4. **Nakba Archive:** Preserving intangible heritage through 500+ video oral-history interviews with Palestinian refugees in Lebanon.

## 3. Interactive Atlases & Relational Heritage Databases

Digitizing a cultural artifact means **redefining it inside a network of relations**—modeling its ontology so dispersed objects, texts, and visual records can be explored together.

### Iranian Cultural Heritage Models
1. **Nowruzgan Travelogue Project:** Maps 7 early modern European travelogues (including Jean Chardin, Adam Olearius, and the Shirley Brothers) onto modern geography, integrating timelines, standalone textual excerpts, thematic classifications, and proper-noun indexes.
2. **Treasury of Iranian Architecture ([simurghnameh.com](https://www.google.com/search?q=https%3A%2F%2Fsimurghnameh.com)):** A virtual museum linking dispersed architectural artifacts, historical fragments, and archival photography.
3. **Atlas of Contemporary Iranian Architectural Heritage (RICHT):** A relational database modeled in **Baserow** (416+ building records) interconnecting structures, architects and institutions, historical periods, styles, construction materials, drawings, photographs, texts, and cross-references.

## 4. Interdisciplinary Extensions

Knowledge modeling and structured archives extend naturally across adjacent humanities and social science domains—including **political science** (legislative and actor-network corpora), **social policy** (evidence synthesis and institutional mapping), and **philosophical and religious studies** (conceptual graphs, commentary networks, and comparative textual traditions).

## Hands-On Exercises

1. **Ontology Sketch ("The Elephant in the Dark" / *فیل در تاریکی*):** Model Rumi's parable as a small ontology by defining classes, individuals (characters, touched body parts, perceived objects, textual evidence), and object properties (`touched`, `perceivedAs`, `evidencedBy`).
2. **Relational Schema Design:** Select 5 historical artifacts, texts, or buildings from your own discipline and design a lightweight relational database (in Baserow, Airtable, or SQLite) linking them to people, places, dates, and themes.

*Module adapted from the Allameh Tabataba'i University Digital Humanities Boot-camp curriculum.*
