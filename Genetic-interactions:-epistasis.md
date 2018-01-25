[__Lecture 6__](https://github.com/AndersenLab/Genetic-Analysis/blob/master/lectures/Lecture6_GeneticInteractions_Epistasis.pdf)

#### What is Epistasis?

__Epistasis__ ("standing upon") occurs when the expression of an allele of one gene masks the expression of the allele of another gene. We say that __gene A__ is epistatic to __gene B__ when __gene A__ _masks_ the phenotype of __gene B__.

#### Epistasis occurs in different contexts

Determining epistasis requires some understanding of the nature of the genetic pathway being analyzed. Is the pathway a biosynthetic (_i.e._ metabolic) pathway or a regulatory pathway? 

![Metabolic/biosynthetic vs. regulatory](https://github.com/AndersenLab/Genetic-Analysis/blob/master/img/reg_vs_bio.png)

* __Biosynthetic/Metabolic pathways__ produce a product. Each gene (usually coding for an enzyme) modifies a precursor to produce a product.
* __Regulatory Pathways__ involve a series of genes that either activate (+) or inactivate (-) downstream members of the pathway.

In a biosynthetic pathway, two distinct phenotypes can be followed:
1. Deficiency in pathway function:
    * A double mutant has the pathway deficiency phenotype of the most __downstream__ gene.
    * __For example:__ In the pathway above, a _gene A_;_gene C_ double mutant will have the pathway deficiency phenotype of the _gene C_ single mutant.
      * If you supply extra __W__ to a _gene A_ mutant, Z will be produced as in the wild type.
      * If you supply extra __Y__ to a _gene C_ mutant, Z will be produced as in the wild type.
      * If you supply extra __W__ to a _gene A_;_gene C_ mutant, Z will __not__ be produced as in the wild type because gene C is mutant and the pathway still gets "stuck" at the transition from _X_ to _Y_.
      * If you supply extra __Y__ to a _gene A_;_gene C_ mutant, Z will be produced as in the wild type.
    * Regardless of the gene action of the upstream gene, a mutation in the downstream gene will halt the pathway at a more downstream step anyway.
    * We would say that the __downstream gene is epistatic to the upstream gene__
2. Accumulation of a precursor:
    * A double mutant accumulates the precursor of the most __upstream__ gene.
    * __For example:__ In the pathway above,
      * A _gene A_ mutant accumulates precursor __Q__.
      * A _gene C_ mutant accumulates precursor __X__.
      * A _gene A_;_geneC_ double mutant accumulates precursor __Q__.
    * Regardless of the action of the downstream gene, a mutation in the upstream gene causes a build up of that precursor.

In a regulatory pathway, __downstream__ genes can mask (or be epistatic to) __upstream__ genes if they negate the input of earlier genes.

In any epistatic relationship, one must always consider that the genes could be acting in parallel. It is difficult to differentiate between downstream/upstream action and parallel action because gene inputs into a pathway or process could be stronger than other gene inputs.

__Question to consider:__

In a double mutant, you find that _gene A_ is epistatic to _gene B_. Why can you not differentiate between (i) _A_ acting __downstream of__ _B_ and (ii) _A_ acting __in parallel to__ _B_?

#### Further Resources

* [Epistasis](http://www.gs.washington.edu/academics/courses/kurjan/37203/quiz/images/epistasis.pdf) - Excellent overview and explanation of biosynthetic (metabolic) vs. regulatory pathways.