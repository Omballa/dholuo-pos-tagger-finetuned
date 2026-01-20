# 📁 Data Documentation — Dholuo POS Tagging  
**KenCorpus → Masakhane / UPOS Alignment**

This directory documents the preprocessing and normalization of Part-of-Speech (POS) tagging data used to fine-tune an **AfroXLM-R Dholuo POS tagger**.

The data originates from **KenCorpus (Dholuo)** and has been cleaned, standardized, and aligned to **Masakhane / Universal POS (UPOS)** conventions to ensure compatibility with modern transformer-based token classification models (e.g. Hugging Face `AutoModelForTokenClassification`).

This README focuses **only on the data**: its source, cleaning steps, tag alignment decisions, and limitations.

---

## 📄 Directory Structure

```text
data/
├── data_upos.csv
└── README.md
````

---

## 📄 Dataset File

### `data_upos.csv`

A cleaned and normalized POS tagging dataset in CSV format.

| Column  | Description                                                   |
| ------- | ------------------------------------------------------------- |
| `id`    | Sentence identifier (used to reconstruct sentence boundaries) |
| `token` | Surface form of the token                                     |
| `upos`  | Normalized POS tag aligned to Masakhane / UPOS                |

Each sentence is represented by multiple rows sharing the same `id`, preserving token order.

---

## 📚 Source Dataset

### KenCorpus (Dholuo)

KenCorpus is a Kenyan language corpus designed to support NLP research for low-resource languages.

* **Language:** Dholuo
* **Annotation:** Part-of-Speech tagging
* **Domain:** Mixed (news, literary, conversational text)

The original KenCorpus POS annotations include:

* Fine-grained tags
* Corpus-specific labels
* Composite tags (e.g. `ADJ+NN+ADJ`)

These characteristics required additional normalization before the data could be used effectively with transformer models.

---

## 🧹 Data Cleaning Pipeline

The raw KenCorpus data was processed using a reproducible Python-based pipeline.

### 1️⃣ Token and Tag Normalization

The following steps were applied:

* Converted tokens and tags to string format
* Stripped leading and trailing whitespace
* Replaced empty strings with null values
* Removed rows where either the token or POS tag was missing

Example:

```python
df["token"] = df["token"].astype(str).str.strip()
df["pos"] = df["pos"].astype(str).str.strip()
df.replace("", pd.NA, inplace=True)
df = df.dropna(subset=["token", "pos"])
```

This step removed malformed or incomplete annotations that could destabilize training.

---

### 2️⃣ Sentence Reconstruction

KenCorpus data is primarily token-level and does not always explicitly encode sentence boundaries.

To reconstruct sentences:

* Tokens were grouped using a sentence identifier (`id`)
* Each group of tokens forms one sentence
* POS tags are aligned positionally with tokens

This structure is required for:

* Hugging Face `datasets.Dataset`
* Token classification training loops
* Accurate evaluation

---

## 🏷️ POS Tag Alignment

**KenCorpus → Masakhane / UPOS**

### Motivation

KenCorpus POS tags differ from the conventions used in:

* Masakhane POS models
* Universal POS (UPOS)
* Hugging Face token classification pipelines

To ensure interoperability, tags were **mapped and normalized** into a Masakhane-aligned UPOS-style label set.

---

### Alignment Principles

The following rules guided tag normalization:

1. Prefer **Universal POS categories** where possible
2. Collapse composite tags into their dominant syntactic role
3. Preserve meaningful distinctions when supported by sufficient data
4. Retain rare tags, but acknowledge lower statistical reliability
5. Avoid introducing new labels not supported by the target model

---

### Example Tag Mappings (Illustrative)

| Original KenCorpus Tag | Normalized Tag |
| ---------------------- | -------------- |
| `NN`                   | `NOUN`         |
| `VB`, `V`              | `VERB`         |
| `ADJ+NN`               | `ADJ`          |
| `CONJ`                 | `CCONJ`        |
| `PREP`                 | `ADP`          |

Composite tags (e.g. `ADJ+NN+ADJ`) were reduced to a single dominant category to avoid label explosion.

---

### Final Label Set

The final POS label set matches the expectations of:

```
masakhane/luo-pos-tagger-afroxlmr
```

and is encoded in the model’s `config.json` via `id2label` and `label2id`.

---

## ⚠️ Known Limitations

* **Rare tags** (e.g. `INTJ`, `PART`, `PUNCT`) have extremely low support
* Macro F1 scores are negatively impacted by class imbalance
* Some KenCorpus-specific linguistic distinctions are lost during normalization
* No manual linguistic re-annotation was performed; all mapping is automatic

These trade-offs were made to prioritize **model stability, reproducibility, and compatibility** over fine-grained linguistic nuance.

---

## 🎯 Intended Use

This dataset is intended for:

* Fine-tuning POS taggers for **Dholuo**
* Low-resource NLP research
* Masakhane-style multilingual modeling
* Educational and experimental use

It is **not intended** to serve as a gold-standard linguistic annotation.

---

## 📎 Citations

### KenCorpus

```bibtex
@misc{kencorpus,
  title  = {KenCorpus: A Kenyan Languages Corpus},
  author = {KenCorpus Contributors},
  year   = {2020},
  note   = {Corpus for Kenyan low-resource languages}
}
```

*(Replace with the official citation if available.)*

---

### Masakhane

```bibtex
@inproceedings{nekoto2020participatory,
  title     = {Participatory Research for Low-resourced Machine Translation},
  author    = {Nekoto, Wilhelmina and others},
  booktitle = {Findings of the Association for Computational Linguistics: EMNLP},
  year      = {2020}
}
```

---

## 🤝 Acknowledgements

* **Masakhane community** for Afrocentric NLP research and open models
* **KenCorpus contributors** for making Dholuo linguistic data available
* Hugging Face for open-source NLP infrastructure
