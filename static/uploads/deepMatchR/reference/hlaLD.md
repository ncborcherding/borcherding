# Two-locus linkage disequilibrium

Linkage disequilibrium between HLA loci, summarised with measures that
are defined for many alleles rather than two. Haplotype frequencies come
from \[hlaHaplotypes()\].

## Usage

``` r
hlaLD(x, ...)

# S3 method for class 'hla_genotype'
hlaLD(
  x,
  loci = NULL,
  at_resolution = NULL,
  detail = FALSE,
  min_freq = 0,
  verbose = TRUE,
  ...
)

# S3 method for class 'hla_pairs'
hlaLD(x, ...)
```

## Arguments

- x:

  An \`hla_genotype\` or \`hla_pairs\` object.

- ...:

  Passed between methods.

- loci:

  Loci to consider; every pair among them is scored. \`NULL\` uses every
  locus on the object.

- at_resolution:

  Truncate alleles to this many fields first.

- detail:

  Return one row per haplotype rather than one per locus pair.

- min_freq:

  When \`detail = TRUE\`, drop haplotypes below this frequency.

- verbose:

  Emit progress messages.

## Value

With \`detail = FALSE\` (default), a data.frame with columns
\`locus_1\`, \`locus_2\`, \`n_samples\`, \`n_haplotypes\`, \`wn\`,
\`dprime\`, \`chisq\`, \`df\` and \`p_value\`, one row per locus pair.
With \`detail = TRUE\`, columns \`locus_1\`, \`allele_1\`, \`locus_2\`,
\`allele_2\`, \`frequency\`, \`expected\`, \`d\`, \`dprime\` and \`r2\`,
one row per haplotype.

## Details

\## Why not r-squared alone

\`r2\` and \`D'\` are defined for a pair of alleles. With 30 alleles at
one locus and 50 at the other there are 1,500 such pairs, so a single
number for the locus pair has to be a summary over them. Two are
returned:

\* \`wn\` is Cramer's V on the haplotype table – the normalised
chi-square statistic, 0 at equilibrium and 1 when one locus determines
the other. It is the measure the HLA population-genetics literature
reports, and it is the one to compare across locus pairs with different
allele counts. \* \`dprime\` is Hedrick's multi-allelic D': the
allele-pair D' values weighted by the product of their marginal
frequencies. It is on the same scale as the two-allele D' people already
have intuitions for.

\`chisq\` and its \`df\` are reported as well, but a locus pair with
many rare alleles will have a sparse haplotype table, so treat the
p-value the way you would treat any sparse contingency table.

Use \`detail = TRUE\` to get the per-haplotype values instead: the ones
that tell you \*which\* alleles are in disequilibrium, which is usually
the interesting question.

## References

Hedrick PW (1987). Gametic disequilibrium measures: proceed with
caution. \*Genetics\* 117:331-341.

## See also

\[hlaHaplotypes()\] for the frequencies, \[alleleFrequency()\] for the
marginals.

## Examples

``` r
geno <- hlaGeno(data.frame(
  A_1 = c("A*01:01", "A*01:01", "A*02:01", "A*02:01"),
  A_2 = c("A*02:01", "A*01:01", "A*02:01", "A*02:01"),
  B_1 = c("B*08:01", "B*08:01", "B*44:02", "B*44:02"),
  B_2 = c("B*44:02", "B*08:01", "B*44:02", "B*44:02")
))
hlaLD(geno, loci = c("A", "B"), verbose = FALSE)
#>   locus_1 locus_2 n_samples n_haplotypes wn dprime chisq df     p_value
#> 1       A       B         4            2  1      1     8  1 0.004677735
hlaLD(geno, loci = c("A", "B"), detail = TRUE, verbose = FALSE)
#>   locus_1 allele_1 locus_2 allele_2 frequency expected         d dprime r2
#> 1       A  A*02:01       B  B*44:02     0.625 0.390625  0.234375      1  1
#> 2       A  A*01:01       B  B*08:01     0.375 0.140625  0.234375      1  1
#> 3       A  A*01:01       B  B*44:02     0.000 0.234375 -0.234375     -1  1
#> 4       A  A*02:01       B  B*08:01     0.000 0.234375 -0.234375     -1  1
```
