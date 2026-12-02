# Ambiguous calls

\`TRUE\` where a slot holds something other than one resolved allele: an
ambiguity list, an unexpanded NMDP code, or any call carrying more than
one candidate allele. The last covers a serologic call that
\[fromSerology()\] has expanded, which is ambiguous at allele level
however it was recorded.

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
