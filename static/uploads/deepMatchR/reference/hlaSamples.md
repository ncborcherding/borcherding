# Sample identifiers

Sample identifiers

## Usage

``` r
hlaSamples(x, ...)

# S3 method for class 'hla_genotype'
hlaSamples(x, ...)

# S3 method for class 'hla_pairs'
hlaSamples(x, ...)
```

## Arguments

- x:

  An \`hla_genotype\` object.

- ...:

  Unused.

## Value

Character vector of sample ids.

## Examples

``` r
geno <- hlaGeno(data.frame(A_1 = c("A*01:01", "A*02:01")))
hlaSamples(geno)
#> [1] "sample1" "sample2"
```
