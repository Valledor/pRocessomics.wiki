
- contar la consistencia 0 o valor significativo
- contar 1 factor y split
- contar 2 factores y split
- -KNN vs RF

## Missing values and data imputation
### Missing values
NAs are Not Available values, they are not numeric, so once we start with algebraic operations NAs can be propagated all along your dataset, masking your results. The origin of the missing values respond to technical artifacts, strongly dependant on the methods you have employed. It is normal you find these values, particularly in proteomics (2-DE and LC-MS based) and metabolomics (CG/LC-MS based). There are lots of papers explaining the origin of these values (that we recommend you to read). Since we cannot completely avoid them, we must to define a strategy for living with them. We can consider that NAs should be replaced by 0s, since if we can not quantify them is because they are below detection limit. However, sometimes this approach is not correct. Imagine that you get a missing value of one protein in one sample, but remaining samples of the same treatment have significant amounts of this protein. In this case replacing this NA by 0 would be worse than replacing by the average of this protein in the other samples, and this worse than performing imputation.

### Missing value imputation
Imputation is a mathematical approach to systematically assign figures to missing values. There are several methods for performing imputation, but all of them try to look for variables that behave similarly to those who have missing values, and employ their behaviors to provide an accurate estimation of the missing value.
Not all missing values will be imputed, if there are not enough significant figures values should not be imputed. As a thumb rule you should not impute more than a 20% of the values. That means that for treatments with n=5 you should have 4 significant values in order to impute one missing. However if your n is smaller you can impute one value (in practice this is better than replacing it by 0). It is important to notice that n is referred to the number of experimental replicates per treatment, and not the total of samples of your study. In the case that you have a multi-level experimental design, pRocessomics will ask you which factors do you want to employ to split your data.

Within pRocessomics you can apply either k-Nearest Neighbor (KNN) or Random Forests (RF) algorithms:
* KNN. In this method, k neighbors are chosen based on some distance measure and their average is used as an imputation estimation. Once the first variable is imputed, distances are re-calculated until all variables are imputed. `- CITA`
* RF. This approach is a machine learning technique that uses bootstrap aggregation of multiple regression trees. These trees are combined to produce accurate predictions.  `reescribirmejor-CITA`

## Pre-filtering of data, variable consistency
It is clear that a variable which has significant figures in all replicates of an experiment should be considered in further analyses. But, what happens with a variable with 4 significant values out of 50 samples? Is this a variable to be considered? Can this variable introduce noise?
With pre-filtering you can establish a consistency criterion. Consistency means that a variable is present in, at least all replicates of one treatment, or in a proportion of the total measurements. This proportion should be defined by the researcher, but in our experience it should be never below 20%.

## Abundance balancing
\n\n Finally it is time to decide if you want to balance your data. You can perform no-balancing (none), sample-centric (Sample), sample-average (AvgIntensity), or treatment-average intensity (TreatAvgIntensity) balancing. Usually you will use Sample (each variable value is represented as parts per unit considering total sample abundance) or AvgIntensity (Sample-centric multiplied by samples average intensity. Gives more realistic values). Please check 'https://github.com/Valledor/pRocessomics/wiki/Pre-processing-your-data' for 
further information. 


## Using the wizards
### preprocess_wizard()
Below we will show a typical session of this wizard. We will continue processing the data imported in our previous tutorial [How to import your data](https://github.com/Valledor/pRocessomics/wiki/How-to-import-your-data):
```
> preprocess_wizard()
##############################################################################################################
#                             Welcome to pRocessomics Data Preprocessing Wizard                             #
##############################################################################################################

This wizard is aimed to guide you for properly preprocess your datasets. Please note that this module will 
only work if you have imported your data using importfromexcel(). Please read 
'https://github.com/Valledor/pRocessomics/wiki/Pre-processing-your-data' before continuing.


If you have imported the data by yourself please change the class of your datalist to 'pRoDS' before 
proceeding. Since no data structure and quality check will be performed. We strongly recommend using 
importfromexcel().


Press [enter] to continue...


We have detected the following datasets available. Please enter the number of the dataset do you want to 
process and press [enter]. If your dataset is not listed please exit pressing [esc] and re-import your data.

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


Now we are ready to start processing the dataset. The first decision to be taken is how you will deal with 
missing values (NAs). NAs indicate that this variable is not present in your dataset or they are artifacts 
that need to be corrected? You can either change NAs to 0 (assuming that they are below detection limit, so 0 
is OK) or perform imputation (a mathematical approach to assing proper figures to NAs). Please check 
'https://github.com/Valledor/pRocessomics/wiki/Pre-processing-your-data' if you feel you need to know more 
about missing value imputation before continuing.

Do you want to perform missing value imputation (Yes) or transform all your missing values into 0s? (No)

1: Yes
2: No

Selection: 1

Data will be split considering the treatments before imputation. Then you must choose the imputation 
threshold (maximum percentage of values to be imputed within each treatment). Imputation threshold below 20% 
(<= 0.2) is recommended, however if you have 3 to 5 replicates per treatment level you can set it to 0.34 (to 
impute maximum one value). Check 'https://github.com/Valledor/pRocessomics/wiki' for more info.

Not imputed values will be converted to 0s.


Data will be split according to treatment1 (unique treatment). This treatment has these levels:
C 2h 8h 2d r

The average number of cases per treatment level is 3 , in consequence we recommend the imputation of a 
maximum of 1 value(s) which corresponds to a 0.34 threshold.

Press [enter] to accept this suggestion or introduce your threshold value [0:1] and press [enter]: 

Now you need to define which imputation method do you want to use. pRocessomics provides K-Nearest-Neighbour 
(KNN) and Random Forests (RF). We recommend to use RF, but in doubt please check 
'https://github.com/Valledor/pRocessomics/wiki' for more information.

Introduce the number of the method of your choice and press [enter]:

1: RF
2: KNN

Selection: 

```