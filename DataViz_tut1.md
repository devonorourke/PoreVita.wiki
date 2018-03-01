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

- If Mac user: This will bring you to a new page, which contains a list of _versions_ of the software. Software gets continuously updated, and we'll select the most recent version. Under the `Files:` header, select `R-3.4.3.pkg`. This will install the disk image file; proceed with installing the software as is typical for most Mac applications.  
- If PC user: You'll have to work a bit harder. Click the `Install R for the first time` link [here](http://lib.stat.cmu.edu/R/CRAN/bin/windows/base/), then on the new page click on the `Download R 3.4.3 for Windows` link. Proceed with install requests as is typical of other Windows software. 

## R-Studio
Installing R-studio requires you to navigate to their _Downloads_ page - [click here](https://www.rstudio.com/products/rstudio/download/). Scroll down on that page until you see a header for `Installers for Supported Platforms`; there will be a list of files for you to choose from, and the item to select depends on your operating system. Make sure you're selecting from the items immediately under that header; the **Mac** file should end in `.dmg` and the **Windows** file should end in `.exe`. If you've downloaded something that ends in `.gz` or `.zip`, you've downloaded the incorrect file (you've incorrectly gone under the `Zip/Tarballs` header; look up to the files under the `Installers for Supported Platforms` header).  

Open up that `.dmg` (Mac) or `.exe` (Windows) file and proceed with installation as usual; install using suggested (default) directories unless you know what you're doing (ie. know how to undo what you're doing...).  

> You may have issues with installing RStudio if you have an operating system that is a bit older. That's okay - you just need to download the version of RStudio that fits. The specific version of RStudio to run depends on the specific version of your operating system - [see this list](https://support.rstudio.com/hc/en-us/articles/206569407-Older-Versions-of-RStudio) for the archived RStudio versions (but note this won't explain which one fits your computer's operating system. You can generally figure out which software version is a match for your operating system when you download R itself (not RStudio) - the version of R you download will typically mention something about the operating system it is supported by.  

# Opening up R-studio

Once you've downloaded R and RStudio, you'll only need to open RStudio directly (from wherever you installed it; you can typically find it in your `Spotlight` icon (Mac) or `Start` taskbar (Windows)). There are no shortage of sites that you can find explaining how to use RStudio; [R the company](https://www.rstudio.com/online-learning/#r-programming) itself has a tremendous amount of documentation, while there are many non-company tutorials out there [like this one](http://www.sthda.com/english/wiki/running-rstudio-and-setting-up-your-working-directory-easy-r-programming) and [this one](https://www.stat.ubc.ca/~jenny/STAT545A/block01_basicsWorkspaceWorkingDirProject.html).  

RStudio by default opens up 3 window panes. As you can see from the image below, you've by default opened up:  
- **2 - R console**
- **3 - Workspace and History**
- **4 - Plots and files**

![](https://raw.githubusercontent.com/devonorourke/PoreVita/master/images/rstudio.windowpanes.png)

What you want to do is open up that one missing window pane - **1 - Code Editor**- and you can do just that a number of ways:  
- With your mouse: click **File**  -->  **New File** --> **R Script**  
- Also with your mouse, just find the icon that looks like a document with a green plus sign (it's the most top-left icon on the entire RStudio window)  
- With your keyboard (fastest): differs for Mac vs. PC...  
> Mac == hold all at once `command + shift + N`  
> PC == ?? I'm unclear... someone with a PC tell me!  

If you've successfully opened up a **Code Editor** window congrats! This is where you can mess around with code and edit it; inevitably there will be bugs in your output and this is the place where you'll edit code (hence the name of the window). To get started, copy and paste the following code from this site directly into your **Code Editor** window:  

```
# install packages
install.packages("data.table")
install.packages("ggplot2")

# load libraries
library(data.table)
library(ggplot2)
```

Now use your mouse and highlight the entire block of code you just pasted in your **Code Editor** window of RStudio. To execute the code you have to do one of two things:
- Either use your mouse and click "RUN" at the top right of the **Code Editor** window, or...  
- Use your keyboard and press and hold down both `command + enter` keys (for Mac) ... what's PC??  

You should see that in the **R Console** window we have packages that are getting installed. Why are we doing this? Think of R and RStudio as a massive warehouse of books - it comes pre-packaged with lots of information to do certain tasks, but every once in a while a brilliant scientist might create a new think that is really useful but wasn't installed in your R/RStudio programs. These additional installation _things_ are called 'libraries' or `packages`; they're programs that work within the R environment to do one or many specific tasks. So to add to the analogy at the beginning, your R warehouse is getting bigger because you're adding new and interesting books (`libraries`/`packages`) that can do things your default installation didn't have.  

What were those new libraries you just installed? `data.table` is a library that does a lot of powerful stuff, but one convenient thing it can do is let you effortlessly import files from websites (rather than just from directories within your computer). That's great for us because I have a nice and tidy data set for you to access - it's a data set that contains all the taxonomic information assigned to each one of the bacterial species detected from the flowcell as well as all the associated metadata (location, dog breed, area of dog swabbed, etc.). If you're curious how I got from raw sequence data to this little spread-sheet looking dataset, see the [Supplementary Code](https://github.com/devonorourke/PoreVita/wiki/SupplementaryCode) page of this wiki. So let's get that dataset! Copy and paste this command into your **Code Editor** window, then execute the commmand:  

```
alldata <- fread('https://raw.githubusercontent.com/devonorourke/PoreVita/master/data/alldata.txt')
```

Did it work? You should see a couple of things happen: 
- A new tab should appear in the top of your **Code Editor** window (this is the new `data.frame` (for the time being, think of it as R's name for a spreadsheet) which contains all the information you'll need for your plots)
- A new item should appear in the **Workspace and History** window (top right of RStudio) which lists this data.frame, named `alldata`.  
> Hint: if you close that tab in your **Code Editor** window, you can always open it back up by clicking on the name of the object in the **Workspace and History** window.  

Check out the data.frame - what kind of information is in it? You can scroll up and down in that window just like in any old spreadsheet. However, you can't type in any of the cells. You'd have to manipulate the information in the data.frame by entering information into the **Code Editor** (or **R Console**) first. That's a big difference between using something like Microsoft Excel or Google Sheets - you don't edit R objects by clicking _on them_; you edit R objects by typing specific commands _to them_. Don't worry - you won't have to edit anything this time!  

Now we want to use that second library you installed initially - we want to use the `ggplot2` library to make really impressive visualizations. `ggplot` is a massively useful set of tools, which you can start to [read about here](http://ggplot2.tidyverse.org/). We're going to next execute some code that will produce an image by selecting some parts of our data.frame (the `alldata` object; that spread-sheet looking thing...) and plotting those bits of data in whatever fashion we tell it. Let's start really easy:  

```
bp <- ggplot(alldata, aes(dogID))
bp + geom_bar(aes(fill = Phylum))
```

What pops up? Hopefully you see an image (aka a _plot_) in the bottom right window - your **Plots and files** window. Does it look something like this?  

![](https://raw.githubusercontent.com/devonorourke/PoreVita/master/images/phylaplot_basic.png)  

Great. What's really awesome about making plots with `ggplot` (and really with scripting a process in general) is that you can tweak what seems like a fairly short few lines and immediately generate a different plot. Let's try to tweak just one word (`Phylum`) from the above code and see how the plot compares:  

```
bp <- ggplot(alldata, aes(dogID))
bp + geom_bar(aes(fill = Order))
```

Any different? What changed?  

![](https://raw.githubusercontent.com/devonorourke/PoreVita/master/images/orderplot_basic.png)  

We know all we changed was one word (`Phylum` was substituted with `Order`)... the legend title would give it away if there weren't so many different taxonomic Order's in our legend key (the legend title got pushed off screen in the screen-grab I made above). But that's it - switching up the `fill = Phylum` with `fill = Order` part of our code produces an entirely different analysis based on that taxonomic level you want. What other things could you switch up with just this variable? Anything! In the context of this type of plot, you could look quickly at the `Kingdom`, or `Phylum`, `Class`, `Order`, `Family`, `Genus`, or `Species` levels. All you'd need to do is swap that single word. Pretty neat.  

You'll notice that the only thing that did change in terms of the variables we were investigating was the legend. We don't actually change our X-axis variable (the dog name) or the Y-axis variable (the number of times that taxonomic order is detected, per dog). You could do that just as easily though. Let's see what happens if we modify the code as follows:  

```
bp <- ggplot(alldata, aes(TissueType))
bp + geom_bar(aes(fill = Phylum))
```

![](https://raw.githubusercontent.com/devonorourke/PoreVita/master/images/phyla_tissuetype.png)  

So what happens here? We've gone back to specifying `fill = Phylum`, so we know that our legend will look a lot like our first graph (in fact, the second line of the above code is identical to the second line of code used to make the first plot). What's different is the first line of code... we've substituted `aes(dogID)` with `aes(TissueType`. What changed as a result of that switch? The x-axis variable. Now, rather than investigating how my different bacteria (at the Phylum taxonomic level) we detect _per dog_, we're asking a fundamentally different question: how do the kinds of bacteria we see differ based on the _area where the swab was applied_: the dog's mouth, the gums, etc. Importantly, this can lump multiple dogs together, and in our small study we don't have a balanced design (we don't have equal number of samples that fit into each bin of our x-axis). Nevertheless, it shows the power of using this scripting style to generate plots. You've again just replaced a single word, yet generated a totally different analysis. What other kinds of words could you replace within that `aes()` argument? Any of your metadata! Substitute in any of the following terms (copy and paste from the list below): 
- `Location` 
- `Breed` 
- `StudentName` 
- `barcodeID` 
- `TissueType` 

Great - last thing to point out is that we can not only rapidly generate different kinds of analyses based on the parts of our dataset we define, but we can generate entirely different looking plots with just a minor modification or two. Here's an example that looks really familiar in code, but really different in output:  

```
bp <- ggplot(alldata, aes(TissueType))
bp + geom_bar(aes(fill = Phylum)) + coord_polar("x", start=0)
```

![](https://raw.githubusercontent.com/devonorourke/PoreVita/master/images/pie_phyla.png)  

It's exactly the same code as the previous example, but divides up the data into a pie-chart style rather than a bar chart. This goes to show that you can use _**and view**_ the same data in different ways, and some are perhaps much less effective than others.  

With that in mind, I've completed a series of templates for you to explore on a final wiki page - [Day-5](https://github.com/devonorourke/PoreVita/wiki/Day-5). Click on that link and feel free to manipulate the code as you see fit using the lessons above as your guide. The great thing with coding (in this context) is you can make as many mistakes as you like and you won't ruin your experiment. The tough thing with coding is you learn best by making mistakes, which is really frustrating at first. The following figures are accompanied by their corresponding code blocks. You can manipulate the code and compare to the graphic to see what changes to give you a sense of what each part of that code is doing. Have fun and happy coding! Thanks for a great week of class!!    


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