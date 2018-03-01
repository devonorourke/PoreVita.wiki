# Background 
To see more about what R is, start by [navigating to](https://www.r-project.org/) their main site. You'll notice that R is a computing environment; it's computer language unto itself that allows you to write an execute code to do extensive kinds of statistical calculations _and_ generate rich visualizations. In our case, we'll use the latter for this tutorial, however you could also use R to perform the statistical analyses of your dataset. For projects like ours, ecological measures of diversity, richness, etc. can all be calculated within R too.  

_In the simplest terms, R is both a massively handy calculator, and fancy picture generator._ 

R software itself not particularly amenable to first time users without much command line experience. However, R users have created a second piece of software called [RStudio](https://www.rstudio.com/) which utilizes all the amazing software in R, yet allows the user to access a graphical interface to make it all happen.  

_Thus we're going to install 2 things: **R** and **RStudio**. All of our work - all the instructions in the following tutorial - take place within **RStudio**. Let's install the two software packages next.  

# Installing R and R-studio 
## R
**Step-1** If you're reading this tutorial on the east coast, [just click here](http://lib.stat.cmu.edu/R/CRAN/)
> If you're not on the east coast, pick from your [favorite CRAN mirror](https://cran.r-project.org/mirrors.html)  

**Step-2** Select the appropriate R software
- Within that first text box (titled `Download and Install R`) select the R software appropriate for your operating system. For example, if you have an Apple machine, select `Download R for (Mac) OS X`. The following instructions depend on which path you choose: PC or Mac...
> If Mac user: This will bring you to a new page, which contains a list of _versions_ of the software. Software gets continuously updated, and we'll select the most recent version. Under the `Files:` header, select `R-3.4.3.pkg`. This will install the disk image file; proceed with installing the software as is typical for most Mac applications.  
> If PC user: You'll have to work a bit harder. Click the `Install R for the first time` link [here](http://lib.stat.cmu.edu/R/CRAN/bin/windows/base/), then on the new page click on the `Download R 3.4.3 for Windows` link. Proceed with install requests as is typical of other Windows software. 

## R-Studio
Installing R-studio requires you to navigate to their _Downloads_ page - [click here](https://www.rstudio.com/products/rstudio/download/). Scroll down on that page until you see a header for `Installers for Supported Platforms`; there will be a list of files for you to choose from, and the item to select depends on your operating system. Make sure you're selecting from the items immediately under that header; the **Mac** file should end in `.dmg` and the **Windows** file should end in `.exe`. If you've downloaded something that ends in `.gz` or `.zip`, you've downloaded the incorrect file (you've incorrectly gone under the `Zip/Tarballs` header; look up to the files under the `Installers for Supported Platforms` header).  

Open up that `.dmg` (Mac) or `.exe` (Windows) file and proceed with installation as usual; install using suggested (default) directories unless you know what you're doing (ie. know how to undo what you're doing...).  

> You may have issues with installing RStudio if you have an operating system that is a bit older. That's okay - you just need to download the version of RStudio that fits. The specific version of RStudio to run depends on the specific version of your operating system - [see this list](https://support.rstudio.com/hc/en-us/articles/206569407-Older-Versions-of-RStudio) for the archived RStudio versions (but note this won't explain which one fits your computer's operating system. You can generally figure out which software version is a match for your operating system when you download R itself (not RStudio) - the version of R you download will typically mention something about the operating system it is supported by.  

# Opening up R-studio

Once you've downloaded R and RStudio, you'll only need to open RStudio directly (from wherever you installed it; you can typically find it in your `Spotlight` icon (Mac) or `Start` taskbar (Windows)). 

## Code:
```
# install packages
install.packages("data.table")
install.package("tidyr")
install.packages("stringr")
install.packages("ggplot2")

# load libraries
library(data.table)
library(tidyr)
library(stringr)
library(ggplot2)

# load data
setwd("~/Desktop/porevita/")
allsintax.df <- fread('https://raw.githubusercontent.com/devonorourke/PoreVita/master/data/sintax_output.txt', header = F)
colnames(allsintax.df) <- c('barcodeID', 'allTaxInfo','strand', 'filtTaxInfo')
allsintax.df$strand <- NULL
allsintax.df$phinchID <- allsintax.df$barcodeID
allsintax.df$phinchID <- gsub(".*=","",allsintax.df$phinchID)

meta.df <- fread('https://raw.githubusercontent.com/devonorourke/PoreVita/master/data/sample_metadata.csv')  

# merge data
alldata.txt <- merge(allsintax.df, meta.df)

# parse data.frame `alldata.txt`
alldat.df <- alldata.txt
alldat.df$barcodeID <- NULL
alldat.df$allTaxInfo <- NULL

# split taxonomy data into separate columns
alldat.df <- separate(data = alldat.df, col = filtTaxInfo, into = c("Kingdom", "Phylum", "Class", "Order", "Family", "Genus", "Species"), sep = ",")

# edit columns to remove taxa prefix from Sintax output
alldat.df$Kingdom <- str_sub(alldat.df$Kingdom, 3)
alldat.df$Phylum <- str_sub(alldat.df$Phylum, 3)
alldat.df$Class <- str_sub(alldat.df$Class, 3)
alldat.df$Order <- str_sub(alldat.df$Order, 3)
alldat.df$Family <- str_sub(alldat.df$Family, 3)
alldat.df$Genus <- str_sub(alldat.df$Genus, 3)
alldat.df$Species <- str_sub(alldat.df$Species, 3)

# remove quotes around various taxons
alldat.df <- as.data.frame(sapply(alldat.df, function(x) gsub("\"", "", x)))

## Plots!
## for reference with ggplot, start here: http://ggplot2.tidyverse.org/reference/geom_bar.html
# barplots:
# 1. fill level == taxonomic level
# 2. x-axis == metadata of choice (breed, dogID, TissueType, etc.)
# 3. y-axis == counts

#.. introduce faceting?

## token example:
bp <- ggplot(alldat.df, aes(dogID))
bp + geom_bar(aes(fill = Phylum))


## bubble plots? ... see: https://www.r-graph-gallery.com/308-interactive-circle-packing/
# libraries
library(packcircles)
library(viridis)
library(ggiraph)
```