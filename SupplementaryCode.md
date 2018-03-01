# Supplementary Code: 

## From MinION raw sequence data to demultiplexed .fastq files:
```
```

## Assigning taxonomic identity via SINTAX:  
```
```

## From SINTAX tabbed output to R data-frame:  
```
# install packages
install.packages("data.table")
install.package("tidyr")
install.packages("stringr")

# load libraries
library(data.table)
library(tidyr)
library(stringr)

# load data sets from Github
allsintax.df <- fread('https://raw.githubusercontent.com/devonorourke/PoreVita/master/data/sintax_output.txt', header = F)  # output from SINTAX
meta.df <- fread('/Users/do/Documents/PoreVita2018/sample_metadata.csv')  ## Add Metadata info from Google Doc

# data wrangling:
colnames(allsintax.df) <- c('barcodeID', 'allTaxInfo','strand', 'filtTaxInfo')
allsintax.df$strand <- NULL
allsintax.df$phinchID <- allsintax.df$barcodeID   ## used to merge with `meta.df` column 
allsintax.df$phinchID <- gsub(".*=","",allsintax.df$phinchID)   ## reformats string to delete everything up to and including equal symbol

alldat.df <- merge(allsintax.df, meta.df)   ## merge metadata with SINTAX taxonomy data

alldat.df$barcodeID <- NULL
alldat.df$allTaxInfo <- NULL
alldat.df <- separate(data = alldat.df, col = filtTaxInfo, into = c("Kingdom", "Phylum", "Class", "Order", "Family", "Genus", "Species"), sep = ",")  ## split taxonomy data into separate columns

rm(meta.df, allsintax.df) ## cleanup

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
```