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
