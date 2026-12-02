# Allele calls as a matrix

Allele calls as a matrix

## Usage

``` r
hlaAlleles(x, ...)

# S3 method for class 'hla_genotype'
hlaAlleles(x, locus = NULL, sample = NULL, raw = TRUE, ...)
```

## Arguments

- x:

  An \`hla_genotype\` object.

- ...:

  Unused.

- locus:

  Optional locus or loci to restrict to.

- sample:

  Optional sample id(s) to restrict to.

- raw:

  If \`TRUE\` return \`allele_raw\` (preserving ambiguity strings and
  serologic calls); otherwise return the canonical \`allele\`, which is
  \`NA\` for anything not resolved to a single allele.

## Value

A character matrix, samples by \`\<locus\>\_\<copy\>\`.

## Examples

``` r
geno <- hlaGeno(data.frame(A_1 = "A*01:01", A_2 = "A*02:01", B_1 = "B*07:02"))
hlaAlleles(geno)
#>         A_1       A_2       B_1      
#> sample1 "A*01:01" "A*02:01" "B*07:02"
hlaAlleles(geno, locus = "A")
#>         A_1       A_2      
#> sample1 "A*01:01" "A*02:01"
```
