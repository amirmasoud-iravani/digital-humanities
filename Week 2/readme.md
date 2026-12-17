# Week 2: Text Preprocessing, Linguistic Annotation & Text Mining

This module focuses on turning raw humanities texts into analyzable corpora. It covers interpretive text cleaning with special attention to Persian NLP challenges, structured linguistic and discourse annotation, and Corpus-Assisted Discourse Studies (CADS).

## Learning Objectives

- Approach text preprocessing as a sequence of documented research decisions rather than a one-size-fits-all script.
- Diagnose and fix the seven core technical pitfalls of Persian text normalization and tokenization in Python.
- Design an annotation schema, run pilot coding, and measure reliability with inter-annotator agreement metrics.
- Apply corpus linguistics and text-mining techniques to analyze discourse, framing, and metaphor in large text collections.

## 1. Text Data Preprocessing & Cleaning

### Guiding Principle
**No single preprocessing pipeline fits every research question.** Removing punctuation, stopwords, numbers, or casing changes what patterns remain visible—always keep an untouched copy of the raw text and record every transformation.

### Seven-Step Preprocessing Pipeline
1. **Encoding:** Standardize files to UTF-8 and resolve broken character encodings.
2. **Cleaning:** Strip HTML markup, URLs, boilerplate, and noise using regular expressions (`regex`).
3. **Normalization:** Unify character variants, whitespace, and (for Latin scripts) letter case.
4. **Tokenization:** Segment documents into sentences and word tokens.
5. **Stopword Filtering:** Remove high-frequency function words only when they do not carry analytical meaning (e.g., retain pronouns or negations for stance/discourse studies).
6. **Stemming vs. Lemmatization:** Choose between fast suffix stripping and morphological root recovery.
7. **Optional POS Tagging:** Add part-of-speech labels when syntactic disambiguation is needed.

### Seven Persian-Specific NLP Challenges
1. **Arabic vs. Persian look-alike characters:** Unifying Arabic `ي` and `ك` into Persian `ی` and `ک`.
2. **Three numeral systems:** Standardizing Persian (`۰-۹`), Arabic-Indic (`٠-٩`), and Latin (`0-9`) digits.
3. **ZWNJ / Half-space (`نیم‌فاصله`):** Normalizing inconsistent spacing (`می‌روم`, `می روم`, `میروم`) so identical words map to the same token.
4. **Diacritics & Tatweel (Kashida):** Stripping optional vowel marks (`حرکات`) and decorative character stretches (`ـ`).
5. **Punctuation & RTL/LTR directionality:** Handling Persian punctuation (`،`, `؟`) and mixed bidirectional text.
6. **Morphology & tokenization:** Managing compound verbs, clitics, and the lack of capitalization for proper nouns.
7. **Persian toolkits:** Applying Persian-aware libraries such as **Hazm** (`Normalizer`, `Tokenizer`, `Lemmatizer`), **Parsivar**, and **spaCy / Stanza**.

### Practical Workflow
- **English baseline:** Tokenizing and cleaning literary texts (e.g., *Pride & Prejudice*) and messy web text using Python `re`, `NLTK`, and `matplotlib`.
- **Persian pipeline:** Combining custom Persian `regex` rules with **Hazm** on classical or modern Persian prose (e.g., *Saadi's Golestan*), verifying token distributions before and after normalization.

## 2. Linguistic & Discourse Annotation

### Perspective-Dependent Coding
The same text yields very different annotation layers depending on the researcher's lens. For example, given a Persian news report on a cultural heritage protest:
- A **linguist** annotates morphosyntax, semantic roles, discourse connectives, and Named Entity Recognition (NER).
- A **social or historical researcher** annotates actors, events, institutions, and social concepts.
- A **critical discourse analyst** annotates agency, framing, ideology, and evaluative language.

### Six-Step Annotation Workflow
1. Define the research question and conceptual categories.
2. Sample and prepare the corpus.
3. Write explicit annotation guidelines with clear boundary cases and examples.
4. Conduct a pilot round with at least two independent annotators.
5. Compute inter-annotator agreement, resolve disagreements, and refine guidelines.
6. Complete full annotation and export in standard formats (`TXT`, `CSV`, `JSON`, `XML`, or `CoNLL`).

### Benchmark Corpora

| Corpus / Project | Scale & Research Focus |
| :--- | :--- |
| **Ekman's Emotions** | 6 foundational emotion categories |
| **GoEmotions** | 58,000 comments annotated across 27 emotion labels |
| **EmpatheticDialogues** | 25,000 empathetic conversation dialogues |
| **Moral Foundations Twitter Corpus** | 35,108 tweets labeled for moral foundations |
| **Manifesto Project** | 5,330 political party manifestos across 67 countries |
| **CUAD** | 510 legal contracts annotated across 41 clause categories |
| **HIPE-2022** | Historical newspaper NER and Entity Linking |

### Annotation Tools & Evaluation Metrics
- **Tools:** `CATMA` (collaborative literary/discourse tagging), `doccano` (ML text labeling), `INCEpTION` (semantic/linguistic annotation), and `ELAN` (audio/video transcription and multimodal coding).
- **Reliability & Performance Metrics:** Percent Agreement, **Cohen's Kappa**, and **Krippendorff's Alpha** for inter-annotator reliability; **Precision**, **Recall**, and **F1-score** for model evaluation against gold-standard labels.

## 3. Text Mining & Corpus-Assisted Discourse Studies (CADS)

Text mining bridges quantitative corpus statistics with close qualitative reading.

### Core Corpus Methods
- **Frequency & Keywords:** Identifying over-represented vocabulary relative to a reference corpus.
- **Collocations & N-grams:** Measuring habitual word pairings and multi-word expressions.
- **KWIC (Key Word in Context):** Inspecting concordance lines to verify how terms function in context.
- **Topic Modeling & Sentiment Analysis:** Discovering latent thematic clusters and evaluative polarity at scale.

### Applied Case Study: Persian Health & Cancer Discourse
Using Persian web and social corpora—such as **PerCanDis** (9,000+ forum topics, ~1.8M tokens from `ninisite.com`) and **LSCP** Persian tweets (~360,000 tokens)—researchers examine how illness is conceptualized in everyday language, mapping source-to-target metaphors and connecting discourse patterns to public health communication and policy.

## Hands-On Exercises

1. **Persian Normalization Lab:** Take a 500-word Persian web article or classical excerpt. Compare raw token counts and top-20 word frequencies before and after applying Arabic-to-Persian character mapping, ZWNJ normalization, and `Hazm` lemmatization.
2. **Mini Annotation Pilot:** Define 3–4 discourse or entity tags in `CATMA` or `doccano`, annotate 20 short sentences with a partner, and calculate your Cohen's Kappa score to diagnose guideline ambiguities.

*Module adapted from the Allameh Tabataba'i University Digital Humanities Boot-camp curriculum.*
