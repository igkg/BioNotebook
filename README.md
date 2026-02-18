# BioNotebook
This work was carried out as part of a study of machine learning and artificial intelligence methods as applied to the field of biomedicine.

## Brief overview of works

### OpenBio

#### HW1_Breast_Cancer_Wisconsin_Diagnostic
This work uses a dataset from the Breast Cancer Wisconsin (Diagnostic) Data Set.
The aim of this work is to study and select the most suitable machine learning algorithms for identifying correlations between cell parameters and whether a sample is pathological or healthy.<br>
_Tools:_ numpy, pandas, matplotlib, seaborn, scikit-learn<br>
_Topics:_ correlation matrix, logistic regression, decision tree, random forest, gradient boosting, knn, cross validation, accuracy, F1 score, feature importances<br>

#### HW2_PCA
Principal component analysis (PCA) transformation and visualization of the data from the article 'Genome-wide variation in the Angolan Namib Desert' by Sandra Oliveira et al.<br>
_Tools:_ numpy, pandas, matplotlib, seaborn, scikit-learn<br>
_Topics:_ PCA<br>

#### HW3_bulk_RNA_seq_and_scRNA_seq
PCA transformation, PCA and UMAP visualisation for bulk RNA-seq and scRNA-seq datasets of impact of AZA on myeloid leukemia cells.<br>
_Tools:_ numpy, pandas, scanpy, matplotlib, seaborn<br>
_Topics:_ PCA, UMAP, AnnData, log1p, batch effect<br>

#### HW4_NN_Classification
Development a neural network model to predict pancreatic disease based on four urinary biomarkers (creatinine, LYVE1, REG1B and TFF1) and the blood plasma CA19-9 biomarker, which will be used for comparison with the urinary biomarkers.<br>
_Tools:_ numpy, pandas, matplotlib, seaborn, scikit-learn, torch, tqdm<br>
_Topics:_ heatmap, Iterative Imputer, MinMax Scaler, Logistic Regression, nn.Linear, SGD, Adam, BCEWithLogitsLoss, Weight Decay, Batch Norm, Dropout, ReLU, Tanh, Sigmoid, confusion matrix<br>

#### HW5_Multiomics
The aim of this work is to practice working with the MOFA program in different modes for processing multi-omics data and to compare the results with PCA, UMAP, and several autoencoder algorithms.<br>
_Tools:_ numpy, pandas, mofapy2, scikit-learn, torch<br>
_Topics:_ MOFA, PCA, UMAP, Autoencoder<br>

#### HW6_eyes_healthy_disease_classification
The aim of this project is to create a neural network model that can predict whether a person has an eye disease, using the Kaggle image dataset of retinal optical coherence tomography (OCT).<br>
_Tools:_ numpy, pandas, torch, torchvision, torchmetrics, timm, kornia, matplotlib, grad-cam, tqdm, seaborn, TensorBoard<br>
_Topics:_ EfficientNetv2, augmentations, transfer learning, fine tuning, region of interest (ROI), grad cam, cuda, autocast, TensorBoard<br>

#### OpenBio_competition_Functional_Tissue_Units_segmentation
In this competition, participants are tasked with teaching their models to identify and segment FTUs in images from different human organs. The challenge lies in getting the models precise-accurately outlining each functional unit in every image.<br>
_Tools:_ numpy, pandas, segmentation-models-pytorch, iterative-stratification, torch, cv2, tqdm, timm<br>
_Topics:_ IoU, MultilabelStratifiedShuffleSplit, EfficientNet, augmentations, DeepLabV3Plus, DiceLoss<br>
_Competition result:_ The final result of the competition: 1st place on the public dataset and 2nd place on the private dataset.<br>

