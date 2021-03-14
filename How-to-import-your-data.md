## Introduction
pRocessomics is intended to work with massive data from label-free proteomic (generated employing MaxQuant, ProteomeDiscoverer, ...), metabolomic (mzMine, ProgenesisQI, ...), transcriptome (NGS, qPCR), physiology, and phenotype datasets. At this moment, pRocessomics will only handle numerical (continuous) variables, being unable to process categorical.

On this page, you will learn how to import your datasets and your annotations files (optional).

## Importing datasets
The first problem that new users face when using bioinformatic tools is introducing their data in the script/program/... To ease this problem pRocessomics has a built-in function to import data directly from an excel file. This function is called **importfromexcel**. This function creates a dataset list to be further used in pRocessomics, and also perform some initial quality and consistency checks. If data is not OK it will give the user some hints to correct it.

The best/quickest approach to prepare your data to be used in pRocessomics is to download a template or an example file and prepare your data in the same way. 
* [Download template file](https://github.com/Valledor/pRocessomics/raw/master/datasets/datasettemplate.xlsx)
* [Download Pinus UV stress response dataset](https://github.com/Valledor/pRocessomics/raw/master/datasets/uvdataset.xlsx) (Pascual et al. 2017. Molecular & Cellular Proteomics 16 (3), 485-501)
* [Download Nitrogen deprivation dataset](https://github.com/Valledor/pRocessomics/raw/master/datasets/ndataset.xlsx) (Valledor et al. 2014. Biotechnology for biofuels 7 (1), 171)

Please, consider that if you want to use this parser the different omic levels within your dataset (from 1 to n) must be integrated into the same Excel file, with one sheet per level. Each Excel sheet should be named with the name you want to give to each omic level. 

As a golden rule: cases (samples) data will be in rows, while variables will be in columns. The first column must indicate the name of the cases or samples, these names should be the same across the different omic levels. All omic levels should have the same number of cases (this is a current limitation of this package). We recommend that the second and third columns will correspond to the different treatments you applied to your data. Most of the time you will only need one column since only one treatment/factor was tested. Immediately after these columns, variables (proteins, metabolites, RNAs, ...) should be indicated. We strongly recommend that you employ protein, metabolite, gene, ... accessions instead of definition or description for naming variables. Later you will be able to upload an annotation matrix to get the most of your data.

With an Excel file, properly formatted, importing data is trivial since we have developed an interactive wizard that does the job. First, run the function. It has only one argument, the name you want to give to your dataset, but if it is not present it will ask you for one.

```
importfromexcel()
Please provide a name for your dataset (not numeric: 123 -> wrong; 123a -> good) and press [enter]: mydataset
```
After pressing enter a dialog window will appear to choose the file with the dataset. Select the file you want and press "Open". Please **do not** use double click for selecting the file. Just afterward importfromexcel() will read your file and show you a portion to define some useful information to characterize the structure of your table, and also perform some checks to ensure data structure is OK:
```
Below you will find a small portion of your dataset so you can easily
check which is your starting row, starting column, and treatment
columns.
          Col 1     Col 2             Col 3             Col 4             Col 5
         Sample Treatment          X6093823        X205829383        X383167485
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
Once tables are read, importfromexcel() will automatically remove empty columns (variables with no data), and check if rows are also blank. The function will also remove all rows from 1 to the row with the first case. If everything is OK you should get `Job Finished!` message. Furthermore, a file with information about the experiment will be created with the name of the dataset and the suffix `_dsettings`

If something goes wrong you should get a detailed error message with some suggested solutions:
```
TABLE ERROR: Error in case names in proteins metabolites dataset(s).

Hint: Case (sample) names should be indicated in the first column of each table, furthermore, these names should be the same across datasets. Cases should also have the same order on all sheets.
```

Obviously, you can also do that in a hard way. In this case, you can import the different tables of your different datasets creating a list. The list should be named. It is not necessary to create `_dsettings`file by yourself, it will be created when using `preprocessing_wizard()`.
```
 mydatalist <- list("proteins" = table1, "metabolites" = table2, ... )
```

## Importing annotations
pRocessomics can automatically import annotation files generated by Mercator ([Mercator](https://mapman.gabipd.org/es/app/mercator)) by a built-in function called `importannotation`. This function creates a table that will be later used for grouping and plotting proteins. Multiple annotations per entry are allowed (i.e. protein that can be in two pathways, common metabolite, etc).
pRocessomics can also import custom annotations, but please be sure you have at least four columns corresponding to gene/transcript/protein/metabolite identifier, its name or description, pathway name or code, and pathway description. 
* [Download Pinus UV stress response dataset annotations](https://github.com/Valledor/pRocessomics/raw/master/datasets/mercator.results_uvdataset.xlsx) (Pascual et al. 2017. Molecular & Cellular Proteomics 16 (3), 485-501)
* [Download Nitrogen deprivation dataset annotations](https://github.com/Valledor/pRocessomics/raw/master/datasets/mercator.results_ndataset.txt) (Valledor et al. 2014. Biotechnology for biofuels 7 (1), 171)

If you execute `importannotation` you will enter a verbose mode. For this example, we will use mercator.results_uvdataset:

### MERCATOR source
```
importannotation()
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
```
pRocessomics automatically reads the environment and suggest you a list of datasets that probably are the source for the annotations file you are uploading. If this is true, you only need to select the name of the dataset, else you can give the name you want selecting "none of the above". You can always change annotation names.
```
We have detected the following dataset(s) in the current environment. Please enter the number of the dataset matching these annotations and press[enter]:

1: mydataset
2: none of the above

Selection: 1

Annotations were automatically named as "mydataset_annot".

Do you want to change that name?

1: Yes
2: No

Selection: 2

Annotations will be now filtered. All unnecessary entries will be removed, keeping only those entries corresponding to variables present in the dataset
Press [enter] to continue

We have detected 44 duplicated cases in your annotation table
```
As you can see above, there are 44 duplicities in our dataset. This means that you have more than one annotation per variable. You can choose either to keep all annotations or select which annotation is the best. This selection is performed case by case, so maybe it is not very useful if the number of duplicates is high. In this case, if you want to keep only one annotation per variable, we recommend preprocessing your annotations file prior to importing.
```
Do you want to manually choose each annotation (yes) or keep duplicates (no)? (Yes/no/cancel) n
1: Yes
2: No

Selection: 2
keeping duplicates

Please note that "mydataset_annot" has been saved in global environment

```
You can now export the curated annotations to an Excel file.
```

Do you want to export the filtered annotations?

1: Yes
2: No

Selection: 2

Job finished!
```

### Custom
As mentioned previously, pRocessomics can also import custom annotations. 
```
###########################################################################################
#                        Welcome to pRocessomics annotation parser                        #
###########################################################################################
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

Selection: 2


Please select file with annotations (xls, xlsx, or txt).


Press [enter] to open the window (note that it can be opened behind this window)
```
The user must have at least four columns corresponding to gene/transcript/protein/metabolite identifier.  We recommend naming them as IDENTIFIER (character), DESCRIPTION (character), CODE/PATHWAY CODE (numeric), and CODE/PATHWAY DESCRIPTION (character).
* IDENTIFIER.
* DESCRIPTION.
* CODE/PATHWAY CODE.
* CODE/PATHWAY DESCRIPTION.
```
Automatic parsing is not implemented for custom annotation tables.

Semi-automatic approach. Annotation tables should have four (4) columns with specific 
information. Please make sure that at least following columns are available in your data 
input. You need to have columns with:
	a: Variable identifier (character);

	b: Variable description (character);

	c: bin/group/pahtway code (numeric);

	d: bin/group/pathway description (character)

New names:
* `` -> ...1


Below you will find the column names of the input table data.

Please provide answers to the following questions:

Select the number of the column containing variable identifiers and press [enter]:

1: ...1
2: IDENTIFIER
3: DESCRIPTION
4: BINCODE
5: NAME

Selection: 
Enter an item from the menu, or 0 to exit
Selection: 2

Select the number of the column containing variable descriptions and press [enter]:

1: ...1
2: IDENTIFIER
3: DESCRIPTION
4: BINCODE
5: NAME

Selection: 3

Select the number of the column containing group codes (pathways, ...) or group-name 
references and press [enter]:

1: ...1
2: IDENTIFIER
3: DESCRIPTION
4: BINCODE
5: NAME

Selection: 4

Select the number of the column containing group name descriptions and press [enter]:

1: ...1
2: IDENTIFIER
3: DESCRIPTION
4: BINCODE
5: NAME

Selection: 5
```
Once again, pRocessomics automatically reads the environment and suggests you a list of datasets.
```
We have detected the following dataset(s) in the current environment. Please enter the number 
of the dataset matching these annotations and press[enter]:

1: uvdataset
2: none of the above

Selection: 1

OK, this is a new dataset. Please provide a name for your annotations (not numeric: 123 
-> wrong; 123a -> right) and press [enter]: 

uvdataset_annot_custom

We have detected 52 duplicated cases in your annotation table
```
As you can see above, there are 52 duplicities in our dataset. This means that you have more than one annotation per variable. You can choose either to keep all annotations or select which annotation is the best.
```
Do you want to manually choose each annotation (Yes) or keep duplicates (No)?

1: Yes
2: No

Selection: 2
keeping duplicates

Please note that "uvdataset_annot_custom" has been saved in global environment
```
You can now export the curated annotations to an Excel file.
```
Do you want to export the filtered annotations?

1: Yes
2: No

Selection: 2

importannotation: Duty Accomplished.
Session log, 201216_1029_ImportAnnotLog.txt has been saved in your working directory: 
C:/Users/crist/Documents
```
