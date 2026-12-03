# Residue Dosage Matrix for a Genotype Object

Encodes HLA typings as the number of copies carrying each amino acid at
each IMGT position – the numeric representation that per-position
association testing, fine mapping, PCA of allele space and clustering
all want, and the one an allele name cannot provide.

Features are named \`\<locus\>\_\<position\>\_\<residue\>\`, e.g.
\`DRB1_86_G\`, in mature-protein numbering. See \[alleleResidues()\] for
how that numbering is derived.

## Usage

``` r
hlaDosage(x, ...)

# S3 method for class 'hla_genotype'
hlaDosage(
  x,
  loci = NULL,
  positions = NULL,
  domain = c("abd", "all"),
  encoding = c("dosage", "onehot"),
  copies = c("typed", "two"),
  at_resolution = NULL,
  drop_invariant = TRUE,
  verbose = TRUE,
  ...
)

# S3 method for class 'hla_pairs'
hlaDosage(x, ...)
```

## Arguments

- x:

  An \`hla_genotype\` or \`hla_pairs\` object.

- ...:

  Unused.

- loci:

  Loci to encode. \`NULL\` uses every locus on the object that can be
  numbered; loci that cannot are dropped with a message.

- positions:

  Integer vector of mature-protein positions, applied to every locus.
  \`NULL\` uses \`domain\`.

- domain:

  Which positions to use when \`positions\` is \`NULL\`. \`"abd"\` (the
  default) is the antigen-binding domain; \`"all"\` is every position
  the locus reference allele has. See \[alleleResidues()\].

- encoding:

  \`"dosage"\` gives the number of typed copies carrying the residue;
  \`"onehot"\` gives 1 if any typed copy carries it.

- copies:

  \`"typed"\` counts only the copies that resolved to an allele, so a
  locus with one resolved call has a denominator of 1. \`"two"\` assumes
  a single resolved call is a homozygote and doubles it, which is how
  most labs report homozygotes but is an assumption the object cannot
  verify.

- at_resolution:

  Optional field depth (1-4) to truncate alleles to before looking up
  sequences. Useful for making cohorts typed at different depths
  comparable; \`NULL\` (the default) uses each call as typed.

- drop_invariant:

  Drop features that take the same value in every sample. On by default,
  since an invariant column carries no information and the full
  antigen-binding domain produces thousands of them.

- verbose:

  Logical; report dropped loci, unplaced alleles and the feature count.

## Value

A numeric matrix, samples by features. Two attributes carry what the
matrix cannot:

\* \`features\` – a data.frame with the \`locus\`, \`position\` and
\`residue\` behind each column, so a position-level test can group
columns without parsing their names. \* \`n_typed\` – an integer matrix,
samples by loci, of how many copies were counted. The dosage
denominator.

\`NA\` marks a value the typing does not determine: a locus with no
resolved call, or a position the allele's IMGT entry does not cover. A
locus typed as genuinely absent (\`DRB3\`/\`DRB4\`/\`DRB5\`) is 0 rather
than \`NA\`, because the gene really carries no residues.

## Details

A dosage of 0 and an \`NA\` mean different things and are kept apart. 0
is "this sample's typed copies do not carry this residue"; \`NA\` is
"the typing does not say". A position is \`NA\` for a sample whenever
any of its typed copies has no residue there, which happens for the many
IMGT entries that are translations of exon 2 alone.

For a residue-level \`SummarizedExperiment\`, transpose: features belong
in rows in Bioconductor's orientation, and \`attr(d, "features")\` is
the \`rowData\`. \[asSummarizedExperiment()\] builds the locus-slot
container instead, which is a different row space.

## See also

\[alleleResidues()\] for the residues themselves,
\[positionVariability()\] for which positions are worth encoding.

## Examples

``` r
# \donttest{
# Requires the IMGT/HLA protein set (downloaded and cached by immReferent).
geno <- hlaGeno(data.frame(
  DRB1_1 = c("DRB1*01:01", "DRB1*04:01", "DRB1*15:01"),
  DRB1_2 = c("DRB1*01:01", "DRB1*15:01", "DRB1*15:01")
))
d <- hlaDosage(geno, positions = c(11, 13, 71, 86))
#> Encoded 11 feature(s) over 4 position(s) and 1 locus/loci.
d
#>         DRB1_11_L DRB1_11_P DRB1_11_V DRB1_13_F DRB1_13_H DRB1_13_R DRB1_71_A
#> sample1         2         0         0         2         0         0         0
#> sample2         0         1         1         0         1         1         1
#> sample3         0         2         0         0         0         2         2
#>         DRB1_71_K DRB1_71_R DRB1_86_G DRB1_86_V
#> sample1         0         2         2         0
#> sample2         1         0         1         1
#> sample3         0         0         0         2
#> attr(,"features")
#>    locus position residue
#> 1   DRB1       11       L
#> 2   DRB1       11       P
#> 3   DRB1       11       V
#> 4   DRB1       13       F
#> 5   DRB1       13       H
#> 6   DRB1       13       R
#> 7   DRB1       71       A
#> 8   DRB1       71       K
#> 9   DRB1       71       R
#> 10  DRB1       86       G
#> 11  DRB1       86       V
#> attr(,"n_typed")
#>         DRB1
#> sample1    2
#> sample2    2
#> sample3    2

# The features behind the columns, and the dosage denominator.
head(attr(d, "features"))
#>   locus position residue
#> 1  DRB1       11       L
#> 2  DRB1       11       P
#> 3  DRB1       11       V
#> 4  DRB1       13       F
#> 5  DRB1       13       H
#> 6  DRB1       13       R
attr(d, "n_typed")
#>         DRB1
#> sample1    2
#> sample2    2
#> sample3    2
# }
```
