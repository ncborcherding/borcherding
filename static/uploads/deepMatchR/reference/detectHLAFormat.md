# Score an input against every registered format

Runs each registered format's detector and reports the ranked scores.
Useful on its own when \[loadHLA()\] declines to choose and you want to
see why.

## Usage

``` r
detectHLAFormat(input, verbose = TRUE)
```

## Arguments

- input:

  A \`data.frame\` or character vector, as read from a file.

- verbose:

  Logical. Message the winning format and its score.

## Value

A list with \`format\` (the winning name, or \`NA_character\_\` when no
format is a clear winner) and \`scores\`, a named numeric vector sorted
decreasing.

## See also

\[loadHLA()\], \[registerHLAFormat()\]

## Examples

``` r
df <- data.frame(A_1 = "A*01:01", A_2 = "A*02:01")
detectHLAFormat(df, verbose = FALSE)
#> $format
#> [1] "wide"
#> 
#> $scores
#>     wide glstring      hml     long serology 
#>        1        0        0        0        0 
#> 

detectHLAFormat("HLA-A*01:01+HLA-A*02:01", verbose = FALSE)
#> $format
#> [1] "glstring"
#> 
#> $scores
#> glstring      hml     long serology     wide 
#>        1        0        0        0        0 
#> 
```
