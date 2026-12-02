# Dimension names of a genotype object

Dimension names of a genotype object

## Usage

``` r
# S3 method for class 'hla_genotype'
dimnames(x)
```

## Arguments

- x:

  An \`hla_genotype\` object.

## Value

A list of sample ids and loci.

## Examples

``` r
dimnames(hlaGeno(data.frame(A_1 = "A*01:01", B_1 = "B*07:02")))
#> [[1]]
#> [1] "sample1"
#> 
#> [[2]]
#> [1] "A" "B"
#> 
```
