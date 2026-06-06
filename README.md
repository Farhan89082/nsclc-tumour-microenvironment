# 🫁 scRNA-seq Tumour Microenvironment Analysis: Mapping Immune Cell Infiltration in Non-Small Cell Lung Cancer

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python) ![Scanpy](https://img.shields.io/badge/Scanpy-1.12.1-green) ![Cells](https://img.shields.io/badge/Cells-111%2C683-orange) ![Cell Types](https://img.shields.io/badge/Cell%20Types-38-purple) ![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## 📌 Background

Non-small cell lung cancer (NSCLC) is the most common form of lung cancer, accounting for approximately 85% of all cases. Despite the success of immune checkpoint inhibitors, a significant proportion of patients do not respond to immunotherapy — a failure largely attributed to T cell exhaustion and immunosuppressive remodelling of the tumour microenvironment (TME).

The TME is a complex ecosystem of tumour cells, immune cells, and stromal cells that collectively determine whether the immune system can mount an effective anti-tumour response. Understanding the cellular composition and functional states within the TME is critical for identifying new therapeutic targets and predicting immunotherapy response.

This project performs a comprehensive single-cell RNA sequencing (scRNA-seq) analysis of the NSCLC tumour microenvironment, profiling **111,683 cells** across **38 distinct cell states** to characterise T cell exhaustion trajectories, macrophage polarisation states, and immune composition differences across histologic subtypes.

---

## 🎯 Objectives

- Map the cellular composition of the NSCLC tumour microenvironment at single-cell resolution
- Characterise T cell exhaustion trajectories from naive → pre-dysfunctional → exhausted states
- Identify functionally distinct macrophage subpopulations and their pro- vs anti-tumour roles
- Compare TME composition across lung adenocarcinoma histologic subtypes
- Quantify the balance of immune-activating vs immune-suppressing cell populations

---

## 🗂️ Dataset

| Field | Details |
|-------|---------|
| **Source** | [CZ CELLxGENE Discover](https://cellxgene.cziscience.com) |
| **Study** | Defining the cellular and molecular identities of histologic subtypes in lung adenocarcinoma |
| **Tissue** | Lung parenchyma |
| **Cells** | 117,266 (111,683 after QC) |
| **Genes** | 57,398 |
| **Assay** | 10× Chromium 3' v3 |
| **Histologic subtypes** | Acinar/Papillary (A/P), A/P + Solid, Micropapillary (MP), Solid |

> ⚠️ Raw data is not included in this repository. Download the H5AD file directly from CELLxGENE and place it in the `data/` folder before running the notebook.

---

## 🔬 Methods

All analysis was performed in Python using the **Scanpy** framework.

**Quality Control** — Cells filtered to retain those with 200–8,000 detected genes, <100,000 UMI counts, and <25% mitochondrial gene content, removing 5,583 low-quality cells.

**Normalisation** — Library sizes normalised to 10,000 counts per cell followed by log1p transformation. Highly variable genes (n=2,544) identified for downstream analysis.

**Dimensionality Reduction** — PCA (50 components) → neighbourhood graph (10 neighbours, 20 PCs) → UMAP embedding.

**Cell Type Analysis** — Cell type annotations from the original study authors used directly. T cell and macrophage subpopulations analysed separately using canonical marker genes.

---

## 📊 Key Findings

### 1. 38 distinct cell states resolved across the NSCLC TME
UMAP visualisation revealed well-separated clusters spanning all major TME compartments — tumour epithelial cells, diverse immune populations, and stromal cells — with fine-grained resolution of T cell and macrophage functional states.

![UMAP](figures/umap_celltype_subtype.png)

---

### 2. T cell exhaustion trajectory identified
Three functionally distinct CD8+ T cell states were identified representing a continuous exhaustion trajectory:

- **T.CD8.Naive** → **T.CD8.Predysfunc** (8,897 cells) → **T.CD8.Exhausted** (1,454 cells)

The pre-dysfunctional state is the largest CD8 population, suggesting active tumour-driven T cell dysfunction. The exhausted population co-expresses multiple immune checkpoints (CTLA4, LAG3, TIGIT, TOX, ENTPD1, CXCL13), while cytotoxic T cells express effector molecules (GZMB, PRF1, IFNG) with minimal checkpoint expression.

![T cells](figures/umap_tcell_subtypes.png)
![Exhaustion](figures/dotplot__exhaustion_markers.png)

---

### 3. Regulatory T cells outnumber cytotoxic T cells
Tregs (6,496 cells) outnumber cytotoxic CD8+ T cells (1,688 cells) — a ~4:1 ratio suggesting significant immunosuppression within the TME. Tregs express high levels of CTLA4 and TOX, consistent with their role in suppressing anti-tumour immunity.

![T cell abundance](figures/tcell_abundance.png)

---

### 4. Pro-tumour macrophages dominate the myeloid compartment
Five macrophage subpopulations were identified with distinct functional signatures:

- **Mac.SPP1 + Mac.SPP1.GPNMB** (~7,054 cells) — pro-tumourigenic, SPP1/osteopontin-expressing macrophages associated with poor prognosis
- **Mac.SELENOP** (3,082 cells) — anti-inflammatory tissue-resident macrophages
- **Mac.CXCL9** (1,118 cells) — anti-tumour macrophages that recruit cytotoxic T cells

The 6:1 ratio of pro-tumour to anti-tumour macrophages reflects a highly immunosuppressive myeloid landscape.

![Macrophages](figures/dotplot__macrophage_markers.png)

---

### 5. Solid tumours show highest immune infiltration
Solid histologic subtype tumours show ~75% immune cell proportion vs ~63% in acinar/papillary tumours — paradoxically the most immune-infiltrated subtype is also the most aggressive, consistent with active immune suppression rather than immune exclusion.

![TME composition](figures/tme_composition.png)

---

## 📁 Repository Structure

```
├── README.md
├── nsclc_tumour_microenvironment.ipynb   ← Full annotated Scanpy pipeline
├── figures/
│   ├── qc_metrics.png
│   ├── umap_celltype_subtype.png
│   ├── umap_detailed_celltypes.png
│   ├── umap_tcell_subtypes.png
│   ├── tcell_abundance.png
│   ├── dotplot__exhaustion_markers.png
│   ├── dotplot__macrophage_markers.png
│   └── tme_composition.png
├── data/
│   └── (download H5AD file from CELLxGENE — see Dataset section)
└── requirements.txt
```

---

## ⚙️ Requirements

```
scanpy==1.12.1
anndata
pandas
matplotlib
seaborn
numpy
scipy
leidenalg
python-igraph
```

```bash
pip install scanpy anndata matplotlib seaborn numpy pandas leidenalg python-igraph
```

---

## 🙏 Acknowledgements

Data was obtained from the [CZ CELLxGENE Discover](https://cellxgene.cziscience.com) platform. Analysis was performed using the [Scanpy](https://scanpy.readthedocs.io) ecosystem.
