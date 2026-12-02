# Homozygosity per locus

\`TRUE\` where every resolved call at a locus is the same allele and
more than one copy was resolved. A locus with a single resolved call and
an untyped second slot is \`NA\`, not \`TRUE\`: the wide format cannot
tell a homozygote from an unreported second allele, and this accessor
refuses to guess.

## Usage

``` r
isHomozygous(x, ...)

# S3 method for class 'hla_genotype'
isHomozygous(x, loci = NULL, ...)
```

## Arguments

- x:

  An \`hla_genotype\` object.

- ...:

  Unused.

- loci:

  Optional loci to restrict to.

## Value

A logical matrix, samples by loci.

## Examples

``` r
geno <- hlaGeno(data.frame(A_1 = "A*01:01", A_2 = "A*01:01", B_1 = "B*07:02"))
isHomozygous(geno)
#>            A  B
#> sample1 TRUE NA
```
