## Introduction
Algo de introduccion sobre heatmaps, y k means
y enlazar con 2 lineas de lo que es mapman

## Variable clustering
### Heatmaps
lalalalalal
### K-means
lalalalalaal

## Functional classification - MapMan
Using pRocessomics wizard for doing a light functional analysis based on MapMan is quite simple:

```
> mapman_wizard()
```
You only need a dataset, in form of processed omic list (POL)  and MapMan-based annotations. Getting this annotations is quite easy, you only need to upload your sequences to [Mercator tool](https://plabipd.de/portal/mercator-sequence-annotation).

This wizard allow you to simply analyze your data individually or grouped by treatments. In this case you can also perform statistics for defining which functional bins were up or down regulated during your assay. You will be able to plot data in form of pie or bar plots, which are interactive (you can zoom in and out), and heatmaps (see image below).

![](https://github.com/Valledor/pRocessomics/blob/master/img/mapman.png)
Plots and related tables can be exported at the moment using the wizard, or later employing export_plot() and export_table(). Typical wizard session is illustrated at the [bottom of this page](###-mapman_wizard()).

For more versatility you can use mapman_group() for doing the analysis, and mapman_plot() for visualizing results. See man pages for more detailed information about their use.


## Typical Wizard sessions

### mapman_wizard()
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

Define the minimum number of variables required for considering a MapMan
category (default = 1) and press [enter].
1

Do you want to group your results by treatments? (means of all replicates of
each treatment)
1: Yes
2: No
1

Do you want to do statistics over your data and get mean, sd, and pvalues?
1: Yes
2: No
2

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


Do you want to plot your mapman analysis?
1: Yes
2: No
1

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

Do you want to save the plot?
1: Yes
2: No
2

Do you want to draw any other plot?
1: Yes
2: No
2

Mapman_Wizard: Duty Accomplished.
Session log, 200421_0012_MapmanLog.txt has been saved in your working directory:
/Users/lvall/processomics
```
