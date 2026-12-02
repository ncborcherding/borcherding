# Expand Serologic Antigens into Candidate Alleles

Reverses \[toSerology()\]: given a serologic antigen such as \`"A1"\` or
\`"DR15"\`, returns the alleles that WMDA assigns to it. This is what
turns a legacy serologic archive loaded by \[loadHLA()\] into something
the allele-level verbs can use.

## Usage

``` r
fromSerology(
  x,
  expand = c("splits", "exact", "broad"),
  return = c("alleles", "data.frame", "genotype"),
  na_action = c("NA", "warn", "error"),
  verbose = TRUE
)
```

## Arguments

- x:

  A character vector of serologic antigens (\`"A1"\`, \`"Cw7"\`,
  \`"DR15"\`, optionally \`HLA-\` prefixed), or an \`hla_genotype\`
  object whose calls include serologic rows.

- expand:

  How far to widen the candidate set beyond the antigen as written:

  - \`"splits"\` (default): a broad antigen also brings in the alleles
    assigned to its splits, because a broad-level typing is compatible
    with any of them. A split brings in only itself.

  - \`"exact"\`: only alleles assigned that antigen number.

  - \`"broad"\`: additionally walk a split up to its broad and include
    the alleles assigned only at broad level. The conservative superset,
    appropriate when a missed candidate is costlier than an extra one.

- return:

  Output format:

  - \`"alleles"\` (default): a named list, one character vector of
    candidate alleles per input antigen.

  - \`"data.frame"\`: one row per candidate allele.

  - \`"genotype"\`: only for an \`hla_genotype\` input; the object back
    with the \`candidates\` column of its serologic rows filled in.

- na_action:

  How to handle an antigen with no expansion: \`"NA"\` (default) yields
  an empty candidate vector, \`"warn"\` does the same with a warning,
  \`"error"\` stops.

- verbose:

  Logical; report how many rows were expanded.

## Value

See \`return\`. A list for \`"alleles"\`, a \`data.frame\` for
\`"data.frame"\`, an \`hla_genotype\` for \`"genotype"\`. An antigen
with no expansion is an empty character vector in the list form, and a
single row of \`NA\` candidates in the table form, so a requested
antigen never simply vanishes from the output.

## Details

Candidates come from the bundled WMDA \`rel_dna_ser\` mapping, at two
fields, and are therefore a snapshot of one IMGT release: an allele
assigned to an antigen after that release will not appear.
\[updateWmdaData()\] refreshes it.

Two limits are worth knowing before relying on the result.

\*\*DP antigens cannot be reversed.\*\* The WMDA table carries no
serologic assignments for DPB1 at all, so \`fromSerology("DP4")\` has
nothing to return. This is a property of the reference data, not of this
function.

\*\*A broad antigen stays broad.\*\* Where WMDA assigns an allele only
at broad level (for example the many B\\15 alleles recorded as B15
rather than B62 or B63), no information exists to narrow it, and
\`expand = "splits"\` widens rather than narrows: it adds the
split-assigned alleles to the broad-assigned ones, since a report of B15
is compatible with all of them.

For an \`hla_genotype\` input the expansion is written to \`candidates\`
and \`allele\` is left \`NA\`, so nothing downstream mistakes a
serologic antigen for a resolved allele. One correction is applied: when
every candidate for a row sits at a single gene other than the one the
row was filed under, the row's locus is moved there. That is what turns
a \`DR51\` recorded in a DRB1 column into a DRB5 call.

## See also

\[toSerology()\] for the forward direction, \[loadHLA()\] for the
\`"serology"\` input format.

## Examples

``` r
# A1 is a narrow antigen
length(fromSerology("A1")[["A1"]])
#> [1] 439

# DR51 is the serologic equivalent of DRB5, not DRB1
utils::head(fromSerology("DR51")[["DR51"]], 3)
#> [1] "DRB5*01:01" "DRB5*01:02" "DRB5*01:03"

# a broad antigen widens to its splits
lengths(fromSerology("A10", expand = "exact"))
#> A10 
#>   6 
lengths(fromSerology("A10", expand = "splits"))
#> A10 
#> 423 

# one row per candidate
utils::head(fromSerology(c("A1", "B7"), return = "data.frame"), 3)
#>   antigen locus  allele serology    via
#> 1      A1     A A*01:01        1 direct
#> 2      A1     A A*01:02        1 direct
#> 3      A1     A A*01:03        1 direct
```
