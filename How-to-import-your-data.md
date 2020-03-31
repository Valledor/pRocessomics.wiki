pRocessomics is intended to work with massive data from label-free proteomic (generated employing MaxQuant, ProteomeDiscoverer, ...), metabolomic (mzMine, Progenesis, ...), transcriptome (NGS, qPCR), physiology and phenotype datasets. At this moment pRocessomics will only handle numerical (continuous) variables, being unable to process categorical.

In this page, you will learn how to import your datasets and your annotations files (optional).

## Importing datasets
The first problem that new users face when using bioinformatic tools is introducing their data in the script/program/... To ease this problem pRocessomics has a built-in function to import data directly from an excel file. This function is called **importfromexcel**. This function creates a dataset list to be further used in pRocessomics, and also perform some initial quality and consistency checks. If data is not OK it will give the user some hints to correct it.

The best/quickest approach to prepare your data to be used in pRocessomics is download a template or an example file and prepare your data in the same way. 
* [Download template file](https://github.com/Valledor/pRocessomics/raw/master/datasets/datasettemplate.xlsx)
* [Download Pinus UV stress response dataset](https://github.com/Valledor/pRocessomics/raw/master/datasets/uvdataset.xlsx) (Pascual et al. 2017. Molecular & Cellular Proteomics 16 (3), 485-501)
* [Download Nitrogen deprivation dataset](https://github.com/Valledor/pRocessomics/raw/master/datasets/ndataset.xlsx) (Valledor et al. 2014. Biotechnology for biofuels 7 (1), 171)

Please, consider that if you want to use this parser the different omic levels within your dataset (from 1 to n) must be integrated in the same Excel file, with one sheet per level. Each Excel sheet should be named with the name you want to give to each omic level. 

As a golden rule: cases (samples) data will be in rows, while variables will be in columns. First column must indicate the name of the cases or samples, these names should be the same across the different omic levels. All omic levels should have the same number of cases (this is a current limitation of this package). We recommend that second and third column will correspond to the different treatments you applied to your data. Most of the times you will only need one column, since only one treatment/factor was tested. Immediately after these columns, variables (proteins, metabolites, RNAs, ...) should be indicated. We strongly recommend that you employ protein, metabolite, gene, ... accessions instead of define or description for naming variables. Later you will be able to upload an annotation matrix to get the most of your data.

With an Excel file, properly formatted, importing data is trivial since we have developed an interactive wizard that does the job. First run the function. It has only one argument, the name you want to give to your dataset, but if it is not present it will ask you for one.

```
  > importfromexcel()
Please provide a name for your dataset (not numeric: 123 -> wrong; 123a -> good) and press [enter]: mydataset
```
After pressing enter a dialog window will appear to choose the file with the dataset. Select the file you want and press "Open". Please **do not** use double click for selecting the file. Just afterwards importfromexcel() will read your file and show you a portion to define some useful information to characterize the structure of your table, and also perform some checks to ensure data structure is OK:
```
Below you will find a small portion of your dataset so you can easily
check which is your starting row, starting column, and treatment
columns.
          Col 1     Col 2             Col 3             Col 4             Col 5
         Sample Treatment           6093823         205829383         383167485
Row 1 Control-1         C 0.330974271602681 0.551627114553486 0.288355529976485
Row 2 Control-2         C 0.298562088023843  0.39808278403179 0.346822251800819
Row 3 Control-3         C  0.24035928562732 0.437014137187948 0.304592017565927
Row 4    1d2h-1        2h 0.310704181881698 0.414261964840912 0.144370402662572
Row 5    1d2h-2        2h 0.292817011254695 0.390419263868094 0.136052556983632
Enter the number of the column containing sample names and press [enter]: 1
Enter the number of the column with the first treatment and press [enter]: 2
Enter the number of the column with the second treatment and press [enter] (optional, press [enter] if you only have one treatment/level): 
Enter the number of the column with the first variable (numerical, not treatment) and press [enter]:  3
Enter the number of the row with the first case (individual) and press [enter]: 1


Removing empty columns.

Job finished!
```
Once tables are read, importfromexcel() will automatically remove empty columns (variables with no data), and check if rows are also blank. Function will also remove all rows from 1 to the row with the first case. If everything is OK you should get `Job Finished!` message. Furthermore a file with information about experiment will be created with the name of the dataset and the suffix `_dsettings`

If something goes wrong you should will get a detailed error message with some suggested solutions:
```
TABLE ERROR: Error in case names in proteins metabolites dataset(s).

Hint: Case (sample) names should be indicated in the first column of each tables, furthermore, these names should be the same across datasets. Cases should also have the same order in all sheets.
```

Obviously, you can also do that in the hard way. In this case you can import the different tables of your different datasets creating a list. List should be named. It is not necessary to create `_dsettings`file by yourself, it will be created when using `preprocessing_wizard()`.
```
  > mydatalist <- list("proteins"=table1,"metabolites"=table2,...)
```

## Importing annotations
pRocessomics can automatically import annotation files generated by Mercator ([Mercator](https://mapman.gabipd.org/es/app/mercator)) by a built-in function called `importannotation`. This function creates a table that will be later used for grouping and plotting proteins. Multiple annotations per entry are allowed (i.e. protein that can be in two pathways, common metabolite, etc.)
pRocessomics can also import custom annotations, but please be sure you have at least four columns corresponding to gene/transcript/protein/metabolite identifier, its name or description, pathway name or code, and pathway description. 
* [Download Pinus UV stress response dataset annotations](https://github.com/Valledor/pRocessomics/raw/master/datasets/mercator.results_uvdataset.xlsx) (Pascual et al. 2017. Molecular & Cellular Proteomics 16 (3), 485-501)
* [Download Nitrogen deprivation dataset annotations](https://github.com/Valledor/pRocessomics/raw/master/datasets/mercator.results_ndataset.txt) (Valledor et al. 2014. Biotechnology for biofuels 7 (1), 171)

If you execute `importannotation` you will enter a verbose mode. For this example we will use mercator.results_ndataset:
```
> importannotation()
#########################################################################################
#                   Welcome to pRocessomics annotation parser                           #
#########################################################################################
This parser will automatically import annotation files generated by Mercator, .txt, (see 
https://mapman.gabipd.org/app/mercator).

Custom annotations following similar scheme can also be imported.

Annotation tables must be in txt, xls, or xlsx format.

Please check pRocessomics documentation available in man pages or check or 
https://github.com/Valledor/pRocessomics/

Press [enter] to continue...

Select the source of your annotations (write the number) and press [enter]:

1: MapMan
2: Custom

Selection: 1

Please select file with annotations from the following window (note that new window can be opened behind this window).

Press [enter] to continue

We have detected the following dataset(s) in current environment.Please enter the number of the dataset matching these annotations and press[enter]:

1: mydataset
2: none of the above

Selection: 1

Annotations were automatically named as "mydataset_annot".

Do you want to change that name?

1: Yes
2: No

Selection: 2

Annotations will be now filtered. All unnecesary entries will be removed, keeping only those entries corresponding to variables present in the dataset
Press [enter] to continue

Please note that "mydataset_annot" has been saved in your global R enviroment

Do you want to export the filtered annotations?

1: Yes
2: No

Selection: 2

Job finished!



A file produced by Mercator was detected. Starting parsing process
We have detected 918 duplicated cases in your annotation table
Do you want to manually choose each annotation (yes) or keep duplicates (no)? (Yes/no/cancel)
```
As you can see above, there are 918 duplicities in our dataset. Here we can choose to keep all annotations, or select which annotation we want to keep, case per case (not very useful if the number of duplicates is high).
```
Do you want to manually choose each annotation (yes) or keep duplicates (no)? (Yes/no/cancel) n
```
If you have previously imported a dataset using importfromexcel, annotation file will be filtered, keeping only those accessions that will be later employed. This will reduce disk use and speed up things. If you don't want to do this is OK. Select "none of the above" and you'll be asked to introduce a name for the annotation object. This object will be obviously unfiltered.
```
We have detected the following datasets available.
Please enter the number of the dataset matching these
annotations and press [enter]:
1: mydataset
2: none of the above

Selection: 1

Annotations were automatically named as  mydataset_annot 

Annotations will be now filtered, keeping only those entries present in the dataset
Press [enter] to continue

Job finished!
```

