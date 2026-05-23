# Integrated Network Pharmacology & Molecular Docking Analysis to Explore the Therapeutic Potential of Gut Microbiota-Derived Metabolites in Breast Cancer

**Author:** Eman Sarfraz (2022-AG-7676)  
**Supervisor:** Ms. Raheela Nasim  
**Department:** Computer Science (Bioinformatics)  
**University:** University of Agriculture, Faisalabad (UAF)  
**Submitted:** May 2026

---

## 📌 Overview

This research project investigates the therapeutic potential of gut microbiota-derived metabolites in breast cancer using an integrated computational approach combining **network pharmacology** and **molecular docking**.

Breast cancer remains one of the most prevalent and deadly cancers worldwide. Emerging evidence suggests that gut microbiota-derived metabolites play a critical role in regulating host immunity, inflammation, and cancer progression. This study systematically maps these metabolites to key breast cancer protein targets using bioinformatics tools.

---

## 🎯 Objectives

- Collect and screen gut microbiota-derived metabolites using ADME and drug-likeness analysis
- Predict protein targets of selected metabolites using Swiss Target Prediction
- Identify common targets between metabolites and known breast cancer genes
- Construct and analyze a Protein-Protein Interaction (PPI) network to find hub genes
- Perform functional enrichment analysis using KEGG pathways
- Conduct molecular docking simulations to identify top metabolite-protein binding pairs
- Visualize docking results using 3D structural analysis tools

---

## 🧪 Methodology

A 10-step integrated pipeline was used:

1. **Metabolite Collection** — 20 gut microbiota-derived metabolites collected from HMDB and literature
2. **ADME Screening** — Drug-likeness filtering using SwissADME and Lipinski's Rule of Five (19/20 passed)
3. **Target Prediction** — Swiss Target Prediction with Homo sapiens as target species (probability ≥ 0.7)
4. **Common Target Identification** — Venn analysis using Venny 2.1; 99 shared targets identified
5. **PPI Network Construction** — STRING database (confidence score ≥ 0.900) + Cytoscape
6. **Hub Gene Identification** — CytoHubba plugin using MCC algorithm; top 15 hub genes selected
7. **Functional Enrichment Analysis** — ShinyGO (FDR < 0.05) for KEGG pathway analysis
8. **Molecular Docking** — PyRx / AutoDock Vina; 285 docking simulations (19 metabolites × 15 proteins)
9. **Affinity Ranking** — Best binding poses ranked by binding free energy (ΔG, kcal/mol)
10. **3D Visualization** — Mol* viewer for structural confirmation

---

## 🔬 Key Results

### Top 15 Hub Genes (MCC Algorithm)
`BCL2` · `MTOR` · `HSP90AA1` · `MMP9` · `BCL2L1` · `TNF` · `AKT1` · `SRC` · `ESR1` · `NFKB1` · `PTGS2` · `MMP2` · `JAK2` · `EGFR` · `MCL1`

### Top Molecular Docking Results

| Metabolite | Target Protein | Binding Affinity (ΔG) |
|---|---|---|
| Ursodeoxycholic Acid | BCL2L1 | −9.7 kcal/mol |
| Urolithin A | MMP2 | −9.0 kcal/mol |
| Deoxycholic Acid | PTGS2 | −9.0 kcal/mol |
| Urolithin A | JAK2 | −8.8 kcal/mol |
| Equol | ESR1 | −8.1 kcal/mol |

### Key KEGG Pathways Enriched
- EGFR Tyrosine Kinase Inhibitor Resistance
- PI3K-Akt Signaling Pathway
- MAPK Signaling Pathway

---

## 🛠️ Tools & Databases Used

| Tool / Database | Purpose |
|---|---|
| HMDB | Metabolite collection |
| SwissADME | ADME & drug-likeness screening |
| Swiss Target Prediction | Target prediction |
| Venny 2.1 | Venn diagram / common targets |
| GeneCards & OMIM | Breast cancer gene retrieval |
| STRING (v11.5) | PPI network construction |
| Cytoscape (v3.10) + CytoHubba | Network visualization & hub gene identification |
| ShinyGO (v0.77) | Functional enrichment analysis |
| RCSB PDB / AlphaFold2 | Protein 3D structures |
| PyRx / AutoDock Vina | Molecular docking |
| Mol* Viewer | 3D visualization of docking complexes |

---

## 📁 Repository Contents

```
├── README.md
└── Final_Gut_Microbiota_Breast_Cancer_Report_numbered.docx   # Full research report
```

---

## 📋 Keywords

Breast Cancer · Gut Microbiota · Network Pharmacology · Molecular Docking · Metabolomics · BCL2L1 · Urolithin A · Ursodeoxycholic Acid · PTGS2 · JAK2 · ESR1

---

## 📄 Declaration

This project is submitted in partial fulfillment of the requirements for the degree of **Bioinformatics**, Department of Computer Science, University of Agriculture, Faisalabad. All work is original and no part has been copied from any published source except references.
