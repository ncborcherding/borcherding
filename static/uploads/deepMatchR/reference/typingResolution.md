# Typing resolution per sample and locus

The number of fields resolved for each call. \`NA\` where the call is
not a single allele (serology, an NMDP code, an absent gene or an
untyped slot).

## Usage

``` r
typingResolution(x, ...)

# S3 method for class 'hla_genotype'
typingResolution(x, ...)
```

## Arguments

- x:

  An \`hla_genotype\` object.

- ...:

  Unused.

## Value

An integer matrix, samples by \`\<locus\>\_\<copy\>\`.

## Examples

``` r
geno <- hlaGeno(data.frame(A_1 = "A*01:01:01:01", A_2 = "A*02:01"))
typingResolution(geno)
#>         A_1 A_2
#> sample1   4   2
```
