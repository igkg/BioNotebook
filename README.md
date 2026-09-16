# 🧬 BioNotebook

**Exploring biomedicine through data, machine learning, and neural networks.**

A collection of seven Jupyter notebooks developed as part of OpenBio studies in machine learning and artificial intelligence for biomedicine. Projects span biomarker classification, population genetics, RNA sequencing, multi-omics integration, and medical image analysis.

## 🏆 Competition highlight

**🥇 1st place on the public dataset · 🥈 2nd place on the private dataset**

The OpenBio final competition project segments functional tissue units (FTUs) in images of human organs using DeepLabV3Plus with an EfficientNet backbone.

[Explore the segmentation notebook →](OpenBio/OpenBio_competition_Functional_Tissue_Units_segmentation.ipynb)

## 📓 Notebook collection

| Project | Notebook | Focus |
| --- | --- | --- |
| HW1 | [Breast cancer classification](OpenBio/HW1_Breast_Cancer_Wisconsin_Diagnostic.ipynb) | Classical machine learning and model comparison |
| HW2 | [Population genetics with PCA](OpenBio/HW2_PCA.ipynb) | Dimensionality reduction and visualization |
| HW3 | [Bulk & single-cell RNA-seq](OpenBio/HW3_bulk_RNA_seq_and_scRNA_seq.ipynb) | Gene expression, PCA, and UMAP |
| HW4 | [Pancreatic disease biomarkers](OpenBio/HW4_NN_Classification.ipynb) | Neural networks for tabular data |
| HW5 | [Multi-omics integration](OpenBio/HW5_Multiomics.ipynb) | MOFA, PCA, UMAP, and autoencoders |
| HW6 | [Retinal OCT classification](OpenBio/HW6_eyes_healthy_disease_classification.ipynb) | Transfer learning and model interpretation |
| Competition | [Functional tissue unit segmentation](OpenBio/OpenBio_competition_Functional_Tissue_Units_segmentation.ipynb) | Semantic segmentation of tissue images |

## 🔬 Project details

### HW1 · Breast cancer classification

Compare machine learning algorithms on the **Breast Cancer Wisconsin (Diagnostic)** dataset to distinguish benign and malignant samples from cell measurements. Explore feature correlations, evaluate classification performance, and identify influential features.

- **Methods:** logistic regression, decision trees, random forests, gradient boosting, k-nearest neighbors, cross-validation, accuracy, F1 score, and feature importance.
- **Tools:** NumPy, pandas, Matplotlib, seaborn, scikit-learn.

### HW2 · Population genetics with PCA

Apply **principal component analysis (PCA)** to data from Sandra Oliveira et al.'s study *Genome-wide variation in the Angolan Namib Desert*. Visualize genetic variation and use sample metadata to interpret the principal components.

- **Methods:** PCA, explained variance, and visualization of population structure.
- **Tools:** NumPy, pandas, Matplotlib, seaborn, scikit-learn.

### HW3 · Bulk & single-cell RNA-seq

Explore **bulk RNA-seq and single-cell RNA-seq** datasets, including the effects of AZA exposure on myeloid leukemia cells. Use dimensionality reduction to visualize expression patterns and investigate potential batch effects.

- **Methods:** PCA, UMAP, AnnData, `log1p` transformation, and batch effect assessment.
- **Tools:** NumPy, pandas, Scanpy, Matplotlib, seaborn.

### HW4 · Pancreatic disease biomarkers

Build a neural network to classify pancreatic disease using four urinary biomarkers: **creatinine, LYVE1, REG1B, and TFF1**. Compare their predictive value with the blood plasma biomarker **CA19-9**.

- **Methods:** iterative imputation, min-max scaling, logistic regression, fully connected neural networks, SGD and Adam, `BCEWithLogitsLoss`, weight decay, batch normalization, dropout, ReLU/Tanh/Sigmoid activations, and confusion matrices.
- **Tools:** NumPy, pandas, Matplotlib, seaborn, scikit-learn, PyTorch, tqdm.

### HW5 · Multi-omics integration

Integrate **gene expression, methylation, and microRNA data** from TCGA breast cancer samples. Explore MOFA in different modes and compare the resulting representations with PCA, UMAP, and autoencoder approaches.

- **Methods:** multi-omics factor analysis (MOFA), PCA, UMAP, and autoencoders.
- **Tools:** NumPy, pandas, mofapy2, scikit-learn, PyTorch.

### HW6 · Retinal OCT classification

Train a neural network to distinguish **healthy and diseased retinal OCT images** from a Kaggle dataset. Explore transfer learning, fine-tuning, and visual explanations of model predictions.

- **Methods:** EfficientNetV2, data augmentation, transfer learning, fine-tuning, regions of interest (ROI), Grad-CAM, CUDA, and mixed precision with `autocast`.
- **Tools:** NumPy, pandas, PyTorch, torchvision, torchmetrics, timm, Kornia, Matplotlib, grad-cam, tqdm, seaborn, TensorBoard.

### Competition · Functional tissue unit segmentation

Identify and outline **functional tissue units (FTUs)** in images from different human organs. The notebook covers data exploration, mask preparation, stratified splitting, augmentation, model training, and evaluation.

- **Methods:** DeepLabV3Plus, EfficientNet, multilabel stratified splitting, data augmentation, Dice loss, and intersection over union (IoU).
- **Tools:** NumPy, pandas, segmentation-models-pytorch, iterative-stratification, PyTorch, OpenCV, tqdm, timm.

## 🚀 Explore the notebooks

1. **Choose a project** from the table above to view its notebook on GitHub.
2. **To run it**, open the notebook in Jupyter or Google Colab and review its imports, setup cells, and dataset references.
3. **Prepare the environment and data** for that notebook, then adjust file paths before running the analysis.

Dependencies and datasets vary by project. The OCT classification and segmentation notebooks include Google Drive paths and Colab setup cells; adapt these to your environment. Their training code supports CUDA acceleration.
