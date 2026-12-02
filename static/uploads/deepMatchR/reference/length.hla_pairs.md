# Number of pairs

Number of pairs

## Usage

``` r
# S3 method for class 'hla_pairs'
length(x)
```

## Arguments

- x:

  An \`hla_pairs\` object.

## Value

Integer.

## Examples

``` r
rec <- hlaGeno(data.frame(A_1 = "A*01:01"))
don <- hlaGeno(data.frame(A_1 = "A*02:01"))
length(pairHLA(rec, don, verbose = FALSE))
#> [1] 1
```
