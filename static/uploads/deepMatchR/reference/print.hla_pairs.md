# Print a pair object

Print a pair object

## Usage

``` r
# S3 method for class 'hla_pairs'
print(x, ...)
```

## Arguments

- x:

  An \`hla_pairs\` object.

- ...:

  Unused.

## Value

\`x\`, invisibly.

## Examples

``` r
rec <- hlaGeno(data.frame(A_1 = "A*01:01"))
don <- hlaGeno(data.frame(A_1 = "A*02:01"))
print(pairHLA(rec, don, verbose = FALSE))
#> HLA Pairs
#>   Pairs:    1
#>   Samples:  2
#>   Loci:     A
#>   Direction: HvG
#>   First pair(s):
#>     pair1: sample1 <- D.sample1
#> Pass to matchLoad()
```
