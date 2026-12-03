# Two-locus haplotype frequencies

Maximum-likelihood haplotype frequencies for a pair of loci, estimated
by EM. Phase is not observed in typing data, so a double heterozygote is
consistent with two different haplotype pairs and the frequencies have
to be inferred rather than counted.

## Usage

``` r
hlaHaplotypes(x, ...)

# S3 method for class 'hla_genotype'
hlaHaplotypes(
  x,
  loci,
  at_resolution = NULL,
  tol = 1e-08,
  max_iter = 500L,
  min_freq = 0,
  verbose = TRUE,
  ...
)

# S3 method for class 'hla_pairs'
hlaHaplotypes(x, ...)
```

## Arguments

- x:

  An \`hla_genotype\` or \`hla_pairs\` object.

- ...:

  Passed between methods.

- loci:

  Exactly two loci.

- at_resolution:

  Truncate alleles to this many fields first.

- tol:

  Convergence tolerance on the largest frequency change.

- max_iter:

  Iteration cap.

- min_freq:

  Drop haplotypes estimated below this frequency from the returned
  table. They still contributed to the fit.

- verbose:

  Report the number of samples, haplotypes and iterations.

## Value

A data.frame with columns \`locus_1\`, \`allele_1\`, \`locus_2\`,
\`allele_2\` and \`frequency\`, ordered by descending frequency, with
the number of samples used in the \`n_samples\` attribute and whether EM
converged in \`converged\`.

## Details

Exactly two loci. The EM for three or more loci is the same idea but the
number of phase configurations grows quickly and the likelihood surface
stops being well behaved; for multi-locus haplotypes use a dedicated
implementation such as the \`haplo.stats\` package.

Only samples with two resolved alleles at both loci are used, since a
sample missing an allele at either locus contributes no phase
information. Iteration starts from linkage equilibrium and stops when no
frequency moves by more than \`tol\`.

## See also

\[hlaLD()\], which builds on these frequencies.

## Examples

``` r
geno <- hlaGeno(data.frame(
  A_1 = c("A*01:01", "A*01:01", "A*02:01", "A*02:01"),
  A_2 = c("A*02:01", "A*01:01", "A*02:01", "A*02:01"),
  B_1 = c("B*08:01", "B*08:01", "B*44:02", "B*44:02"),
  B_2 = c("B*44:02", "B*08:01", "B*44:02", "B*44:02")
))
hlaHaplotypes(geno, loci = c("A", "B"), verbose = FALSE)
#>   locus_1 allele_1 locus_2 allele_2 frequency
#> 1       A  A*02:01       B  B*44:02     0.625
#> 2       A  A*01:01       B  B*08:01     0.375
```
