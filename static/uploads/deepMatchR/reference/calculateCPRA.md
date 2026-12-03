# Calculated panel-reactive antibody

The proportion of donors a recipient would be incompatible with, given a
list of unacceptable antigens and a reference allele-frequency table.

## Usage

``` r
calculateCPRA(
  unacceptable,
  frequencies,
  loci = NULL,
  at_resolution = NULL,
  verbose = TRUE
)
```

## Arguments

- unacceptable:

  Character vector of unacceptable allele names, or a
  \`virtualCrossmatch()\` result, from which the unacceptable rows are
  taken.

- frequencies:

  A data.frame of \`locus\`, \`allele\` and \`frequency\`, such as
  \[alleleFrequency()\] returns. Frequencies are used as given.

- loci:

  Restrict the calculation to these loci, or \`NULL\` to use every locus
  in \`frequencies\`.

- at_resolution:

  Truncate both the unacceptable antigens and the frequency table to
  this many fields before matching.

- verbose:

  Emit a message about unmatched antigens.

## Value

A single number between 0 and 1, with a per-locus breakdown on the
\`by_locus\` attribute and any unmatched antigens on \`unmatched\`.

## Details

\## The formula, and what it assumes

At each locus, \`f\` is the summed frequency of the unacceptable
alleles, so the chance a random donor carries none of them at that locus
is \`(1 - f)^2\` under Hardy-Weinberg. Multiplying across loci and
subtracting from one gives the cPRA.

That multiplication assumes the loci are independent, and HLA loci are
not: A, B and C are in strong linkage disequilibrium, as are DRB1 and
DQB1. The OPTN calculator uses haplotype frequencies from its reference
population instead, and will generally report a different number –
usually higher, because unacceptable antigens at linked loci travel
together. Use this for a cPRA against \*your own\* donor pool, which is
what the frequency argument is for and what the OPTN figure cannot give
you; use the official calculator for an allocation figure.

\## Unacceptable antigens the frequency table does not know

An unacceptable allele absent from \`frequencies\` contributes nothing,
which understates the cPRA. Those are counted and reported rather than
dropped quietly, and listed in the \`unmatched\` attribute.

## See also

\[alleleFrequency()\] to build the frequency table from a cohort,
\[virtualCrossmatch()\] for the single-donor counterpart.

## Examples

``` r
freq <- data.frame(
  locus = c("A", "A", "A", "B", "B"),
  allele = c("A*01:01", "A*02:01", "A*03:01", "B*07:02", "B*08:01"),
  frequency = c(0.2, 0.3, 0.5, 0.6, 0.4)
)
cpra <- calculateCPRA(c("A*01:01", "B*08:01"), freq, verbose = FALSE)
cpra
#> [1] 0.7696
#> attr(,"by_locus")
#>   locus n_unacceptable freq_unacceptable p_compatible
#> 1     A              1               0.2         0.64
#> 2     B              1               0.4         0.36
#> attr(,"unmatched")
#> character(0)
attr(cpra, "by_locus")
#>   locus n_unacceptable freq_unacceptable p_compatible
#> 1     A              1               0.2         0.64
#> 2     B              1               0.4         0.36
```
