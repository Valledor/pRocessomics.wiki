## Introduction
With pRocessomics you will be able to perform parametric (t-test, ANOVA) and non-parametric (U-Mann-Whitney, Kruskal-Wallis) univariate tests calculating p-values and also FDR (q-values). Furthermore, in our `univariate_wizard()` you will find a handy tool for testing dataset parametricity using Kolmogorov and Levene tests. During the wizard, you will be able to export different plots and tables ready to publish (see below).

### Using the wizard
Using pRocessomics wizard for doing a Venn analysis over your dataset is as simple as typing:
```
univariate_wizard()
```
```
#########################################################################################################
#                          Welcome to pRocessomics Univariate Analysis Wizard                          #
#########################################################################################################

This wizard is aimed to guide you for properly analyze your datasets. Please note that this module 
will only work if you have preprocessed your data with preprocess_wizard() or preprocess_omic_list 
functions().Please read 'https://github.com/Valledor/pRocessomics/wiki/Univariate' before continuing.

If you have preprocessed the data by yourself please change the class of your datalist to 'POL' before 
proceeding. But do it at your own risk, no data structure and quality check will be performed. We 
strongly recommend using pRocessomics import, annotation, preprocess and transform functions.

Press [enter] to continue...


We have detected the following datasets available. Please enter the number of the dataset do you want 
to transform and press [enter].

If your dataset is not listed please exit pressing [esc] and re-import your data.

1: uvdataset_preprocessed

Selection: 1
You have selected uvdataset_preprocessed dataset. This dataset has the following omic levels:

proteome metabolome geneexpression physiology
Importing dataset settings from global environment

Initialrow: 1 	Treatment1 column:  1 	Treatment2: NA 	Initialcolumn:  2

Selected Treatment: 1

Do you agree employing these dataset settings?

1: Yes
2: No

Selection: 1
```
This wizard only requires a processed omics list object, POL. Don't worry this object is created after finishing preprocessing wizard. Then you only need to carefully read screen messages and follow instructions until finishing. At the end, you will be able to export plots and tables. This wizard has several functions:

### Parametricity test and data transformation
After selecting the dataset you want to process, you will be asked for testing data parametricity. We strongly recommend you perform this step to start knowing your data.

To to this, your data will be split by treatments and normality will be tested considering the different biological replicates (Kolmogorov-Smirnov). Then the variances of the different treatments are compared (Levene). The log will inform you the percentage of variables fulfilling parametricity criteria. This log is automatically saved in your working directory, but at the end of the process a graph will visually summarize these results.


```
Do you want to test is your data is parametric (normal-distributed and homocedastic) before starting?
Knowing your data before performing univariate analyses is relevant for deciding the best statistical test
to apply.
1: Yes
2: No


Testing normality of proteome dataset.
Out of 6140 groups (treatment * variables), 5918 (96.38%) are normally distributed (Kolmogorov-Smirnov
p>0.1).

(...)

Testing variances equality in proteome dataset.
Out of 1228 variables, 1150 (93.65%) have equal variances (Levene p > 0.05)


Plot legend:
Parametricity plot depicts whether your data is (or not) normally distributed according to
the different treatments and whether the variance of the data is homocedastic (light green) or
heterocedastic (yellow).
Normality is illustrated taking into account each treatment of each variable. The color cases show how
many treatments of each variable are normally distributed.
For considering a dataset is parametric each line (normality and homocedasticity) should be the greener
the better!

Do you want to save this plot and associated tables?
1: Yes
2: No

If you are interested in using parametric tests but your data does not fulfill
normality and/or homocedascity assumptions, you can try again with data
transformation.

Data transformation is a common step in omics workflow, in pRocessomics there
are several data transformation methods implemented.

Do you want to try any data transformation?
1: Yes
2: No
```
Blabla bla del plot de parametricidad:
![](https://github.com/Valledor/pRocessomics/blob/master/img/parametricityplot.png)
![](parametricityplot.png)

In the case you want to transform data, you will be asked for selecting wich tranformation you want to apply. Since in this step you probably a omic-level specific transformation, you must select what you want to do with each dataset.

```
Your omic list contains 4 datasets: proteome metabolome genexpression
physiology

Please select one transformation method for each dataset. It is expected that
you type 4 numbers separated by spaces i.e. "1 2 3 4". Follow the order of the
datasets shown above. If you don't want to transform a particular dataset use 9
(none).
1:   z
2:   z-centered
3:   Log10
4:   Log10plus1
5:   box-cox-lambda
6:   sqrt
7:   cubic
8:   arcsine
9:   none

Enter one or more numbers separated by spaces, or an empty line to cancel
9 3 6 6
```
This dumb example shows how not transform proteome, log10 transform metabolome, and square root transform genexpression and physiology datasets.
After data transformation you can re-check parametricity in order to keep transformations or try new ones. If you are happy with your data, just tell the wizard you don't want to try new transformations, and data processing will continue with the last transformation(s) you tried.

### Statistical tests
Then you need to choose which test you want to use, if your dataset only has two treatments you can only choose between t-test (parametric) and u-Mann-Whitney (non-parametric). If you have more than two treatments one-way and two way ANOVA (parametric) and Kruskal-Wallis (non-parametric) are available. To avoid artifacts related to mass spectrometry, if your experiment has more than 5 biological replicates we recommend you using non-parametric tests `cita`.
Also you can choose to perform posthoc analyses (if there are significant differences between groups, then these groups are compared two-by-two) and also calculate FDR. If you include annotations, final table will include variable names.

```
You are comparing more than two treatments. Two univariate tests are available: ANOVA
(parametric) and Kruskal-Wallis (non-parametric).

Please select the test you want to apply
1: Parametric
2: Non-parametric
1
Do you want to perform a posthoc analysis (Tukey's HSD or Duncan) to compare treatments by
pairs?
1: Yes
2: No
1
Do you want to calculate FDR (BH)?
1: Yes
2: No
1
Do you want to add the variable "description" from your annotation file to the resulting
tables?
1: Yes
2: No
1

Starting Univariate Analysis
Out of  1228 initial variables,  0 have been found to be empty and dropped from the analysis
Out of  118 initial variables,  0 have been found to be empty and dropped from the analysis
Out of  6 initial variables,  0 have been found to be empty and dropped from the analysis
Out of  5 initial variables,  0 have been found to be empty and dropped from the analysis
Press [enter] to continue/display next plot

UVdataset_univariate has been saved in global environment.

Do you want to save univariate analysis tables and associated plots in XLS/PDF?
1: Yes
2: No

Saving...
```
During the analysis, plots showing p-values distribution are given to the user.

grafico pvalores

Typical output table of univariate_wizard():

|Variable|Description|Mean Control||SD Control|Mean 2h||SD 2h|...|p-value|q-value|Cvs2h|Cvs5h|2hv5h|
|-----|-----|-----|----|----|-|------|----|---|---|-|-|-|-|
|X107599327|TRYPTOPHAN SYNTHASE ALPHA CHAIN|0|±|0|0.0560|±|0.0035|...|0.0012|0.0036|0.0070|0.6174|0.0343|
|X108773418|ARABIDOPSIS RAB GTPASE HOMOLOG E1B|0.0431|±|0.0083|0.0312|±|0.0072|...|0.3267|0.3299|0.4327|0.2113|0.1832|
|...|...|...|±|...|...|±|...|...|...|...|...|...|...|
