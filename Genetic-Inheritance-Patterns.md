# Genetic Models

The following sections describe what rules that apply for the different genetic models.
For default **genmod** will annotate a variant that a inheritance pattern is followed if it is not contradicted in the data.
So for example if a sick proband is ```0/1```and one healthy parent is ```0/0```and the other healthy parent is ```./.``` the Autosomal Dominant inheritance pattern is followed, since there is nothing in the data that contradicts the model.
There is a flag in **genmod** named ```--strict```. When used each model has to be 'prooved' in the data.
So in the above example the proband would not be annotated as Autosomal Dominant.
More of that under each model.
## Short explanation of genotype calls in VCF format##

Genetic inheritance models will only be correctly annotated for diploid (human) species, the genotypes represent what we see on both alleles in a single position.
0 represents the reference sequence, 1 is the first of the alternative alleles, 2 second alternative and so on.
If no phasing has been done the genotype is an unordered pair on the form x/x, so 0/1 means that the individual is heterozygote at the given position with the reference base on one of the alleles and the first of the alternatives on the other.
2/2 means that we see the second of the alternatives on both alleles.
Some chromosomes are only present in one copy in humans, here it is allowed to only use a single digit to show the genotype. A 0 would mean reference and 1 first of alternatives.

If phasing has been done the pairs are not unordered anymore and the delimiter is then changed to ```'|'```, so one can be heterozygote in two ways; ```0|1``` or ```1|0```.
In this case we say that the variant is phased.

## Conditions for Genetic Models ##

### Autosomal Recessive ###

For this model individuals can be carriers so healthy individuals can be heterozygous. Both alleles need to have the variant for an individual to be sick so a healthy individual can not be homozygous alternative and a sick individual *has* to be homozygous alternative.

**A variant is following the AR_hom pattern if:**
- Healthy individual:
  - Can not be homozygote alternative.
  - If no call we can not exclude AR
- if ```--strict```:
  - Have to be homozygote reference or heterozygote.
  - No call will induce that the model is not followed
    
Affected:
        - Have to be homozygote alternative.
        - If no call we can not exclude AR
        if strict:
            - Have to be homozygote alternative
            - No call will return false
    
    No affection status:
        We can not tell if variant follows the model or not.

* Affected individuals have to be homozygous alternative (hom. alt.)
* Healthy individuals cannot be hom. alt.
* Variant is considered _de novo_ if both parents are genotyped and do not carry the variant


### Autosomal Dominant ###

* Affected individuals have to be heterozygous (het.)
* Healthy individuals cannot have the alternative variant
* Variant is considered _de novo_ if both parents are genotyped and do not carry the variant


### Autosomal Compound Heterozygote ###

This model includes pairs of exonic variants that are present within the same gene. 
**The default behaviour of GENMOD is to look for compounds only in exonic/canonical splice sites**.
The reason for this is that since some genes have huge intronic regions the data will be drowned in compound pairs.
If the user wants all variants in genes checked use the flag -gene/--whole_gene.

1. Non-phased data:
	* Affected individuals have to be het. for both variants
	* Healthy individuals can be het. for one of the variants but cannot have both variants
	* Variant is considered _de novo_ if only one or no variant is found in the parents
  	
  
2. Phased data:
	* All affected individuals have to be het. for both variants **and** the variants has to be on two different alleles
	* Healthy individuals can be heterozygous for one but cannot have both variants
	* If only one or no variant is found in parents it is considered _de novo_


### X-Linked Dominant###

These traits are inherited on the x-chromosome, of which men have one allele and women have two. 

* Variant has to be on chromosome X
* Affected individuals have to be het. or hom. alt.
* Healthy males cannot carry the variant
* Healthy females can carry the variant (because of X inactivation)
* If sex is male the variant is considered _de novo_ if mother is genotyped and does not carry the variant
* If sex is female variant is considered _de novo_ if none of the parents carry the variant
    

### X Linked Recessive ###

* Variant has to be on chromosome X
* Affected males have to be het. or hom. alt. (het is theoretically not possible in males, but can occur due to Pseudo Autosomal Regions).
* Affected females have to be hom. alt.
* Healthy females cannot be hom. alt.
* Healthy males cannot carry the variant
* If sex is male the variant is considered _de novo_ if mother is genotyped and does not carry the variant
* If sex is female variant is considered _de novo_ if not both parents carry the variant

