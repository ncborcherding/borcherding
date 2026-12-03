# HLA evolutionary divergence

The Grantham distance between the two alleles a person carries at a
locus, averaged over the positions compared – HLA evolutionary
divergence (HED). A homozygote scores 0; the further apart the two
molecules are in the peptide-binding domain, the higher the score. HED
has become a biomarker in its own right, in transplant outcome and in
checkpoint-inhibitor response, and it is reported per locus and as a
class-wide mean.

## Usage

``` r
hlaDivergence(x, ...)

# S3 method for class 'character'
hlaDivergence(
  x,
  positions = NULL,
  domain = c("abd", "all"),
  metric = c("grantham", "hamming"),
  locus = NULL,
  verbose = TRUE,
  ...
)

# S3 method for class 'hla_genotype'
hlaDivergence(
  x,
  loci = NULL,
  positions = NULL,
  domain = c("abd", "all"),
  metric = c("grantham", "hamming"),
  at_resolution = NULL,
  aggregate = c("none", "class", "mean"),
  verbose = TRUE,
  ...
)

# S3 method for class 'hla_pairs'
hlaDivergence(x, ...)
```

## Arguments

- x:

  An \`hla_genotype\` object, an \`hla_pairs\` object, or a character
  vector of exactly two allele names.

- ...:

  Passed between methods.

- positions:

  Integer positions to average over, or \`NULL\` to use \`domain\`.

- domain:

  \`"abd"\` (default) for the antigen-binding domain, \`"all"\` for
  every position in the reference allele.

- metric:

  \`"grantham"\` (default) for the mean Grantham distance, or
  \`"hamming"\` for the proportion of compared positions that differ.

- locus:

  For the character method, the locus to interpret the two alleles in;
  inferred from the names when \`NULL\`.

- verbose:

  Emit progress messages.

- loci:

  Loci to score, or \`NULL\` for every locus on the object that can be
  numbered.

- at_resolution:

  Truncate allele names to this many fields before looking up sequences,
  or \`NULL\` to use them as typed.

- aggregate:

  \`"none"\` (default) for one row per sample and locus, \`"class"\` for
  the mean over class I and class II loci separately, or \`"mean"\` for
  one mean per sample over all scored loci.

## Value

For the character method, a single number. Otherwise a data.frame: with
\`aggregate = "none"\`, columns \`sample_id\`, \`locus\`, \`allele_1\`,
\`allele_2\`, \`status\`, \`n_compared\` and \`divergence\`; with
\`aggregate = "class"\`, columns \`sample_id\`, \`class\`, \`n_loci\`
and \`divergence\`; with \`aggregate = "mean"\`, columns \`sample_id\`,
\`n_loci\` and \`divergence\`.

## Details

\## What is averaged

Positions come from the same derived IMGT numbering \[alleleResidues()\]
uses, so \`domain = "abd"\` restricts to the antigen-binding domain –
the region HED is defined over. A position counts only when both alleles
put a real amino acid there: positions one entry does not cover (\`NA\`,
common for the many IMGT entries that are exon 2 translations alone) and
deletions relative to the reference (\`"-"\`) are dropped, and
\`n_compared\` reports how many positions actually went into the
average. Comparing two samples whose \`n_compared\` differ widely is
comparing two different averages, which is why the column is returned
rather than hidden.

\## Why an incompletely typed locus is NA

A locus with one resolved allele and one unreported slot returns \`NA\`
with \`status = "incomplete"\`, not 0. Treating the missing slot as a
copy of the reported one would put that sample at the bottom of the
scale – the most conserved individual in the cohort – purely because of
a gap in its typing. The four \`status\` values are \`"heterozygous"\`,
\`"homozygous"\`, \`"incomplete"\` (fewer than two resolved alleles) and
\`"absent"\` (a DRB3/4/5 gene typed and genuinely not present, which has
no protein to compare).

## References

Grantham R (1974). Amino acid difference formula to help explain protein
evolution. \*Science\* 185:862-864.

Pierini F, Lenz TL (2018). Divergent allele advantage at human MHC
genes: signatures of past and ongoing selection. \*Molecular Biology and
Evolution\* 35:2145-2158.

## See also

\[alleleResidues()\] for the residues this averages over,
\[positionVariability()\] for variability across a cohort rather than
within an individual.

## Examples

``` r
# \donttest{
# Requires the IMGT/HLA protein set (downloaded and cached by immReferent).
# Two alleles directly.
hlaDivergence(c("B*07:02", "B*44:02"))
#> [1] 14.21978

# A homozygote is the floor.
hlaDivergence(c("B*07:02", "B*07:02"))
#> [1] 0

# Per locus across a cohort.
geno <- hlaGeno(data.frame(
  A_1 = c("A*01:01", "A*02:01"), A_2 = c("A*02:01", "A*02:01"),
  B_1 = c("B*07:02", "B*08:01"), B_2 = c("B*44:02", "B*08:01")
))
hlaDivergence(geno, verbose = FALSE)
#>   sample_id locus allele_1 allele_2       status n_compared divergence
#> 1   sample1     A  A*01:01  A*02:01 heterozygous        182   10.44505
#> 2   sample2     A  A*02:01  A*02:01   homozygous        182    0.00000
#> 3   sample1     B  B*07:02  B*44:02 heterozygous        182   14.21978
#> 4   sample2     B  B*08:01  B*08:01   homozygous        182    0.00000
hlaDivergence(geno, aggregate = "class", verbose = FALSE)
#>   sample_id class n_loci divergence
#> 1   sample1     I      2   12.33242
#> 2   sample2     I      2    0.00000
# }
```
