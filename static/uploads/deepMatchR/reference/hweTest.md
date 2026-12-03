# Hardy-Weinberg equilibrium test

Tests whether genotype counts at a locus match the proportions expected
from its allele frequencies. The default is a Monte Carlo exact test,
which is the appropriate choice for loci with many alleles; the
chi-square goodness-of-fit test is available and reports when its
approximation has broken down.

## Usage

``` r
hweTest(x, ...)

# S3 method for class 'hla_genotype'
hweTest(
  x,
  loci = NULL,
  at_resolution = NULL,
  method = c("exact", "chisq"),
  n_sim = 10000L,
  seed = NULL,
  verbose = TRUE,
  ...
)

# S3 method for class 'hla_pairs'
hweTest(x, ...)
```

## Arguments

- x:

  An \`hla_genotype\` or \`hla_pairs\` object.

- ...:

  Passed between methods.

- loci:

  Loci to test, or \`NULL\` for all of them.

- at_resolution:

  Truncate alleles to this many fields first.

- method:

  \`"exact"\` (default) for the Monte Carlo exact test, or \`"chisq"\`
  for the goodness-of-fit test.

- n_sim:

  Permutations for the exact test.

- seed:

  Optional seed, so a Monte Carlo p-value is reproducible.

- verbose:

  Emit messages, including the small-expected-count warning for \`method
  = "chisq"\`.

## Value

A data.frame with columns \`locus\`, \`n_samples\`, \`n_alleles\`,
\`obs_het\`, \`exp_het\`, \`statistic\`, \`df\`, \`p_value\` and
\`method\`. \`statistic\` and \`df\` are \`NA\` for the exact test,
which has neither.

## Details

\## Why the exact test is the default

A locus with \`k\` observed alleles has \`k(k+1)/2\` genotype classes.
At 50 alleles that is 1,275 classes for perhaps a few hundred samples,
so almost every expected count is far below 1 and the chi-square
approximation does not hold. The exact test instead conditions on the
observed allele counts and asks how unusual the observed genotype array
is among arrays with the same allele counts, using Levene's conditional
probability. Arrays are drawn by permuting the pooled alleles, which is
the random-union-of-gametes null, and the p-value is the proportion of
draws no more probable than what was observed. It is a Monte Carlo
p-value, so it carries its own simulation error – raise \`n_sim\` for a
tighter one.

\## Which samples count

Only samples with exactly two resolved alleles at the locus, since
anything else is not a genotype. \`n_samples\` reports how many that
was, which will be below the cohort size whenever typing is incomplete.

## References

Levene H (1949). On a matching problem arising in genetics. \*Annals of
Mathematical Statistics\* 20:91-94.

Guo SW, Thompson EA (1992). Performing the exact test of Hardy-Weinberg
proportion for multiple alleles. \*Biometrics\* 48:361-372.

## See also

\[alleleFrequency()\] for the frequencies this conditions on.

## Examples

``` r
set.seed(1)
geno <- simulateCohort(n = 60, loci = "A", verbose = FALSE)
hweTest(geno, n_sim = 500, seed = 1, verbose = FALSE)
#>   locus n_samples n_alleles   obs_het   exp_het statistic df   p_value method
#> 1     A        60        19 0.8833333 0.8929972        NA NA 0.4091816  exact
```
