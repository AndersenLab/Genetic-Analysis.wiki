__Lecture 9__

### Logical flow through Lecture 9

1. The cell lineage of _C. elegans_ has been completely determined, which makes this model great for studying development!

2. The wild-type vulva of this nematode is composed of three vulval precursor cells (P5.p, P6.p, and P7.p) and three non-vulval precursor cells (P3.p, P4.p, and P8.p).

3. Bob Horvitz did a screen for Egl mutants (cannot lay eggs) and found several biological reasons why each mutant could not lay eggs.

4. Each mutant was characterized (Vul for vulvaless, Muv for multivulva)

5. Double mutants were phenotyped to create the pathway.

6. _lin-39_ was shown to be a [Hox](https://en.wikipedia.org/wiki/Hox_gene) gene (a class of genes that are arranged along the chromosome in the same order that they should be acting in the body plan)

7. Ablation of the anchor cell led to a loss of vulval development. This result suggests that the AC is necessary for proper vulval development.

8. If you move the AC to a different location, a different precursor cell will receive the signal that was intended for P6.p and the vulva will be shifted.

9. The anchor cell ablation and loss of _lin-3_ seem to have the same phenotype and are both upstream of other genes in the vulval development pathway.

10. _lin-3_ expression in whole animal or in just the AC was sufficient to rescue the vulvaless phenotype of a _lin-3_ null mutant.

__Pop Quiz:__ Why was the GFP plasmid injected along with the _lin-3_ plasmid? Why was this experiment done by injecting _lin-3_ WT into a _lin-3_ null animal and not the other way around?

11. Cell autonomy of the _let-60_ experiment:
    * The _let-60_ loss-of-function mutation makes a vulvaless animal. Question: Does _let-60_ act in the vulval cells (cell autonomous) or in other cells (cell non-autonomous) to make this mutant?
    * start with a _let-60_ knockout animal
    * insert _let-60_ rescue plasmids containing wild-type _let-60_ with GFP (to track which cells have the construct)
    * look for examples where a certain cell type is not GFP (meaning that _let-60_ is deficient in this particular cell) and see if that animal is able to develop a normal vulva
    * They found that lacking _let-60_ function in the anchor cell or in non-vulval cells did not matter. _let-60_ expression in the vulval cells was __required__ to rescue the vulvaless phenotype and create a wild-type animal.

12. Cell autonomy of _lin-3_ experiment:

__Pop Quiz:__ Given what you learned about _lin-3_ and what you have learned about cell autonomy experiments, can you tell what this experiment proved?

13. _lin-2_, _lin-7_, and _lin-10_ all work together to localize the LET-23 receptor to the proper side of the cell

Question: Why do we care about vulval development in _C. elegans_?

Answer: It taught us about Ras signaling and the basics about how cells decide to divide or not. This last point is exactly what goes wrong in human cancer. So tiny worms taught us A LOT about cancer!

---

The _Drosophila_ eye is made up of hundreds of ommatidia, hexagonal structures that protect the underlying neurons. Each ommatidium contains eight neuronal cells: R1-R8.

When wild-type flies are faced with the choice of white light or UV light, they will choose the UV light. Mutants that prefer white light were found to lack a certain neuron in their ommatidia -- R7. The gene responsible for this mutant phenotype was named _sevenless_.

To determine if _sevenless_ was cell autonomous (necessary within the R7 cells) or cell non-autonomous (required in some other cell besides the R7), a mosaic analysis experiment was done.

In this case, we will be __losing__ _sevenless_ function in a small number of cells, whereas other cells will have wild-type _sevenless_ function.

__How can we track which cells are homozygous for the _sevenless_ mutant allele?__

* Start with a white-eyed (_w<sup>-</sup>_/_w<sup>-</sup>_); _sev<sup>+</sup>_/_sev<sup>-</sup>_ embryo.

* Introduce a P element that will insert a wild-type _white_ gene _w<sup>+</sup>_ copy distal to the wild-type _sev_ allele. And let it develop to adulthood.

* The cells in the eye of that adult fly will have the following genotype:
    * _sev<sup>+</sup> w<sup>+</sup>_/_sev<sup>-</sup>_ ; _w<sup>-</sup>_/_w<sup>-</sup>_ (they will look red and be heterozygous for the _sevenless_ mutation)

* If you induce double-strand breaks in the DNA, mitotic recombination will occur between the centromere and the _sev_ locus, and homology-driven repair will result in a new mitotic product. These cells will either be:
    * _sev<sup>-</sup>_/_sev<sup>-</sup>_ ; _w<sup>-</sup>_/_w<sup>-</sup>_ (they will look white and lack _sevenless_ function)
    * _sev<sup>+</sup>_ _w<sup>+</sup>_/_sev<sup>+</sup>_ _w<sup>+</sup>_ ; _w<sup>-</sup>_/_w<sup>-</sup>_ (they will look red and have wild-type _sevenless_ function)

__Pop Quiz:__ If we see a red cell, do we know if it is heterozygous or homozygous for _sevenless_?

__Determine cell autonomy__:

Look at all of the flies that have white spots in their eye. These animals have some cells that lack _sevenless_ function.

Some ommatidia of those animals will have certain neurons that are lacking _sevenless_ function.

Your question: In which neurons (R1-R8) does loss of _sevenless_ function result in the lack of an R7 cell, and therefore our mutant phenotype?

Answer: If you lose _sevenless_ function in R1, R2, R3, R4, R5, R6, or R8, R7 cells still have the ability to develop properly. Therefore, _sevenless_ function is not required in those cells. However, when you lose _sevenless_ function in the R7 cell itself, you have the mutant phenotype (R7 cell is not present and flies fail to go toward UV light). _sevenless_ is cell-autonomous.

You have another gene, _bride of sevenless_ (_boss_) that also results in lack of an R7 cell and flies that fail to go toward UV light. You perform a cell autonomy experiment with this mutant.

__Pop Quiz:__ How would you generate a mosaic analysis experiment where you can track cells that lost _boss_ function?

This gene was found to be non cell-autonomous (it is required in R8 to make a proper R7 cell). Think of all the possible outcomes of your mosaic analysis experiment and what phenotypes you would expect in each case. (_e.g._ what happens when you lose _boss_ function in the R7?)

Using a virus gene mutant found in chickens, a temperature-sensitive reduction-of-function mutation of _sev_ (_sev<sup>B4</sup>_) was engineered.

At the __permissive temperature__, _sev<sup>B4</sup>_ animals have 100% R7 development.

At the __restrictive temperature__, _sev<sup>B4</sup>_ animals have 90% R7 development.

You decide to do an enhancer screen to find mutations on the third chromosome (_sev_ is on the X chromosome) that decrease the R7 development at the __permissive temperature__. We will call these enhancers _E(sev)_.

__Pop Quiz:__ Given a _sev_ loss-of-function strain and a strain with a TM3 balancer chromosome with a _sev<sup>B4</sup>_ P element on the third chromosome, write out an enhancer screen for third chromosome enhancers of the _sev<sup>B4</sup>_ mutation. (Hint: the answer is in lecture)

In the same manner as we did for the _sev_ and _boss_ mosaic analysis, cell autonomy for _E(sev)_ can be established.

The opposite way of looking at the mosaic analysis:

* Use a P element with _w<sup>+</sup>_ distal to the __mutant__ _E(sev)_ allele

* The most common cells __will have__ pigment and will have the _mutant E(sev)_ allele

* Cells without pigment will have the wild-type allele of _E(sev)_

#### Further Resources

* [Wormbook: Vulval Development](http://www.wormbook.org/chapters/www_vulvaldev/vulvaldev.html) - __Excellent review for Lecture 9__.
* [Wikipedia: Cell Fate Determination](http://en.wikipedia.org/wiki/Cell_fate_determination)
* [Berkeley Review of Mosaic Analysis](http://mcb.berkeley.edu/courses/mcb140/garriga_08/mosaic_analysis_notes.pdf)