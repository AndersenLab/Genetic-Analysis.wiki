* __Lecture 12__

__How to think through modes of inheritance:__

1. How many individuals are affected?
    * Lots - probably dominant
    * Few - probably recessive
2. Does inheritance skip a generation?
    * Yes - probably recessive (carriers do not show the disease)
    * No - probably dominant
3. Is there a bias toward one sex or the other?
    * Yes - probably sex-linked
    * No - probably autosomal
4. Do affected sons always come from affected mothers?
    * Yes - probably X-linked dominant (because the son's X chromosome always comes from his mom)
    * No - probably not X-linked dominant. If there is a male bias, might be X-linked recessive.
5. Do affected fathers always give rise to affected daughters?
    * Yes - probably X-linked dominant (because dad always gives his X chromosome to his daughter)
    * No - probably not X-linked dominant. Could be X-linked recessive if there is a sex bias.
6. Do progeny always have the phenotype that their mother has?
    * Yes - probably cytoplasmic
    * No - not cytoplasmic
7. Do progeny phenotypes skip a generation (have the phenotype of their mother's genotype)?
    * Yes - maybe maternal


With pedigrees, we often want to use disease information to identify a disease marker. These could be single nucleotide variants (SNVs), insertion-deletion variants (indels), copy-number variants (CNVs), or microsatellites/short tandem repeats.

Oftentimes, we know (i) whether the individual is affected or not and (ii) the allele(s) the individual contains at a certain locus.

We need to establish which allele is on the same chromosome as the disease-causing allele (the _phase_) so we can use these markers as a test for likelihood of an individual inheriting the disease.

---

__Phase:__

The _phase_ of an individual is the chromosomal arrangement of two loci of interest. For example, alleles at a disease locus and a marker locus. If you know the phase of an individual, you know which marker allele is on the same chromosome as the disease-causing allele.

Example of phase shown on slide 2:

You know that individual I1 is heterozygous for the disease allele (Dd) and has marker allele 1 and 2. You __do not__ know if the D allele is on the same chromosome as marker allele 1 or marker allele 2 (D1/d2 or D2/d1). Therefore you __do not__ know the phase of individual I1.

Individual II1 is affected and therefore carries the D allele. His father (I1) was also affected and must have given him this disease allele. II1 has two marker alleles: 1 and 4. Because his father (I1) only had marker alleles 1 and 2, II1 must have inherited marker allele 1 from his father. Therefore, the disease allele (D) must be on the same chromosome as the marker allele 1 in individual II1. Therefore you __do__ know the phase of individual II1 (D1/d4).

Now that you know the phase of II1, you might be able to determine the phase of his progeny.

III1 inherited the disease allele and markers 1 and 3. We know he inherited the disease allele from his father, but he could have inherited marker allele 1 from either his mother or his father. However, 3 must have come from his mother, so his phase is (D1/d3). These chromosomes are both parental, so we label individual III1 as a P for parental.

III7 inherited the disease allele from her father. She also inherited marker alleles 1 and 4. Marker allele 4 must have been inherited from her father, because her mother did not have this allele. Therefore, she inherited D and 4 from her father even though those alleles are not found on the same chromosome in her father. Therefore, her (D4) chromosome was only possible if recombination occurred.

Sometimes we do not know the phase of the parents, like in slide 3. In this case, we don't know if individual I1 is (D1/d4) or (D4/d1). We would assign the progeny to parental (P) or recombinant (R) groups given each phase possibility for I1.

__Just because you know the genotypes of the parents does not mean you can tell the phase of progeny__. Examples on slide 4 show how you could still have an uninformative individual even if you know that individual's parent's genotypes at the disease locus and marker locus.

The recombination frequency tells you how close a marker is to the disease locus. You can calculate this by __(number of recombinants/total progeny)__. We call this value "theta". If theta is 0, that means the two loci are very close to each other -- they are in perfect linkage. If the theta is 0.5, that means the two loci are maximally distant from each other -- they are unlinked. Remember that the maximum recombination frequency between two markers is 0.5.

__Pop Quiz:__ What is the advantage of finding a marker locus nearby the disease locus?

We can report the association of the disease phenotype in this case (D allele) with a certain marker allele as the log of the odds score (LOD). This is the same as the __log<sub>10</sub>(probability of the given pedigree given the calculated recombination frequency/probability of the given pedigree given no linkage, where theta is 0.5)__

_If we know the phase:_

The probability of the pedigree given the calculated theta is: __(1-theta)<sup>#non-recombinants</sup> x (theta)<sup>#recombinants</sup>__ and the probability of the pedigree with no recombination is __(0.5)<sup>(total #progeny)</sup>__

_If we don't know the phase:_

The equation is on slide 21

__Further resources:__

[__Genetic mapping in human disease__](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2694957/)
