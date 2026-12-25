# Week 6: Investigative Data Journalism, AI Ethics & the DH Ecosystem

This closing module explores how investigative journalism combines quantitative evidence with public-interest storytelling, synthesizes cutting-edge empirical research on AI ethics in the humanities, and maps the research infrastructure, corpora, and funding landscape supporting Digital Humanities.

## Learning Objectives

- Connect investigative data journalism to statistical reasoning, distant reading, and reflexive social inquiry.
- Evaluate contemporary empirical risks of generative AI in humanities research, including synthetic data, qualitative fabrication, citation distortion, and peer-review bias.
- Navigate domestic and international DH funding opportunities, digital research centers, and open Persian/Islamic corpora.

## 1. Investigative Journalism & Data

### From Data to Wisdom—and Its Limits
- Russell Ackoff's (1989) **DIKW / DIKUW pyramid** (*Data -> Information -> Knowledge -> Understanding -> Wisdom*, echoing T.S. Eliot's *The Rock*) offers a useful hierarchy, but **data is not reality**.
- Sound investigative work pairs quantitative evidence with reflexivity, social theory, and lived human experience.

### Methodological Lineage
Traces the progression from **Scientific Journalism** -> **Computer-Assisted Reporting (CAR)** -> **Precision Journalism** (exemplified by Philip Meyer's 1967 Detroit riot survey overturning official narratives) -> **Data-Driven & Computational Journalism**, alongside remote sensing, Franco Moretti's **Distant Reading**, Google Books Ngram trends, and James T. Hamilton's *Democracy's Detectives*.

### Iranian Data-Journalism Case Studies ([d-mag.ir](https://www.google.com/search?q=https%3A%2F%2Fd-mag.ir))
1. **Crisis of Political Representation & 1401 Protests:** `d-mag.ir/p8797`
2. **Online Anti-Immigrant / Anti-Afghan Campaigns** across Persian Twitter and Telegram: `d-mag.ir/p18994`
3. **COVID-19 Vaccination Impact on Mortality** using Civil Registration records: `d-mag.ir/p4599`, `d-mag.ir/p4657`
4. **40-Year Iranian Publishing & Media Discourse Shifts:** Long-term trends in "success" and "occult/new-age" books (`d-mag.ir/p3611`, `d-mag.ir/p5198`) and IRNA vocabulary shifts (e.g., rising `"ناترازی"` vs. declining `"فقر"`).

## 2. Ethical Considerations in Digital Humanities & AI

Moving beyond basic privacy checklists, contemporary DH ethics addresses six empirically documented challenges (2025–2026 research):

1. **Cultural Heritage Authenticity & Community Rights:** Balancing AI restoration and historical identification (*Aeneas* 2025 Latin inscriptions; *From Numbers to Names* 2022 Holocaust facial recognition) with **CARE Principles**, **Local Contexts Labels**, and **FAIR** data governance.
2. **Data Ethics & Participant Consent:** The ethical boundaries of covert online experimentation (e.g., the 2025 University of Zurich covert AI persuasion study on Reddit's `r/ChangeMyView`).
3. **Method Validity & Synthetic Data:**
   - AI interviewers polarizing participant responses (Austin et al., 2026).
   - Automated bots passing **99.8%** of 6,000 survey attention checks (Westwood, 2025).
   - Structural limits of simulating human subjects with synthetic personas (Park, Ashokkumar, Xie, 2026).
4. **Knowledge Validity & Qualitative Integrity:**
   - AI assistants fabricating verbatim quotes in 4 of 5 qualitative datasets (Josi et al., 2025).
   - LLM qualitative coding biases in vulnerable-population research (Ashwin et al., 2025).
   - AI literature-review tools missing **68–96%** of relevant studies (Clark et al., 2025).
   - Only **43.5%** of AI-generated citations accurately matching their source claims (Linardon et al., 2026).
5. **Academic Evaluation & Intellectual Independence:**
   - Cross-model language bias in AI-assisted peer review (Zhou et al., 2026).
   - Hidden prompt-injection attacks dropping reviewer error detection from **56% to 25%** (Choi et al., 2026).
   - Reproducibility benchmarks (Brodeur et al., 2026): **Humans 94%**, **Human + AI 91%**, **Minimally supervised AI 37%**.
   - Predictive autocomplete subtly steering user opinions (Williams-Ceci et al., 2026).
6. **Transparency in AI-Assisted Literary Translation:** Disclosure norms and authorship debates highlighted by the 1405 Persian translation controversy around Haruki Murakami's *Kaho*.

## 3. Research Infrastructure, Corpora & Funding Ecosystem

### Funding Pathways
- **International (European Commission, Otero-Borges et al., TPDL 2026):** 211 DH projects funded out of 49,868 under Horizon 2020 and Horizon Europe across 529 organizations and 13 research clusters, with 2026–2027 calls including ECHOES (€60k/project), HERITAGE-03 (€15M), AI4Creatives (€5M), and HERITAGE-08 (€12M).
- **Domestic (Haamee / مؤسسه حامی علوم انسانی):** Supported 7 Iranian DH initiatives (1402–1404) at 90–150M toman each (including DH training schools, art-history conferences, RAG-assisted oral history, and heritage games), alongside 128 scholars funded across scholarships, fellowships, and grants (over \$1.093M USD and 8.141B toman in cumulative support).

### Digital Islamic & Persian Research Infrastructure
- **Noor Computer Research Center (CRCIS) & Noor AI Lab ([ai.inoor.ir](https://www.google.com/search?q=https%3A%2F%2Fai.inoor.ir)):** Major platforms (*Noorlib*, *Noormags*, *Jami al-Ahadith*, Comprehensive History Portal), Persian writing tools ([Paknevis.ir](https://www.google.com/search?q=https%3A%2F%2Fpaknevis.ir)), diachronic classical Persian software, Quranic/hadith morphological and network analysis, and RAG systems (*Chat with Tafsir* at 77% expert-rated accuracy).
- **Key Open/Research Corpora:** 260,000 parallel Arabic-Persian pairs, 1M-word OCR image-text corpus, 320,000 morphologically tagged words, and 60,000 NER-tagged hadiths.

### Recommended Self-Paced Technical Track
To build independent coding fluency alongside these six modules, learners should follow a progressive 16-topic Python and data science sequence:
- **Foundations:** How computers work -> Python basics -> Problem solving -> Algorithms & data structures.
- **Data & Visualization:** `NumPy` -> `pandas` -> `matplotlib` -> `seaborn` -> Data storytelling & data journalism.
- **Quantitative & ML Methods:** Optimization -> Linear algebra -> Statistics -> Computational thinking & statistical inference -> Dimensionality reduction -> Machine learning foundations -> Supervised learning.

## Capstone Reflection

Draft a one-page Digital Humanities project proposal combining a humanities research question, a corpus and baseline design, an ethical risk assessment (including human-in-the-loop verification if using AI), and a target dataset or funding pathway.

*Module adapted from the Allameh Tabataba'i University Digital Humanities Boot-camp curriculum.*
