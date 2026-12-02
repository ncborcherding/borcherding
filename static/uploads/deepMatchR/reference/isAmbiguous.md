# Ambiguous calls

\`TRUE\` where a slot holds something other than one resolved allele: an
ambiguity list or an unexpanded NMDP code.

## Usage

``` r
isAmbiguous(x, ...)

# S3 method for class 'hla_genotype'
isAmbiguous(x, ...)
```

## Arguments

- x:

  An \`hla_genotype\` object.

- ...:

  Unused.

## Value

A logical matrix, samples by \`\<locus\>\_\<copy\>\`.

## Examples

``` r
geno <- hlaGeno(data.frame(A_1 = "A*01:01/A*01:02", A_2 = "A*02:01"))
isAmbiguous(geno)
#>          A_1   A_2
#> sample1 TRUE FALSE
```
