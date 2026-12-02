# Subset a genotype object by sample and locus

Subset a genotype object by sample and locus

## Usage

``` r
# S3 method for class 'hla_genotype'
x[i, j, ..., drop = FALSE]
```

## Arguments

- x:

  An \`hla_genotype\` object.

- i:

  Samples: character ids, integer positions or logical.

- j:

  Loci: character names, integer positions or logical.

- ...:

  Unused.

- drop:

  Ignored; present for signature compatibility.

## Value

An \`hla_genotype\` object.

## Examples

``` r
geno <- hlaGeno(data.frame(
  A_1 = c("A*01:01", "A*02:01"),
  B_1 = c("B*07:02", "B*08:01")
))
geno[1, ]
#> HLA Genotype Data
#> -----------------
#> Loci present: A, B 
#> Number of samples: 1 
#> 
#>       A_1     B_1
#> 1 A*01:01 B*07:02
geno[, "A"]
#> HLA Genotype Data
#> -----------------
#> Loci present: A 
#> Number of samples: 2 
#> 
#>       A_1
#> 1 A*01:01
#> 2 A*02:01
```
