# LRManioc2025

This repository contains the data, code, and manuscript for a literature review and meta-analysis on manioc (cassava) diversity and documentation, conducted as part of a master’s research project.

The project follows reproducible research practices and integrates structured data extraction, exploratory analysis, and a Quarto-based manuscript.

---

## Repository structure (overview)

```bash
├── Pris
├── Research
│   ├── cleaning_phase
│   ├── codes
│   ├── data_community
│   └── data_documents
├── _output
├── .gitignore
├── LICENSE
├── README.md
├── _quarto.yml
├── environment.yml
└── lit_review.qmd
```

---

## Main components

### 📄 Documents
- **`lit_review.qmd`**  
  Quarto document containing a summary of the literature review.
- **`_output/lit_review.pdf`**  
  Rendered PDF provided for convenience. This document can be considered the main part of the Suplementary Material.
  The document can be fully reproduced from the Quarto source.

---

### 📊 Research materials (`Research/`)
Holds all research materials generated during the review process, including data, code, and intermediate screening products.

- **`cleaning_phase/`**  
  Screening and data preparation files generated during the PRISMA workflow.

- **`codes/`**  
  Jupyter notebooks used for data cleaning, analysis, and visualization. It also contains the principal images of the analysis

- **`data_community/`**  
  Final curated dataset related to community-level information.

- **`data_documents/`**  
  Final curated dataset related to document-level information.

---

### 📋 PRISMA documentation (`Pris/`)
- PRISMA 2020 checklist
- PRISMA flow diagram documenting the screening process

---

## 📦 environment.yml: Reproducibility

The computational environment is specified in `environment.yml` and can be recreated using Conda.

Rendered outputs are included for reference, while all analyses can be reproduced from the source files.

---
## Citation and further comments

If you use this repository in research or teaching, please cite:

> Olmos-Núñez, S. F. *LRManioc2025: Literature review and meta-analysis on manioc diversity and documentation*.

Citation information will be updated upon publication and DOI registration.

---
## License

This repository is released under the MIT License.  
Code and materials may be reused with appropriate attribution.
