## Introduction
Data preprocessing is a crucial step before starting your statistical analyses. We have prepared three different wizards that will guide you during this process.

**preprocessing_wizard()** will guide you during [missing value imputation](##-Missing-values-and-data-imputation) (k-nearest neighbors or Random Forests), [prefiltering of your data](##-Pre-filtering-of-data,-variable-consistency) using consistency criterion, and [abundance balancing](##-Abundance-balancing) considering sample-, average-, or treatment- centric approaches.

**transformation_wizard()** will perform direct [transformation](##-Data-transformation) of your datasets (z, cubic root, arcsin, lambda, ...). You can transform each omic level independently, and try different transformations.

**featureselection_wizard()** gives you the opportunity of [filtering](##-Feature-Selection) variables based on their variability. Sometimes you will need more stable variables, sometimes you will want to remove them. This filtering can be performed base on Inter Quartile Range (IQR), statistical value (p or q values), or coefficient of variation (CV).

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
* KNN. In this method, k neighbors are chosen based on some distance measure and their average is used as an imputation estimation. Once the first variable is imputed, distances are re-calculated until all variables are imputed. `- CITA`:question:
* RF. This approach is a machine learning technique that uses bootstrap aggregation of multiple regression trees. These trees are combined to produce accurate predictions.  `reescribirmejor-CITA`:question:

## Pre-filtering of data, variable consistency
It is clear that a variable which has significant figures in all replicates of an experiment should be considered in further analyses. But, what happens with a variable with 4 significant values out of 50 samples? Is this a variable to be considered? Can this variable introduce noise?
With pre-filtering you can establish a consistency criterion. Consistency means that a variable is present in, at least all replicates of one treatment, or in a proportion of the total measurements. This proportion should be defined by the researcher, but in our experience it should be never below 20%.

## Abundance balancing
Abundance balancing tries to compensate the error associated to processing different amounts of sample. For instance it is impossible to inject every time the same exact mass of digested proteins in your Orbitrap. Imagine intensities of three proteins coming from two samples: S1Prot1 100, S1Prot2 150 S1Prot3 50;S2Prot1 200, S2Prot2 300 S2Prot3 100. If you directly compare abundances  you can say that proteins in sample 2 are overaccumulated, compared to sample 1. But if you consider total intensities in each sample (300 for Sample 1 and 600 for Sample 2), and divide proteins abundances within each sample by the total intensity you get 0.33, 0.5, 0.17 for proteins 1,2,3 respectively in both datasets. So the relative abundance of the proteins is the same.
This is called Sample-centric (sample) balancing approach and, at it was demonstrated, is quite useful for comparing datasets. However expressing abundances as per unit gives very small values that are difficult to interpret. To overcome this limitation and provide more realistic values, sample-centric values can be multiplied by the average of the total intensities considering all samples (Avg Intensity) or the intensities considering samples within the different treatments (TreatAvgIntensity) balancing.
Usually you will use Sample or AvgIntensity, but in pRocessomics you can also perform TreatAvgIntensity or do nothing and keep your data as it is.

## Data transformation
The high dynamic range in transcriptome, proteome, or metabolome, together with some artifacts related to data acquisition (i.e. strong dependency between mean and standard deviation) make necessary the transformation of data. ```cita```
Within pRocessomics you can perform z-transformation (z = (x – μ) / σ)

## Feature Selection
Sometimes you will need to reduce the noise in your system, removing those variables with very low variabilities (less dispersion). Or those values which are near detection limit and exhibit an unjustified dispersion. We included several methods in our package:
* IQR, inter quartile range, is the difference between 75th and 25th percentiles. Higher IQRs indicate higher dispersion.
* Statistical approach, *p* or *q-values*, obtained from parametric or non parametric tests. Less disperse variables will have higher values.
* Coefficient of variation (CV), σ*100/μ, measures the relative variability of the datasets on a ratio scale.

pRocessomics is very flexible, after setting a threshold you can keep those variables above or below the the established threshold.

## Using the wizards
### preprocess_wizard()
Below we will show a typical session of this wizard. We will continue processing the data imported in our previous tutorial [How to import your data](https://github.com/Valledor/pRocessomics/wiki/How-to-import-your-data). In the first stage of the wizard you should decide either you want to perform imputation, pre-filtering, etc. and the different thresholds you want to apply. In some cases the wizard will suggest you some thresholds:
```
>preprocess_wizard()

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

We have detected information about previous import.

Initialrow:  1
Initialcolumn:  2
Treatment1:  1
Treatment2: NA

Press [enter] to continue...


Now we are ready to start processing the dataset. The first decision to be taken is how
you will deal with missing values (NAs). NAs indicate that this variable is not present in
your dataset or they are artifacts that need to be corrected? You can either change NAs to
0 (assuming that they are below detection limit, so 0 is OK) or perform imputation (a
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
Imputation threshold below 20% (<= 0.2) is recommended, however if you have 3 to 5
replicates per treatment level you can set it to 0.34 (to impute maximum one value). Check
'https://github.com/Valledor/pRocessomics/wiki' for more info.

Not imputed values will be converted to 0s.

Data will be split according to treatment1 (unique treatment). This treatment has these
levels:
C 2h 8h 2d r

The average number of cases per treatment level is 3 , in consequence we recommend the
imputation of a maximum of 1 value(s) which corresponds to a 0.34 threshold.

Press [enter] to accept suggested threshold, or introduce a value [0:1] and press [enter]:

Now you need to define which imputation method do you want to use. pRocessomics provides
K-Nearest-Neighbor (KNN) and Random Forests (RF). We recommend to use RF, but in doubt
please check 'https://github.com/Valledor/pRocessomics/wiki' for more information.

Introduce the number of the method of your choice and press [enter]:

1: RF
2: KNN

Selection: 1


Do you want to apply a consistency pre-filter to your data? This will discard those
variables that are not present in a suffient number of samples and can introduce noise in
later analyses. If you prefer to keep your dataset as it is select No.

1: Yes
2: No

Selection: 1

Now you have to establish the consistency threshold. This is the minimum proportion of
significant values to satisfy consistency (e.g. threshold = 0.2 will drop out variables
present in less than 20% of the cases). Note that qualitative variables (those present in
all the replicates of a treatment) will NOT be discarded independently of the applied
threshold.
Introduce the threshold, a number between 0-1 and press [enter]: 0.2


Finally it is time to decide if you want to balance your data. You can perform
no-balancing (none), sample-centric (Sample), sample-average (AvgIntensity), or
treatment-average intensity (TreatAvgIntensity) balancing. Usually you will use Sample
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
After establishing all the settings, you must decide which omic levels you want to process with this settings. Probably you don't want to pre-process all of your datasets with the same parameters. In this case, first run the wizard with "X" settings for preprocessing selected datasets, and then reprocess the preprocessed file with "Y" settings for processing the rest of the datasets.
Non-selected datasets will be provided unmodified in the output object, so you can always reprocess them.
```
Select which omic levels you want to process with this settings:

1:   proteome
2:   metabolome
3:   geneexpression
4:   physiology

Enter one or more numbers separated by spaces, or an empty line to cancel
1: 1 2
```
Some parts of the preprocessing will be benefited from parallel computing. Choose yes for using more than one thread. By default pRocessomics employ all available threads -1.
```
Do you want to employ parallel computing to speed up processing?

1: Yes
2: No

Selection: 1

```
Now processing can start. You will get some progress messages and information summarizing what is being done:
```
Random Forest or none imputation method has been selected. k value,if provided, will be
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


SUMMARY: Dataset imputation, filtering and balancing
-----------------------------------------
proteome, metabolome datasets were considered

Missing value imputation.........
proteome, metabolome were respectively imputed employing RF, RF methods.
Minimum percentage of significant values per variable/treatment to allow imputation was  0.34
Run in parallel TRUE

Consistency based filter.........
Consistency based criteria was applied to all datasets according to defined 0.2 threshold.
Abundance balancing.........
proteome, metabolome were respectively balanced employing AvgIntensity, AvgIntensity methods.

Job finished!

```
Now that preprocessing is finished, it is time to save the object to global environment and export the data to a spreadsheet (if you want it)
```
Output will have the same structure than the original input. Not-processed omic levels
will remain unmodified in the output.

Press [enter] to continue:

Output object name was not set by user. Employing default name: mydataset_preprocessed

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

myexample.xlsx has been saved in your working directory:
C:/Users/lvall/processomics/processomics

Preprocessing_Wizard: Duty Accomplished.
Session log, 200407_2135_PreProcWzrdLog.txt has been saved in your working directory:
C:/Users/lvall/processomics/processomics

```
Finally all objects are saved in global environment, plus exported excel file and a log of the activity which are saved into working directory.
### transformation_wizard()
Below we will show a typical session of this wizard. We will continue our example. In this case we will z-transform all datasets:
```
##########################################################################################
#                   Welcome to pRocessomics Data Transformation Wizard                   #
##########################################################################################
This wizard is aimed to guide you for properly transform your dataset. Please note that
this module will only work if you have preprocessed your data with preprocess_wizard() or
preprocess_omic_list() functions. Please read
'https://github.com/Valledor/pRocessomics/wiki/Pre-processing-your-data' before
continuing.

If you have preprocessed the data by yourself please change the class of your datalist to
'POL' before proceeding. But do it at your own risk, since no data structure and quality
check will be performed. We strongly recommend using pRocessomics import, annotation,
preprocess and transform functions.

Press [enter] to continue...

We have detected the following datasets available. Please enter the number of the dataset
do you want to transform and press [enter].

If your dataset is not listed please exit pressing [esc] and re-import your data.

1: mydataset_preprocessed

You have selected mydataset_preprocessed dataset. This dataset has the following omic
levels: proteome metabolome geneexpression physiology.

Importing dataset settings from global environment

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

Select which omic levels you want to process with this settings:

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
'POL' before proceeding. But do it at your own risk, since no data structure and quality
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

There are three available methods for droping noisy or constant variables of your
dataset: InterQuartile Range (IQR), variables with an IQR above/below threshold will be
removed; p-value (Stat), variables showing a p-value (ANOVA or Kruskal-Wallis)
greater/lower than threshold will be removed; or coefficient of variation (VarCoef),
variables showing a coefficient of variation greater/lower than threshold will be removed.
Please check 'https://github.com/Valledor/pRocessomics/wiki/Pre-processing-your-data' for
further information.
Please select which filtering method(s) you want to apply

1:   IQR
2:   Stat
3:   VarCoef
4:   none

Enter one or more numbers separated by spaces, or an empty line to cancel
1

Select which omic levels you want to process with this settings:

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
structure than the original input. Not-transformed omic levels will remain unmodified.

You have selected IQR. First we will calculate the average IQR of your dataset, and then
and multiply it by your threshold [-99:99]%. All variables with an IQR above/below (you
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

mydataset_preprocessed_z_transf_IQR_featsel has been saved in global environment.

Do you want to export the filtered dataset to an Excel file?

1: Yes
2: No
2

FeatureSelection_Wizard: Duty Accomplished.
Session log, 200407_2148_FeatSelLog.txt has been saved in your working directory:
C:/Users/lvall/processomics/processomics
```
