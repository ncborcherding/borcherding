# Dimensions of a genotype object

Dimensions of a genotype object

## Usage

``` r
# S3 method for class 'hla_genotype'
dim(x)
```

## Arguments

- x:

  An \`hla_genotype\` object.

## Value

Integer vector \`c(n_samples, n_loci)\`.

## Examples

``` r
dim(hlaGeno(data.frame(A_1 = "A*01:01", B_1 = "B*07:02")))
#> [1] 1 2
```
