[__Lecture 6__](https://github.com/AndersenLab/Genetic-Analysis/blob/master/lectures/Lecture6_GeneticInteractions_Epistasis.pdf)

#### What is Epistasis?

__Epistasis__ ("standing upon") occurs when the allele of one gene masks the expression of the alleles of another gene. We say that __gene A__ is epistatic to __gene B__ when __gene A__ _masks_ the phenotype of __gene B__.

#### Epistasis occurs in different contexts

Determining epistasis requires some understanding of the nature of the genetic pathway being analyzed. Distinguishing between the two is important as __the nature of the epistatic interaction is dependent on the type of pathway involved__. Is the pathway a biosynthetic (i.e. metabolic) pathway or a regulatory pathway? 

![Metabolic/biosynthetic vs. regulatory](https://github.com/AndersenLab/Genetic-Analysis/blob/master/img/reg_vs_bio.png)

* __Biosynthetic/Metabolic pathways__ produce a product. Each gene (usually coding for enzymes) modifies a precursor through a series of steps to produce a final product.
* __Regulatory Pathways__ involve a series of genes that either activate (+) or inactivate (-) downstream members of the pathway.

In a biosynthetic pathway, there are two distinct phenotypes to follow:
1. Deficiency in the pathway (where things get "stuck"):
    * A double mutant has the pathway deficiency phenotype of the most __downstream (later)__ gene.
    * __For example:__ In the pathway above, a _gene A_;_gene C_ double mutant will have the pathway deficiency phenotype of the _gene C_ single mutant.
      * If you supply extra __W__ to a _gene A_ mutant, Z will be produced as in wildtype.
      * If you supply extra __Y__ to a _gene C_ mutant, Z will be produced as in wildtype.
      * If you supply extra __W__ to a _gene A_;_gene C_ mutant, Z will __not__ be produced as in wildtype because gene C is mutant and the pathway still gets "stuck" at the transition from _X_ to _Y_.
      * If you supply extra __Y__ to a _gene A_;_gene C_ mutant, Z will be produced as in wildtype.
    * Regardless of the gene action of the upstream gene, a mutation in the downstream gene will halt the pathway at a more downstream step anyway.
    * We would say that the __downstream gene is epistatic to the upstream gene__
2. Accumulation of a precursor:
    * A double mutant accumulates the precursor of the most __upstream (earlier)__ gene.
    * __For example:__ In the pathway above,
      * A _gene A_ mutant accumulates precursor __Q__.
      * A _gene C_ mutant accumulates precursor __X__.
      * A _gene A_;_geneC_ double mutant accumulates precursor __Q__.
    * Regardless of the action of the downstream gene, a mutation in the upstream gene causes a build up of that precursor.

In a regulatory pathway, __downstream (later)__ genes can mask (or be epistatic to) __upstream (earlier)__ genes if they negate the input of earlier genes.

__Question to consider:__

In a double mutant, you find that _gene A_ is epistatic to _gene B_. Why can you not differentiate between (i) _A_ acting __downstream of__ _B_ and (ii) _A_ acting __in parallel to__ _B_?

#### Further Resources

* [Epistasis](http://www.gs.washington.edu/academics/courses/kurjan/37203/quiz/images/epistasis.pdf) - Excellent overview and explanation of biosynthetic (metabolic) vs. regulatory pathways.