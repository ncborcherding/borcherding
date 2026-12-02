# IMGT/HLA release recorded on the object

IMGT/HLA release recorded on the object

## Usage

``` r
imgtVersion(x, ...)

# S3 method for class 'hla_genotype'
imgtVersion(x, ...)

imgtVersion(x) <- value
```

## Arguments

- x:

  An \`hla_genotype\` object.

- ...:

  Unused.

- value:

  An IMGT release string, e.g. \`"3.57.0"\`.

## Value

Character scalar, \`NA_character\_\` when not recorded.

## Examples

``` r
geno <- hlaGeno(data.frame(A_1 = "A*01:01"))
imgtVersion(geno) <- "3.57.0"
imgtVersion(geno)
#> [1] "3.57.0"
```
