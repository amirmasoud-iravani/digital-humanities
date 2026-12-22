# Week 5: Data Visualization, Critical Reasoning & Social Network Analysis

This module connects visual reasoning with Computational Social Science (CSS) and Social Network Analysis (SNA). It teaches how to build honest, argument-driven visualizations and how to design rigorous, human-validated social media studies.

## Learning Objectives

- Distinguish exploratory from explanatory visualization and apply Edward Tufte's principles of graphical integrity.
- Critique charts as intellectual and ethical arguments rather than decorative summaries.
- Formulate sharp, testable CSS research questions and separate descriptive, comparative, and causal claims.
- Design social media corpora with proper baselines and combine transformer models, LLMs, and human validation responsibly.

## 1. Data Visualization, Critical Thinking & Message Delivery

### Visualization as Argument ("حق مطلب")
Effective visualization exists to communicate a **clear, defensible claim**, not to overwhelm readers with cluttered dashboards.
- **Exploratory visualization:** Used by the researcher during analysis to inspect distributions, outliers, and patterns (building on John Tukey's Exploratory Data Analysis and boxplots).
- **Explanatory visualization:** Designed for an audience to present verified evidence clearly, honestly, and memorably.

### Canonical Historical & Iranian Case Studies
- **Charles Joseph Minard (1869):** Napoleon's 1812 Russian campaign—encoding six variables in two dimensions to deliver a powerful anti-war argument (paired with his companion map of Hannibal).
- **Neil Halloran:** *The Fallen of World War II*—leveraging visual scale and pacing to humanize historical statistics.
- **John Snow (1854) vs. William Farr:** Snow's Broad Street cholera map challenging Farr's elevation/miasma chart—demonstrating how visual design directly shapes causal reasoning.
- **Iranian Data Journalism ([d-mag.ir](https://www.google.com/search?q=https%3A%2F%2Fd-mag.ir)):** Comparing Iran-Iraq war martyr distributions across forces and operations, and contextualizing COVID-19 daily mortality trajectories rather than reporting isolated daily figures.

### Edward Tufte's Nine Principles
1. **Data-Ink Ratio:** Dedicate maximum visual ink to data rather than decoration.
2. **Graphical Integrity:** Keep visual proportions faithful to underlying numbers.
3. **Maximize Data Density:** Convey rich information cleanly without clutter.
4. **Small Multiples:** Use repeated mini-charts to compare across categories or time.
5. **Micro/Macro Readings:** Enable both overarching pattern recognition and close detail inspection.
6. **Layering & Separation:** Establish visual hierarchy between foreground data and reference context.
7. **Escaping Flatland:** Represent multivariate dimensions thoughtfully on 2D surfaces.
8. **Contextual Integrity:** Anchor every number to meaningful baselines and comparisons.
9. **Narrative of Evidence:** Treat visual communication as an intellectual and ethical responsibility.

## 2. Computational Social Science & Social Network Analysis

### Self-Reports vs. Digital Traces
- Traditional surveys suffer from **Social Desirability Bias**, whereas digital traces offer observational scale (*Everybody Lies*, Seth Stephens-Davidowitz).
- Yet social media's four superpowers (scale, real-time capture, natural behavior, relational structure) are balanced by severe pitfalls: sampling bias (the 1936 *Literary Digest* lesson), bots, algorithmic curation, and **data decay** ("data is perishable").

### Research Question Sharpening Formula
Every strong CSS research question follows a clear structural template:
> **Population + Measurable Concept + Timeframe + Baseline**

Be explicit about which level of claim your design supports:
- **Descriptive:** What occurred?
- **Comparative:** How does Group or Period A differ from Group or Period B?
- **Causal:** Did X cause Y? (Rarely justified from observational social traces alone.)

### Corpus Design, Analytical Lenses & Core Pitfalls
- **Corpus Design vs. Ad-Hoc Scraping:** Pair event-specific keyword collections with a **baseline / control corpus**.
- **Three Analytical Lenses:** Structure (network ties), Content (text and topics), and Metadata (timestamps, geography, account history).
- **Key Phenomena:** Echo chambers (Conover et al., 2011), hashtag hijacking, **Sentiment ≠ Stance**, Participatory AI, and Guided/Active Learning.
- **API Decay vs. LLMs (2018–2026):** As platform APIs tighten and LLMs become ubiquitous, **human validation** remains indispensable—especially for low-resource languages like Persian.

### Published Iranian CSS Case Studies (IJCAI)

| Study | Corpus Design | Methodology & Key Finding |
| :--- | :--- | :--- |
| **#WomanLifeFreedom / #MahsaAmini** | 21.3M protest tweets + 6M gender tweets + 2.2M stopword-baseline tweets (Persian Twitter) | Combined **ParsBERT + Active Learning** to separate genuine attitude change from shifts in participant composition. |
| **A Survival Guide for Iranian Women** | 523,232 posts & 13.2M comments on **NiniSite** (2011–2023) | Benchmarked GPT-3.5 as a filter/summarizer vs. judge (GPT-3.5 Cohen's $\kappa = 0.37$ vs. human $\kappa = 0.92$); used **ParsBERT + human review** to track bystander confrontation rising from **28.2% to 35.2%**. |

## Hands-On Exercises

1. **Chart Critique:** Find a published news or social media chart, evaluate it against Tufte's principles (data-ink ratio, scale integrity, baseline context), and sketch a cleaner redesign.
2. **CSS Research Design:** Rewrite a broad topic into a testable question using the formula *Population + Measurable Concept + Timeframe + Baseline*, and specify both your target corpus and your control baseline.

*Module adapted from the Allameh Tabataba'i University Digital Humanities Boot-camp curriculum.*
