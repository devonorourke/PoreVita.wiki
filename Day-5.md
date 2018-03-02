# Overview
See the previous tutorial, [DataViz_tut1](https://github.com/devonorourke/PoreVita/wiki/DataViz_tut1), for context; all code used below assumes you also have imported the necessary R libraries and data. If not, make sure you execute this code first before using any of the subsequent code below:  

```
# install packages
install.packages("data.table")
install.packages("ggplot2")

# load libraries
library(data.table)
library(ggplot2)

alldata <- fread('https://raw.githubusercontent.com/devonorourke/PoreVita/master/data/alldata.txt')
```

Pots below are accompanied by code used to generate them. Happy coding!  

## Dog Breed by Taxonomic Class
```
bp <- ggplot(alldata, aes(Dog))
bp + geom_bar(aes(fill = Phylum))
```

## TissueType Plot

## Treemap

Treemaps are similar to pie charts in that the area of the object is divided by some quantity. In the case of our dataset, the number of observations of a particular taxonomic level is what's being counted, so the more of that kind of taxonomic level, the larger the area that is represented in the plot. Unlike pie charts, you can next levels of taxonomy and scale those boxes accordingly; thus you can represent and compare multiple levels of taxonomy in a single chart. See [this link](https://cran.r-project.org/web/packages/treemap/treemap.pdf) for the package used to generate the following plot.  

```
install.packages("treemap")    ## run this just once
library(treemap)

alldata$counts <- 1   # add quantity for Treemap to count

treemap(alldata,
        index=c("Phylum","Class"),
        vSize="counts",
        type="index")   
```

## 