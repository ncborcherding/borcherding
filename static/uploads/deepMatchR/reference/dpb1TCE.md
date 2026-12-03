# HLA-DPB1 T-cell-epitope groups and permissiveness

DPB1 is mismatched in most unrelated-donor transplants, so the
clinically useful question is not whether it matches but whether the
mismatch is permissive. The T-cell-epitope (TCE) algorithm sorts DPB1
alleles into immunogenicity groups – 1 the most immunogenic, 3 the least
– and classifies a mismatch by comparing groups rather than alleles.

## Usage

``` r
dpb1TCE(x, ...)

# S3 method for class 'character'
dpb1TCE(x, verbose = TRUE, ...)

# S3 method for class 'hla_genotype'
dpb1TCE(x, at_resolution = NULL, verbose = TRUE, ...)

# S3 method for class 'hla_pairs'
dpb1TCE(x, at_resolution = NULL, verbose = TRUE, ...)
```

## Source

Group assignments from IPD-IMGT/HLA, \`tce/dpb_tce.csv\`
(<https://github.com/ANHIG/IMGTHLA/tree/Latest/tce>).

## Arguments

- x:

  A character vector of DPB1 allele names, an \`hla_genotype\` object,
  or an \`hla_pairs\` object.

- ...:

  Passed between methods.

- verbose:

  Emit messages about alleles with no assignment.

- at_resolution:

  Truncate allele names to this many fields before comparing them, or
  \`NULL\` to compare as typed. Group lookup is always at two fields,
  since that is the grain the assignment is defined on.

## Value

For the character method, a data.frame of \`allele\`, \`tce_group\` and
\`core\`. For a genotype, one row per sample with \`sample_id\`,
\`allele_1\`, \`allele_2\`, \`group_1\`, \`group_2\`, \`core_1\`,
\`core_2\` and \`tce_group\` (the more immunogenic of the two). For a
pairs object, one row per pair with \`pair_id\`, \`recipient_id\`,
\`donor_id\`, \`rec_group\`, \`don_group\`, \`mismatch\` and
\`classification\`. All carry the IPD release on the \`imgt_version\`
attribute.

## Details

\## How a pair is classified

Each side is reduced to its most immunogenic group, the lower of its two
alleles' group numbers. Then:

\* equal groups – \*\*permissive\*\*; \* the donor in a lower-numbered
(more immunogenic) group than the recipient – \*\*non-permissive
HvG\*\*, because the recipient can respond to material the graft
carries; \* the recipient in a lower-numbered group than the donor –
\*\*non-permissive GvH\*\*, the mirror image.

A pair carrying the same DPB1 alleles on both sides is reported as
\`"matched"\` rather than permissive: there is no mismatch to be
permissive about, and collapsing the two loses that distinction.

\## Which version this is

Version 2.0 of the algorithm. Versions 2.1 and 3.0 use the same group
assignments but refine directionality using immunopeptidome divergence
and the group 3 core / non-core split; that refinement is not publicly
specified in reproducible form, so it is not implemented. The \`core\`
annotation is returned alongside the group so it can be applied by hand,
and the IPD-IMGT/HLA release the table came from is on the result's
\`imgt_version\` attribute. For a classification that tracks version
3.0, use the IPD-IMGT/HLA tool directly.

\## What is not assigned

Null alleles (an \`N\` suffix) express no protein and have no group.
Because the suffix sits on the full allele name, it is read before any
truncation: \`DPB1\*04:01:01:24N\` is not given the group of
\`DPB1\*04:01\`. Alleles newer than the bundled table, and non-DPB1
names, are \`NA\` as well.

## References

Zino E, Frumento G, Marktel S, et al. (2004). A T-cell epitope encoded
by a subset of HLA-DPB1 alleles determines nonpermissive mismatches for
hematologic stem cell transplantation. \*Blood\* 103:1417-1424.

Fleischhauer K, Shaw BE, Gooley T, et al. (2012). Effect of
T-cell-epitope matching at HLA-DPB1 in recipients of unrelated-donor
haemopoietic-cell transplantation: a retrospective study. \*Lancet
Oncology\* 13:366-374.

Crivello P, Zito L, Sizzano F, et al. (2015). The impact of amino acid
variability on alloreactivity defines a functional distance predictive
of permissive HLA-DPB1 mismatches in hematopoietic stem cell
transplantation. \*Biology of Blood and Marrow Transplantation\*
21:233-241.

## See also

\[matchGrade()\] for the allele and antigen match grades,
\[deepMatchR_dpb1_tce\] for the bundled table.

## Examples

``` r
# Groups for individual alleles.
dpb1TCE(c("DPB1*09:01", "DPB1*03:01", "DPB1*04:01"))
#>       allele tce_group core
#> 1 DPB1*09:01         1 <NA>
#> 2 DPB1*03:01         2 <NA>
#> 3 DPB1*04:01         3 core

# A null allele has no protein and so no group, even though its two-field
# truncation names an expressed one.
dpb1TCE("DPB1*04:01:01:24N", verbose = FALSE)
#>              allele tce_group core
#> 1 DPB1*04:01:01:24N        NA <NA>

# Per sample, reduced to the more immunogenic of the two alleles.
geno <- hlaGeno(data.frame(
  DPB1_1 = c("DPB1*04:01", "DPB1*03:01"),
  DPB1_2 = c("DPB1*04:02", "DPB1*04:01")
))
dpb1TCE(geno)
#>   sample_id   allele_1   allele_2 group_1 group_2 core_1 core_2 tce_group
#> 1   sample1 DPB1*04:01 DPB1*04:02       3       3   core   core         3
#> 2   sample2 DPB1*03:01 DPB1*04:01       2       3   <NA>   core         2

# And as a permissiveness call on a pair.
dpb1TCE(pairHLA(geno, recipient = "sample1", donor = "sample2",
                verbose = FALSE))
#>   pair_id recipient_id donor_id rec_group don_group mismatch     classification
#> 1   pair1      sample1  sample2         3         2     TRUE non-permissive HvG
```
