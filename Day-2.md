# QOTD: 
_Is what you see what you got?_  

# Agenda

0. Nanopore progress with EPI2ME    
1. Extract our own DNA
2. Complete AWS EC2 [comp-tut2]() - baby steps into cloud computing   
3. Scientist of the day: [Dave Plachetzki](http://www.unh.edu/plachetzki-lab/)  
4. Q & A  

# Part 0 - How's our run going?
At this point sequencing should have proceeded for about 24 hours - how are we doing? Consider:  
- are there similar number of reads per barcode?  
- are we getting similar types of taxonomic features per dataset?  
- what about the flow cell itself... restart the run? add more library?  

# Part 1 - Molecular techniques
Though we can't recapitulate the exact protocol I used in isolating your bacterial swabs, we can certainly try extracting some DNA using the same principles. There are dozens of ways researchers might extract DNA from their source material, yet no single technique is universally optimal. This is largely because there isn't one kind of cell or tissue type, and every extraction protocol is tailored to be optimized (or balances tradeoffs) to maximize DNA yield of their target tissue. Nevertheless, most extraction protocols follow a similar workflow:  

i. **obtain tissue** -->  
ii. **get cells into suspension** -->  
iii. **lyse cells** -->   
iv. **denature proteins** -->  
v. **separate protein from nucleic acid(s)** -->  
vi. **isolate DNA**

We're going to follow a scaled-down version of [Josh Quick's protocol](https://www.protocols.io/view/ultra-long-read-sequencing-protocol-for-rad004-mrxc57n) (itself a modified version of a classic Sambrook protocol). The instructions for the procedure we're using [available here](https://github.com/devonorourke/PoreVita/wiki/DNA_extraction_protocol).  

# Part 2 
Now that you're masters of the command line, we're going to up our game and take our game to the next level - to the cloud. Rather than using your own computer's hardware and software to carry out the analyses, we're going to _rent_ computers available online. We'll add in some new Bash tricks, learn how to install and update programs, look at the structure of file types we'll be generating once our Nanopore data is ready for analysis... all from the command line. See [comp_tut2]() for complete details. 

# Part 3 
Questions for Dave?  

# Part 4 
Questions and comments thus far in the course? 