# Agenda
1. Gel electrophoresis - load PCR products
2. Data processing and visualization in R 
3. Meet a real microbiologist - Meghan Hartwick 
4. Examine PCR products on gel  

# Gel electrophoresis 
We're going to take the PCR products completed from Day-3 and load them into the wells of our agarose gel. A few questions to clarify: 
**1. What is gel electrophoresis?**  
> DNA has a net negative charge. Applying an electric current to DNA (in a solution that can conduct electricity) positioned near the anode (the negatively charged end) will facilitate the migration of the molecules towards the cathode (the positively charged end). The rate that DNA will migrate through a gel is dependent up on the length of the fragment; the longer the molecule is, the slower it will move through the gel (and vice versa: the shorter the fragment, the faster it moves towards the cathode). Thus gel electrophoresis is a tool used to separate DNA molecules based upon fragment length.  
> - Note that electrophoresis isn't used exclusively for DNA. The same trick can be applied to RNA and to protein (ultimately any charged molecule); there are caveats and differences for each molecule, however, which are not discussed here. 

**2. What do we need to _do_ gel electrophoresis?**  
> We'll need a few things:  
> - a gel tank (the plastic bin that the buffer and gel are placed in)  
> - a buffer to conduct the current  
> - a gel to place the DNA molecules in; this is made of agarose and buffer (the same buffer used to fill the tank)  
> - pipettes to load the samples  
> - loading dye to help our DNA stay positioned in the well when we're loading it  
> - a tray and comb to actually make the mold for the gel itself  
> - DNA ladder and DNA samples; positive/negative controls for DNA as appropriate  

**3. How do we _do_ gel electrophoresis?**  
_Start by making the gel_
> Each agarose gel can be made as a percent (by mass) solution - thus if you want a 1% agarose gel, add 1.0 g of agarose to every 100 mL of buffer. The higher percent gels are used to resolve small fragments; low percent gels are more appropriate for larger fragments. For our purposes (our fragment is ~ 1500 bp) we'll be fine with a 1% gel. 
> Once 1.0 g and 100 mL are massed, place together in a flask and stir gently. Heat in a microwave until the solution boils (typically about 75 seconds). Ensure all solute is thoroughly dissolved, then heat again until boiling (typically about 10 seconds). 
> Add a DNA dye. This is a solution which will bind to the DNA and then fluoresce under appropriate conditions. We use a product that is safe to handle but highly sensitive under a UV light (called [GelRed](https://biotium.com/product/gelred-nucleic-acid-gel-stain/)), but you could also use [other molecules](http://www.fotodyne.com/content/stains) such as ethidium bromide; you could also use something like methylene blue if you don't have a UV light and want to stain the DNA with white light. Volume of dye needed is specific to each dye. With GelRed, it's a 10,000x solution so for a 100 mL agarose gel you add 10 uL. Adding a stir bar and allowing the molten agarose with dye will ensure a homogeneous gel (typically we let it stir for about 5 minutes).   
> Pour the agarose into a mold. You'll want to add the most appropriate comb (depends on numbers of samples you're adding and the volume of sample you need to add). Allow agarose to completely cool before placing in gel tank (typically about 30 minutes at room temperature; you can speed this up by pouring the agarose into a mold positioned in a 4 C refrigerator).  

_Prepare the DNA for loading_  
> While the gel is cooling, set up the PCR product + loading dye mix. DNA loading dye is essential to ensuring you can accurately pipette your DNA products into the gels. It increases the density of the solution DNA is mixed with (your PCR mixture, or DNA extraction buffer - whatever the DNA is dissolved in); as a bonus, it also contains a color that make it really easy to know where your liquid is being pipetted (so you don't miss the well). Finally, this loading dye also contains (typically) two additional dyes which act as the migration front and end of the process, so you have a sense of when (A) your DNA has been sufficiently separated; and (B) when to stop the gel. We typically add about 1 uL of loading dye for every 5 to 6 uL of DNA added. It also depends on the fragment length and concentration of DNA - highly concentrated or high molecular weight fragments need more dye. Transfer an appropriate volume of your DNA into a new tube, and add the necessary amount of loading dye by pipetting. 
> - In our case, we'll transfer 2 uL of loading dye with 10 uL of PCR product. Pipette smoothly to ensure even mixing.  

_Load the sample in the gel in the tank with the buffer_  
> Once the gel has cooled, carefully place it in the tank with appropriate buffer. We're using 1X TAE - [see here](https://www.thebalance.com/how-to-make-a-tae-buffer-in-3-steps-375495) for details on the recipe. You should add enough buffer that the top of the buffer sits an equal thickness above the gel as the gel is thick itself. In other words, think about how thick the gel is, and make sure there is a buffer layer of that same thickness _on top of the gel_.  
> Remove the comb from the gel mold. Take care not to rip the gel apart! Removing the comb once the gel is submerged in buffer ensures you don't get unwanted air bubbles in the wells of the gel; if you do you can try to remove them by pipetting.  
> Carefully add the DNA ladder (not loading dye) to your first well. This ladder serves as the guide to compare your fragment length (even if it's a known length like ours) to a set of known (standardized) DNA fragment lengths. The ladder of choice depends on the expected length of your fragment(s) - see a range of options [here](https://www.thermofisher.com/us/en/home/life-science/dna-rna-purification-analysis/nucleic-acid-gel-electrophoresis/dna-ladders/dna-size-markers-mass-ladders.html). We'll be using a 2-log ladder.  
> Add your samples into the wells, one sample per well. Be sure to make note of which samples go in each well. I generally add 8 samples in sequence; after the 8th sample I'll add another ladder as this helps when zooming in on samples for photographs later.  

_Run the gel_  
> You can either apply a constant current or constant voltage to the gel; we generally apply a constant voltage of 100 V for 1% gels like these. The specific voltage applied depends on the length of fragments you're separating, the length of the gel you've poured, as well as the buffer you've used - [see guidelines here](https://www.thermofisher.com/content/dam/LifeTech/global/brands/Documents/1114/general-recommendations-dna-electrophoresis.pdf) for more information. We'll set up our gel to run for 45 minutes at 100 V, but periodically check that leading dye front to ensure we don't run our samples off the gel!  

_Gel visualization_  
> Because we used GelRed to stain our DNA we're going to use a UV light to illuminate our DNA. Carefully transfer the gel out of the gel tank, and carefully remove the gel from the gel tray you made the mold in and place it on the transilluminator (or whatever device is applying the UV light). Once the UV light is on, record your photograph. If you aren't using an illuminator device with a door that blocks out all UV light ensure you are wearing appropriate PPE and use all relevant safeguards to protect yourself from the UV radiation.  

# Data processing with R  

We're going to install a couple of software programs to do our subsequent data visualizations. See [DataViz_tut1](https://github.com/devonorourke/PoreVita/wiki/DataViz_tut1) for the instructions on software installation and subsequent analyses. 