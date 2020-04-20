## Introduction

## Built in color palettes
pRocessomics has several built-in palettes, customly designed or taken from grDevices, colRColorBrewer and Viridis packages. The function select_palette() allows you to choose one of the included color palettes verbosely. You can also invert color order in chosen palette.
To run this wizard simply type this:
```
> select_palette()
```

select_palette() graphs showing selected and available palettes:

[[https://github.com/Valledor/pRocessomics/blob/master/img/palettes.png|alt=pRocessomics Palette]]


## Employing your own palettes
The function set_custom_palettes(name, newcustomvalues) allows you to modify any graphical parameter. It is very simple to use. The first argument indicate which palette you want to modify:
* Color palettes ("mapman","treatments" "levels","continuous"), as indicated above
* Symbols ("symbols"), default palette is "circle","cross","square","star","diamond" and "triangle".
* Fontsizes ("fontsizes"), a vector of length 4, with these default values (14,10,16,12) corresponding to axes labels, tick marks, title, and legend respectively.

Example of usage:

```
# We define a new palette using topo colors
> mycustomcontinuouspalette <- topo.colors(100)

# We replace current continous palette by our new palette
> set_custom_palettes("continous",mycustomcontinuouspalette)

pRocessomics custom palette.
continous has been correctly replaced.

# Now we will increase title font size up to 20
> set_custom_palettes("fontsizes",c(14,10,20,12))

pRocessomics custom palette.
fontsizes has been correctly replaced.

```
