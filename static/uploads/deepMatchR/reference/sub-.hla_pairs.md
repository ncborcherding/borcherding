# Subset pairs

Keeps the selected edges and drops any sample no longer referenced, so a
subset of a large cohort does not carry the whole cohort's typing with
it.

## Usage

``` r
# S3 method for class 'hla_pairs'
x[i, ...]
```

## Arguments

- x:

  An \`hla_pairs\` object.

- i:

  Pairs: \`pair_id\` strings, integer positions or logical.

- ...:

  Unused.

## Value

An \`hla_pairs\` object.

## Examples

``` r
rec <- hlaGeno(data.frame(A_1 = c("A*01:01", "A*02:01")))
don <- hlaGeno(data.frame(A_1 = c("A*03:01", "A*11:01")))
p <- pairHLA(rec, don, verbose = FALSE)
length(p[1])
#> [1] 1
```
