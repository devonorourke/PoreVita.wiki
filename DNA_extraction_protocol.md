# Motivation 

We're following a modified procedure [described here](https://www.protocols.io/view/ultra-long-read-sequencing-protocol-for-rad004-mrxc57n) by [Josh Quick](https://twitter.com/Scalene). In brief, we're going to obtain cells from a sterile swab, then lyse the cells, separate the DNA out from all the other macromolecules, rinse away any junk we don't want, and finally (hopefully!) have purified DNA in a happy, stable buffer.  Let's get going!

# Workflow

## Part 1 - Cell lysis
**What's going on?**  
We're going to collect our sample and split crack open all the cells.  

**How do I do it?**  
1. Couldn't be easier - obtain a 15 mL Falcon tube and generate ~ 1mL of spit. Please cap the tube, then clean the outside of the tube with some ethanol.
2. Add 3 mL of TLB (lysis buffer) and vortex at full speed for 5 seconds.  
3. Incubate for 30 minutes at 37 C. Invert occasionally to ensure thorough mixing of solution and cell contents.   
> What's in this lysis buffer? 
- 100 mM NaCl (helps regulate osmolarity of solution)  
- 10 mM Tris-Cl, pH 8.0 (helps maintain pH of solution)  
- 25 mM EDTA, pH 8.0 (helps prevent DNAses from chopping the DNA to bits)  
- 0.5% (w/v) SDS (anionic detergent splits helps crack apart the cell membrane)  
- 20 µg/ml Qiagen RNase A (degrades the RNA, the nucleic acid we don't want in this case)  
4. Add 30 uL of Proteinase-K and vortex for 5 seconds at maximum speed.  
5. Incubate for 30 minutes at 50 C. Rotate end over end occasionally to ensure thorough mixing of lysate.  

## Part 2 - Macromolecule separation
**What's going on?**  
Cells have been split open and their various macromolecules are now moving freely in suspension. We need to separate the DNA molecules from all other components like proteins, lipids, free nucleotides, and carbohydrates. We're going to do this by leveraging the fact that some molecules like proteins and lipids will not dissolve in an aqueous solvent (something containing mostly water), but will happily dissolve in an organic solvent (something containing mostly NOT water, usually a hydrocarbon compound). So if we stick our cell lysate (which contains mostly water, because, well, you're mostly water) into an organic solvent, we can separate out proteins and lipids from the DNA... carbohydrates can carry over into the aqueous phase though, so we'll deal with those later.  

**How do I do it?**  
6. Aliquot 1 mL of the lysate into 2 mL microfuge tubes; for this experiment we'll transfer just twice.  
7. Add 500 uL of phenol to the tube; close cap tightly.  
8. Invert tube occasionally for 5 minutes.  
9. Spin tube for 10 minutes at 4500 x g.  

`Warning - the next step requires very careful pipetting`  

10. Transfer _only_ the aqueous phase (top, colorless layer) into a new microfuge tube.  
11. Add 250 uL phenol and 250 uL chloroform:isoamyl alcohol mixture to the tube containing aqueous layer transferred from **Step 10**.  
12. Invert tube occasionally for 5 minutes.  
13. Spin tube for 10 minutes at 4500 x g.  

`Warning - the next step requires more careful pipetting`  

14. Transfer _only_ the aqueous phase (top layer, though both phases are near colorless) into a new microfuge tube. **Combine all tubes aqueous contents into a single tube**.  
15. Add 200 uL of 3M sodium acetate (alternatively, could add 5M ammonium acetate) to aqueous layer transferred in **Step 14**.  
16. Rotate tube gently 5 times.  
17. Add 1000 uL ice cold 100% Ethanol to tube containing aqueous layer and acetate salt.  
18. Centrifuge for up to 30 minutes to precipitate DNA pellet. Use a refrigerated centrifuge set to 4 C if possible.  
> Tip: make a mark where the DNA should pellet - ie. the bottom/side of the tube wall facing away from the rotor.  

`Warning - the next step requires the most careful pipetting of all~!`  

19. Gently discard supernatant by pipetting ethanol solution from tube, leaving behind (sometimes clear, sometimes opaque) DNA pellet.  
20. Gently add 1000 uL of 70% Ethanol to the pellet in tube.  
> Tip: add the ethanol along the side away from the pellet so you don't dislodge it.  
21. Spin at 10,000 x g for 10 minutes.  
22. Remove as much ethanol as possible by pipetting, then air dry for 15 minutes.  
23. Add 50 uL of TE buffer to dissolve DNA pellet, cap tube, and incubate overnight in refrigerator. 