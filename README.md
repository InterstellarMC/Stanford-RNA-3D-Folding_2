# Stanford RNA 3D Folding: Hybrid Prediction Pipeline
[![Kaggle](https://img.shields.io/badge/Kaggle-Stanford%20RNA--3D--Folding-blue)](https://www.kaggle.com/competitions/stanford-rna-3d-folding-2)
[![Hardware](https://img.shields.io/badge/GPU-NVIDIA%20Tesla%20T4-green)](#-hardware--environment)

This repository implements a high-accuracy 3D RNA structure prediction pipeline developed for the **Stanford RNA 3D Folding Challenge (Part 2)**. The system combines Template-Based Modeling (TBM) with deep learning inference to predict RNA folds from sequence data alone.

## 🧬 Technical Strategy: TBM + Protenix Hybrid
Predicting RNA 3D structure is a "messier" problem than protein folding, requiring both historical templates and modern geometric deep learning. This pipeline uses a three-phase approach:

1.  **Phase 1: Template-Based Modeling (TBM)**: Scans a massive library of 5,744 known RNA structures to find high-similarity sequences. This "discovery" phase is critical for sequences that follow established structural motifs.
2.  **Phase 2: Protenix Inference**: For targets without templates, the system runs the **Protenix-v1** model. We implemented a custom "chunking" algorithm to handle long RNA sequences (up to 1,000+ nucleotides) while staying within the 16GB VRAM limit.
3.  **Phase 3: Reranking & Diversity**: Uses Kabsch RMSD alignment to compare and select the most diverse candidates from the best-of-5 TM-scores requested by the competition.

## 💻 Hardware & Environment
Developed and tested on the Kaggle compute infrastructure:
* **Accelerator**: NVIDIA Tesla T4 GPU (with CUDA support)
* **Language**: Python 3.12.12
* **Runtime**: Optimized for the 8-hour GPU notebook submission limit

## 📁 Repository Structure
* `notebooks/folding_submission.ipynb`: The primary notebook for Kaggle inference.
* `src/tbm_discovery.py`: Logic for sequence-independent structural alignment using US-align.
* `src/protenix_runner.py`: Model inference scripts using pre-trained weights.
* `requirements.txt`: Versions for specialized bio-libraries (Biotite, Biopython, RDKit).

## 🛠️ Datasets & Dependencies
* **Competition Dataset**: Official Stanford RNA sequences and reference structures.
* **Protenix Weights**: `protenix_base_20250630_v1.0.0.pt`.
* **Internal Templates**: Pre-computed structural motifs used to accelerate TBM.
