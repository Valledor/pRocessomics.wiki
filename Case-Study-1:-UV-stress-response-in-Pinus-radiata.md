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

## Venn
With this package, we can easily draw Venn diagrams. In our example, we will compare 5 experimental treatments at the protein level. This function is prepared to draw plots when data have more than one treatment. As in other plots, Venn analysis is a two-step process. First, we generate a Venn object.

**Source code**
```
# Generation of Venn object

uv_venn_proteins <- Venn_analysis(
  datalist = my.preprocessed.list,
  initialrow = 1,
  initialcolumn = 2,
  treatment1col = 1,
  treatment2col = NA,
  treatment = 1,
  omiclevel = "proteome",
  threshold = 3
)
```
... then, we plot it ... 

**Source code**
```
# Plot Venn object

venn_plot.proteome <- Venn_plot(
  datalist = uv_venn_proteins,
  Euler.dist = TRUE, 
  alpha = 0.5, 
  num.cex = 3,
  font.cex = 3
)
```
... and, we export the plot and the table.

**Source code**
```
# Plot 

export_plot(
  plot_object = venn_plot.proteome,
  filename= "venn_plot.proteome.pdf",
  width=NULL,
  height=NULL,
  cutoff=NULL
)
```
**Source code**
```
# Results table with variable groups

export_table(
  result_list = uv_venn_proteins,
  filename = "uv_venn_proteins.xlsx"
)
```
This is the plot that we created:

![](https://github.com/Valledor/pRocessomics/blob/master/img/11.case1_venn_plot.proteome.png)
![](11.case1_venn_plot.proteome.png)

See the output table of `Venn_analysis()`:

|Groups|Frecuency|Variables|
|-----|-----|-----|
|2d|3| X355498298; X257783296; X226456407
|2d_r|12| X116785835; X148910751; X148905922; X148906219; X149774708; X302142202; X222631550; X300154990; X408902955; X241939155; X116784487; X297736681
|-----|-----|-----|

With this table, we can know the unique and common variables (proteins) in the different treatments.

## Mapman clustering
If mapman annotations are available, we can take advantage and get descriptive statistics and classifications considering functional groups. First of all, we need to define a mapman group. Multiple parameters can be established here in order to group variables, treatments... please, have a deeper look onto documentation.

**Source code**
```
uvmapman <- mapman_group(
  datalist = my.preprocessed.list,
  annotation = my.data.annot,
  initialrow = 1,
  initialcolumn = 2,
  treatment1col = 1,
  treatment2col = NULL,
  group = TRUE,
  omiclevel = "proteome",
  threshold = 1,
  stats = FALSE, 
  scalevalues = FALSE
)
```
**Expected output**
```
GROUPING VARIABLES ACCORDING TO MAPMAN

Single thread computing. It may take a while...


Out of  1228 initial variables,  0 have been found to be empty and dropped from the analysis
mapman_group: done!
```
Then, we can see the variable means in each treatment and functional categories. Moreover, we can see  `uvmapman$sd`, `uvmapman$number_bin_elements`, `uvmapman$pvalues`,and  `uvmapman$treatments`.

**Source code**
```
uvmapman$mean
```
**Expected output**

```
                                                           C         2h          8h         2d           r
glycolysis                                        1.78046304  1.7693593  1.32746625  1.5365965  2.12026265
PS                                               39.87065276 34.2616090 31.88831477 38.3266502 43.07848012
gluconeogenesis / glyoxylate cycle                1.29279225  1.3215765  1.61827332  1.4113712  1.49630109
minor CHO metabolism                              0.40309753  0.3342143  0.32316548  0.4589229  0.69546455
```
Once groups are defined, we can plot data in different ways. We can get an overview of how different functional categories change with the different treatments:

**Source code**
```
mapman_plot.bar <- mapman_plot(
  MMOlist = uvmapman,
  plottype = "bar",
  ploterror = TRUE,
  logscale = FALSE,
  hmparameters = c("manhattan","manhattan","ward.D",TRUE,"row"),
  normbyelements = FALSE,
  fontsizes = c(14,10,16,12)
)
```
![](https://github.com/Valledor/pRocessomics/blob/master/img/11.case1_mapman_plot.bar.png)
![](11.case1_mapman_plot.bar.png)

Since we employ Plot.ly, you can make zoom or select treatments in order to explore your data. Below you can see a detail of the plot above, but filtering out control (C) and recovered (r) treatments.

![](https://github.com/Valledor/pRocessomics/blob/master/img/11.case1_mapman_plot.bar_zoom.png)
![](11.case1_mapman_plot.bar_zoom.png)

Heatmaps can also be a plot with ease.
```
  mapman_plot.heatmap <- mapman_plot(
    MMOlist = uvmapman,
    plottype = "heatmap",
    ploterror = TRUE,
    logscale = TRUE,
    hmparameters = c("manhattan","manhattan","ward.D",TRUE,"row"),
    normbyelements = FALSE,
    fontsizes = c(14,10,16,12)
  )
```
![](https://github.com/Valledor/pRocessomics/blob/master/img/11.case1_mapman_plot.heatmap.png)
![](11.case1_mapman_plot.heatmap.png)

# Step 3 - Multivariate Analysis
## Principal Component Analysis (PCA)
To further explore the dataset, several analyses can be performed, as Principal Component Analysis (PCA) for complexity reduction: Please note omiclevel = c ("proteome", "metabolome", "genexpression", "physiology") is a vector that means all datasets will be concatenated to be the input of a single analysis. 

```
PCA.data <- pca_analysis(
  datalist = my.preprocessed.list,
  annotation = NULL,
  initialrow = 1,
  initialcolumn = 2,
  treatment1col = 1, 
  treatment2col = NULL,
  treatment = 1,
  omiclevel = c ("proteome", "metabolome", "genexpression", "physiology") 
)
```

Eigenvalues and cumulative explained variance can be extracted from `PCA.data` as follows:

**Source code**
```
Eigenvalues <- PCA.data$pca$sdev^2

Eigenvalues

 [1] 4.562250e+02 2.431362e+02 2.161530e+02 1.810154e+02 7.079485e+01 3.806293e+01
 [7] 3.182494e+01 2.500919e+01 2.239129e+01 1.971764e+01 1.879724e+01 1.709503e+01
[13] 1.515910e+01 1.618203e+00 1.421158e-28
```
**Source code**
```
explainedvariance <- round((PCA.data$pca$sdev^2)*100/sum(PCA.data$pca$sdev^2),2)

explainedvariance
 [1] 33.62 17.92 15.93 13.34  5.22  2.80  2.35  1.84  1.65  1.45  1.39  1.26  1.12
[14]  0.12  0.00

cumulative_exp_var <- cumsum(explainedvariance)

cumulative_exp_var
 [1]  33.62  51.54  67.47  80.81  86.03  88.83  91.18  93.02  94.67  96.12  97.51
[12]  98.77  99.89 100.01 100.01
```
PCA loadings can be accessed as:
```
PCA.data$pca$rotation
```
In order to plot the sample distribution in the selected components (in this case X axis Component, Component 1; Y axis Component, Component 2) we use the function `pca_plot`:

**Source code**
```
pca_plot.score <- pca_plot(
  pca_list = PCA.data,
  treatment = 1,
  compX = 1,
  compY = 2,
  compZ = NULL,
  plottype = "Score",
  useannot = FALSE,
  fontsizes = c(14,10,16,12), 
  fortopscoring = c(1,20,"abs"),
  confidence = 0.9
)
```

**Expected output**
```
Out of  1228 initial variables,  0 have been found to be empty and dropped from the analysis

CALCULATING PCA

Single thread computing. It may take a while...


pca_analysis: done!
```
**Source code**
```
# Export plot

export_plot(
  plot_object = pca_plot.score, 
  filename = "pca_plot.score.pdf", 
  width = NULL,
  height = NULL,
  cutoff = NULL
)
```
![](https://github.com/Valledor/pRocessomics/blob/master/img/11.case1_pca_plot.score.png)
![](11.case1_pca_plot.score.png)


From PCA sample plot, we can observe the separation among the different UV exposition times. 

We can obtain different kinds of plots. As example, if we want to see the explained variance percentage of each component, we can use the `plottype = "Scree"`

**Source code**
```
pca_plot.scree <- pca_plot(
  pca_list = PCA.data,
  treatment = 1,
  compX = 1,
  compY = 2,
  compZ = NULL,
  plottype = "Scree",
  useannot = FALSE,
  fontsizes = c(14,10,16,12), 
  fortopscoring = c(1,20,"abs"),
  confidence = 0.9
)
```
**Source code**
```
# Export plot

export_plot(
  plot_object = pca_plot.scree, 
  filename = "pca_plot.scree.pdf", 
  width = NULL,
  height = NULL,
  cutoff = NULL
)
```
![](https://github.com/Valledor/pRocessomics/blob/master/img/11.case1_pca_plot.scree.png)
![](11.case1_pca_plot.scree.png)


Moreover, an interesting plot is the top-scoring of a selected component. This plot allows us to see the top-scoring variable (loading). For that, we use the argument `plottype = "Topscoring"`.

**Source code**

First, the 20 top score variable in component 1 (left):
```
pca_plot.topscoring.1 <- pca_plot(
  pca_list = PCA.data,
  treatment = 1,
  compX = 1,
  compY = 2,
  compZ = NULL,
  plottype = "Topscoring",
  useannot = TRUE,
  fontsizes = c(14,10,16,12), 
  fortopscoring = c(1,20,"abs"),
  confidence = 0.9
)
```
**Source code**

```
# Export the plot

export_plot(
  plot_object = pca_plot.topscoring.1, 
  filename = "pca_plot.topscoring.1.pdf", 
  width = NULL,
  height = NULL,
  cutoff = NULL
)
```
Second, the 20 top score variable in component 2 (right)

**Source code**
```
pca_plot.topscoring.2 <- pca_plot(
  pca_list = PCA.data,
  treatment = 1,
  compX = 1,
  compY = 2,
  compZ = NULL,
  plottype = "Topscoring",
  useannot = my.data.annot,
  fontsizes = c(14,10,16,12), 
  fortopscoring = c(2,20,"abs"),
  confidence = 0.9
)
```
**Source code**
```
# Export the plot

export_plot(
  plot_object = pca_plot.topscoring.2, 
  filename = "pca_plot.topscoring.2.pdf", 
  width = NULL,
  height = NULL,
  cutoff = NULL
)
```
![](https://github.com/Valledor/pRocessomics/blob/master/img/11.case1_pca_plot.topscoring1&2.png)
![](11.case1_pca_plot.topscoring1&2.png)




...work in progress...
please check back soon!
