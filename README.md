# STM Molecular Image Analysis and Automated Classification

**Portfolio snapshot · Status: Completed**

This repository presents selected work from a completed group project using scanning tunnelling microscopy (STM) images to detect, crop, label, and automatically classify molecular structures.

The repository is intended as a visual portfolio snapshot. The rendered notebook outputs and figures are included for review; the original STM data and full crop datasets are intentionally not included.

## Project workflow

```text
STM image
   ↓
Molecule detection and segmentation
   ↓
Image crops and manual labels
   ↓
Automated classification with a four-layer CNN and compact ResNet-10
   ↓
External-scan evaluation, confusion matrices, and prediction overlays
```

## Selected visual results

### Segmentation and molecule detection

The segmentation workflow identifies candidate molecular objects and produces image crops for later analysis. The examples below compare different parameter settings on a Helicene STM image.

![Helicene segmentation with current parameters](figures/segmentation_helicene_md12.png)

| Original setting | Current setting | Tighter setting |
|---|---|---|
| ![Original segmentation](figures/segmentation_helicene_md05.png) | ![Current segmentation](figures/segmentation_helicene_md12.png) | ![Tighter segmentation](figures/segmentation_helicene_md15.png) |

### Labelled objects and molecule crops

The project uses manually labelled molecular crops to inspect class structure and prepare a classification dataset.

![Labelled objects and class distribution](figures/classification_overview.png)

![Representative molecule crops grouped by class](figures/classification_crops.png)

### Automated classification and external evaluation

The final analysis compares a four-layer CNN with a compact ResNet-10-style classifier. Both models were trained on the 020 scan and evaluated on independent 008 and 021 scans.

![CNN external evaluation confusion matrices](figures/external_cnn_confusion_matrices.png)

![ResNet external evaluation confusion matrices](figures/external_resnet_confusion_matrices.png)

The ResNet predictions were also mapped back onto the full 021 STM image to visualise the predicted molecular classes and candidates flagged for review.

![ResNet prediction overlay on the 021 STM image](figures/resnet_021_prediction_overlay.png)

## My contribution

My contribution to the project focused on automated molecule classification. This included:

- loading manually labelled molecule crops;
- creating a stratified training/validation split;
- applying grayscale normalization and random rotation augmentation;
- using class-balanced sampling during training;
- defining and training a four-layer CNN in PyTorch;
- defining and training a compact ResNet-10-style model in PyTorch; and
- reviewing training curves, external confusion matrices, rotation sensitivity, and full-image prediction overlays.

The final experiments trained on manually labelled crops from the Helicene_Ag(111)020 scan and evaluated generalisation on independently labelled 008 and 021 scans. The consolidated analysis used 64 × 64 grayscale crops across four classes.

The wider group workflow also included unsupervised feature analysis: molecular fingerprint extraction, PCA projection, KMeans/DBSCAN-style clustering, and geometric feature diagnostics.

### External evaluation snapshot

| Model | 008 accuracy | 021 accuracy | Model description |
|---|---:|---:|---|
| Four-layer CNN | 96.8% | 93.9% | Four convolutional stages with channels 32/64/128/256 |
| Compact ResNet-10 | 99.2% | 95.3% | Four residual stages with channels 32/64/128/256 |

The 021 evaluation uses the fixed-ID/local-mask variant documented in the final ResNet analysis. These metrics are external-scan results rather than an internal validation estimate.

## Final notebooks

- [1018cnn_molecule_classifier_Jiajie_train_test_008_021(2).ipynb](notebooks/1018cnn_molecule_classifier_Jiajie_train_test_008_021%282%29.ipynb) — final four-layer CNN training and external evaluation workflow.
- [1018resnet_molecule_classifier_Jiajie_train_test_008_021(1).ipynb](notebooks/1018resnet_molecule_classifier_Jiajie_train_test_008_021%281%29.ipynb) — final compact ResNet training, external evaluation, and full-image overlays.

## Group analysis

- [pca_clustering_notebook_group_member.ipynb](notebooks/pca_clustering_notebook_group_member.ipynb) — group-member PCA projection, clustering, and molecular feature analysis.
- [resnet_molecule_classifier_Yihan_supplementary.ipynb](notebooks/resnet_molecule_classifier_Yihan_supplementary.ipynb) — supplementary two-channel ResNet experiment using crop and mask inputs.
- [final_ads2002_groupcm1_notebook.ipynb](notebooks/final_ads2002_groupcm1_notebook.ipynb) — consolidated end-to-end project notebook.

The notebooks are included primarily for inspection. Re-running them requires the original local data structure, manual labels, molecule crops, and the relevant Python/PyTorch environment.

## Project status

**Completed.** The project developed and documented a workflow for STM image segmentation, manual labelling, and automated molecular classification using both CNN and ResNet models. This repository preserves selected notebooks, outputs, and figures for inspection.
