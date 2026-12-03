# WMDA P-Group and G-Group Membership

Allele-level membership of the IPD-IMGT/HLA P-groups and G-groups,
parsed from \`hla_nom_p.txt\` and \`hla_nom_g.txt\`. A P-group is a set
of alleles with identical protein sequences across the antigen
recognition site; a G-group is a set with identical nucleotide sequences
across the exons encoding it.

## Usage

``` r
data(deepMatchR_wmda_groups)
```

## Format

A data.table with the following columns:

- locus:

  \`character\`. HLA locus without the asterisk, e.g. \`"A"\`,
  \`"DRB1"\`.

- allele:

  \`character\`. Member allele, without the locus prefix, at the
  resolution the nomenclature file states, e.g. \`"01:01:01:01"\`.

- group:

  \`character\`. Group designation without the locus prefix, e.g.
  \`"01:01:01G"\`.

- type:

  \`character\`. \`"P"\` or \`"G"\`.

## Source

\`hla_nom_p.txt\` and \`hla_nom_g.txt\` from the IPD-IMGT/HLA GitHub
repository (<https://github.com/ANHIG/IMGTHLA/tree/Latest/wmda>), built
by \`data-raw/build-nomenclature.R\`.

## Details

Only alleles that belong to a named group have rows. An allele whose
protein (or ARS nucleotide sequence) is unique to it has no group and so
no row, which is why
[`toPGroup`](https://www.borch.dev/uploads/deepMatchR/reference/toPGroup.md)
reports \`n_candidates\` 0 rather than inventing a single-member group
name.

A group name is unique only within a locus: \`"01:01:01G"\` names a
group at \`A\*\` and a different one at \`B\*\`, so the key is \`(locus,
allele, type)\`.

\`attr(, "imgt_version")\` records the IPD-IMGT/HLA release the table
was built from.

## See also

[`toPGroup`](https://www.borch.dev/uploads/deepMatchR/reference/toPGroup.md),
[`toGGroup`](https://www.borch.dev/uploads/deepMatchR/reference/toPGroup.md),
[`deepMatchR_wmda_alleles`](https://www.borch.dev/uploads/deepMatchR/reference/deepMatchR_wmda_alleles.md)

## Examples

``` r
data(deepMatchR_wmda_groups)
dim(deepMatchR_wmda_groups)
#> [1] 44669     4
head(deepMatchR_wmda_groups, 3)
#> Key: <locus, allele, type>
#>     locus       allele     group   type
#>    <char>       <char>    <char> <char>
#> 1:      A  01:01:01:01 01:01:01G      G
#> 2:      A  01:01:01:01    01:01P      P
#> 3:      A 01:01:01:02N 01:01:01G      G
```
