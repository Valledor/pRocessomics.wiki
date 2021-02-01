## Introduction
With pRocessomics you will be able to perform several analyses that allow the user to explore one single data set (proteomics, transcriptomics, metabolomics, ...) and integrate two or more data set measures on the same samples. Thus, pRocessomics contains the most frequently used multivariate methods (Principal Component Analysis (PCA), Independent Component Analysis (ICA), and sparse Partial Least Squared Discriminant Analysis (sPLS-DA)).

Multivariate methods, which simultaneously take all variables into consideration, are generally considered more suitable for high-dimensional “omics” data analysis. 

These methods build components that aggregate observable variables (e.g. transcript, proteins, metabolites) to summarize the source of variation in the data. Thus, reduce data dimension and help to capture and explain variation (actual information) in the data. This would be difficult with conventional statistical methods.

The multivariate methods can be divided into two main groups (supervised and non-supervised). In pRocessomics, you can apply PCA and ICA (non-supervised methods) and sPLS-DA (supervised method). Furthermore, each multivariate analysis has its own wizard which guides you to obtain the different interactive visualization plots and tables. 
+ **pca_analysis_wizard()** will guide you during the PCA analysis and will give you the necessary results to identify trends or patterns in your data. These patterns will be able to show you if there are sample clustering related to the different treatments or if there are samples with experimental bias. 
+ **ica_analysis_wizard()** will guide you during the ICA analysis and, such as the PCA analysis, will give you the necessary results to identify trends or patterns in your data. But, in this case, the goal is to find a linear representation of independent variables so that the components are statistically independent, or as independent as possible.
+ **da_analysis_wizard()** will guide you during the sPLS-DA analysis that will help you to classify your samples into known classes or to know how informative are your data (proteins, transcripts, metabolites, ...) for the previous classification. And, such as the PCA, this analysis will help you to select the variables that promote the sample grouping.

:question: Algún modo de explicarlo mejor??

### Principal Component Analysis (PCA)

PCA, as we said before, is an **unsupervised method** which objective is clustering and dimension reduction. PCA projects the data into a new coordinate system such that most of the data variance lies in the first few principal components (PCs). If you want to identify the patterns in your omic level (your samples cluster according to their biological conditions or experimental treatment) or detect experimental bias, PCA is the most commonly used.

The results of PCA are usually discussed in terms of scores and loadings (see the figure below). The scores represent the original data in the new coordinate system, and the loadings are the weights applied to the original data during the projection process.

![](https://github.com/Valledor/pRocessomics/blob/master/img/8.pca_scores_loadings.png)
![](8.pca_scores_loadings.png)



