# Map allele names onto P-groups or G-groups

\`toPGroup()\` returns the P-group an allele belongs to: the set of
alleles whose proteins are identical across the antigen recognition
site. \`toGGroup()\` returns the G-group: the set whose nucleotide
sequences are identical across the exons encoding that site.

## Usage

``` r
toPGroup(x, verbose = TRUE)

toGGroup(x, verbose = TRUE)
```

## Arguments

- x:

  Character vector of allele names, or an \`hla_genotype\`.

- verbose:

  Logical. Message a summary.

## Value

A \`data.frame\` with one row per input name, in input order:
\`allele\`, \`locus\`, \`group\`, \`n_candidates\`. \`attr(,
"imgt_version")\` names the release used.

## Details

The two differ in the resolution they need, and the difference is a
property of the nomenclature rather than of this implementation.

A two-field name already fixes the protein, so it fixes the P-group. In
the shipped tables not one of the 8080 two-field stems spans more than
one P-group, so \`toPGroup()\` answers from two fields.

A G-group is nucleotide identity, and synonymous substitutions split one
protein across several G-groups: the two-field stem \`G\*01:01\` spans
nine of them, and 104 stems span more than one. Three fields are enough
– no three-field stem in the shipped tables spans two G-groups. So a
name whose G-groups number more than one gets \`NA\` with the count in
\`n_candidates\`, rather than one group picked from several; a two-field
name that happens to cover exactly one G-group is answered, since for
that name there is nothing to choose between.

An allele in no group is not an error. A P-group or G-group is only
named when it has more than one member, so an allele whose protein (or
whose ARS nucleotide sequence) is unique to it has no group, and
\`group\` is \`NA\` with \`n_candidates\` 0. The WMDA convention of
writing such an allele as its own group is not followed here, because
inventing \`"A\*01:32P"\` for a group that the nomenclature does not
define would make a name no file contains.

## See also

\[hlaResolution()\], \[validateAllele()\]

## Examples

``` r
# Two fields are enough for a P-group.
toPGroup(c("A*01:01", "A*02:01", "B*07:02"), verbose = FALSE)
#>    allele locus    group n_candidates
#> 1 A*01:01     A A*01:01P            1
#> 2 A*02:01     A A*02:01P            1
#> 3 B*07:02     B B*07:02P            1

# They are not enough for a G-group: C*07:01 spans several.
toGGroup(c("A*01:01:01:01", "C*07:01"), verbose = FALSE)
#>          allele locus       group n_candidates
#> 1 A*01:01:01:01     A A*01:01:01G            1
#> 2       C*07:01     C        <NA>            8
```
