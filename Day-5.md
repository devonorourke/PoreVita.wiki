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

This example follows the same basic code outlined in the earlier tutorial, but expands on a few bits of code to enhance the figure.  
- We've added a black outline to help distinguish between the unique taxonomic Classes within each bar  
- We've added x and y-axis labels, a legend label, and a title  

As before, you can analyze any taxonomic level by replacing the `fill = Class` value in the code (below) with any other level (`Phylum`, `Order`, `Family`, `Genus`, or `Species`). Beware that beyond the `Order` level the number of unique taxonomic classes gets really big. You can turn off showing the legend entirely to make the plot work out (I'll show you that in the next example). Likewise, you can investigate a different independent variable like `TissueType` or `Location` instead of `dogID` too (I'll do that in the next example also).  

```
bp <- ggplot(alldata, aes(dogID))
bp + geom_bar(aes(fill = Class),colour="black") +
  labs(x = "Name of Dog",
       y = "Number of Observations",
       title = "Taxonomic Class Abundance Observed across all \nSamples Detected by Nanopore Sequencing",
       fill = "Taxonomic Class") +
  theme(legend.position = "bottom")
```  

![](https://raw.githubusercontent.com/devonorourke/PoreVita/master/images/dogID_by_taxClass.png)


## Tissue Type by taxonomic Family  
As mentioned above, we can analyze something other than the `dogID` by replacing the `aes(dogID)` term with a different independent variable. In addition, we can focus our taxonomic level to something other than `Class` by substituting in a different taxonomic level. We'll do both things here, focusing on how the tissue type influences the various Family-level taxons we observe. Because there are **a lot** of unique Family taxonomic names in the plot (21!), we're going to substitute the default color scheme used with a palette that is better for such a complex visualization (that's the `scale_fill_manual` command; if you're wondering how we selected those specific colors, the very first line of the code with all the funny looking number/letter combinations are specifying the exact colors we want in our palette.  

```
tol21rainbow= c("#771155", "#AA4488", "#CC99BB", "#114477", "#4477AA", "#77AADD", "#117777", "#44AAAA", "#77CCCC", "#117744", "#44AA77", "#88CCAA", "#777711", "#AAAA44", "#DDDD77", "#774411", "#AA7744", "#DDAA77", "#771122", "#AA4455", "#DD7788")
bp <- ggplot(alldata, aes(TissueType))
bp + geom_bar(aes(fill = Family),colour="black") +
  labs(x = "Name of Dog",
       y = "Number of Observations",
       title = "Taxonomic Family Abundance Observed across all \nTissue Samples Detected by Nanopore Sequencing",
       fill = "Taxonomic Family") +
  theme(legend.position = "bottom") +
  scale_fill_manual(values=tol21rainbow)
```

![](https://raw.githubusercontent.com/devonorourke/PoreVita/master/images/tissueType_by_taxFamily.png)

## Treemap

Treemaps are similar to pie charts in that the area of the object is divided by some quantity. In the case of our dataset, the number of observations of a particular taxonomic level is what's being counted, so the more of that kind of taxonomic level, the larger the area that is represented in the plot. Unlike pie charts, you can next levels of taxonomy and scale those boxes accordingly; thus you can represent and compare multiple levels of taxonomy in a single chart. See [this link](https://cran.r-project.org/web/packages/treemap/treemap.pdf) for the package used to generate the following plot.  

This kind of data visualization can be really useful when you have nested data like our taxonomic dataset here. To produce the following plot you'll need to install another package called `treemap`. The basic syntax of the following argument that you'll be able to manipulate right away is the number of (taxonmic) levels you want to nest - in the example code and plot below we are just using two levels (`Phylum` and `Family`), but you could substitute those to be some other pair (say `Class` and `Genus`); what's really crazy is you can nest as many levels as you want - you could go totally crazy and change the following code to say  `index=c("Phylum","Class","Order","Family","Genus","Species")` and it would produce nested boxes at all taxonomic levels where variation in our dataset exist. It'd be a big mess though! Finally, you'll notice we're actually modifying our underlying data.frame object `alldata` too. The reason for this is that the program needs to keep track of some quantitative data, so we're just appending a "count" of `1` to scale the boxes size equal to the number of observations at each taxonomic level.  

```
install.packages("treemap")    ## run this just once
library(treemap)

tol21rainbow= c("#771155", "#AA4488", "#CC99BB", "#114477", "#4477AA", "#77AADD", "#117777", "#44AAAA", "#77CCCC", "#117744", "#44AA77", "#88CCAA", "#777711", "#AAAA44", "#DDDD77", "#774411", "#AA7744", "#DDAA77", "#771122", "#AA4455", "#DD7788")

alldata$counts <- 1   # add quantity for Treemap to count

treemap(alldata,
        index=c("Family", "Phylum"),
        vSize="counts",
        type="index",
        palette = tol21rainbow,
        position.legend = "right",
        fontsize.legend = 8,
        title = "Proportion of taxonomic Family of microbes detected by \nNanopore sequencing, grouped by taxonomic Phyla",
        title.legend = "Taxonomic Family",
        fontsize.labels = 0) ```

Personally I don't like this specific output. Too messy; including labels makes it more confusing. I'd avoid this one, but wanted to show you how to build it.  

![](https://raw.githubusercontent.com/devonorourke/PoreVita/master/images/treemap_PhylumByClass.png)  

## 