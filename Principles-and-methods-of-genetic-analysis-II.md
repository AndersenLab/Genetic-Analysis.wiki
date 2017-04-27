[__Lecture 8__](https://github.com/AndersenLab/Genetic-Analysis/blob/master/lectures/Lecture8_GeneticAnalysisEDIT.pdf)

# Steps of genetic analysis

1. __Define the problem:__ Let the question guide your analysis, not the other way around

2. __Choose an organism:__ Consider mutation rates, number of organisms needed, space they take up, etc.

3. __Perform a mutant hunt:__ You want to find an animal that has a phenotype of interest.
    * Consider mutagenesis to increase chances of finding a loss of function mutation (10^-3 with mutagenesis) or a specific mutation (10^-5 - 10^-6) with mutagenesis
    * Perform a __screen__ or a __selection__ experiment to isolate mutants of interest

4. __Screen until saturation:__ Keep in mind limits of time and number of mutations you can expect to find

5. __Establish a strain:__ You need a strain that is viable and fertile. If you are propagating a heterozygous strain (usually if homozygous mutants are lethal), use a __balancer__. Ideally, freeze the mutant strain to preserve it.

6. __Backcross and/or outcross:__ To remove background mutations. __Backcross__ to the parental strain used in the screen/selection. __Outcross__ to a wildtype strain.

7. __Test for dominance:__ By generating heterozygous strains and determining if they display the mutant or wildtype phenotype.

8. __Single-gene phenotype:__ Determine if the mutation is caused by an allele of a single gene.

9. __Mapping and complementation:__ To identify where in the genome the gene of interest lies.

10. __Characterize the phenotype:__ Look at your mutants __in detail__. What part of which process has been modified? Is this a __pleiotropic__ locus (one locus that impacts multiple traits)? 

11. __Define the nature of the mutant allele:__ Is the mutant a hyper/hypomorph? How many copies of the mutant allele are required for the mutant phenotype?

12. __Perform non-complementation screens:__ Generate heterozygotes that express the wild-type phenotype. Find new mutations that rescue the __mutant__ phenotype. Where are these new mutations?

13. __Define the null phenotype__

14. __Clone the gene:__ By complementation, phenocopy, or sequence.

15. __Determine where the gene is expressed:__ Using _in situ_ hybridization, antibodies, fluorescent transgenes.

16. __Determine site of gene action:__ Rescue mutant phenotype in a single cell/tissue or cell autonomy experiments.

    * Use a homozygous recessive mutant animal (_e.g._ _red-_/_red-_ red isopod)
    * Inject a construct with a wild-type allele driven by a specific promoter (e.g. leg promoter attached to _red+_ construct)
    * Look for rescue of the wild-type phenotype (e.g. If _red+_ driven by a leg promoter rescues the wild-type phenotype of a grey color in the leg, then you know the _red_ gene acts in the leg of the animal.)

17. __Determine the time of gene action:__ By inducing expression at a specific time or by generating temperature-sensitive mutants.
    * The _right_ way to look at temperature sensitivity:
      * The y-axis is the percent of the animals that look wild-type _after_ development (or whenever you are assaying the animals)
      * The x-axis is the time at which the temperature was shifted (when it was shifted from permissive to restrictive in an upshift experiment or from restrictive to permissive in a downshift experiment)
      * The temperature-sensitive period is the period of time during which the gene action is required (if the animals were experiencing the restrictive temperature at this time they will begin to show the mutant phenotype at the end of the assay)

    * The _wrong_ way to look at temperature sensitivity:
      * The y-axis represents the phenotype of the animal at the time of temperature switch
      * The x-axis represents the time at which you are switching the temperature and looking at the animals

18. __Determine if there is maternal/cytoplasmic inheritance:__ This requires observation through several generations after crossing.

    * Maternal Inheritance:
      * The progeny show the phenotype indicated by _their mother's genotype_
      * The expected Mendelian phenotypic ratios are observed _one generation later_
    * Cytoplasmic Inheritance:
      * All progeny of an affected mother will look affected, regardless of the father's genotype

Questions to consider: Say straight hair is a recessive, single-genic trait. If you cross a (aa) straight-hair mother with a (AA) curly-hair father, what phenotypes do you expect in the F1 and F2 generations with maternal inheritance? Cytoplasmic inheritance? (Hint: keep track of the genotypes _and_ the phenotypes in each case to see how the genotypes impact each generation)

19. __Determine the over-expression phenotype:__ By expressing multiple copies of your allele.

20. __Perform an over-expression screen for additional modifiers:__ Screen for dominant phenotypes similar to your mutants, inducible overexpression, transposon-mediated over expression.

21. __Isolate suppressors and enhancers__

Questions to consider: If you want to identify a suppressor of a mutant, which strain would you mutagenize (wild-type or mutant)?
How can you tell the difference between an extragenic suppressor and an intragenic suppressor just by performin a cross?


22. __Investigate pathways:__ Interactions and epistasis?