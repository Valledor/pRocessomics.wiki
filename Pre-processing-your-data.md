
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

Within pRocessomics you can apply either k-Nearest Neighbor (KNN) or Random Forests (RF) algorithm
* KNN explicar - cita
* RF explicar base - cita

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
```