# Comparative Evaluation of Deep Learning Models for Litchi Leaf Disease Classification

This repository contains the preprocessing scripts, model training and evaluation notebooks, partition manifests, deduplication audit logs, and statistical evaluation tables supporting the manuscript:

> **Comparative Evaluation of Deep Learning Models for Litchi Leaf Disease Classification**  
> Subrata Kumar Das, Md. Akash Sorder, Mahdi Noor Tasnim, Indrani Mandal, Uzzal Kumar Prodhan, Aakif Mairaj, and Md Aktaruzzaman

---

## Live Web Application
* **Streamlit Deployment:** https://streamlit.app

---

## Source Datasets
The original images were curated from two publicly available Mendeley Data repositories (excluding the non-litchi class *Entomosporium Leaf Spot on Woody Ornamentals* and the pre-augmented archive of Dataset 2):
1. **Dataset 1:** *Comprehensive Litchi Leaf Dataset: Digital Images for Analysis and Classification* (V1) — DOI: `10.17632/xf7ryhs3cd.1` (3,716 functional original images across 7 litchi classes)
2. **Dataset 2:** *Litchi Leaf Disease Dataset: Advancing Agriculture and Sustainability through Machine Learning-Based Diagnosis* (V1) — DOI: `10.17632/jb7w4452pg.1` (3,768 original, non-augmented field captures across 10 classes)

---

## Repository Contents

### 1. Partition Manifest & Deduplication Audit Logs
* **`dataset_partition_manifest.csv`**: Complete sample-level manifest listing image identifiers, source dataset, original and consolidated class labels, assigned split, and MD5 hashes across all 4,765 original training, 4,335 offline-augmented training, 1,022 validation, and 1,030 test images (6,817 unique deduplicated images; 9,100 balanced training images).
* **`md5_duplicate_log.csv`**: Audit log of the 6 exact file-level duplicates removed via MD5 cryptographic hashing (7,484 $\rightarrow$ 7,478 images).
* **`phash_duplicate_log.csv`**: Audit log of all 661 near-duplicate images removed via 64-bit ($8 \times 8$ DCT) perceptual hashing at a Hamming distance threshold of $\le 5$ bits (614 from Dataset 1 and 47 from Dataset 2, yielding 6,817 unique images).
* **`phash_cross_class_conflicts.csv`**: Post-hoc audit detailing the 28 cross-class pHash removals (plus up to 8 unprefixed Dataset 1 pairs) identified due to global hash caching across plain-background images.

### 2. Evaluation & Statistical Analysis Tables
* **`test_nearest_train_phash_distances.csv`**: Minimum 64-bit pHash Hamming distance from each unaugmented test sample ($N = 1,030$) to its nearest original training neighbor ($N = 4,765$) within the same consolidated class, supporting the stratified distance robustness analysis (Table 10).
* **`multiseed_mcnemar_results.csv`**: Sample-level predictions and pairwise two-sided exact binomial McNemar’s test results ($n_{11}, n_{10}, n_{01}, n_{00}$, and exact $p$-values) across all five matched random seeds (`9, 23, 29, 38, 47`) and validation-selected elite checkpoints for Custom CNN, EfficientNetB0, and ViT-Tiny (Table 8).
* **`cross_source_4class_results.csv`**: Zero-shot bidirectional cross-repository generalization metrics across the four overlapping classes (*Anthracnose*, *Dry Leaf*, *Healthy Leaf*, and *Leaf Blight*) trained on one repository and evaluated on the unseen repository (Table 11).

### 3. Code & Notebooks
* **Data Preprocessing & Splitting**: MD5 exact deduplication, 64-bit pHash near-duplicate filtering, stratified `70:15:15` partitioning prior to class merging, 13-class consolidation, and training-only `Albumentations` balancing (700 images/class).
* **Model Training & Multi-Seed Evaluation**: Training, best-validation checkpoint selection, and deterministic test-set evaluation pipelines for **Custom CNN** (TensorFlow/Keras), **EfficientNetB0** (TensorFlow/Keras), and **ViT-Tiny** (`vit_tiny_patch16_224`, PyTorch/`timm`) across seeds `9, 23, 29, 38, 47`.
* **Statistical & Explainability Analysis**: Exact binomial McNemar's tests, nearest-neighbor pHash distance stratification, cross-source transferability experiments, Grad-CAM / patch-token attention visualizations, and CPU/GPU inference latency benchmarking.

---   

## Reproducibility Summary
* **Input Resolution:** $224 \times 224 \times 3$ RGB
* **Final Consolidated Taxonomy:** 13 classes (*Anthracnose*, *Bituminous Leaf*, *Curl Leaf*, *Deficiency Leaf*, *Dry Leaf*, *Felt Leaf*, *Fungal Leaf Spot*, *Healthy Leaf*, *Leaf Blight*, *Leaf Gall*, *Litchi Algal Spot*, *Litchi Leaf Mites*, *Litchi Mayetiola*)
* **Random Seeds:** `9, 23, 29, 38, 47`
