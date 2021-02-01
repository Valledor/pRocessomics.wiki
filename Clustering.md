## Introduction
There are other visualization techniques to obtain an intuitive overview of the data values. K-means and Mapman group functions allow you to reorganize and group the variables reducing the complexity of the omics data. Thus, you can detect which variables (transcripts, proteins, or metabolites) have a similar behavior or which are the trend of the different pathways or functional groups across time series or treatments.

pRocessomics allow you to achieve variable clusterings by two different strategies (K-means and functional classification (Mapman-based or Custom classification)). The employed functional classification by pRocessomics is MapMan-based annotation by Mercator or the custom classification imported by the user ([Importing annotations]()). 

Each clustering strategy has its own wizard which guides you to obtain the different interactive visualization plots and tables.
+ **kmeans_wizard()** will guide you during the determination of the number of clusters into which the variables may be clustered.
+ **mapman_wizard()**  will guide you during the development of the analyze the functional groups' trends.
### K-means 
k-means clustering is a method that aims to partition the different variables into k clusters in which each variable belongs to the cluster with the nearest mean, serving as a model of the cluster.

![](https://github.com/Valledor/pRocessomics/blob/master/img/7.kmeans_proteome.png)
![](7.kmeans_proteome.png)

Plots and related tables can be exported at the moment using the wizard, or later employing `export_plot()` and `export_table()`. A typical wizard session is illustrated at the bottom of this page.

### Functional classification - MapMan

Mercator is an online tool to assign functional annotation to transcripts and protein sequences. This tool groups the variables in different plant functional categories, called BINs.

You only need a dataset, in form of a processed omic list (POL)  and MapMan-based annotations. Getting these annotations is quite easy, you only need to upload your sequences to [Mercator tool](https://plabipd.de/portal/mercator-sequence-annotation).

The wizard allows you to simply analyze your data individually or grouped by treatments. In this case, you can also perform statistics for defining which functional bins were up- or down-regulated during your assay. You will be able to plot data in form of pie or bar plots, which are interactive (you can zoom in and out), and heatmaps (see image below).

![](https://github.com/Valledor/pRocessomics/blob/master/img/7.mapman.png)
![](7.mapman.png)
Plots and related tables can be exported at the moment using the wizard, or later employing `export_plot()` and `export_table()`. Typical wizard session is illustrated at the [bottom of this page](###-mapman_wizard()).

## Using the wizards

### kmeans_wizard() 

**Source code**
```
kmeans_wizard() 
```
**Expected output**
```
################################################################
#       Welcome to pRocessomics K means analysis Wizard       #
################################################################

This wizard is aimed to guide you for performing a k-means 
analysis

Please note that this module will only work if you have 
preprocessed your data with preprocess_wizard or 
preprocess_omic_list functions.


If you have preprocessed the data by yourself please change the
class of your data list to 'POL' before proceeding. But do 
it at your own risk, since no data structure and quality check 
will be performed. We strongly recommend using pRocessomics 
import, annotation, preprocess, filter, and transform 
functions.



Press [enter] to continue...
```
As the other wizard, it is going to appear a dialogue indicating the available datasets. 
```
We have detected the following datasets available. Please enter the number of the 
dataset do you want to transform and press [enter]. If your dataset is not listed please 
exit pressing [esc] and re-import your data.

1: my.preprocessed.list

Selection: 1
```
Once you selected the dataset, the wizard´s dialogue is going to indicate your dataset characteristics.
```
You have selected my.preprocessed.list dataset. This dataset has the following omic levels:

proteome metabolome geneexpression physiology
Importing dataset settings from global environment

Initialrow: 1 	Treatment1 column:  1 	Treatment2: NA 	Initialcolumn:  2

Selected Treatment: 1

Do you agree to employ these dataset settings?

1: Yes
2: No

Selection: 1
```
Then, you will ask about your treatment group's organization.
```
Please select which treatment you want to use for splitting your data.


1: Treatment 1
2: Treatment 2
3: Combination of Treatments 1 and 2

Selection: 3
```
Afterward, you will be asked about the scaling methods for k-means analysis.  You have different options (scaling but not centering, scaling and centering, column scaling expressed as decimal, and row scaling expressed as decimal).
```
K-means clustering is a simple unsupervised learning algorithm that is used to cluster 
variables that follow the same pattern all across the treatments.

It follows a simple procedure of classifying a dataset into a number of clusters defined 
by the letter k (K-means), which will be fixed later.

All the variables will be then sorted according to the nearest behavior pattern.

To ease the clustering, variables should be scaled first, since in this kind of analysis 
is focused on general patterns and not on absolute values.

Available scaling methods for k means analysis are:

scaling but not centering 
scaling and centering 
column scaling expressed as decimal 
row scaling expressed as decimal
Your omic list contains 4 datasets:
proteome metabolome geneexpression physiology
1:   scaling and NOT centering
2:   scaling and centering
3:   column scaling as dec
4:   row scaling as dec

Enter one or more numbers separated by spaces, or an empty line to cancel
1: 2 
```
And finally, you must select the omic level to analyze.
```
Please select which omic levels de you want to analyze:


1:   proteome
2:   metabolome
3:   geneexpression
4:   physiology
5:   all

Enter one or more numbers separated by spaces, or an empty line to cancel
1: 1
```
Following the dataset description, selection, and scaling, you should establish the optimal number of clusters.
```
To set the optimal number of clusters, we are going to use the elbow method.

This method consist of selecting the number of clusters (x axis) where the cumulative 
whitin-clusters sum of squares (y axis) value drops.

We strongly recommend to select a range of clusters centered in the theoric optimun eg (10 
- 15 if the optimum is in 12 clusters)

Out of  1228 initial variables,  0 have been found to be empty and dropped from the analysis

```
To determine the optimal number of clusters, we have to select the value of k at the “elbow”  the point after which the cumulative 
within-clusters sum of squares starts decreasing in a linear fashion. 

![](https://github.com/Valledor/pRocessomics/blob/master/img/7.kmeans_elbow.png)
![](7.kmeans_elbow.png)

Thus for the given plot, we conclude that the optimal number of clusters for the data is 20.
```
Please select the maximum cluster number value

20

Please select the minimum cluster number value

5

Out of  1228 initial variables,  0 have been found to be empty and dropped from the analysis
kmeans analysis....Done!

Do you want to plot your kmeans results?

Please note,  my.preprocessed.list_kmeans  has been saved in your global environment.
<environment: R_GlobalEnv>
```
![](https://github.com/Valledor/pRocessomics/blob/master/img/7.kmeans_kmeansclust_proteome.png)
![](7.kmeans_kmeansclust_proteome.png)

### mapman_wizard()
Using pRocessomics wizard for doing a light functional analysis based on MapMan is quite simple:

**Source code**
```
mapman_wizard()
```
**Expected output**

```
##################################################################################
#                     Welcome to pRocessomics Mapman Wizard                     #
##################################################################################
This wizard is aimed to guide you for properly analyse mapman categories within
your data. Please note that this module will only work if you have preprocessed
your data with preprocess_wizard or preprocess_omic_list functions. Please read
'https://github.com/Valledor/pRocessomics/wiki/heatmaps-and-mapman' before
continuing.

If you have preprocessed the data by yourself please change the class of your
datalist to 'POL' before proceeding. But do it at your own risk, since no data
structure and quality check will be performed. We strongly recommend using
pRocessomics import, annotation, preprocess and transform functions.

Press [enter] to continue...

We have detected the following datasets available. Please enter the number of
the dataset do you want to filter and press [enter].

If your dataset is not listed please exit pressing [esc] and re-import your
data.

1: mydataset_preprocessed

Enter an item from the menu, or 0 to exit

You have selected mydataset_preprocessed dataset. This dataset has the following omic
levels: proteome metabolome geneexpression physiology.

Importing dataset settings from global environment

Initialrow: 1 	Treatment1 column:  1 	Treatment2: NA 	Initialcolumn:  2

Selected Treatment: 1

Do you agree employing these dataset settings?

1: Yes
2: No


We have detected the following levels in your data. Please enter the number(s)
of the level(s) you want to process and press [enter].


1:   proteome
2:   metabolome
3:   geneexpression
4:   physiology

Enter one or more numbers separated by spaces, or an empty line to cancel
1: 1

Now you need to choose the annotations you want to employ to build MapMan groups
We have detected the following annotation files available. Please enter the
number of the annotation file do you want to use and press [enter].

1: mydataset_annot

1: 1
```
Again, you will ask about your dataset characteristics and different specific questions about the MapMan analysis. First, the minimum number of required group variables. 
```
Define the minimum number of variables required for considering a MapMan
category (default = 1) and press [enter].
1
```

If you want to group the replicates values by treatment.
```
Do you want to group your results by treatments? (means of all replicates of
each treatment)

1: Yes
2: No
1
```
If you want to do statistical analysis.
```
Do you want to do statistics over your data and get mean, sd, and pvalues?

1: Yes
2: No
2
```
If you want to scale the data for the statistical analysis.
```
Do you want scale data for doing stats?

1: Yes
2: No
2

Let's classify your data!


GROUPING VARIABLES ACCORDING TO MAPMAN

Single thread computing. It may take a
while...


Out of  1228 initial variables,  0 have been found to be empty and dropped from the analysis
mapman_group: done!
Press [enter] to continue


Output object name was not set by user. Employing default name:
mydataset_preprocessed_mapman


mydataset_preprocessed_mapman has been exported successfully to your global environment

Do you want to save MapMan results in .xlsx?

1: Yes
2: No

```
Once the analysis is done, you will aks if you want to plot the results.
```
Do you want to plot your mapman analysis?

1: Yes
2: No
1
```
The kind of plot and other plot features.
```
Which type of plot do you want to try?

1: bar
2: pie
3: heatmap
1

Do you want to logscale Y axis?

1: Yes
2: No
1

Do you want to add error bars?

1: Yes
2: No
1
```
Finally, you will ask if you want to save the plot in .pdf format and to try another type of plot.
```
Do you want to save the plot?

1: Yes
2: No
2
```
```
Do you want to draw any other plot?

1: Yes
2: No
2

Mapman_Wizard: Duty Accomplished.
Session log, 200421_0012_MapmanLog.txt has been saved in your working directory:
/Users/lvall/processomics
```
## Using the independent functions

### kmeans_analysis() and kmeans_plot()

K-means clustering can be obtained in pRocessomics via the function `kmeans_analysis()` as displayed below:
```
**Source code**
kmeans <- kmeans_analysis(
  datalist = uvdataset_preprocessed,
  annotation = NULL,
  initialrow = 1,
  initialcolumn = 2, 
  treatment1col = 1,
  treatment2col = 1,
  treatment = 1,
  omiclevel = "proteome",
  scalation = 2,
  clusters = c(10,20),
  show.elbow.plot = FALSE
)
```
Arguments:
* `datalist` List with different preprocessed omic levels. POL class object.
* `annotation` Character, unquoted name of annotations object, an object generated by `importannotation()` function of class "annot".
* `initialrow` First row of numeric data within datasets.
* `initialcolumn` First column of numeric data within datasets.
* `treatment1col` Column number in which treatment 1 is indicated.
* `treatment2col` Column number in which treatment 2 is indicated (if applicable). If there is only one treatment indicate the same column as treatment1col.
* `treatment` numeric. Set 1 to split the dataset according to treatment1, 2 to split the dataset according to treatment 2 and 3 to split the dataset according to the combination of both treatments.
* `omiclevel` Character vector indicating the quoted name or names of the omiclevel(s) to be analyzed.
* `scalation` Numeric, indicating the type of scaling method to be applied to the data Available scaling methods for k means analysis are: 
  * scaling but not centering <- 1
  * scaling and centering <- 2 
  * column scaling expressed as decimal <- 3 
  * row scaling expressed as decimal <- 4
* `clusters` Vector (length 2) indicating the maximum and the minimum number of cluster to test.
* `show.elbow.plot`	Boolean indicating whether elbow plot is desired to be displayed.

**Source code**
```
# K-means heatmap
kmeans_plot(
  kmeansobject = kmeans,
  clusternumber = 20,
  plottype = "heatmap",
  fontsizes = c(14,10,16,12)
)
```
**Expected output**
![](https://github.com/Valledor/pRocessomics/blob/master/img/7.kmeans_heatmap_proteome.png)
![](7.kmeans_heatmap_proteome.png)

**Source code**
```
# K-means cluster
kmeans_plot(
  kmeansobject = kmeans,
  clusternumber = 20,
  plottype = "kmeansclust",
  fontsizes = c(14,10,16,12)
)
```
**Expected output**
![](https://github.com/Valledor/pRocessomics/blob/master/img/7.kmeans_kmeansclust_proteome.png)
![](7.kmeans_kmeansclust_proteome.png)

Arguments:
* `kmeansobject` List containing kmeans analysis result generated with `pRocessomics::kmeans_analysis()`.
* `clusternumber` Numeric. Number of clusters to be represented. Note that the number of clusters has to be concordant with the respective analysis. If set to NULL or not declared and selected plottype is kmeansclust all calculated plot will be displayed and in the case of heatmap plottype all variables wiil be displayed as heatmap rows.
* `plottype` Character. Class of the plot to display available options are kmeansclust and heatmap.
* `fontsizes` Vector (length 4) containing the font sizes to be used in the plot.


