# QOTD 
_What do scientists do with molecular and computational tools?_  

# Agenda

1. Generate list of **goals** and **questions** for the week.  
2. Finish library prep, then prime and load library on flow cell; start sequencing 16-S library.  
3. Discuss (behind the scenes) molecular methods used to construct library.  
5. Complete first bioinformatic tutorial [comp_tut1](https://github.com/devonorourke/PoreVita/wiki/comp_tut1)  
6. Q & A  


# Part 1  
- What are we hoping to accomplish this week? 
- How are we going to do that?  
- What burning questions need to be answered *right now!*  
- What burning questions can't be answered until we're many days into our experiments?  

# Part 2 
Library prep and flow cell loading will require:  
- adding 1 uL RAP  
- thawing SQB, LLB, FLB, FLT on ice  
- removing ~ 3 uL of buffer from flow cell to get rid of air bubble  
- vortex FLB; flick FLT... spin... mix by pipetting... add 30 uL thawed and mixed FLT to FLB  
- open PrimingPort valve, adding 800 uL of FLT+FLB mix to priming port (SpotOn valve closed)... set timer for 5 minutes  
- vortex SQB and LLB, spin, mix by pipetting, 
- aliquoting 30 uL SQB to LowBind Eppy tube  
- add 25.5 uL LLB to LowBind Eppy tube  
- add 4.5 uL NFW  
- add 11 uL library  
- mix by pipetting  
- keep priming port valve open, open SpotOn port and add 200 uL of FLT+FLB mix _to PrimingPort_  
- mix by pipetting the total library ... add library drop wise to SpotOn  
- close SpotOn port, close valve
- start MinKnow scripts  
- start EPI2ME scripts  

Cross fingers, hope for high pore occupancy!  

# Part 3 
- (What) What did we just do? 
- (How) How did we get there? 
- (When) What are we doing this entire week?  
- (Why) What are we going to generate when the sequencing is done? 
- (Who) What's up with that "talk to a scientist" thing? 
- (Hunh?) Explain Q&A, daily journal entries, vlogs  

# Part 4 - First bioinformatic tutorial
Step 1. Do you have a Mac? If yes, you're done (lucky!), go to # Part 1 below. If no, go to Step 2.
Step 2. Apologies PC people... this extra work you're doing is my fault. Because I'm highly unfamiliar with how a Windows machine functions, I'm asking that all users with PCs download [this free software](https://mobaxterm.mobatek.net/download-home-edition.html) from MobaXterm. What this software will allow us to do is use a common computer language as a class. PCs and Macs just don't speak the same language, so think of this software as a way to speak like an Apple machine without _buying_ an Apple.  

Like most software you install on your computer, you'll be asked to download the file (any location is fine). It's going to download a `.zip` file (probably to your `Downloads` folder, so open up a Windows Explorer window and then double click on the `.zip` file. This should automatically unzip the package and get you to the point where you just install the program by clicking through the default options like any old program install. Once it's installed, try to open the program and see if an application that [looks like this](https://mobaxterm.mobatek.net/demo.html) opens up. Everything working? That's it - you're done!

We're going to use our computers a bunch in this workshop to process data. We're going to shift our attention from software that is generally familiar to most computer users - the point an click Graphical User Interfaces (GUIs) we often use for things like word processing, data organization in spreadsheets, and viewing information on the internet. Instead, we're going to use computer programs that are likely quite unfamiliar to most students, because they deprive you of your mouse and any ability to click on icons to do a job - most work is completed from a single, boring looking screen called a _console_, typing commands to that _console_ along the _command line_ (thus these kinds of programs are called Command Line Interfaces (CLIs)). What are the advantages and disadvantages of GUIs vs. CLIs? ... Just Google that and you'll see it's an endless debate.  

Here's the relevant: why are _we bothering_? Because **we have to**. There are no programs to do what we need to do in a GUI format. All that exist are in CLI format. It's that simple, and it's often the case in the various scientific communities that highly specialized fields generate highly specialized software; quite often (but not always), this software comes in the form of a CLI.  

To do this, you're going to have to get at least a little bit familiar with a terminal emulator - a.k.a. console. This is the piece of software that will make your parents nod whimsically (or run fearfully). It's the super low-tech-looking (but not actually low tech!) piece of software on every computer that acts as the platform which you communicate directly to your computer without clicking anything - just by typing. If you've never used it, it seems really strange. If you have used it before, it seems strangely amazing. However, depending on your OS (Operating System) of choice, you communicate with your console using different languages - in other words, 'speaking' with a Windows machine is executed differently than with a Mac. We're simplifying this problem in this course by following a UNIX-styled syntax, and forcing Windows users to install a third-party application that can effectively translate their Windows syntax into UNIX on the fly. Let's get going, starting with our first tutorial - [comp_tut1](https://github.com/devonorourke/PoreVita/wiki/comp_tut1).
