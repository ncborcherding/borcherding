# Allele frequencies with confidence intervals

Counts resolved alleles per locus and divides by the number of
chromosomes actually observed at that locus, with a Wilson score
interval on each frequency.

## Usage

``` r
alleleFrequency(x, ...)

# S3 method for class 'hla_genotype'
alleleFrequency(
  x,
  loci = NULL,
  at_resolution = NULL,
  conf_level = 0.95,
  min_count = 0L,
  verbose = TRUE,
  ...
)

# S3 method for class 'hla_pairs'
alleleFrequency(x, ...)
```

## Arguments

- x:

  An \`hla_genotype\` or \`hla_pairs\` object.

- ...:

  Passed between methods.

- loci:

  Loci to tabulate, or \`NULL\` for all of them.

- at_resolution:

  Truncate alleles to this many fields before counting, which is how you
  move between allele-level and two-field frequencies.

- conf_level:

  Coverage of the Wilson interval.

- min_count:

  Drop alleles seen fewer than this many times.

- verbose:

  Emit a summary message.

## Value

A data.frame with columns \`locus\`, \`allele\`, \`count\`,
\`n_chromosomes\`, \`frequency\`, \`conf_low\` and \`conf_high\`,
ordered by locus and then descending frequency.

## Details

The denominator is observed chromosomes, not twice the number of
samples. A sample with one resolved allele at a locus contributes one
chromosome, and a sample with none contributes nothing – so a half-typed
cohort gives smaller counts rather than frequencies biased toward
whatever was reported. \`n_chromosomes\` is returned so the denominator
is never implicit.

Only calls resolved to a single allele are counted. A serologic call, an
ambiguity string or an NMDP code names a set of alleles rather than one,
so counting it would mean choosing a member; those are excluded and the
chromosome is not counted.

## See also

\[hweTest()\] for the Hardy-Weinberg check on the same counts,
\[hlaLD()\] for two-locus linkage disequilibrium.

## Examples

``` r
geno <- hlaGeno(data.frame(
  A_1 = c("A*01:01", "A*02:01", "A*02:01", "A*03:01"),
  A_2 = c("A*02:01", "A*02:01", "A*03:01", "A*03:01")
))
alleleFrequency(geno, verbose = FALSE)
#>   locus  allele count n_chromosomes frequency   conf_low conf_high
#> 1     A A*02:01     4             8     0.500 0.21521606 0.7847839
#> 2     A A*03:01     3             8     0.375 0.13684429 0.6942576
#> 3     A A*01:01     1             8     0.125 0.02241749 0.4708882

# Two-field frequencies from allele-level typing.
alleleFrequency(geno, at_resolution = 1L, verbose = FALSE)
#>   locus allele count n_chromosomes frequency   conf_low conf_high
#> 1     A   A*02     4             8     0.500 0.21521606 0.7847839
#> 2     A   A*03     3             8     0.375 0.13684429 0.6942576
#> 3     A   A*01     1             8     0.125 0.02241749 0.4708882
```
