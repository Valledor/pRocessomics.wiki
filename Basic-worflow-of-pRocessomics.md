## Introduction
pRocessomics is designed for analyzing your data sequentially in a logical and understandable way. The designed workflow is versatile, with many statistical and integrative tests available. If a Mapman-based annotation is provided, some basic functional analyses can also be performed with pRocessomics.

## Workflow
There are basic tutorials describing the functions of pRocessomics in this wiki and also case-studies that will show you some real-life examples already published. But, in brief, a dataset will be processed as follows:

1. **Data table import**. [Read your data](How-to-import-your-data) to be analyzed with pRocessomics. Data can be directly imported from a .xlsx file employing the provided wizard. Check the corresponding wiki page for reading some important info and downloading templates.
2. **Data pre-processing**. [Prepare your data](Pre-processing-your-data) for statistical analyses. A wizard is available for guiding you through missing value imputation, variable filtering based on consistency, abundance balancing. You can also transform data (z, log, etc.) or/and feature select variables.
3. **Univariate statistics**. [Get data descriptives, perform ANOVA, t-test, Kruskal-Wallis, Mann-Whitney U, and post hoc tests](Univariate-analyses). You will get a ready-to publish table after finishing univariate_wizard.
4. **Logic analyses**. [Get qualitative differences between datasets](). The application Venn analyses will give you a first quick overview of the experimental differences.
5. **Clustering and heatmapping**. [Draw heatmaps of your variables and functional pathways]() (if dataset annotations are provided). You will get nice plots of all of your variables and treatments.
6. **Multivariate analyses**. [Get those variables more important for explaining the differences between your treatments](). PCA, ICA, and discriminant analyses are available within pRocessomics.
7. **Integrative analyses**. [Discover the (cor)relations between variables of your datasets](). Which variables are more important in your system? Definition of multi-level interaction networks. You can employ sPLS, Diablo or MCOA.

We hope you enjoy **pRocessomics**!
