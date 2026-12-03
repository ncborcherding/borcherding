# Coerce a Genotype Object to a SummarizedExperiment

Turns an \`hla_genotype\` into a \`SummarizedExperiment\` with one row
per locus slot and one column per sample, so the object can be handed to
the rest of Bioconductor. \`as(x, "SummarizedExperiment")\` does the
same thing.

## Usage

``` r
asSummarizedExperiment(x, assays = .SE_ASSAYS, ...)
```

## Arguments

- x:

  An \`hla_genotype\` object.

- assays:

  Which assays to build, from \`"allele"\`, \`"allele_raw"\`,
  \`"call_type"\`, \`"resolution"\` and \`"ambiguous"\`. The first
  becomes the container's primary assay.

- ...:

  Unused.

## Value

A \`SummarizedExperiment\`.

## Details

\`rowData\` carries the \`locus\` and \`copy\` of each slot, so a row
subset by locus is a \`rowData\` query. \`colData\` is whatever
\[hlaMeta()\] holds. \`metadata\` keeps the fields that are properties
of the typing rather than of any one call: \`loci\`, \`imgt_version\`,
\`typing\` and \`provenance\`.

Only \`resolution\` and \`ambiguous\` are numeric or logical; the allele
and call-type assays are character matrices. That is deliberate – an
allele name is not a measurement, and encoding it as one is how allele
identity gets silently treated as an ordered quantity. The numeric assay
downstream modelling wants is residue dosage, which \[hlaDosage()\]
builds; its features are residues rather than locus slots, so it is a
different row space and goes into its own container.

Rows are ordered by locus, in the object's own locus order, then by
copy, so two objects over the same panel coerce to the same row order.

## See also

\[hlaCalls()\] for the long form this is built from, \[hlaDosage()\] for
the numeric residue-level matrix.

## Examples

``` r
geno <- hlaGeno(data.frame(
  A_1 = c("A*01:01", "A*02:01"),
  A_2 = c("A*02:01", "A*03:01"),
  B_1 = c("B*07:02", "B*08:01")
))
se <- asSummarizedExperiment(geno)
dim(se)
#> [1] 3 2
SummarizedExperiment::assayNames(se)
#> [1] "allele"     "allele_raw" "call_type"  "resolution" "ambiguous" 
```
