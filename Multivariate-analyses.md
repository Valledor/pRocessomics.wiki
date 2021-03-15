## Introduction
Multivariate methods, which simultaneously take all variables into consideration, are generally considered more suitable for high-dimensional “omics” data analysis. 

With pRocessomics you will be able to perform several analyses that allow the user to explore one single data set (proteomics, transcriptomics, metabolomics, ...) and integrate two or more dataset measures on the same samples. Thus, pRocessomics contains the most frequently used multivariate methods (Principal Component Analysis (PCA), Independent Component Analysis (ICA), and sparse Partial Least Squared Discriminant Analysis (sPLS-DA)).

These methods build components that aggregate observable variables (e.g. transcript, proteins, metabolites) to summarize the source of variation in the data. Thus, reduce data dimension and help to capture and explain variation (actual information) in the data. This would be difficult with conventional statistical methods.

The multivariate methods can be divided into two main groups (supervised and non-supervised). In pRocessomics, you can apply PCA and ICA (non-supervised methods) and sPLS-DA (supervised method). Furthermore, each multivariate analysis has its own wizard which guides you to obtain the different interactive visualization plots and tables. 
+ **pca_analysis_wizard()** will guide you during the PCA analysis and will give you the necessary results to identify trends or patterns in your data. These patterns will be able to show you if there is sample clustering related to the different treatments or if there are samples with experimental bias. 
+ **ica_analysis_wizard()** will guide you during the ICA analysis and, such as the PCA analysis, will give you the necessary results to identify trends or patterns in your data. But, in this case, the goal is to find a linear representation of independent variables so that the components are statistically independent, or as independent as possible.
+ **da_analysis_wizard()** will guide you during the sPLS-DA analysis that will help you to classify your samples into known classes or to know how informative are your data (proteins, transcripts, metabolites, ...) for the previous classification. And, such as the PCA, this analysis will help you to select the variables that promote the sample grouping.

:question: Algún modo de explicarlo mejor??

### Principal Component Analysis (PCA)

PCA, as we said before, is an **unsupervised method** which objective is clustering and dimension reduction. PCA projects the data into a new coordinate system such that most of the data variance lies in the first few principal components (PCs). If you want to identify the patterns in your omic level (your samples cluster according to their biological conditions or experimental treatment) or detect experimental bias, PCA is the most commonly used.

The results of PCA are usually discussed in terms of scores and loadings (see the figure below). The scores represent the original data in the new coordinate system, and the loadings are the weights applied to the original data during the projection process.

![](https://github.com/Valledor/pRocessomics/blob/master/img/8.pca_scores_loadings.png)
![](8.pca_scores_loadings.png)

An important aspect of PCA is that the scores matrix and loading matrix share similar geometric properties. This way, a comparison of the plots can be used to identify, which variables (loadings) are most important for separating the different samples (scores).

### Independent Component Analysis (ICA)
ICA is also an **unsupervised method** which objective is clustering and dimension reduction. But, it is recommended for nongaussian data. ICA components are statistically independent, or as independent as possible. 

For more information read the following work: *Hyvärinen, A. & Oja, E. Independent Component Analysis: Algorithms and Applications. Neural Networks 13, 411–430 (2000)*.

![](https://github.com/Valledor/pRocessomics/blob/master/img/8.ica_scores_loadings.png)
![](8.ica_scores_loadings.png)

### sparse Partial Least Squared Discriminant Analysis (sPLS-DA)
sPLS-DA also allows performing variable selection and classification. But with this approach, you can select the most predictive (the most discriminative variables). Moreover, sPLS-DA is **supervised method** and it selects the variables with respect to different sample classes or treatments. 
With sPLS-DA you can select the optimal number of components and number of variables in each component. Then, you can evaluate the sPLS-DA tunning with the DA model.

In the figure below, you can see the DA model previously performing keepX (left figure) and after performing keepX (right figure).

![](https://github.com/Valledor/pRocessomics/blob/master/img/8.da_performing_keepX.png)
![](8.da_performing_keepX.png)

Sometimes, the optimized model doesn´t improve the model, but you can detect which are the best biomarkers and the lowest number of them for construct the model. 

## Using the wizards
### pca_analysis_wizard	
Below, we will show a typical session of this wizard. We will continue our example. 
```
pca_analysis_wizard()
```
```
##########################################################################################
#                           Welcome to pRocessomics PCA Wizard                           #
##########################################################################################

This wizard is aimed to guide you to properly perform a PCA on your datasets. Please 
note that this module will only work if data has been already preprocessed with 
preprocess_wizard() or preprocess_omic_list() functions.Please read 
'https://github.com/Valledor/pRocessomics/wiki/Multivariate' before continuing.


If you have preprocessed the data by yourself please change the class of your datalist 
to 'POL' before proceeding. But do it at your own risk, no data structure and quality 
check will be performed. We strongly recommend using pRocessomics import, annotation, 
preprocess and transform functions.

Press [enter] to continue...
```
The wizard tells you the different datasets available and a full description of levels and treatment. Also, the wizard will ask you which level o choice and analysis settings (different experimental factors).
```
We have detected the following datasets available. Please enter the number of the 
dataset do you want to choose to perform the PCA analysis and press [enter].

If your dataset is not listed please exit pressing [esc]  and re-import your data.

1: my.preprocessed.list

Selection: 1
You have selected my.preprocessed.list dataset. This dataset has the following omic 
levels:

proteome, metabolome, geneexpression, physiology

We have detected the following levels in your data. Please enter the number(s) of the 
level(s) you want to process and press [enter]


1:   proteome
2:   metabolome
3:   geneexpression
4:   physiology

Enter one or more numbers separated by spaces, or an empty line to cancel
1: 1

Importing dataset settings from the global environment

Initialrow: 1 	Treatment1 column:  1 	Treatment2: NA 	Initialcolumn:  2

Selected Treatment: 1

Do you agree to employ these dataset settings?

1: Yes
2: No

Selection: 1

Do you want to add annotations to this analysis?

1: Yes
2: No

Selection: 1
We have detected the following annotation files available. Please enter the number of the 
annotation file do you want to use and press [enter].

1: uvdataset_annot

Selection: 1

Out of  1228 initial variables,  0 have been found to be empty and dropped from the analysis

CALCULATING PCA

Single thread computing. It may take a while...


pca_analysis: done!
Press [enter] to continue
```
After the PCA was calculated, the wizard will ask you if you want to save the results.
```
The output object name was not set by the user. Employing default name:  
my.preprocessed.list_pca
my.preprocessed.list_pca has been exported successfully to your global environment

Do you want to save PCA results in .XLSX?

1: Yes
2: No

Selection: 1
Saving...
EXPORTING PCA TABLES
A single core will be used. It may take a while...
 Generating and saving Scores table. Step 1/3
Generating and saving Loadings table. Step 2/3
Generating and saving Explained Variance table. Step 3/3
Done!

Results saved in your working directory, C:/Users/crist/Documents, as 
201223_1116_pca_results.xlsx .
```
Then, the wizard will ask you if you want to plot the results.
```
Are you ready to plot PCA results?

1: Yes
2: No

Selection: 1

Please select the results you want to plot
Scree, showing the variance explained by each component, and also the accumulative.
Score, represents samples according to their scores to selected PCs
Score_Ellipse, a Score plot with confidence ellipses by sample groups
Topscoring, top scoring variables in the selected principal component
Var, represents variables according to their scores to selected PCs
Biplot, PCA biplot showing samples and variables, Score + Var

1: Scree
2: Score
3: Score_Ellipse
4: Topscoring
5: Var
6: Biplot
7: Composite
```
The next plot represents the variance explained by each component.

![](https://github.com/Valledor/pRocessomics/blob/master/img/8.pca_Scree_plot_proteome.png)
![](8.pca_Scree_plot_proteome.png)

Then, you will be asked if you want to save the plot and if you want to try another plot type.
```
Selection: 1
Do you want to export the current plot?

1: Yes
2: No

Selection: 1
Saving...

 
Plot saved in your working directory, C:/Users/crist/Documents, as 
201223_1120_pca_Scree_plot.pdf

Do you want to try any other PCA plot type?

1: Yes
2: No

Selection: 1
```
Now, you can select another plot type. 

```
Please select the results you want to plot
Scree, showing the variance explained by each component, and also the accumulative.
Score, represents samples according to their scores to selected PCs
Score_Ellipse, a Score plot with confidence ellipses by sample groups
Topscoring, top scoring variables in the selected principal component
Var, represents variables according to their scores to selected PCs
Biplot, PCA biplot showing samples and variables, Score + Var

1: Scree
2: Score
3: Score_Ellipse
4: Topscoring
5: Var
6: Biplot
7: Composite

Selection: 2
Now you will select which components will be plotted
Component to be plotted in X axis (type 1 for PC1, 2 for PC2, ...)
1
Component to be plotted in Y axis (type 1 for PC1, 2 for PC2, ...)
2
3D plot?

1: Yes
2: No

Selection: 2
Do you want to export the current plot?

1: Yes
2: No

Selection: 1
Saving...

 
Plot saved in your working directory, C:/Users/crist/Documents, as 
201223_1133_pca_Score_plot.pdf

Do you want to try any other PCA plot type?

1: Yes
2: No

Selection: 1
```

The next plot represents samples according to their scores to selected principal components (PCs). You will be able to choose which will be the represented components. Also, you will be able to plot a 2 dimensions plot (2 components) or a 3 dimensions plot (3 components).


![](https://github.com/Valledor/pRocessomics/blob/master/img/8.pca_Score_plot_proteome.png)
![](8.pca_Score_plot_proteome.png)
```
Please select the results you want to plot
Scree, showing the variance explained by each component, and also the accumulative.
Score, represents samples according to their scores to selected PCs
Score_Ellipse, a Score plot with confidence ellipses by sample groups
Topscoring, top scoring variables in the selected principal component
Var, represents variables according to their scores to selected PCs
Biplot, PCA biplot showing samples and variables, Score + Var

1: Scree
2: Score
3: Score_Ellipse
4: Topscoring
5: Var
6: Biplot
7: Composite

Selection: 4
Do you want to use annotations with your plot?

1: Yes
2: No

Selection: 1
Which component number do you want to analyze?
1
How many of top scoring variables do you want to plot?
20
Which mode do you want to use?
the mode to compute abs for absolute value and posneg for positive and negative loading 
analyzed separately

1: abs
2: posneg

Selection: 2
Do you want to export the current plot?

1: Yes
2: No

Selection: 1
Saving...

 
Plot saved in your working directory, C:/Users/crist/Documents, as 
201223_1146_pca_Topscoring_plot.pdf

Do you want to try any other PCA plot type?

1: Yes
2: No

Selection: 1
```
The next plot shows top scoring variables in the first principal component. 

![](https://github.com/Valledor/pRocessomics/blob/master/img/8.pca_Topscoring_plot_proteome.png)
![](8.pca_Topscoring_plot_proteome.png)

```
Please select the results you want to plot
Scree, showing the variance explained by each component, and also the accumulative.
Score, represents samples according to their scores to selected PCs
Score_Ellipse, a Score plot with confidence ellipses by sample groups
Topscoring, top scoring variables in the selected principal component
Var, represents variables according to their scores to selected PCs
Biplot, PCA biplot showing samples and variables, Score + Var

1: Scree
2: Score
3: Score_Ellipse
4: Topscoring
5: Var
6: Biplot
7: Composite

Selection: 5
Now you will select which components will be plotted
Component to be plotted in X axis (type 1 for PC1, 2 for PC2, ...)
1
Component to be plotted in Y axis (type 1 for PC1, 2 for PC2, ...)
2
Do you want to use annotations with your plot?

1: Yes
2: No

Selection: 1
Do you want to export the current plot?

1: Yes
2: No

Selection: 1
Saving...

 
Plot saved in your working directory, C:/Users/crist/Documents, as 
201223_1155_pca_Var_plot.pdf

Do you want to try any other PCA plot type?

1: Yes
2: No

Selection: 1
```
Also, you will be able to plot the loadings (variables). In this case, dot colors explain the annotation information related to functional categories.


:question: Se acaban los colores y si se observa bien se ven puntos blancos superpuestos.

![](https://github.com/Valledor/pRocessomics/blob/master/img/8.pca_Var_plot_proteome.png)
![](8.pca_Var_plot_proteome.png)

```
Please select the results you want to plot
Scree, showing the variance explained by each component, and also the 
accumulative.
Score, represents samples according to their scores to selected PCs
Score_Ellipse, a Score plot with confidence ellipses by sample groups
Topscoring, top scoring variables in the selected principal component
Var, represents variables according to their scores to selected PCs
Biplot, PCA biplot showing samples and variables, Score + Var

1: Scree
2: Score
3: Score_Ellipse
4: Topscoring
5: Var
6: Biplot
7: Composite

Selection: 7
Do you want to export the current plot?

1: Yes
2: No

Selection: 1
Saving...

 
Plot saved in your working directory, C:/Users/crist/Documents, as 
201223_1159_pca_Composite_plot.pdf

Do you want to try any other PCA plot type?

1: Yes
2: No

Selection: 2

PCA_analysis_Wizard: Duty Accomplished.
Session log, 201223_1145_PCAWzrdLog.txt has been saved in your working 
directory: C:/Users/crist/Documents
```
![](https://github.com/Valledor/pRocessomics/blob/master/img/8.pca_Composite_plot_proteome.png)
![](8.pca_Composite_plot_proteome.png)

In the working directory is going to save the .xlsx file and file that contains all the wizard dialogue and the answered questions.

### ica_analysis_wizard	
Below, we will show a typical session of this wizard. We will continue our example.
```
ica_analysis_wizard()
```
The first steps are the same as the PCA.
```
##############################################################################
#                     Welcome to pRocessomics ICA Wizard                     #
##############################################################################

This wizard is aimed to guide you to properly perform an ICA on your 
datasets. Please note that this module will only work if data has been 
already preprocessed with preprocess_wizard() or preprocess_omic_list() 
functions. Please read 
'https://github.com/Valledor/pRocessomics/wiki/Multivariate' before 
continuing.


If you have preprocessed the data by yourself please change the class of 
your datalist to 'POL' before proceeding. But do it at your own risk, no data 
structure and a quality check will be performed. We strongly recommend using 
pRocessomics import, annotation, preprocess and transform functions.

Press [enter] to continue...


We have detected the following datasets available. Please enter the number of 
the dataset do you want to choose to perform the ICA analysis and press [enter].

If your dataset is not listed please exit by pressing [esc] and re-import your 
data.

1: my.preprocessed.list

Selection: 1

You have selected my.preprocessed.list dataset. This dataset has the following 
omic levels:

proteome, metabolome, geneexpression, physiology

We have detected the following levels in your data. Please enter the number(s) 
of the level(s) you want to process and press [enter]
.

1:   proteome
2:   metabolome
3:   geneexpression
4:   physiology

Enter one or more numbers separated by spaces, or an empty line to cancel
1: 1

Importing dataset settings from the global environment

Initialrow: 1 	Treatment1 column:  1 	Treatment2: NA 	Initialcolumn:  2

Selected Treatment: 1

Do you agree to employ these dataset settings?

1: Yes
2: No

Selection: 1
```
```
Do you want to add annotations to this analysis?

1: Yes
2: No

Selection: 1
We have detected the following annotation files available. Please enter the 
number of the annotation file do you want to use and press [enter].

1: my.data.annot

Selection: 1

How many Independent Components (ncomp) do you want to determine?
2

Out of  1228 initial variables,  0 have been found to be empty and dropped from the analysis

CALCULATING ICA

Single thread computing. It may take a while...


ica_analysis: done!
Press [enter] to continue



The output object name was not set by the user. Employing default name:  
my.preprocessed.list_ica
my.preprocessed.list_ica has been exported successfully to your global 
environment
```
And like PCA, the wizard will ask you if you want to save the results and plot them. 

```
Do you want to save ICA results in .xlsx?

1: Yes
2: No

Selection: 1
Saving...
EXPORTING ICA TABLES
A single core will be used. It may take a while...
 Generating and saving signal estimates table. Step 1/3
Generating and saving estimated unmixing matrix. Step 2/3
Generating and saving variance-accounted-for by each component. Step 3/3
Done!

Results saved in your working directory, C:/Users/crist/Documents, as 
210112_1315_ica_results.xlsx .
```
```
Are you ready to plot ICA results?

1: Yes
2: No

Selection: 1

Please select the results you want to plot
Scree, showing the variance explained by each component, and also the cumulative 
sum.
Score, represents samples according to their scores to selected components
Score_Ellipse, a Score plot with confidence ellipses by sample groups
Topscoring, top scoring variables in the selected component
Var, represents variables according to their scores to selected components

1: Scree
2: Score
3: Score_Ellipse
4: Topscoring
5: Var
6: Composite

Selection: 1
Do you want to export the current plot?

1: Yes
2: No

Selection: 1
Saving...

 
Plot saved in your working directory, C:/Users/crist/Documents, as 
210112_1315_ica_Scree_plot.pdf
```
![](https://github.com/Valledor/pRocessomics/blob/master/img/8.ica_Scree_plot_proteome.png)
![](8.ica_Scree_plot_proteome.png)
```
Do you want to try any other ICA plot type?

1: Yes
2: No

Selection: 1

Please select the results you want to plot
Scree, showing the variance explained by each component, and also the cumulative 
sum.
Score, represents samples according to their scores to selected components
Score_Ellipse, a Score plot with confidence ellipses by sample groups
Topscoring, top scoring variables in the selected component
Var, represents variables according to their scores to selected components

1: Scree
2: Score
3: Score_Ellipse
4: Topscoring
5: Var
6: Composite

Selection: 2
Now you will select which components will be plotted
Component to be plotted in X axis (type 1 for PC1, 2 for PC2, ...)
1
Component to be plotted in Y axis (type 1 for PC1, 2 for PC2, ...)
2
3D plot?

1: Yes
2: No

Selection: 2
Do you want to export the current plot?

1: Yes
2: No

Selection: 1
Saving...

 
Plot saved in your working directory, C:/Users/crist/Documents, as 
210112_1315_ica_Score_plot.pdf
```
![](https://github.com/Valledor/pRocessomics/blob/master/img/8.ica_Score_plot_proteome.png)
![](8.ica_Score_plot_proteome.png)

```
Do you want to try any other ICA plot type?

1: Yes
2: No

Selection: 1

Please select the results you want to plot
Scree, showing the variance explained by each component, and also the cumulative 
sum.
Score, represents samples according to their scores to selected components
Score_Ellipse, a Score plot with confidence ellipses by sample groups
Topscoring, top scoring variables in the selected component
Var, represents variables according to their scores to selected components

1: Scree
2: Score
3: Score_Ellipse
4: Topscoring
5: Var
6: Composite

Selection: 4
Do you want to use annotations with your plot?

1: Yes
2: No

Selection: 1
Which component number do you want to analyze?
1
How many of top scoring variables do you want to plot?
10
Which mode do you want to use?
the mode to compute abs for absolute value and posneg for positive and negative 
loading analyzed separately

1: abs
2: posneg

Selection: 1
Do you want to export the current plot?

1: Yes
2: No

Selection: 1
Saving...


Plot saved in your working directory, C:/Users/crist/Documents, as 
210112_1316_ica_Topscoring_plot.pdf
```
![](https://github.com/Valledor/pRocessomics/blob/master/img/8.ica_Topscoring_plot_proteome.png)
![](8.ica_Topscoring_plot_proteome.png)
```
Do you want to try any other ICA plot type?

1: Yes
2: No

Selection: 1

Please select the results you want to plot
Scree, showing the variance explained by each component, and also the 
cumulative sum.
Score, represents samples according to their scores to selected components
Score_Ellipse, a Score plot with confidence ellipses by sample groups
Topscoring, top scoring variables in the selected component
Var, represents variables according to their scores to selected components

1: Scree
2: Score
3: Score_Ellipse
4: Topscoring
5: Var
6: Composite

Selection: 5
Now you will select which components will be plotted
Component to be plotted in X axis (type 1 for PC1, 2 for PC2, ...)
1
Component to be plotted in Y axis (type 1 for PC1, 2 for PC2, ...)
2
Do you want to use annotations with your plot?

1: Yes
2: No

Selection: 2
Do you want to export the current plot?

1: Yes
2: No

Selection: 1
Saving...

 
Plot saved in your working directory, C:/Users/crist/Documents, as 
210112_1320_ica_Var_plot.pdf

```
![](https://github.com/Valledor/pRocessomics/blob/master/img/8.ica_Var_plot_proteome.png)
![](8.ica_Var_plot_proteome.png)
```
Do you want to try any other ICA plot type?

1: Yes
2: No

Selection: 1

Please select the results you want to plot
Scree, showing the variance explained by each component, and also the 
cumulative sum.
Score, represents samples according to their scores to selected components
Score_Ellipse, a Score plot with confidence ellipses by sample groups
Topscoring, top scoring variables in the selected component
Var, represents variables according to their scores to selected components

1: Scree
2: Score
3: Score_Ellipse
4: Topscoring
5: Var
6: Composite

Selection: 6
Do you want to export the current plot?

1: Yes
2: No

Selection: 1
Saving...

 
Plot saved in your working directory, C:/Users/crist/Documents, as 
210112_1322_ica_Composite_plot.pdf

Do you want to try any other ICA plot type?

1: Yes
2: No

Selection: 2

ICA_analysis_Wizard: Duty Accomplished.
Session log, 210112_1314_ICAWzrdLog.txt has been saved in your working 
directory: C:/Users/crist/Documents
```
![](https://github.com/Valledor/pRocessomics/blob/master/img/8.ica_Composite_plot_proteome.png)
![](8.ica_Composite_plot_proteome.png)

### da_analysis_wizard
```
da_analysis_wizard()
```
Below, we will show a typical session of this wizard. We will continue our example.
```
##############################################################################
#                     Welcome to pRocessomics DA Wizard                     #
##############################################################################

This wizard is aimed to guide you in properly perform a DA on your 
datasets, including model tuning and performance estimation. Please note that 
this module will only work if data has been already preprocessed with 
preprocess_wizard() or preprocess_omic_list() functions.Please read 
'https://github.com/Valledor/pRocessomics/wiki/Multivariate' before 
continuing.


If you have preprocessed the data by yourself please change the class of 
your datalist to 'POL' before proceeding. But do it at your own risk, no data 
structure and quality check will be performed. We strongly recommend using 
pRocessomics import, annotation, preprocess and transform functions.

Most of the function employed by this wizard is part of MixOmics package, 
please visit 'http://mixomics.org/' for more information and please do not 
forget citing the work of our colleagues.

***Currently pRocessomics only allows DA models of two components***

Press [enter] to continue...

We have detected the following datasets available. Please enter the number 
of the dataset do you want to choose to perform the DA analysis and press 
[enter].

If your dataset is not listed please exit pressing [esc]  and re-import your 
data.

1: my.preprocessed.list

Selection: 1

You have selected my.preprocessed.list dataset. This dataset has the 
following omic levels:

proteome, metabolome, geneexpression, physiology

We have detected the following levels in your data. Please enter the 
number(s) of the level(s) you want to process and press [enter].


1:   proteome
2:   metabolome
3:   geneexpression
4:   physiology

Enter one or more numbers separated by spaces, or an empty line to cancel
1: 2

Importing dataset settings from the global environment

Initialrow: 1 	Treatment1 column:  1 	Treatment2: NA 	Initialcolumn:  2

Selected Treatment: 1

Do you agree to employ these dataset settings?

1: Yes
2: No

Selection: 1

Do you want to add annotations to this analysis?

1: Yes
2: No

Selection: 1
We have detected the following annotation files available. Please enter the 
number of the annotation file do you want to use and press [enter].

1: my.data.annot

Selection: 1
```
Sometimes, the discriminant analysis can permorm a good model for your data. Therefore, you can apply a DA model in order to reduce the number of variables and improve the model with less error. 
```
DA model allows to define the number of variables to be kept after analysis. 
Depending on the number of retained variables the model will have different 
performances (see 
'https://github.com/Valledor/pRocessomics/wiki/Multivariate'). Do you want to 
autotune the model (yes) or employ all variables (no)?

1: Yes
2: No

Selection: 2
```
Then, you can see a plot that shows the classification error rate
```
Do you want to estimate the performance of the model after finishing the 
analysis?

1: Yes
2: No

Selection: 1

Out of  118 initial variables,  0 have been found to be empty and dropped from the analysis

CALCULATING DA

Single thread computing. It may take a while...


Finished!


Analyzing model performance
It may take a while...

da_analysis: done!
Press [enter] to continue

Output object name was not set by user. Employing default name:  
my.preprocessed.list_da
```
As the previous wizard, it will ask you if you want to save and plot the results.
```
Do you want to save DA results in .xlsx?

1: Yes
2: No

Selection: 2

Are your ready to plot DA results?

1: Yes
2: No

Selection: 1
```
```
Please select the results you want to plot
Distance, represents samples according to their scores to selected components
Distance_Ellipse, Distance plot with confidence ellipses according to sample 
groups
Var, represents variables according to their scores to selected components
Topscoring, top scoring variables in the selected component
Network, representation of the relationship between variables and selection 
vector
Composite, the combination of the most representative plots (Score, Var and 
Biplot)

1: Distance
2: Distance_Ellipse
3: Var
4: Topscoring
5: Network
6: Composite

Selection: 3
Do you want to use annotations with your plot?

1: Yes
2: No

Selection: 2
Do you want to export the current plot?

1: Yes
2: No

Selection: 1
Saving...

 
Plot saved in your working directory, C:/Users/crist/Documents, as 
210112_1251_da_Var_plot.pdf
```
![](https://github.com/Valledor/pRocessomics/blob/master/img/8.da_Var_plot_metabolome.png)
![](8.da_Var_plot_metabolome.png)
```
Do you want to try any other DA plot type?

1: Yes
2: No

Selection: 1

Please select the results you want to plot
Distance, represents samples according to their scores to selected components
Distance_Ellipse, Distance plot with confidence ellipses according to sample 
groups
Var, represents variables according to their scores to selected components
Topscoring, top scoring variables in the selected component
Network, representation of the relation between variables and selection 
vector
Composite, combination of the most representative plots (Score, Var and 
Biplot)

1: Distance
2: Distance_Ellipse
3: Var
4: Topscoring
5: Network
6: Composite

Selection: 4
Do you want to use annotations with your plot?

1: Yes
2: No

Selection: 2
Which component number do you want to analyze?
1
How many of top scoring variables do you want to plot?
15
Which mode do you want to use?
the mode to compute abs for absolute value and posneg for positive and 
negative loading analyzed separately

1: abs
2: posneg

Selection: 1
Do you want to export the current plot?

1: Yes
2: No

Selection: 1
Saving...

 
Plot saved in your working directory, C:/Users/crist/Documents, as 
210112_1252_da_Topscoring_plot.pdf
```
![](https://github.com/Valledor/pRocessomics/blob/master/img/8.da_Topscoring_plot_metabolome.png)
![](8.da_Topscoring_plot_metabolome.png)
```
Do you want to try any other DA plot type?

1: Yes
2: No

Selection: 1

Please select the results you want to plot
Distance, represents samples according to their scores to selected components
Distance_Ellipse, Distance plot with confidence ellipses according to sample 
groups
Var, represents variables according to their scores to selected components
Topscoring, top scoring variables in the selected component
Network, representation of the relationship between variables and selection 
vector
Composite, the combination of the most representative plots (Score, Var and 
Biplot)

1: Distance
2: Distance_Ellipse
3: Var
4: Topscoring
5: Network
6: Composite

Selection: 5
Do you want to use annotations with your plot?

1: Yes
2: No

Selection: 1
Please select the correlation value cutoff for plotting edges and thus 
selecting variable nodes.

Introduce a value [0:1] and press [enter]:0.75

Call:
 mixOmics::splsda(X = variablesforda, Y = as.factor(vtreatments), ncomp = 2, mode = "regression", keepX = keepX) 

 sPLS-DA (regression mode) with 2 sPLS-DA components. 
 You entered data X of dimensions: 15 118 
 You entered data Y with 5 classes. 

 Selection of [118] [118] variables on each of the sPLS-DA components on the X data set. 
 No Y variables can be selected. 

 Main numerical outputs: 
 -------------------- 
 loading vectors: see object$loadings 
 variates: see object$variates 
 variable names: see object$names 

 Functions to visualise samples: 
 -------------------- 
 plotIndiv, plotArrow, cim 

 Functions to visualise variables: 
 -------------------- 
 plotVar, plotLoadings, network, cim 

 Other functions: 
 -------------------- 
 selectVar, tune, perf, auc 
Do you want to export the current plot?

1: Yes
2: No

Selection: 1
Saving...

Exporting network plot. It may take a while

Exporting gml network for Cytoscape. It may take a while


Plot saved in your working directory, C:/Users/crist/Documents, as 
210112_1253_da_Network_plot.pdf
```
![](https://github.com/Valledor/pRocessomics/blob/master/img/8.da_network_metabolome.png)
![](8.da_network_metabolome.png)
```
Do you want to try any other DA plot type?

1: Yes
2: No

Selection: 1
Please select the results you want to plot
Distance, represents samples according to their scores to selected components
Distance_Ellipse, Distance plot with confidence ellipses according to sample 
groups
Var, represents variables according to their scores to selected components
Topscoring, top scoring variables in the selected component
Network, representation of the relation between variables and selection 
vector
Composite, combination of the most representative plots (Score, Var and 
Biplot)

1: Distance
2: Distance_Ellipse
3: Var
4: Topscoring
5: Network
6: Composite

Selection: 6
Do you want to use annotations with your plot?

1: Yes
2: No

Selection: 2
Do you want to export the current plot?

1: Yes
2: No

Selection: 1
Saving...

 
Plot saved in your working directory, C:/Users/crist/Documents, as 
210112_1254_da_Composite_plot.pdf
```
![](https://github.com/Valledor/pRocessomics/blob/master/img/8.da_Composite_plot_metabolome.png)
![](8.da_Composite_plot_metabolome.png)
```
Do you want to try any other DA plot type?

1: Yes
2: No

Selection: 2

DA_analysis_Wizard: Duty Accomplished.
Session log, 210112_1254_DAWzrdLog.txt has been saved in your working 
directory: C:/Users/crist/Documents
```
## Using the independent functions

### pca_analysis() and pca_plot()	
A function to perform a Principal Component Analysis on the given dataset or dataset levels
Details
This function performs a PCA of scaled and centered data.

Value
A "pcaanalysis" class list containing the main outputs of the PCA can be plotted by using the pRocessomics::pca_plot() function
```
pca <- pca_analysis(
    datalist = my.preprocessed.list,
    annotation = my.data.annot,
    initialrow = 1,
    initialcolumn = 3, 
    treatment1col = 1,
    treatment2col = 2,
    treatment = 3,
    omiclevel = NULL
)
  ```

Arguments:

* `datalist` List with different preprocessed omic levels. pRoDS class object.
* `annotation` optional. pRoAnnot class object created with `pRocessomics::importannotation` function containing the descriptions of the variables within the datasets.
* `initialrow` First row of numeric data within datasets.
* `initialcolumn` First column of numeric data within datasets.
* `treatment1col` Column number in which treatment 1 is indicated.
* `treatment2col` Column number in which treatment 2 is indicated (if applicable). If there is only one treatment indicate the same column as treatment1col.
* `treatment` numeric. Set 1 to split the dataset according to treatment1, 2 to split the dataset according to treatment 2, and 3 to split the dataset according to the combination of both treatments.
* `omiclevel` Vector containing the name/s of omics layers to be analyzed.
```
pca_plot(
    pca_list = pca,
    treatment = 4,
    compX = 1,
    compY = 2,
    compZ = NULL,
    plottype = "Var",
    useannot = TRUE,
    fontsizes = c(14,10,16,12), 
    fortopscoring = c(1,20,"abs"),
    confidence = 0.9
)
```
Arguments:
* `pca_list` pca object to plot, created with pRocessomics::pca_analysis() function
* `treatment` numeric value to determine the colors and symbols to be displayed in the plot, used in Score or Score_ellipse plot, Topscring plot and Biplot. Available options are:
  * `1` to show different colors according to treatment 1 (treatment1col).
  * `2` to show different colors according to treatment 2 (treatment2col).
  * `3` to show different colors according to the combination of both treatments.
  * `4` to show different colors according to treatment 1 and different symbols for treatment 2
* `compX` Component to be plotted in X axis in Score and Var plots, default 1.
* `compY` Component to be plotted in X axis in Score and Var plots, default 2
* `compZ` Component to be plotted in Z axis for 3D plots in Score and Var plots, default NULL
* `plottype` Available options:
    * `Scree` Explained variance plot.
    * `Score` Sample plot each dot represents a sample.
  * `Score_Ellipse` Score plot with confidence ellipses by treatment.
  * `Topscoring` Top scoring variables in the selected (PC) principal component.
  * `Biplot` PCA biplot showing samples and variables.
  * `Var` Variable plot, each dot represents a variable.
  * `Composite` Combination of the most representative plots (Score, Var, and Biplot).
  * `All` All aforementioned plots will be exported as .pdf files in your working directory.
* `useannot` logical. Indicating if annotations should be used or not, please note the previous PCA analysis should include annotations.
* `fontsizes` Vector containing the font sizes to use in the plots.
* `fortopscoring` Vector indicating the number of the component to be analyzed, the top n loadings to plot, and the mode to compute "abs" for absolute value and "posneg" for positive and negative loading analyzed separately.
* `confidence` numeric value between 0 and 1 for confidence ellipses in Score_Ellipse plot.

### ica_analysis() and ica_plot()
```
ica <- ica_analysis(
    datalist = my.preprocessed.list, 
    annotation = my.data.annot,
    initialrow = 1, 
    initialcolumn = 3,
    treatment1col = 1,
    treatment2col = 2,
    treatment = 3,
    ncomp = 3,
    omiclevel = "met"
)
```
Arguments:
* `datalist` List with different preprocessed omic levels. POL class object.
* `annotation` optional. pRoAnnot class object created with `pRocessomics::importannotation` function.
* `initialrow` First row of numeric data within datasets.
* `initialcolumn` First column of numeric data within datasets.
* `treatment1col` Column number in which treatment 1 is indicated.
* `treatment2col` Column number in which treatment 2 is indicated (if applicable). If there is only one treatment indicate the same column as treatment1col.
* `treatment` numeric. Set 1 to split the dataset. according to treatment1, 2 to split the dataset according to treatment 2 and 3 to split the dataset according to the combination of both treatments.
* `ncomp` Integer. The number of components of the model.
* `omiclevel` Vector containing the name/s of omics layers to be analyzed.
```
ica_plot(
    ica_list = ica,
    treatment = 4,
    compX = 1,
    compY = 2,
    compZ = NULL,
    plottype = "Topscoring",
    useannot = FALSE,
    fontsizes = c(14,10,16,12),
    fortopscoring = c(1,20,"abs"),
    confidence = 0.9
)
```
Arguments:
* `ica_list` ica object to plot, class "icaanalysis"
* `treatment` numeric value to determine the colors and symbols to be displayed in the plot, used in Score plot and Topscring plot. Available options are:
    * `1` to show different colors according to treatment 1 (treatment1col).
    * `2` to show different colors according to treatment 2 (treatment2col).
    * `3` to show different colors according to the combination of both treatments.
    * `4` to show different colors according to treatment 1 and different symbols for treatment 2.
* `compX` Component to be plotted in X axis in Score and Var plots, default 1.
* `compY` Component to be plotted in X axis in Score and Var plots, default 2.
* `compZ` Component to be plotted in Z axis for 3D plots in Score and Var plots, default NULL
* `plottype` Available options:
    * `Scree`. Explained variance plot.
    * `Score`. Sample plot each dot represents a sample.
    * `Score_Ellipse`. Score plot with confidence ellipses by treatment.
    * `Topscoring`. Top scoring variables in the selected (IC) independent component.
    * `Var`. In the variable plot, each dot represents a variable.
    * `Composite` Combination of the two most representative plots (Score and Var).
    * `All` All aforementioned plots will be exported as .pdf files in your working directory.
* `useannot` logical. Indicating if annotation should be used or not, please note the previous ICA analysis should include it.
* `fontsizes` Vector containing the font sizes to use in the plots.
* `fortopscoring` Vector indicating the number of the component to be analyzed, the top n loadings to plot and the mode to compute "abs" for absolute value and "posneg" for positive and negative loading analyzed separately.
* `confidence` Numeric value between 0 and 1 for confidence ellipses in Score_Ellipse plot

### da_analysis() and da_plot()

```
da <- da_analysis (
  datalist = my.preprocessed.list, 
  annotation = my.data.annot, 
  initialrow = 1, 
  initialcolumn = 3,
  treatment1col = 1,
  treatment2col = 2,
  treatment = 3, 
  omiclevel = "all",
  keepX = NULL,
  autotune = FALSE,
  performance = FALSE,
  folds = 3
)
```
Arguments: 
* `datalist` List with different preprocessed omic levels. POL class object.
* `annotation` optional, pRoAnnot class object created with pRocessomics::importannotation function containing the descriptions of the variables within the datasets.
* `initialrow` First row of numeric data within datasets.
* `initialcolumn` First column of numeric data within datasets.
* `treatment1col` Column number in which treatment 1 is indicated.
* `treatment2col`	Column number in which treatment 2 is indicated (if applicable). If there is only one treatment indicate the same column as treatment1col.
* `treatment` Numeric. Set 1 to split the dataset according to treatment1, 2 to split the dataset according to treatment 2 and 3 to split the dataset according to the combination of both treatments.
* `omiclevel` Vector containing the name/s of omics layers to be analyzed.
* `keepX` Number of variables to take into account for the analysis, if set to NULL all variables will be considered.
* `autotune` Logical, if set to TRUE several KeepX values will be tested and the better (less model error) will be employed.
* `performance` Logical, analysis of the generated model performance in order to determine the optimum number of components.
* `folds` Numeric, the folds in the Mfold cross-validation, maximum allowed 50.

```
da_plot(
  da_list = da, 
  treatment = 4,
  plottype = "Var",
  variablespace = "x",
  useannot = TRUE,
  fontsizes = c(14,10,16,12),
  cutoff = 0.8,
  fortopscoring = c(1,20,"abs"), 
  confidence = 0.9
)
```
Arguments:
* `da_list`	da analysis object, class "daanalysis"
* `treatment` numeric value to determine the colors and symbols to be displayed in the plot, used in Score plot and Topscring plot. Available optiones are:
    * `1` to show different colors according to treatment 1 (treatment1col).
    * `2` to show different colors according to treatment 2 (treatment2col).
    * `3` to show different colors according to the combination of both treatments.
    * `4` to show different colors according to treatment 1 and different symbols for treatment 2.
* `plottype` Available options:
    * `Distance` Sample plot each dot represents a sample.
    * `Distance_Ellipse` Distance plot with confidence ellipses by treatment.
    * `Topscoring` Most representative loadings according to Distance plot.
    * `Var` Variable plot, each dot represents a variable. select dataset and annotation.
    * `Composite` Combination of the two most. representative plots.
    * `Composite_Annotated` Same as composite but with annotations, recommended for exploratory analysis.
    * `Network` Network
    * `All` All aforementioned plots will be exported as .pdf files in your working directory.
* `variablespace` c("x","y","xy")
* `useannot` logical. Indicating if annotations should be used or not, please note the previous plsda analysis should include annotations.
* `fontsizes` Font sizes for plot elements.
* `cutoff` Cutoff value for network running.
* `fortopscoring` Vector indicating the number of the component to be analyzed, the top n loadings to plot, and the mode to compute "abs" for absolute value and "posneg" for positive and negative loading analyzed separately
* `confidence` Numeric value between 0 and 1 for confidence ellipses in Distance_Ellipse plot.



