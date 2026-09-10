# The Gut Microbiome-based Health Index
>[!NOTE]
>This entire project was conducted as a course project at machine learning course.
>Idea was based on one of the data analysis contest challenges made public by CAMDA 2025 Conference.

## Main goal
Create Neural Network model that will have higher accuracy in predicting sample categories, then existing health indexes. Models will be tested on two sets of categories: 
- Binary categories (1 - healthy, 0 - unhealthy)
- 37 categories based on detected diseases (including their coexistance)
Whole project will be written in Python using libraries written down in requirements.yml file.

## Workflow
1. Analysis of given data (explained variance ratio, PCA2 plot)
2. Analysis of existing health indexes and their ability to differentiate categories
3. Creation, training and validation of four main NN classification models:
  - Index Model (Based on existing health indexes)
  - Tax-Path Model (Based on taxonomic and functional data for each sample)
  - Bacterial Metadata Model (Based on embeddings derived from BacDive metadata)
  - Fusion Model (Based on classification from three previous models)

## Available data
According to description available on CAMDA 2025 Conference website: 
1. <b>taxonomy.txt:</b> species-level contribution to the taxonomic profile, calculated using MetaPhlAn
2. <b>pathways.txt:</b> functional profiles of the samples, calculated using HumanN.
3. <b>metadata.txt:</b> contains sample names, cohort and diagnosis assignment for each sample, along with scores predicted by the existing taxonomic health indices. Note that higher scores indicate better health for Shannon entropies and GMHI, while worse disease for hiPCA.
4. <b>bacdive_metadata.csv:</b> additionaly BacDive tool was used to extract additional metadata describing bacterial properties for each taxonomic identifier. Results were saved in

## Repository contents
```text
Gut_health_index/
|
|--- data/
|    |--- bacdive_metadata.csv
|    |--- metadata.txt
|    |--- pathways.txt
|    |--- taxa.txt
|
|--- plots/     #All PNG files generated during models training and validation
|
|--- bacdive.ipynb  #Script containing usage of BacDive tool
|--- main_pipeline.ipynb #Script with data analysis, training and validation of created NN models
|--- requirements.yml
|--- README.md
```
