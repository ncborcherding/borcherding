# The edge table of a pair object

The edge table of a pair object

## Usage

``` r
hlaPairs(x, ...)

# S3 method for class 'hla_pairs'
hlaPairs(x, ...)
```

## Arguments

- x:

  An \`hla_pairs\` object.

- ...:

  Unused.

## Value

A \`data.table\` with one row per pair.

## Examples

``` r
rec <- hlaGeno(data.frame(A_1 = "A*01:01", A_2 = "A*02:01"))
don <- hlaGeno(data.frame(A_1 = "A*01:01", A_2 = "A*03:01"))
hlaPairs(pairHLA(rec, don, verbose = FALSE))
#>    pair_id recipient_id  donor_id relationship candidate_rank  graft
#>     <char>       <char>    <char>       <char>          <int> <char>
#> 1:   pair1      sample1 D.sample1         <NA>             NA   <NA>
```
