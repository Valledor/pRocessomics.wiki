If you have imported your data with our wizard, you should have your list containing the omic level(s) of your dataset. The class of this object is `pRoDS` (pRocessomicsDataSet). Pre-processing wizard will recognize all objects with class `pRoDS`automatically, and ask you for selecting one of these objects for further processing. If you have imported your dataset manually, please give this class to your dataset (`> class(yourdataset) <- "pRoDS"`), you should answer some questions about your data structure before starting.

Now it is time to start preprocessing wizard. You can use this function as it is or provide one argument, the name of the output object.

```
> preprocess_wizard()

#################################################################
#      Welcome to pRocessomics data preprocessing wizard        #
#################################################################

 This wizard is aimed to guide you for properly preprocess your
 datasets. Please note that this module will only work if you have
 imported your data from a Excel file by using importfromexcel
 function.

 If you have imported the data by yourself please change the
 class of your datalist to 'pRoDS' before proceeding. But do it
 at your own risk, since no data structure and quality check
 will be performed. We strongly recommend using importfromexcel.


 Press [enter] to continue...

We have detected the following datasets available. Please
enter the number of the dataset do you want to process and
press [enter]. If your dataset is not listed please exit
pressing [esc] and re-import your data.
1: uvdataset

Selection: 1
You have selected uvdataset dataset. This dataset has the following omic levels:
proteome metabolome geneexpression physiology

Imported information about treatment(s), initial column and row from previous step
	Initialcolumn:  2 	Treatment1:  1 	Treatment2: NA
Press [enter] to continue...
```
If the settings file of your dataset is not available in R global environment, you will be asked to answer some questions, in a similar way to [importfromexcel()](/How-to-import-your-data).

```
Now we are ready to start working with your data. 
We are going to establish rules to deal with 0s and missing nvalues (NAs).
NAs are Not Available values, they are not numeric,
so once we start with algebraic operations NAs can be propagated all
along your dataset, masking your results. To avoid it, we are going
to convert them in numerical values.

The first decision to be made is if you want to perform a missing
value imputation or switch all NAs to 0.

Imputation is a mathematical approach to systematically assign figures
to missing values. These methods try to look for variables that behave
similarly to those who have missing values, and employ their behaviors
to provide an accurate estimation of the missing value. Not all missing
values will be imputed, they will need to satisfy some rules that will
be later defined.
Do you want to perform imputation (yes) or transform all your missing data into 0s? (no) (Yes/no/cancel) 
```
The first question you should answer is if you want to perform data imputation or not. If you are not familiar to data imputation please have a look to our [webpage with statistical concepts](/Biostatistical-concepts-for-dummies). As a thumb rule we recommend performing data imputation for all omic levels, since these methodologies are prone to produce missing values. In general we cannot recommend imputing values in qPCR, physiological, and biochemical data without a good understanding of how these missing values were generated.

```
Since you want to perform a missing value imputation you must decide a rule
for deciding which value is a 0 and which value is a NA. For this we split
your data in the different treatments and we recommend you that you never
impute more than 20% of missing values within a treatment (=0.2 threshold). If you have 3 to
5 replicates per treatment level, you should not impute more than 1 value.

Not imputed values will be converted to 0s.

Facts about your dataset:
*************************
Data will be split according to treatment1. This treatment has these levels: C 2h 8h 2d r
The average number of cases per treatment level is 3
in consequence we recommend the imputation of a maximum of 1 value(s).
which corresponds to a 0.34 threshold.
Press [enter] to accept this suggesion or introduce your threshold value [0:1] and press [enter]: 
```
As a general rule, you should never impute a value if more than 20 % (0.2 threshold) of the variable values are missing in its corresponding treatment. However, if you have three or four replicates, results are more reliable with imputation than w/o imputation, so this threshold can be increased up to 0.34.

```
Now you need to define which imputation method do you want
to use. pRocessomics provides K-Nearest-Neighbour (KNN) and
Random Forests (RF). We recommend using RF, but in doubt
please check XXXXX for more information. Now introduce the
number of the method of your choice and press [enter]:
1: RF
2: KNN

Selection: 1
```
Now you need to choose which algorithm you want to use for imputation. In pRocessomics we have implemented RF and KNN, RF is slightly superior to KNN but both give good results, please have a look to our [webpage with statistical concepts](/Biostatistical-concepts-for-dummies). 

```
Finally, it is time to decide if you want to balance your data. This
is important for allowing an adequate comparison between samples and
to prevent biases related to loading different amount of sample, etc.
Here you have four possibilities: doing nothing and kept data as it is
(none), sample centric balancing - percentage (sample),
percentage multiplied by average sample abundance/intensity (AvgIntensity)
percentage multiplied by average of samples within treatment
abundance/intensity (TreatAvgIntensity). Again, please check http:XXXXX
for further information.

1: none
2: sample
3: AvgIntensity
4: TreatAvgIntensity

Selection: 3
```
It is important to normalize abundances of your variables, in order to correct some biases related to unequal loading of sample. Sample centric (sample) and Average Intensity (AvgIntensity) are the most frequent approaches to balance abundances.  Please have a look to our [webpage with statistical concepts](/Biostatistical-concepts-for-dummies) if you have any doubts. 

```
Select which omic levels you want to process with these settings:

1:   proteome
2:   metabolome
3:   geneexpression
4:   physiology

Enter one or more numbers separated by spaces, or an empty line to cancel
1: 1 2

Do you want to employ parallel computing to speed up processing? (Yes/no/cancel) Yes
```
As we said above, imputation and abundance balancing is generally applied only to omic datasets. **You can preprocess _n_ levels of your dataset with some settings and later repeat the process with different settings and omic levels**. So you can use this wizard over one omic level, then apply the wizard over resulting file and process another dataset, and so on.
Furthermore you can choose if you want to use parallel computing or not for speeding things up.

Now you get some verbosity explaining the different steps of preprocessing:
```
[1] "Random Forest or none imputation method has been selected. k value will be ignored"

MISSING VALUE IMPUTATION
Multiple processor cores (4) will be used. It may take a while...
RF method will be used for proteome dataset
 RF method will be used for metabolome dataset

Processing proteome dataset
Original data contained 5359 zeroes and 0 NAs in  669  and  0  variables, respectively. After processing 796 values present in  439 variables have been considered suitable for imputation according to the defined 0.34 threshold.
  missForest iteration 1 in progress...done!
  missForest iteration 2 in progress...done!
  missForest iteration 3 in progress...done!
  missForest iteration 4 in progress...done!
Missing values have been imputed according to RF method.

Processing metabolome dataset
Original data contained 8 zeroes and 0 NAs in  5  and  0  variables, respectively. After processing 5 values present in  5 variables have been considered suitable for imputation according to the defined 0.34 threshold.
  missForest iteration 1 in progress...done!
  missForest iteration 2 in progress...done!
  missForest iteration 3 in progress...done!
  missForest iteration 4 in progress...done!
  missForest iteration 5 in progress...done!
Missing values have been imputed according to RF method.

REMOVING EMPTY COLUMNS OF ALL DATASETS
Single processor core will be used. It may take a while...

ABUNDANCE BALANCING
Single processor core will be used. It may take a while...
AvgIntensity balancing will be used for proteome dataset
 AvgIntensity balancing will be used for metabolome dataset

Processing proteome dataset
Processing metabolome dataset


SUMMARY: Dataset imputation and balancing
-----------------------------------------
proteome, metabolome datasets were considered
 
Missing value imputation.........
proteome, metabolome were respectively imputed employing RF, RF methods. 
Minimum percentage of significant values per variable/treatment to allow imputation was  0.34 
Run in parallel TRUE 
 
Abundance balancing.........
proteome, metabolome were respectively balanced employing AvgIntensity, AvgIntensity methods.

 Job finished!



		IMPORTANT INFORMATION
Notice that final output will have the same levels than the original input
despite not all omic levels were pre-processed. The levels that were not
processed will remain without any modification in the output file.

Press [enter] to continue:



Output object name was not set by user. Employing default name:  uvdataset_preprocessed
Job finished!
```
Since we didn't pass any argument to preproces_wizard() the preprocessed dataset were created in global environment with the name `uvdataset_preprocessed`. This object will have the same levels than uvdataset, but only proteome and metabolome were processed. Please check package man page of `preprocess_omic_list` for more information


If you don't like these wizards, with so many text, questions and answers, you can always employ core function directly from command line:
```
mypreprocesseddata <- preprocess_omic_list(datalist, initialrow=1, initialcolumn=3, treatment1col=1, treatment2col=2,
treatment=1, combinetreatments=NULL, imputation=NULL, abdbal=NULL, threshold=0.25, k=3, parallel=FALSE)
```

Arguments:
* `datalist` List with different omic levels. Elements in list should be named.
* `initialrow` First row of numeric data within datasets.
* `initialcolumn` First column of numeric data within datasets.
* `treatment1col` Column number in which treatment 1 is indicated.
* `treatment2col` Column number in which treatment 2 is indicated (if applicable).
* `treatment` 1 dataset will be split by treatment 1; 2, dataset will be split by treatment 2; 3, dataset will be split by treatments1&2
* `imputation` Method for imputation, "RF" - Random Forests ,"KNN" - K-nearest neighbor, or "none". If NULL Random Forest methods will be employed.This can be provided as a single value or a vector with the same number of elements than list. Each vector element can be a different imputation method or none.
* `abdbal` Abundance balancing normalization. "sample" - sample centric approach, "AvgIntensity" - data will be processed according to a sample centric approach and then each value is multipled by average intensity. "TreatAvgIntensity" - data is sample centric normalized and then multiplied by the average intensity of samples of specific treatments. "none" - no abundance balancing is performed.
* `threshold` Maximum number of NAs, in 0/00, per variable to be imputed.
* `k` integer. Number of neighbors employed in KNN algorithm.
* `parallel` boleean. If parallel=TRUE missing value imputation algorithm will be run in parallel.

