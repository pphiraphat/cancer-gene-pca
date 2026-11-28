# Cancer Type Classification from Gene Expression with PCA

Classifying five cancer types from RNA-Seq gene expression with Logistic Regression and Random Forest, and comparing performance before and after dimensionality reduction with Principal Component Analysis (PCA).

> Final assignment for Mathematics for Data Science (01236252), Semester 1, Academic Year 2026 (B.E. 2569).
> Faculty of Engineering, King Mongkut's Institute of Technology Ladkrabang (KMITL).

## Results

The models use expression levels of 20,531 genes from 801 tumour samples to predict five cancer types: BRCA (breast), KIRC (kidney), LUAD (lung), PRAD (prostate) and COAD (colon).

| Model | Setting | Features | CV F1 (5-fold) | Test F1 | Fit time (s) |
|---|---|---:|---:|---:|---:|
| Logistic Regression | No PCA | 20,254 | 0.999 ± 0.003 | 0.995 | 0.272 |
| Logistic Regression | PCA, 90% variance | 310 | 0.999 ± 0.003 | **1.000** | 0.016 |
| Logistic Regression | PCA, k = 10 | 10 | 0.995 ± 0.006 | 0.995 | 0.008 |
| Random Forest | No PCA | 20,254 | 0.997 ± 0.003 | 0.995 | 0.637 |
| Random Forest | PCA, 90% variance | 310 | 0.973 ± 0.014 | 0.940 | 0.459 |
| Random Forest | PCA, k = 10 | 10 | 0.980 ± 0.011 | 0.969 | 0.408 |

The test set has 161 samples (stratified 80/20 split). All F1 scores are macro-averaged.

- **PCA reduces dimensionality 65-fold** (20,254 → 310 components) while keeping 90% of the variance.
- **PCA helps Logistic Regression.** It classifies every test sample correctly and trains about 17 times faster.
- **PCA hurts Random Forest.** Trees split on one axis at a time, but after PCA each axis is a weighted sum of thousands of genes.
- **LUAD and BRCA are the hardest pair to separate.** Most errors are lung tumours predicted as breast tumours.

![Workflow](figures/fig00_workflow.png)

## Dataset

[Gene Expression Cancer RNA-Seq](https://archive.ics.uci.edu/dataset/401/gene+expression+cancer+rna+seq) from the UCI Machine Learning Repository, derived from the TCGA Pan-Cancer project (about 70 MB).

The dataset is not included in this repository. The notebook downloads and extracts it into `data/` on the first run.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook cancer_gene_pca.ipynb
```

Then choose **Kernel → Restart & Run All**. A full run takes about 3 minutes. Results are reproducible because `random_state = 42` is fixed.

Tested with Python 3.14, scikit-learn 1.9, pandas 3.0, NumPy 2.4, Matplotlib 3.11 and seaborn 0.13.

Note: the notebook's explanatory text is written in Thai.

## Repository structure

```
cancer_gene_pca.ipynb   All code, with explanations and executed outputs
figures/                Charts exported from the notebook
requirements.txt        Required libraries
data/                   Created automatically, not tracked by git
```

The notebook follows the CRISP-DM process: load data → EDA → data preparation → modelling → evaluation → PCA → before/after comparison → conclusions.

Constant-gene removal, standardization and PCA run inside a scikit-learn `Pipeline`, so they are fitted on the training data only. This prevents data leakage during both cross-validation and test-set evaluation.

## References

- Fiorini, S. (2016). Gene expression cancer RNA-Seq [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5R88H
- The Cancer Genome Atlas Research Network et al. (2013). The Cancer Genome Atlas Pan-Cancer analysis project. *Nature Genetics, 45*(10), 1113–1120. https://doi.org/10.1038/ng.2764
- Jolliffe, I. T., & Cadima, J. (2016). Principal component analysis: A review and recent developments. *Phil. Trans. R. Soc. A, 374*(2065), 20150202. https://doi.org/10.1098/rsta.2015.0202
- Breiman, L. (2001). Random forests. *Machine Learning, 45*(1), 5–32. https://doi.org/10.1023/A:1010933404324
