# QOTD: 
_Is what you see what you got?_  

# Agenda

0. Nanopore progress with EPI2ME    
1. Molecular technique: PCR using 16-S primers from extracted DNA  
2. Complete AWS EC2 [Tutorial-2] - baby steps into cloud computing   
3. Scientist of the day: [Dave Plachetzki](http://www.unh.edu/plachetzki-lab/)  
4. Q & A  

# Part 0 - How's our run going?
At this point sequencing should have proceeded for about 24 hours - how are we doing? Consider:  
- are there similar number of reads per barcode?  
- are we getting similar types of taxonomic features per dataset?  
- what about the flow cell itself... restart the run? add more library?  

# Part 1 - PCR  
So we've (hopefully) isolated DNA from our spit, then rinsed away all contaminants with our ethanol washes, leaving behind pure DNA in a Tris-EDTA (TE) buffer. What's next? Well that DNA is _total_ DNA - it's the nucleic acid stripped from all cells from the tissues we sampled from: this includes DNA from any human cells as well as microbial cells (or viral, or maybe even the plants and animal tissues you ate...). To isolate the bacterial DNA we're going to sequence just a single gene found in all bacteria - the small subunit ribosomal RNA gene (a.k.a. the 16-S gene). This is going to be accomplished by amplifying that single genetic region found only in bacteria and archaea; because it's not in viruses fungi, animals, or plants, the resulting pool of DNA following amplification is nearly completely bacterial. How do we do this? Using the Polymerase Chain Reaction (PCR).  

Unlike the more involved DNA extraction performed previously, the setup for PCR is much simpler. See [this quick video](https://youtu.be/DkT6XHWne6E) illustrating the common components and process used to carry out a PCR. We're going to set up a very similar reaction, though our job is even easier because we're using a premixed buffer containing everything but the primers and template DNA needed to complete the reaction. The process is as follows:  

## Methods
In a single PCR tube, add:
> 20 uL AccuStartII PCR SuperMix  
> 1 uL F and R primer cocktail  
> 5 uL DNA extract  
> 14 uL Nuclease Free Water  

The primers used to amplify the 16-S gene are those developed by the [Earth Microbiome Project](http://press.igsb.anl.gov/earthmicrobiome/protocols-and-standards/16s/) (we're using barcoded primers ready for Illumina sequencing, but in principle we could use the base primer combinations just the same). Mix all components thoroughly by pipetting, then briefly spin down in centrifuge. Set the thermal cycler to the following settings (as described in EMPs protocol):  
> 3 minutes at 94 °C  
> ... then 35 cycles of ...  
> 45 seconds at 94 °C  
> 60 seconds at 50 °C  
> 90 seconds at 72 °C  
> ... then a final extension of ...  
> 10 minutes at 72 °C  
> hold at 4 °C  

Once complete, PCR products will be visualized on a gel the next day. Expect an amplicon size of 390 bp.  

# Part 3 
Questions for Dave?  

# Part 4 
Questions and comments thus far in the course? 