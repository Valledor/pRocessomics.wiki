# First step
Download and install this package from the repository.

# Data import
The already attached dataset is a list class object and contains four omic layers: proteome, metabolome, gene expression and, physiology. This dataset comes from an adaptive study of *Pinus radiata* upon UV stress (**Pascual et al., 2016**). Please note all listed omic layers are named and follow the same main structure, the treatment column is always located at the same position, and also do the numeric data (columns & rows).

**Having an adequate data structure is required for working with pRocessomics**. If you overcome this obstacle, the use of this package will be very simple.

This package is meant to work with lists, even if you only want to process a single omic dataset you need your table to be in a list.
The different elements in the list should be named (proteins, metabolites, etc.) and have the same number of rows. Each row corresponds to a sample. Samples should have the same order within the different datasets to be analyzed (if you want to integrate the different datasets).

If you have troubles importing your data into process omits, [**please check this tutorial**](How-to-import-your-data).
For this case study, you only need to load a sample dataset. 

**Source code**
```
# load package and data
library("pRocessomics")
datalist <- pRocessomics::UVdataset
```
```
# load annotations
my.data.annot<- pRocessomics::UVdataset_ids
```

# Step 1 - Data pre-processing
Before exploring our data, few considerations may be taken into account: as omics datasets are often obtained from mass spectrometry techniques, such as proteome and metabolome, some values can be missed or may need a global abundance scaling. To overcome these issues, the first step in our analysis is to run `preprocess_omic_list` function. This function will perform missing data imputation, empty columns removal, and abundance balancing.

If you want to know more about Data pre-processing, [**please check this tutorial**](Pre-processing-your-data).

## Missing value imputation
There are three available options: using a RandomForest algorithm, k-nearest neighbor and do not impute missing values. This argument can be provided as a vector defining the desired operation for each omic layer in the dataset. In our case study, we will employ different methods to illustrate the capability of pRocessomics.

## Abundance balancing
pRocessomics has implemented three kinds of abundance scaling: sample (relative amount of each variable within samples, as percentage; gives really small values, not easy to interpret), treatment intensity (normalized by all samples within each treatment) and average intensity (percentage multiplied for the average total intensity of samples, this is proportional to the first approach, but numbers are bigger, in "real-world" ranges, and in consequence easier to interpret). When dealing with biological samples it is very important to make sure that numerical values can be compared across samples. We must control differences due to bad sample loading, miss-quantification of initial amounts, etc. 

## Pre-filtering and variable consistency
Omics data such as mass spectrometry acquired data usually contains variables or features that don´t fulfil consistency criterion (a variable is present in, at least all replicates of one treatment, or in a proportion of the total measurements). These variables can introduce noise, so in our experience we recommend filtering this values (it should be never below 20%). For this,`preprocess_omic_list

**Source code**
```
my.preprocessed.list <- preprocess_omic_list(
   datalist = datalist, 
   initialrow = 1,
   initialcolumn = 2,
   treatment1col = 1,
   treatment2col = NULL,
   treatment = 1, 
   imputation = c("KNN","RF","none","none"),
   abdbal = c("AvgIntensity","AvgIntensity","none","none"),
   imputhld = 0.34,
   k = 3,
   varsel = TRUE,
   varselthld = 0.20,
   parallel = TRUE
  )
```
**Expected output**
```
REMOVING EMPTY COLUMNS OF ALL DATASETS

Single processor core will be used. It may take a while...


Out of  1228 initial variables,  0 have been found to be empty and dropped from the analysis
Out of  118 initial variables,  0 have been found to be empty and dropped from the analysis
Out of  6 initial variables,  0 have been found to be empty and dropped from the analysis
Out of  5 initial variables,  0 have been found to be empty and dropped from the analysis

MISSING VALUE IMPUTATION

Multiple processor cores (7) will be used. It may take a while...

KNN imputation method will be used for proteome dataset

RF imputation method will be used for metabolome dataset

none imputation method will be used for genexpression dataset

none imputation method will be used for physiology dataset


Processing proteome dataset
Original data contained 5359 zeroes and 0 NAs in  669  and  0  variables, respectively. After processing 796 values present in  439 variables have been considered suitable for imputation according to the defined 0.34 threshold.
Missing values have been imputed according to KNN method.

Processing metabolome dataset
Original data contained 8 zeroes and 0 NAs in  5  and  0  variables, respectively. After processing 5 values present in  5 variables have been considered suitable for imputation according to the defined 0.34 threshold.
  missForest iteration 1 in progress...done!
  missForest iteration 2 in progress...done!
  missForest iteration 3 in progress...done!
  missForest iteration 4 in progress...done!
  missForest iteration 5 in progress...done!
Missing values have been imputed according to RF method.

Processing genexpression dataset
Original data contained 0 zeroes and 0 NAs in  0  and  0  variables, respectively. After processing no variable has been considered suitable for imputation according to the defined 0.34 threshold.

Processing physiology dataset
Original data contained 0 zeroes and 0 NAs in  0  and  0  variables, respectively. After processing no variable has been considered suitable for imputation according to the defined 0.34 threshold.


SELECTING VARIABLES BASED ON CONSISTENCY

Single processor core will be used. It may take a while...


Processing proteome dataset
Variable Selection based on consistency. Variable was present at least on 3  cases, or all replicates of a treatment
Initial Variables:  1228  Selected Variables:  1228  Removed Variables:  0
Processing metabolome dataset
Variable Selection based on consistency. Variable was present at least on 3  cases, or all replicates of a treatment
Initial Variables:  118  Selected Variables:  118  Removed Variables:  0
Processing genexpression dataset
Variable Selection based on consistency. Variable was present at least on 3  cases, or all replicates of a treatment
Initial Variables:  6  Selected Variables:  6  Removed Variables:  0
Processing physiology dataset
Variable Selection based on consistency. Variable was present at least on 3  cases, or all replicates of a treatment
Initial Variables:  5  Selected Variables:  5  Removed Variables:  0

ABUNDANCE BALANCING

Single processor core will be used. It may take a while...

AvgIntensity balancing will be used for proteome dataset

AvgIntensity balancing will be used for metabolome dataset

none balancing will be used for genexpression dataset

none balancing will be used for physiology dataset


Processing proteome dataset
Processing metabolome dataset
Processing genexpression dataset
Processing physiology dataset

 Job finished!
```
## Data transformation

Sometimes, it may be useful apply a mathematical transformation to the data, in order to get a normal distribution, to this end `transformdata` function can be used as follows:

**Source code**
```
my.transform.list <- transformdata(
  datalist = my.preprocessed.list,
  initialrow = 1,
  initialcolumn = 2,
  treatment1col = 1,
  treatment2col = 1,
  treatment = 1,
  transf = c("Log10","Log10","none","z")
)
```
**Expected output**
```
TRANSFORMATION OF DATASETS

Single processor core will be used. It may take a while...

Log10 transformation method will be used for proteome dataset
 Log10 transformation method will be used for metabolome dataset
 none transformation method will be used for genexpression dataset
 z transformation method will be used for physiology dataset

Processing proteome dataset
Processing metabolome dataset
Processing genexpression dataset
Processing physiology dataset
done!
```
# Step 2 - Univariate Analysis
## Check parametricity 
For applying univariate analysis, you must know our data (Are our data parametric (normally distributed and homoscedastic)?) This way, you will know which test  (ANOVA, Wilcox test, Kruskal Wallis, ...) you should apply. The wizard `univariate_wizard` guide us for properly analyze our datasets.  [Please check this tutorial](Univariate-analyses).

 ```
 # my.preprocessed.list_parametricity

Testing normality of proteome dataset.
Out of 6140 groups (treatment * variables), 5915 (96.34%) are normally distributed 
(Kolmogorov-Smirnov p>0.1).

Testing normality of metabolome dataset.
Out of 590 groups (treatment * variables), 318 (53.9%) are normally distributed 
(Kolmogorov-Smirnov p>0.1).

Testing normality of genexpression dataset.
Out of 30 groups (treatment * variables), 11 (36.67%) are normally distributed 
(Kolmogorov-Smirnov p>0.1).

Testing normality of physiology dataset.
Out of 25 groups (treatment * variables), 0 (0%) are normally distributed (Kolmogorov-Smirnov 
p>0.1).

Testing variances equality in proteome dataset.
Out of 1228 variables, 1156 (94.14%) have equal variances (Levene p > 0.05)

Testing variances equality in metabolome dataset.
Out of 118 variables, 118 (100%) have equal variances (Levene p > 0.05)

Testing variances equality in genexpression dataset.
Out of 6 variables, 6 (100%) have equal variances (Levene p > 0.05)

Testing variances equality in physiology dataset.
Out of 5 variables, 5 (100%) have equal variances (Levene p > 0.05)

Plot legend:
Parametricity plot depicts whether your data is (or not) normally distributed 
according to the different treatments and whether the variance of the data is homocedastic (light green) or heterocedastic (yellow).
Normality is illustrated taking into account each treatment of each variable. The color cases show how many treatments of each variable are normally distributed.
For considering a dataset is parametric each line (normality and homocedasticity) should be the greener the better!
 ``` 
![](https://github.com/Valledor/pRocessomics/blob/master/img/11.case1_my.preprocessed.list_parametricity_plot.png)
![](11.case1_my.preprocessed.list_parametricity_plot.png)

 ```
 # my.transform.list_parametricity
Testing normality of proteome dataset.
Out of 6140 groups (treatment * variables), 1727 (28.13%) are normally distributed 
(Kolmogorov-Smirnov p>0.1).

Testing normality of metabolome dataset.
Out of 590 groups (treatment * variables), 209 (35.42%) are normally distributed 
(Kolmogorov-Smirnov p>0.1).

Testing normality of genexpression dataset.
Out of 30 groups (treatment * variables), 11 (36.67%) are normally distributed 
(Kolmogorov-Smirnov p>0.1).

Testing normality of physiology dataset.
Out of 25 groups (treatment * variables), 0 (0%) are normally distributed (Kolmogorov-Smirnov 
p>0.1).

Testing variances equality in proteome dataset.
Out of 1228 variables, 1152 (93.81%) have equal variances (Levene p > 0.05)

Testing variances equality in metabolome dataset.
Out of 118 variables, 118 (100%) have equal variances (Levene p > 0.05)

Testing variances equality in genexpression dataset.
Out of 6 variables, 6 (100%) have equal variances (Levene p > 0.05)

Testing variances equality in physiology dataset.
Out of 5 variables, 5 (100%) have equal variances (Levene p > 0.05)

Plot legend:
Parametricity plot depicts whether your data is (or not) normally distributed 
according to the different treatments and whether the variance of the data is homoscedastic 
(light green) or heteroscedastic (yellow).
Normality is illustrated taking into account each treatment of each variable. The color cases 
show how many treatments of each variable are normally distributed.
For considering a dataset is parametric each line (normality and homoscedasticity) should be the 
greener the better!

 ``` 
![](https://github.com/Valledor/pRocessomics/blob/master/img/11.case1_my.transform.list_parametricity_plot.png)
![](11.case1_my.transform.list_parametricity_plot.png)

You can see, that our data don´t acquire a normal distribution with data transformation. It is because the imported data is transformed data, so we continue the analysis with `my.preprocessed.list`. 

## ANOVA
Now, we have imputed, balance and, transform our data, we can explore our data. Following a classic approach, we will perform an ANOVA test followed by Tukey HSD post hoc. We will employ irradiation time (column 1) as a variable to define the different treatments. q-values will be also estimated.

**Source code**
```
univariate.list <- univariate(
  datalist = my.preprocessed.list,
  initialrow = 1,
  initialcolumn = 2,
  treatment1col = 1,
  treatment2col = NULL,
  treatment = 1,
  parametric = TRUE,
  posthoc = TRUE,
  FDR = TRUE,
  round = 5
)
```
The output of this test will be a list, containing original values, the average per treatment, SD per treatment, p and q values. Results can be easily printed on screen or exported into Excel file, i.e. ANOVA p and q values, and also Tukey's for all pairs comparisons for the six first proteins in our dataset:
```
print(univariate.list$pvalue$proteome[1:6,1:6])

        X6093823 X205829383 X383167485 X356997196 X383149096 X1168580
p-value  0.01769    0.07947    0.00002    0.00003      0e+00  0.00000
q-value  0.02306    0.08922    0.00004    0.00006      0e+00  0.00000
2h-C     0.77030    0.67532    0.00624    0.36817      0e+00  0.36374
8h-C     0.99972    0.88499    0.99487    0.00295      5e-05  0.00131
2d-C     0.99048    0.93899    0.00004    0.99998      2e-05  1.00000
r-C      0.02115    0.47207    0.75828    0.00434      0e+00  0.00028
```
Table with mean ± SD values is also generated:
```
print(univariate.list$meansd$proteome[1:6,1:6])

            Mean.C  X.    SD.C Mean.2h X..1   SD.2h
X6093823   0.28668  ±  0.04116 0.35911   ±  0.09626
X205829383 0.45630  ±  0.06534 0.41237   ±  0.01717
X383167485 0.31072  ±  0.03779 0.14370   ±  0.00598
X356997196 0.94871  ±  0.04699 0.83869   ±  0.08564
X383149096 0.24694  ±  0.03536 0.00000   ±  0.00000
X1168580   0.87167  ±  0.01722 0.79243   ±  0.08841
```
And, a table with mean, SD, p-value, and q-value:
```
univariate.list$composite$proteome[1:4,]

            Mean.C  X.    SD.C Mean.2h X..1   SD.2h Mean.8h X..2   SD.8h Mean.2d X..3   SD.2d
X6093823   0.28668  ±  0.04116 0.35911   ±  0.09626 0.29785   ±  0.00953 0.31445   ±  0.04984
X205829383 0.45630  ±  0.06534 0.41237   ±  0.01717 0.42630   ±  0.01685 0.43167   ±  0.02402
X383167485 0.31072  ±  0.03779 0.14370   ±  0.00598 0.29712   ±  0.01175 0.00000   ±  0.00000
X356997196 0.94871  ±  0.04699 0.83869   ±  0.08564 0.65149   ±  0.01907 0.94347   ±  0.04043
            Mean.r X..4    SD.r p-value q-value    2h-C    8h-C    2d-C     r-C   8h-2h   2d-2h
X6093823   0.52589   ±  0.12440 0.01769 0.02306 0.77030 0.99972 0.99048 0.02115 0.85619 0.94751
X205829383 0.51226   ±  0.05145 0.07947 0.08922 0.67532 0.88499 0.93899 0.47207 0.99211 0.97378
X383167485 0.26813   ±  0.08970 0.00002 0.00004 0.00624 0.99487 0.00004 0.75828 0.01097 0.01654
X356997196 1.23029   ±  0.11473 0.00003 0.00006 0.36817 0.00295 0.99998 0.00434 0.05231 0.41123
              r-2h   2d-8h    r-8h    r-2d
X6093823   0.12720 0.99868 0.02791 0.04223
X205829383 0.07318 0.99981 0.13944 0.17730
X383167485 0.03792 0.00007 0.92216 0.00016
X356997196 0.00034 0.00335 0.00001 0.00381
```
If we want to see the our data statistical distribution, we can plot histograms:

**Source code**
```
histogram.plot <- univariate_plot(
  univarobject = univariate.list, 
  plottype = "histogram",
  annotatefile = NULL,
  savetofile = TRUE, 
  filename = NULL
)
```
![](https://github.com/Valledor/pRocessomics/blob/master/img/11.case1_histogram_plots.png)
![](11.case1_histogram_plots.png)

... or distribution plots: 

**Source code**
```
distribution.plot <- univariate_plot(
  univarobject = univariate.list, 
  plottype = "distribution",
  annotatefile = NULL,
  savetofile = TRUE, 
  filename = NULL
)
```
![](https://github.com/Valledor/pRocessomics/blob/master/img/11.case1_distribution_plots.png)
![](11.case1_distribution_plots.png)

Moreover, we can export previous tables directly to Excel file:

**Source code**
```
export_table(
  univariate.list,
  "univariate.xlsx"
)
```
...work in progress...
please check back soon!
