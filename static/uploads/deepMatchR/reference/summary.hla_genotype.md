# Summarize a genotype object

Summarize a genotype object

## Usage

``` r
# S3 method for class 'hla_genotype'
summary(object, ...)
```

## Arguments

- object:

  An \`hla_genotype\` object.

- ...:

  Unused.

## Value

A \`data.frame\`, one row per locus, giving the number of samples with
at least one resolved call, total resolved calls, and counts of
ambiguous, absent and untyped slots.

## Examples

``` r
geno <- hlaGeno(data.frame(
  A_1 = "A*01:01", A_2 = "A*02:01",
  B_1 = "B*07:02/B*07:03", DRB3_1 = "DRBX*NNNN"
))
summary(geno)
#>   locus samples resolved ambiguous serologic absent untyped
#> 1     A       1        2         0         0      0       0
#> 2     B       1        0         1         0      0       0
#> 3  DRB3       1        0         0         0      1       0
```
