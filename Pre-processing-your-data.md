## Introduction
Data preprocessing is a crucial step before starting your statistical analyses. We have prepared three different wizards that will guide you during this process.

* **preprocessing_wizard()** will guide you during [missing value imputation](##-Missing-values-and-data-imputation) (k-nearest neighbors or Random Forests), [prefiltering of your data](##-Pre-filtering-of-data,-variable-consistency) using consistency criterion, and [abundance balancing](##-Abundance-balancing) considering sample-, average-, or treatment- centric approaches.

* **transformation_wizard()** will perform direct [transformation](##-Data-transformation) of your datasets (z, cubic root, arcsin, lambda, ...). You can transform each omic level independently, and try different transformations.

* **featureselection_wizard()** gives you the opportunity of [filtering](##-Feature-Selection) variables based on their variability. Sometimes you will need more stable variables, sometimes you will want to remove them. This filtering can be performed base on Inter Quartile Range (IQR), statistical value (p or q values), or coefficient of variation (CV).

In the following lines you will find some explanations for understanding the why and how, and just below some flavor of the [use of the wizards](##-Using-the-wizards). We recommend you following the case studies after this read.

## Missing values and data imputation
### Missing values
Missing data are a problem inherent and common in data collection. Due to NAs are Not Available values, they are not numeric, so once we start with algebraic operations NAs can be propagated all along with your dataset, masking your results. The origin of the missing values responds to technical artifacts, strongly dependant on the methods you have employed. It is normal you find these values, particularly in proteomics (2-DE and LC-MS based) and metabolomics (CG/LC-MS based). 

There are lots of papers explaining the origin of these values (that we recommend you to read). Since we cannot completely avoid them, we must define a strategy for living with them. So, a number of strategies have been devised for dealing with missing data.

The simplest means is discarding the variables for which values are missing. This is inefficient and potentially leads to biased observations and information waste. Otherwise, we can consider that NAs should be replaced by 0s since if we can not quantify them is because they are below the detection limit. However, sometimes this approach is not correct. Imagine that you get a missing value of one protein in one sample, but the remaining samples of the same treatment have significant amounts of this protein. In this case, replacing this NA by 0 would be worse than replacing it by the average of this protein in the other samples, and this worse than performing imputation.

### Missing value imputation
Imputation is a mathematical approach to systematically assign figures to missing values. There are several methods for performing imputation, but all of them try to look for variables that behave similarly to those who have missing values and employ their behaviors to provide an accurate estimation of the missing value.
Not all missing values will be imputed, if there are not enough significant figures values should not be imputed. As a thumb rule, you should not impute more than 20% of the values. That means that for treatments with n=5 you should have 4 significant values in order to impute one missing. However, if your n is smaller you can impute one value (in practice this is better than replacing it by 0). It is important to notice that n is referred to the number of experimental replicates per treatment, and not the total of samples of your study. In the case that you have a multi-level experimental design, pRocessomics will ask you which factors do you want to employ to split your data.

Within pRocessomics you can apply either **k-Nearest Neighbor** (KNN) or **Random Forests** (RF) algorithms:
* **KNN**. In this method, k neighbors are chosen based on some distance measure and their average is used as an imputation estimation. Once the first variable is imputed, distances are re-calculated until all variables are imputed. `- CITA`:question:
* **RF**. This approach is a machine learning technique that uses bootstrap aggregation of multiple regression trees. These trees are combined to produce accurate predictions.  `reescribirmejor-CITA`:question:

## Pre-filtering of data, variable consistency
It is clear that a variable which has significant figures in all replicates of an experiment should be considered in further analyses. But, what happens with a variable with 4 significant values out of 50 samples? Is this a variable to be considered? Can this variable introduce noise?
With pre-filtering you can establish a consistency criterion. Consistency means that a variable is present in, at least all replicates of one treatment, or in a proportion of the total measurements. This proportion should be defined by the researcher, but in our experience it should be never below 20%.

## Abundance balancing
Abundance balancing tries to compensate the error associated to processing different amounts of sample. For instance it is impossible to inject every time the same exact mass of digested proteins in your Orbitrap. Imagine intensities of three proteins coming from two samples: S1Prot1 100, S1Prot2 150 S1Prot3 50;S2Prot1 200, S2Prot2 300 S2Prot3 100. If you directly compare abundances  you can say that proteins in sample 2 are overaccumulated, compared to sample 1. But if you consider total intensities in each sample (300 for Sample 1 and 600 for Sample 2), and divide proteins abundances within each sample by the total intensity you get 0.33, 0.5, 0.17 for proteins 1,2,3 respectively in both datasets. So the relative abundance of the proteins is the same.
This is called Sample-centric (sample) balancing approach and, at it was demonstrated, is quite useful for comparing datasets. However expressing abundances as per unit gives very small values that are difficult to interpret. To overcome this limitation and provide more realistic values, sample-centric values can be multiplied by the average of the total intensities considering all samples (Avg Intensity) or the intensities considering samples within the different treatments (TreatAvgIntensity) balancing.
Usually you will use Sample or AvgIntensity, but in pRocessomics you can also perform TreatAvgIntensity or do nothing and keep your data as it is.

## Data transformation
The high dynamic range in transcriptome, proteome, or metabolome, together with some artifacts related to data acquisition (i.e. strong dependency between mean and standard deviation) make necessary the transformation of data. ```cita```:question:

Within pRocessomics you can perform: 

  + `z` Data scaling. z-transformation (z = (x – μ) / σ)
  + `z-centered` Data centering and scaling.
  + `Log10` Logarithmic transformation. Please note negative values will yield a NaN.
  + `Log10plus1` Log(data+1)). Please note negative values will yield a NaN.
  + `box-cox-lambda` Box cox lambda transformation.
  + `sqrt` Square root. Please note negative values are not allowed.
  + `cubic` Cubic root.
  + `arcsine` Arcsine. Please note maximum absolute value is 100.
*What happened when the data transformation yield is NaN?* The next data analysis steps such as univariate analysis **will give you an error**.

## Feature Selection
Sometimes you will need to reduce the noise in your system, removing those variables with very low variabilities (less dispersion). Or those values which are near detection limit and exhibit an unjustified dispersion. We included several methods in our package:
* IQR, inter quartile range, is the difference between 75th and 25th percentiles. Higher IQRs indicate higher dispersion.
* Statistical approach, *p* or *q-values*, obtained from parametric or non parametric tests. Less disperse variables will have higher values.
* Coefficient of variation (CV), σ*100/μ, measures the relative variability of the datasets on a ratio scale.

pRocessomics is very flexible, after setting a threshold you can keep those variables above or below the the established threshold.

## Using the wizards
If you have imported your data with our wizard, you should have your list containing the omic level(s) of your dataset. The class of this object is `pRoDS` (pRocessomicsDataSet). 

Pre-processing wizard will recognize all objects with class `pRoDS` automatically, and ask you for selecting one of these objects for further processing. If you have imported your dataset manually, please give this class to your dataset (`class(yourdataset) <- "pRoDS")`, you should answer some questions about your data structure before starting.

Now, it is time to start preprocessing wizard (`preprocess_wizard`). You can use this function as it is or provide one argument, the name of the output object.
### preprocess_wizard()
Below we will show a typical session of this wizard. We will continue processing the data imported in our previous tutorial [How to import your data](https://github.com/Valledor/pRocessomics/wiki/How-to-import-your-data). In the first stage of the wizard you should decide either you want to perform imputation, pre-filtering, etc. and the different thresholds you want to apply. In some cases the wizard will suggest you some thresholds:
```
preprocess_wizard()

###########################################################################################
#                    Welcome to pRocessomics Data Preprocessing Wizard                    #
###########################################################################################

This wizard is aimed to guide you for properly preprocess your datasets. Please note
that this module will only work if you have imported your data using importfromexcel().
Please read 'https://github.com/Valledor/pRocessomics/wiki/Pre-processing-your-data'
before continuing.


If you have imported the data by yourself please change the class of your datalist to
'pRoDS' before proceeding. Since no data structure and quality check will be performed. We
strongly recommend using importfromexcel().


Press [enter] to continue...


We have detected the following datasets available. Please enter the number of the dataset
do you want to process and press [enter]. If your dataset is not listed please exit
pressing [esc] and re-import your data.

1: mydataset

Selection: 1
You have selected mydataset dataset. This dataset has the following omic levels:

proteome metabolome geneexpression physiology
```
If the settings file of your dataset is not available in R global environment, you will be asked to answer some questions, in a similar way to `importfromexcel()`.
```
We have detected information about previous import.

Initialrow:  1
Initialcolumn:  2
Treatment1:  1
Treatment2: NA

Press [enter] to continue...

```
The first question you should answer is if you want to perform data imputation or not. If you are not familiar with data imputation please have a look at our [webpage with statistical concepts](/Biostatistical-concepts-for-dummies):question:. As a thumb rule, we recommend performing data imputation for all omic levels, since these methodologies are prone to produce missing values. In general, we cannot recommend imputing values in qPCR, physiological, and biochemical data without a good understanding of how these missing values were generated.

As a general rule, you should never impute a value if more than 20% (0.2 threshold) of the variable values are missing in its corresponding treatment. However, if you have three or four replicates, results are more reliable with imputation than w/o imputation, so this threshold can be increased up to 0.34.
```
Now we are ready to start processing the dataset. The first decision to be taken is how
you will deal with missing values (NAs). NAs indicate that this variable is not present in
your dataset or they are artifacts that need to be corrected? You can either change NAs to
0 (assuming that they are below the detection limit, so 0 is OK) or perform imputation (a
mathematical approach to assing proper figures to NAs). Please check
'https://github.com/Valledor/pRocessomics/wiki/Pre-processing-your-data' if you feel you
need to know more about missing value imputation before continuing.

Do you want to perform missing value imputation (Yes) or transform all your missing
values into 0s? (No)

1: Yes
2: No

Selection: 1

Data will be split considering the treatments before imputation. Then you must choose the
imputation threshold (maximum percentage of values to be imputed within each treatment).
Imputation threshold below 20% (<= 0.2) is recommended, however, if you have 3 to 5
replicates per treatment level you can set it to 0.34 (to impute a maximum of one value). Check
'https://github.com/Valledor/pRocessomics/wiki' for more info.

Not imputed values will be converted to 0s.

Data will be split according to treatment1 (unique treatment). This treatment has these
levels:
C 2h 8h 2d r

The average number of cases per treatment level is 3, in consequence, we recommend the
imputation of a maximum of 1 value(s) which corresponds to a 0.34 threshold.

Press [enter] to accept the suggested threshold, or introduce a value [0:1] and press [enter]:
```
Now, you need to choose which algorithm you want to use for imputation. In pRocessomics we have implemented RF and KNN, RF is slightly superior to KNN but both give good results, please have a look at our webpage with statistical concepts.
```
Now you need to define which imputation method do you want to use. pRocessomics provides
K-Nearest-Neighbor (KNN) and Random Forests (RF). We recommend using RF, but in doubt
please check 'https://github.com/Valledor/pRocessomics/wiki' for more information.

Introduce the number of the method of your choice and press [enter]:

1: RF
2: KNN

Selection: 1
```
Once the missing values were imputed, we recommended applying a consistency pre-filter of the variables. This way, not consistent variables will discard. Thus, deleting the "noise" that could introduce these variables.
```
Do you want to apply a consistency pre-filter to your data? This will discard those
variables that are not present in a sufficient number of samples and can introduce noise in
later analyses. If you prefer to keep your dataset as it is select No.

1: Yes
2: No

Selection: 1
```
Now you need to choose which algorithm you want to use for imputation. In pRocessomics we have implemented RF and KNN, RF is slightly superior to KNN but both give good results, please have a look at our [webpage with statistical concepts](/Biostatistical-concepts-for-dummies). 
```
Now you have to establish the consistency threshold. This is the minimum proportion of
significant values to satisfy consistency (e.g. threshold = 0.2 will drop out variables
present in less than 20% of the cases). Note that qualitative variables (those present in
all the replicates of a treatment) will NOT be discarded independently of the applied
threshold.
Introduce the threshold, a number between 0-1, and press [enter]: 0.2
```
Moreover, it is important to normalize the abundances of your variables, in order to correct some biases related to unequal loading of the sample. Sample centric (sample) and Average Intensity (AvgIntensity) are the most frequent approaches to balance abundances.
```
Finally, it is time to decide if you want to balance your data. You can perform
no-balancing (none), sample-centric (Sample), sample-average (AvgIntensity), or
treatment-average intensity (TreatAvgIntensity) balancing. Usually, you will use Sample
(each variable value is represented as parts per unit considering total sample abundance)
or AvgIntensity (Sample-centric multiplied by samples average intensity. Gives more
realistic values). Please check
'https://github.com/Valledor/pRocessomics/wiki/Pre-processing-your-data' for further
information.
Please select which balancing method you want to apply

1: none
2: Sample
3: AvgIntensity
4: TreatAvgIntensity

Selection: 3
```
After establishing all the settings, you must decide which omic levels you want to process with these settings. As we said above, imputation and abundance balancing is generally applied only to omic datasets. **You can preprocess n levels of your dataset with some settings and later repeat the process with different settings and omic levels**. Non-selected datasets will be provided unmodified in the output object, so you can always reprocess them.

Probably you don't want to pre-process all of your datasets with the same parameters. In this case, first, run the wizard with "X" settings for preprocessing selected datasets, and then reprocess the preprocessed file with "Y" settings for processing the rest of the datasets.
Non-selected datasets will be provided unmodified in the output object, so you can always reprocess them.
```
Select which omic levels you want to process with these settings:

1:   proteome
2:   metabolome
3:   geneexpression
4:   physiology

Enter one or more numbers separated by spaces, or an empty line to cancel
1: 1 2
```
Some parts of the preprocessing will be benefited from parallel computing. Choose yes for using more than one thread. By default, pRocessomics employs all available threads -1.
```
Do you want to employ parallel computing to speed up processing?

1: Yes
2: No

Selection: 1

```
Now processing can start. You will get some progress messages and information summarizing what is being done:
```
Random Forest or none imputation method has been selected. k value, if provided, will be
ignored

REMOVING EMPTY COLUMNS OF ALL DATASETS
Single processor core will be used. It may take a while...

Out of  1228 initial variables,  0 have been found to be empty and dropped from the analysis
Out of  118 initial variables,  0 have been found to be empty and dropped from the analysis
MISSING VALUE IMPUTATION
Multiple processor cores (15) will be used. It may take a while...
RF method will be used for proteome dataset
 RF method will be used for metabolome dataset

Processing proteome dataset
Original data contained 5359 zeroes and 0 NAs in  669  and  0  variables, respectively. After
processing 796 values present in  439 variables have been considered suitable for imputation
according to the defined 0.34 threshold.
  missForest iteration 1 in progress...done!
  missForest iteration 2 in progress...done!
  missForest iteration 3 in progress...done!
  missForest iteration 4 in progress...done!
  missForest iteration 5 in progress...done!
Missing values have been imputed according to RF method.

Processing metabolome dataset
Original data contained 8 zeroes and 0 NAs in  5  and  0  variables, respectively. After
processing 5 values present in  5 variables have been considered suitable for imputation
according to the defined 0.34 threshold.
  missForest iteration 1 in progress...done!
  missForest iteration 2 in progress...done!
  missForest iteration 3 in progress...done!
  missForest iteration 4 in progress...done!
Missing values have been imputed according to RF method.

SELECTING VARIABLES BASED ON CONSISTENCY
Single processor core will be used. It may take a while...

Processing proteome dataset
Variable Selection based on consistency. Variable was present at least on 3  cases, or all
replicates of a treatment
Initial Variables:  1228  Selected Variables:  1228  Removed Variables:  0
Processing metabolome dataset
Variable Selection based on consistency. Variable was present at least on 3  cases, or all
replicates of a treatment
Initial Variables:  118  Selected Variables:  118  Removed Variables:  0

ABUNDANCE BALANCING
Single processor core will be used. It may take a while...
AvgIntensity balancing will be used for proteome dataset
AvgIntensity balancing will be used for metabolome dataset

Processing proteome dataset
Processing metabolome dataset


SUMMARY: Dataset imputation, filtering, and balancing
-----------------------------------------
proteome, metabolome datasets were considered

Missing value imputation.........
proteome, metabolome were respectively imputed employing RF, RF methods.
The minimum percentage of significant values per variable/treatment to allow imputation was  0.34
Run in parallel TRUE

Consistency based filter.........
Consistency-based criteria were applied to all datasets according to the defined 0.2 thresholds.
Abundance balancing.........
proteome, metabolome were respectively balanced employing AvgIntensity, AvgIntensity methods.

Job finished!

```
Now that preprocessing is finished, it is time to save the object to the global environment and export the data to a spreadsheet (if you want it)
```
The output will have the same structure as the original input. Not-processed omic levels
will remain unmodified in the output.

Press [enter] to continue:

The output object name was not set by the user. Employing default name: mydataset_preprocessed

Do you want to export the preprocessed dataset to an Excel file?

1: Yes
2: No

Selection: 1

Please provide a name for your XLSX (do not include extension;i.e. .xlsx) file and press
[enter]
myexample
EXPORTING PRE-PROCESSED, TRANSFORMED and/or FEATURE SELECTED TABLES
A single core will be used. It may take a while...
 Generating and saving proteome table. Data was grouped.
Done!
Generating and saving metabolome table. Data was grouped.
Done!
Generating and saving geneexpression table. Data was grouped.
Done!
Generating and saving physiology table. Data was grouped.
Done!
```
In the working directory is going to save the .xlsx file and file that contains all the wizard dialogue and the answered questions.
```
myexample.xlsx has been saved in your working directory:
C:/Users/lvall/processomics/processomics

Preprocessing_Wizard: Duty Accomplished.
Session log, 200407_2135_PreProcWzrdLog.txt has been saved in your working directory:
C:/Users/lvall/processomics/processomics
```
If you have a previous object with the same name, the next warning is going to appear:
```
Warning: we found an object with the same name in a global environment. Do you want 
to rename the preprocessed dataset?

1: Yes
2: No

Selection: 1
```
Since we didn't pass any argument to `preproces_wizard()` the preprocessed dataset was created in the global environment with the name uvdataset_preprocessed. This object will have the same levels as uvdataset, but only proteome and metabolome were processed.

Finally, all objects are saved in the global environment, plus exported excel files and a log of the activity which are saved into working directory.

### transformation_wizard()
Below we will show a typical session of this wizard. We will continue our example. In this case, we will z-transform all datasets:
```
##########################################################################################
#                   Welcome to pRocessomics Data Transformation Wizard                   #
##########################################################################################
This wizard is aimed to guide you to properly transform your dataset. Please note that
this module will only work if you have preprocessed your data with preprocess_wizard() or
preprocess_omic_list() functions. Please read
'https://github.com/Valledor/pRocessomics/wiki/Pre-processing-your-data' before
continuing.

If you have preprocessed the data by yourself please change the class of your datalist to
'POL' before proceeding. But do it at your own risk, since no data structure and a quality
check will be performed. We strongly recommend using pRocessomics import, annotation,
preprocess and transform functions.

Press [enter] to continue...

We have detected the following datasets available. Please enter the number of the dataset
do you want to transform and press [enter].

If your dataset is not listed please exit pressing [esc] and re-import your data.

1: mydataset_preprocessed

You have selected mydataset_preprocessed dataset. This dataset has the following omic
levels: proteome metabolome geneexpression physiology.

Importing dataset settings from the global environment

Initialrow: 1 	Treatment1 column:  1 	Treatment2: NA 	Initialcolumn:  2

Selected Treatment: 1

Do you agree employing these dataset settings?

1: Yes
2: No
1

Available transformations are:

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
1

Select which omic levels you want to process with these settings:

1:   proteome
2:   metabolome
3:   geneexpression
4:   physiology

Enter one or more numbers separated by spaces, or an empty line to cancel
1 2 3 4
Let's shape your data!

TRANSFORMATION OF DATASETS

Single processor core will be used. It may take a while...

 z transformation method will be used for proteome dataset
 z transformation method will be used for metabolome dataset
 z transformation method will be used for geneexpression dataset
 z transformation method will be used for physiology dataset

Processing proteome dataset
Processing metabolome dataset
Processing geneexpression dataset
Processing physiology dataset
done!

mydataset_preprocessed_z_transf has been saved in global environment.

Do you want to export the transformed dataset to an Excel file?

1: Yes
2: No
2

Transformation_Wizard: Duty Accomplished.
Session log, 200407_2147_TransfWzrdLog.txt has been saved in your working directory:
C:/Users/lvall/processomics/processomics

```

### featureselection_wizard()
Below we will show a typical session of this wizard. We will continue our example. In this case we will filter out more disperse variables (despite in real life probably you want to do the opposite).
```
###########################################################################################
#                    Welcome to pRocessomics Feature Selection Wizard                    #
###########################################################################################
This wizard is aimed to guide you for properly filtering noisy variables in your dataset.
Please note that this module will only work if you have preprocessed your data with
preprocess_wizard or preprocess_omic_list functions. Please read
'https://github.com/Valledor/pRocessomics/wiki/Pre-processing-your-data' before
continuing.

If you have preprocessed the data by yourself please change the class of your datalist to
'POL' before proceeding. But do it at your own risk, since no data structure and a quality
check will be performed. We strongly recommend using pRocessomics import, annotation,
preprocess and transform functions.

Press [enter] to continue...

We have detected the following datasets available. Please enter the number of the dataset
do you want to filter and press [enter].

If your dataset is not listed please exit pressing [esc] and re-import your data.

1: mydataset_preprocessed
2: mydataset_preprocessed_z_transf
2

You have selected mydataset_preprocessed_z_transf dataset. This dataset has the following
omic levels: proteome metabolome geneexpression physiology.

Importing dataset settings from global environment

Initialrow: 1 	Treatment1 column:  1 	Treatment2: NA 	Initialcolumn:  2

Selected Treatment: 1

Do you agree employing these dataset settings?

1: Yes
2: No
1

There are three available methods for dropping noisy or constant variables of your
dataset: InterQuartile Range (IQR), variables with an IQR above/below threshold will be
removed; p-value (Stat), variables showing a p-value (ANOVA or Kruskal-Wallis)
greater/lower than the threshold will be removed, or the coefficient of variation (VarCoef),
variables showing a coefficient of variation greater/lower than the threshold will be removed.
Please check 'https://github.com/Valledor/pRocessomics/wiki/Pre-processing-your-data' for
further information.
Please select which filtering method(s) you want to apply

1:   IQR
2:   Stat
3:   VarCoef
4:   none

Enter one or more numbers separated by spaces, or an empty line to cancel
1

Select which omic levels you want to process with these settings:

1:   proteome
2:   metabolome
3:   geneexpression
4:   physiology

Enter one or more numbers separated by spaces, or an empty line to cancel
1 2
Let's filter your data!

```
To filter out more disperse variables, we will set up a threshold of maximum IQR, and then filter in all variables below:
```
You have decided not transforming all of your omic levels. Outputs will have the same
structure as the original input. Not-transformed omic levels will remain unmodified.

You have selected IQR. First, we will calculate the average IQR of your dataset, and then
and multiply it by your threshold [-99:99]%. For all variables with an IQR above/below (you
will also choose that) this value will be kept.
Please provide threshold [-99:99] and press [enter]:
80

Do you want to keep variables above or below this threshold?

1: Above
2: Below
2

FEATURE SELECTION

IQR filtering: Single processor core will be used. It may take a while...

IQR filtering: Out of 1228 variables, 1018 showed an IQR Below 80 % average IQR.

IQR filtering: Out of 118 variables, 105 showed an IQR Below 80 % average IQR.

mydataset_preprocessed_z_transf_IQR_featsel has been saved in a global environment.

Do you want to export the filtered dataset to an Excel file?

1: Yes
2: No
2

FeatureSelection_Wizard: Duty Accomplished.
Session log, 200407_2148_FeatSelLog.txt has been saved in your working directory:
C:/Users/lvall/processomics/processomics
```
## Using the independent functions
If you don't like these wizards, with so much text, questions, and answers, you can always employ core function directly from the command line:
### preprocess_omic_list()
**Source code**
```
mypreprocesseddata <- preprocess_omic_list(
  datalist = uvdataset,
  initialrow = 1,
  initialcolumn = 3,
  treatment1col = 1,
  treatment2col = 2,
  treatment = 1,
  combinetreatments = NULL,
  imputation = NULL,
  abdbal = NULL,
  threshold = 0.25,
  k = 3,
  parallel = FALSE
)
```

Arguments:
* `datalist` List with different omic levels. Elements in the list should be named.
* `initialrow` First row of numeric data within datasets.
* `initialcolumn` First column of numeric data within datasets.
* `treatment1col` Column number in which treatment 1 is indicated.
* `treatment2col` Column number in which treatment 2 is indicated (if applicable).
* `treatment` 1 dataset will be split by treatment 1; 2, dataset will be split by treatment 2; 3, dataset will be split by treatments1&2
* `imputation` Method for imputation, "RF" - Random Forests ,"KNN" - K-nearest neighbor, or "none". If NULL Random Forest methods will be employed. This can be provided as a single value or a vector with the same number of elements as the list. Each vector element can be a different imputation method or none.
* `abdbal` Abundance balancing normalization. "sample" - sample centric approach, "AvgIntensity" - data will be processed according to a sample centric approach and then each value is multiplied by average intensity. "TreatAvgIntensity" - data is sample centric normalized and then multiplied by the average intensity of samples of specific treatments. "none" - no abundance balancing is performed.
* `threshold` Maximum number of NAs, in 0/00, per variable to be imputed.
* `k` integer. The number of neighbors employed in KNN algorithm.
* `parallel` boolean. If parallel=TRUE missing value imputation algorithm will be run in parallel.

Please check the package main page of `preprocess_omic_list` for more information.

### transformdata()
**Source code**
```
my.transformeddata <- transformdata(
  datalist = mypreprocesseddata, 
  initialrow = 1, 
  initialcolumn = 3, 
  treatment1col = 1, 
  treatment2col = 2, 
  treatment = 3,
  transf = NULL
)
```
Arguments:
* `datalist` List with different preprocessed omic levels. pRoDS class object.
* `initialrow` First row of numeric data within datasets.
* `initialcolumn` First column of numeric data within datasets.
* `treatment1col` Column number in which treatment 1 is indicated.
* `treatment2col` Column number in which treatment 2 is indicated (if applicable). If there is only one treatment indicate the same column as treatment1col.
* `treatment` numeric. Set 1 to split the dataset according to treatment1, 2 to split the dataset according to treatment 2 and 3 to split the dataset according to the combination of both treatments.
* `transf` Character vector, where transf and datalist should have the same length determining the method used to transform each omiclevel. If only one value is provided as transf="Log" all the omiclevel will be log transformed, available options are:
  + z <- data scaling
  + z-centered <- data centering and scaling
  + Log10 <- logarithmic transformation *please note negative values will yield a NaN
  + Log10plus1 <- log(data+1) *please note negative values will yield a NaN
  + box-cox-lambda <- box cox lambda transformation
  + sqrt <- square root *please note negative values are not allowed
  + cubic <- cubic root
  + arcsine <- arcsine *please note maximum absolute value is 100

Please check the package main page of `transformdata` for more information.

### featureselection()
**Source code**
```
my.selectedfeatures <- featureselection(
  datalist = mypreprocesseddata, 
  initialrow = 1, 
  initialcolumn = 2, 
  treatment1col = 1,
  treatment2col = NULL,
  treatment = 1,
  method = "IQR", 
  threshold = 0.8,
  parametric = TRUE,
  stat = "p",
  abovebelow = "Below"
)
```
**Expected output**
```
FEATURE SELECTION

IQR filtering: Single processor core will be used. It may take a while...

IQR filtering: Out of 1228 variables, 1018 showed an IQR Below 80 % average IQR.

IQR filtering: Out of 118 variables, 105 showed an IQR Below 80 % average IQR.

IQR filtering: Out of 6 variables, 3 showed an IQR Below 80 % average IQR.

IQR filtering: Out of 5 variables, 5 showed an IQR Below 80 % average IQR.
```

Arguments:
+ `datalist` List with different preprocessed omic levels. pRoDS class object.
+ `initialrow` First row of numeric data within datasets.
+ `initialcolumn` First column of numeric data within datasets.
+ `treatment1col` Column number in which treatment 1 is indicated.
+ `treatment2col` Column number in which treatment 2 is indicated (if applicable). If there is only one treatment indicate the same column as treatment1col.
+ `treatment` numeric. Set 1 to split the dataset according to treatment1, 2 to split the dataset according to treatment 2 and 3 to split the dataset according to the combination of both treatments.
+ `method` Method for selecting variables: 
    + "IQR"- interquartile range
    + "Stat" - ANOVA/Kruskal Wallis
    + "VarCoef" - Coefficient of variation.
+ `threshold` Desired threshold to apply to the data.
    +  For "IQR": % over the average IQR
    +  For "Stat": p or q value
    +  For "VarCoef": Coefficient of variation
+ `parametric` boolean (TRUE, FALSE). If TRUE ANOVA test will be used, if FALSE Kruskal Wallis.
+ `stat` Indicates which statistic will be used p-values,"p", or q-values, "q". Only required when method = "Stat".
+ `abovebelow` character. Set to "Above" for keeping those variable- values above the threshold or "Below" to keep those variables below the threshold.

Please check the package main page of `featureselection` for more information.