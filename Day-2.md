# Agenda

0. For non-Mac users, install [MobaXterm](https://mobaxterm.mobatek.net/) (note this may have been done prior to class).  
1. Molecular technique: DNA extraction and quantification  
2. Introduce command line tools and complete [Tutorial-1] below. 
3. Discussion topic: _what you see isn't necessarily what you got_  

# Part 0 - You non-Mac enthusiasts...
Step 1. Do you have a Mac? If yes, you're done (lucky!), go to # Part 1 below. If no, go to Step 2.
Step 2. Apologies PC people... this extra work you're doing is my fault. Because I'm highly unfamiliar with how a Windows machine functions, I'm asking that all users with PCs download [this free software](https://mobaxterm.mobatek.net/download-home-edition.html) from MobaXterm. What this software will allow us to do is use a common computer language as a class. PCs and Macs just don't speak the same language, so think of this software as a way to speak like an Apple machine without _buying_ an Apple.  

Like most software you install on your computer, you'll be asked to download the file (any location is fine). It's going to download a `.zip` file (probably to your `Downloads` folder, so open up a Windows Explorer window and then double click on the `.zip` file. This should automatically unzip the package and get you to the point where you just install the program by clicking through the default options like any old program install. Once it's installed, try to open the program and see if an application that [looks like this](https://mobaxterm.mobatek.net/demo.html) opens up. Everything working? That's it - you're done! On to Part 1.

# Part 1 - Molecular techniques
Though we can't recapitulate the exact protocol I used in isolating your bacterial swabs, we can certainly try extracting some DNA using the same principles. There are dozens of ways researchers might extract DNA from their source material, yet no single technique is universally optimal. This is largely because there isn't one kind of cell or tissue type, and every extraction protocol is tailored to be optimized (or balances tradeoffs) to maximize DNA yield of their target tissue. Nevertheless, most extraction protocols follow a similar workflow:  

i. **obtain tissue** -->  
ii. **get cells into suspension** -->  
iii. **lyse cells** -->   
iv. **denature proteins** -->  
v. **separate protein from nucleic acid(s)** -->  
vi. **isolate DNA**

We're going to follow a scaled-down version of [Josh Quick's protocol](https://www.protocols.io/view/ultra-long-read-sequencing-protocol-for-rad004-mrxc57n) (itself a modified version of a classic Sambrook protocol). The instructions for the procedure we're using [available here](https://github.com/devonorourke/PoreVita/wiki/DNA_extraction_protocol).  

Because there are a few steps where samples are incubating, we'll jump into and out of this procedure and start up with the bioinformatic section of the class - part 2, below.  

# Part 2 - Using computers to compute
We're going to use our computers a bunch in this workshop to process data. We're going to shift our attention from software that is generally familiar to most computer users - the point an click Graphical User Interfaces (GUIs) we often use for things like word processing, data organization in spreadsheets, and viewing information on the internet. Instead, we're going to use computer programs that are likely quite unfamiliar to most students, because they deprive you of your mouse and any ability to click on icons to do a job - most work is completed from a single, boring looking screen called a _console_, typing commands to that _console_ along the _command line_ (thus these kinds of programs are called Command Line Interfaces (CLIs)). What are the advantages and disadvantages of GUIs vs. CLIs? ... Just Google that and you'll see it's an endless debate.  

Here's the relevant: why are _we bothering_? Because **we have to**. There are no programs to do what we need to do in a GUI format. All that exist are in CLI format. It's that simple, and it's often the case in the various scientific communities that highly specialized fields generate highly specialized software; quite often (but not always), this software comes in the form of a CLI.  

To do this, you're going to have to get at least a little bit familiar with a terminal emulator - a.k.a. console. This is the piece of software that will make your parents nod whimsically (or run fearfully). It's the super low-tech-looking (but not actually low tech!) piece of software on every computer that acts as the platform which you communicate directly to your computer without clicking anything - just by typing. If you've never used it, it seems really strange. If you have used it before, it seems strangely amazing. However, depending on your OS (Operating System) of choice, you communicate with your console using different languages - in other words, 'speaking' with a Windows machine is executed differently than with a Mac. We're simplifying this problem in this course by following a UNIX-styled syntax, and forcing Windows users to install a third-party application that can effectively translate their Windows syntax into UNIX on the fly. Let's get going, starting with our [first tutorial]().
