# 🇰🇪 Dholuo POS Tagger — AfroXLM-R (KenCorpus Fine-tuning)

This repository contains the **training code, preprocessing pipeline, and documentation** for a **Dholuo (Luo) Part-of-Speech (POS) tagging model**, fine-tuned from **AfroXLM-R** using **KenCorpus** data.

The final trained model is published on Hugging Face:

👉 **Hugging Face Model:**  
https://huggingface.co/Omballa/dholuo-pos-afroxlmr-finetuned

This work follows **Masakhane-aligned practices** for low-resource African NLP.

---

## ✨ Overview

- **Task:** POS tagging (token classification)
- **Language:** Dholuo (Luo)
- **Base Model:** `masakhane/luo-pos-tagger-afroxlmr`
- **Architecture:** AfroXLM-R
- **Training Data:** KenCorpus (Dholuo)
- **Framework:** Hugging Face Transformers
- **Output:** UPOS / Masakhane-aligned POS tags

---

## 📂 Repository Structure

```text
.
├── data/
│   ├── data_upos.csv
│   └── README.md          # Detailed data documentation & preprocessing
├── training/
│   ├── train.py           # Training script
│   ├── evaluate.py        # Evaluation utilities
│   └── utils.py
├── notebooks/
│   └── exploration.ipynb
├── README.md              # This file
└── LICENSE
````

> 📌 **Important:**
> See `data/README.md` for full details on **KenCorpus cleaning**, **POS tag alignment**, and **data limitations**.

---

## 📚 Dataset

### KenCorpus (Dholuo)

The training data originates from **KenCorpus**, a Kenyan language corpus designed to support NLP research for low-resource languages.

* **Language:** Dholuo
* **Annotations:** POS tags
* **Characteristics:**

  * Fine-grained and composite POS tags
  * Corpus-specific labels
  * Token-level annotation

To ensure compatibility with transformer-based models and Masakhane tooling, the data was **cleaned and normalized** into a **Masakhane / Universal POS (UPOS)** label set.

📄 Full details are documented in:
➡️ `data/README.md`

---

## 🧹 Preprocessing Summary

The preprocessing pipeline includes:

* Token and tag normalization
* Removal of malformed or empty annotations
* Sentence reconstruction from token-level data
* POS tag alignment from KenCorpus tags → Masakhane / UPOS

No manual re-annotation was performed; all mappings are rule-based and reproducible.

---

## 🧠 Model Training

The model was fine-tuned using Hugging Face’s `Trainer` API with class-weighted loss to mitigate label imbalance.

### Training Configuration (Summary)

* **Epochs:** 6
* **Max Sequence Length:** 256
* **Loss:** Weighted Cross-Entropy
* **Evaluation Metrics:**

  * Accuracy
  * Macro F1
  * Weighted F1

---

## 📊 Evaluation Results (Test Set)

| Metric      | Score      |
| ----------- | ---------- |
| Accuracy    | **0.7167** |
| Macro F1    | **0.5338** |
| Weighted F1 | **0.7248** |

### Observations

* Strong performance on **NOUN** and **VERB**
* Moderate performance on function words (ADP, PRON, DET)
* Rare tags (e.g. `INTJ`, `PART`) show low scores due to limited data
* Macro F1 is affected by label imbalance

---

## 🚀 Using the Model

### Install Dependencies

```bash
pip install transformers torch sentencepiece
```

### Inference Example

```python
from transformers import AutoTokenizer, AutoModelForTokenClassification, pipeline

model_name = "Omballa/dholuo-pos-afroxlmr-finetuned"

tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModelForTokenClassification.from_pretrained(model_name)

pos_tagger = pipeline(
    "token-classification",
    model=model,
    tokenizer=tokenizer
)

pos_tagger("Nyathi odhi chamo chiemo")
```

---

## 🎯 Intended Use

This project is intended for:

* Dholuo POS tagging
* Low-resource NLP research
* Masakhane-style multilingual modeling
* Educational and experimental purposes

It is **not intended** as a linguistically perfect or gold-standard POS annotation.

---

## ⚠️ Limitations

* Class imbalance affects macro-level metrics
* Rare tags have limited support
* Some KenCorpus-specific distinctions are collapsed during normalization
* Domain coverage depends on KenCorpus source material

---

## 🌍 Masakhane Context

This project aligns with the **Masakhane** initiative, which promotes:

* African NLP research
* Open data and models
* Community-driven development
* Reproducible pipelines

Masakhane has been instrumental in advancing NLP for low-resource African languages.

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

* **Masakhane community** for Afrocentric NLP leadership
* **KenCorpus contributors** for Dholuo linguistic data
* **Hugging Face** for open-source NLP infrastructure
* AfroXLM-R authors for multilingual representation learning

---

## 📜 License

This repository follows the license specified in `LICENSE`.
Please ensure KenCorpus licensing terms are respected when redistributing data.

---

## ⭐ Contributing

Contributions are welcome:

* Improvements to preprocessing
* Better tag alignment strategies
* Evaluation on additional datasets
* Documentation enhancements

Please open an issue or submit a pull request.

```