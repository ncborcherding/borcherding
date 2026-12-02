# Observed copy number per locus

Counts calls that resolved to an actual allele. This is the accessor
that makes DRB3/4/5 tractable: a locus with no rows was never on the
panel, a locus whose call is \`absent\` was typed and found not present,
and both are distinguishable from a locus that was attempted but
returned nothing.

## Usage

``` r
copyNumber(x, ...)

# S3 method for class 'hla_genotype'
copyNumber(x, loci = NULL, ...)
```

## Arguments

- x:

  An \`hla_genotype\` object.

- ...:

  Unused.

- loci:

  Optional loci to restrict to.

## Value

An integer matrix, samples by loci.

## Examples

``` r
geno <- hlaGeno(data.frame(
  A_1 = "A*01:01", A_2 = "A*02:01",
  DRB3_1 = "DRBX*NNNN"
))
copyNumber(geno)
#>         A DRB3
#> sample1 2    0
```
