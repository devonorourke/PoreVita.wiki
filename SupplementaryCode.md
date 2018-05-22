# Supplementary Code: 

## From MinION raw sequence data to demultiplexed .fastq files:
```
read_fast5_basecaller.py \
--worker_threads 1 \
--input /mnt/lustre/macmaneslab/devon/poreVita/fast5s \
--recursive \
--save_path /mnt/lustre/macmaneslab/devon/poreVita/ \
--reads_per_fastq_batch 0 \
--files_per_batch_folder 0 \
--flowcell FLO-MIN106 \
--kit SQK-RAB201 \
--barcoding \
--output_format fastq
```
This produces output `workspace` directory with individual barcode subdirectories. For preliminary analysis all barcoded samples were concatenated into `all.fastq`.

## Assigning taxonomic identity via SINTAX:  
Started by downloading `USEARCH` software to assign taxonomy to sequences from site (drive5.com). Then chose reference database: multiple options available [from site](https://www.drive5.com/usearch/manual/sintax_downloads.html); we're going to be using [sintax](https://www.drive5.com/usearch/manual/cmd_sintax.html)
```
wget https://www.drive5.com/sintax/rdp_16s_v16_sp.fa.gz
gzip -d rdp_16s_v16_sp.fa.gz
```
Next - make reference database using 16S RDP fasta file
```
usearch10 -makeudb_sintax rdp_16s_v16_sp.fa -output rdp_16s.udb
```

Assign taxonomy using database
```
usearch10 -sintax all.fastq -db rdp_16s.udb -tabbedout allreads.sintax -strand both -sintax_cutoff 0.75
```

- convert output to OTUtable
```
usearch -sintax_summary sintax.txt -otutabin otutab.txt -output phylum_summary.txt -rank p
```

## From SINTAX tabbed output to R data-frame:  
```
# install packages
install.packages("data.table")
install.package("tidyr")
install.packages("stringr")
install.packages("dplyr")
if (!require("devtools")) install.packages("devtools")
devtools::install_github("sjmgarnier/viridis")

# load libraries
library(data.table)
library(tidyr)
library(stringr)
library(dplyr)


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

alldat.df <- as.data.frame(sapply(alldat.df, function(x) gsub("\"", "", x)))  # remove quotes around various taxons
colnames(alldat.df)[1] <- "barcodeID"   ## rename first column

alldat.df$Kingdom <- as.character(alldat.df$Kingdom)
alldat.df$Phylum <- as.character(alldat.df$Phylum)
alldat.df$Class <- as.character(alldat.df$Class)
alldat.df$Order <- as.character(alldat.df$Order)
alldat.df$Family <- as.character(alldat.df$Family)
alldat.df$Genus<- as.character(alldat.df$Genus)
alldat.df$Species<- as.character(alldat.df$Species)

alldat.df <- alldat.df %>% replace_na(list(Kingdom = "undefined_Kingdom",
                              Phylum = "undefined_Phylum",
                              Class = "undefined_Class",
                              Order = "undefined_Order",
                              Family = "undefined_Family",
                              Genus = "undefined_Genus",
                              Species = "undefined_Species"))

# write table to output
setwd("~/Desktop/porevita/")
write.table(alldat.df, "alldata.txt", quote = F, row.names = F, sep = "\t")
```