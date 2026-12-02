# Per-sample metadata

Covariates carried alongside the typing. When the object predates the
metadata field, any non-allele columns of the underlying wide data frame
are returned instead, so a spreadsheet with \`age\` and \`outcome\`
columns yields those for free.

## Usage

``` r
hlaMeta(x, ...)

# S3 method for class 'hla_genotype'
hlaMeta(x, ...)

hlaMeta(x) <- value
```

## Arguments

- x:

  An \`hla_genotype\` object.

- ...:

  Unused.

- value:

  A data frame with one row per sample.

## Value

A \`data.frame\` with one row per sample.

## Examples

``` r
geno <- hlaGeno(data.frame(A_1 = "A*01:01", age = 50))
hlaMeta(geno)
#>   age
#> 1  50
```
