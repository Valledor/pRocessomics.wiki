## Introduction
A Venn diagram uses overlapping circles or other figures to illustrate logical relationships between two or more sets of elements. For the management of omic data, you can use it to see which variables are exclusive to a treatment, or which are shared between different treatments. This is a very useful approach for qualitative analysis.

### Using the wizard
Using pRocessomics wizard for doing a Venn analysis over your dataset is as simple as typing:
```
Venn_diagram_wizard()
```
This wizard only requires a processed omics list object, POL. Don't worry this object is created after finishing preprocessing wizard. Then, you only need to carefully read screen messages and follow instructions until finishing. In the end, you will be able to export plots and outputs. Typical wizard session is illustrated at the [bottom of this page](#-Typical-Venn_diagram_wizard()-session).
```
#######################################################################################################################
#                                     Welcome to pRocessomics Venn Diagram Wizard                                     #
#######################################################################################################################

This wizard is aimed to guide you for ploting Venn Diagrams and generate information about qualitative differences
found in your dataset(s). Please read 'https://github.com/Valledor/pRocessomics/wiki/venn' before continuing

If you have preprocessed the data by yourself please change the class of your datalist to 'POL' before proceeding.
But do it at your own risk, no data structure and quality check will be performed. We strongly recommend using
pRocessomics import, annotation, preprocess and transform functions.

Press [enter] to continue...

We have detected the following datasets available. Please enter the number of the dataset do you want to process and
press [enter]. If your dataset is not listed please exit pressing [esc] and re-import your data.

1: nds_preprocessed
2: nds_t_preprocessed

2
You have selected nds_t_preprocessed dataset. This dataset has the following omic levels:

Proteome Metabolome GrowthPhys
Importing dataset settings from global environment

Initialrow: 1 	Treatment1 column:  1 	Treatment2: NA 	Initialcolumn:  2

Selected Treatment: 1

Do you agree employing these dataset settings?

1: Yes
2: No


Please select the omic level(s) you want to include in analysis:

1:   Proteome
2:   Metabolome
3:   GrowthPhys

Enter one or more numbers separated by spaces, or an empty line to cancel
1 2

Please select presence threshold. Select the minimum number of non-zero values per treatment to consider this
variable as present. Since you have 4 replicates please introduce a number between 1 and 4 and press [enter].

Out of  814 initial variables,  0 have been found to be empty and dropped from the analysis
 7 variables have been removed from the analysis, as were not in at least of 2 replicates in any treatment.

A Venn plot summarizing your data has been plot. The different groups employed to draw this plot will be available
in nds_t_preprocessed_VennGroups. Press [enter] to continue.

nds_t_preprocessed_VennGroups has been saved in global environment.

Do you want to save and export tables and plots?

1: Yes
2: No

Saving...

EXPORTING VENN TABLES AND PLOTS

A single core will be used. It may take a while...


Generating and saving Venn diagram associated table.

Done!
```
In the working directory is going to save the .xlsx file and file that contains all the wizard dialoge and the answered questions.
```
Plot and table saved in your working directory, C:/Users/lvall/processomics/processomics, as
200417_2143_venn_plot.pdf and 200417_2143_venn_results.xlsx .

Venn_Wizard: Duty Accomplished.
Session log, 200417_2140_VennWzrdLog.txt has been saved in your working directory:
C:/Users/lvall/processomics/processomics
```

pRocessomics currently can generate circles plot (four or lower number of treatments; left on the image below) or sunburst plots (for more than four treatments; right on the image below).

![](https://github.com/Valledor/pRocessomics/blob/master/img/6.venn.png)

### Understanding Outputs
Graphical output is the most visual interpretation of this analysis. However pRocessomics also generates a table with the different groups and the variables within. This is very useful if you want to see which variables are shared between treatments, or characteristic of a specific set of samples. These data are available within vennanalysis output ($data).

|Groups|frequency|variables|
|----|----|----|
|T0|20|Pp121321,Pp237261,Pr932100,...
|T5|22|Pt000231,Pp231231,At5g49760,...
|T0-T5|26|...
|...|

## Using the independent functions
### venn_analysis() and venn_plot()
The wizard make easy single Venn analyses, however if you want to directly call the functions you can use `venn_analysis()` to generate vennanalysis objects, and then `venn_plot()` for plotting. Tables and images can be exported with `export_table()` and `export_plot()`. See code below for a naive example, and package help for more information.

**Source code**
```
myvenn_analysis <- Venn_analysis(
    datalist = mydata_preprocessed,
    initialrow = 1,
    initialcolumn= 2,
    treatment1col = 1,
    = omiclevel = "all",
    threshold = 3
)
```
**Expected output**
```
Out of  1357 initial variables,  0 have been found to be empty and dropped from the analysis
 114 variables have been removed from the analysis, as were not in at least of 3 replicates in any treatment.
```
Also, you can export the result table.
```
export_table(
    result_list = myvenn_analysis,
    filename = "myvenn_analysis.xlsx"
)
```
Arguments:
* `datalist` List with different preprocessed omic levels. pRoDS class object.
* `initialrow` First row of numeric data within datasets.
* `initialcolumn`	First column of numeric data within datasets.
* `treatment1col`	Column number in which treatment 1 is indicated.
* `treatment2col`	Column number in which treatment 2 is indicated (if applicable). If there is only one treatment indicate the same column as treatment1col.
* `treatment`	numeric. Set 1 to split the dataset according to treatment1, 2 to split the dataset according to treatment 2 and 3 to split the dataset according to the combination of both treatments.
* `omiclevel`	Vector containing the name/s of omics layers to be analyzed
* `threshold` Numeric indicating the minimum cases in which a variable has to be different to 0 to be taken into account.

**Source code**
```
myvenn_plot <- Venn_plot(
    datalist = myvenn_analysis,
    Euler.dist = TRUE,
    alpha = 0.5,
    num.cex = 3,
    font.cex = 3
)
```
Arguments:
* `datalist` An object of class "vennanalysis" provided by `Venn_analysis()` function.
* `Euler.dist`	
Boolean indicating whether to draw Euler diagrams when conditions are met or not (Venn Diagrams with moveable circles).
* `alpha` Number giving the alpha transparency of circle areas.
* `num.cex`	Number indicating the size of the numbers ploted.
* `font.cex` Number indicating the size of the font depicting the treatments/categories.

And, you can export the plot.

**Source code**
```
export_plot(
    plot_object = myvenn_plot,
    filename = "myvenn.pdf",
    width = NULL,
    height = NULL,
    cutoff = NULL
)
```