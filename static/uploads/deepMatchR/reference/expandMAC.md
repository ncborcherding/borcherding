# Expand NMDP multiple-allele codes into allele lists

Resolves a MAC such as \`"A\*01:AB"\` into the alleles it stands for.
Run \[updateMACData()\] once first: the registry is a 50 MB download
that the NMDP publishes under its own terms, so it is cached rather than
bundled.

## Usage

``` r
expandMAC(x, filter = TRUE, verbose = TRUE)
```

## Arguments

- x:

  Character vector of allele names, or an \`hla_genotype\`.

- filter:

  Logical. Drop expansion members that are not current alleles.

- verbose:

  Logical. Report what was expanded.

## Value

For a character vector, a \`data.frame\` with one row per input name:
\`allele\`, \`is_mac\`, \`code\`, \`n_alleles\`, \`n_dropped\` and
\`expansion\` (a list column of character vectors). For an
\`hla_genotype\`, the object with the \`candidates\` of its
\`nmdp_code\` calls filled in and those calls retyped as
\`ambiguity_list\`.

## Details

A code's subtype list is either a list of second fields or a list of
complete two-field designations, and the two expand differently.

\`"A\*01:AB"\` against the list \`01/02\` gives \`A\*01:01\` and
\`A\*01:02\`: the code's entries fill the field the code occupies.

\`"DRB1\*13:BM"\` against the list \`13:05/13:06/14:05\` gives
\`DRB1\*13:05\`, \`DRB1\*13:06\` and \`DRB1\*14:05\`: the entries
replace both fields, so the expansion can leave the first field the
typing was written with. Those codes exist precisely to span antigen
groups, and an expansion that forced the written first field back on
would drop members.

The expansion is then filtered against the current IPD-IMGT/HLA allele
list, because a code's membership is fixed when the code is issued while
the set of alleles that exist keeps changing. \`n_dropped\` counts
members that no longer name a current allele; set \`filter = FALSE\` to
see them.

A name is only treated as a MAC when it has exactly two fields and the
second is alphabetic. \`"A\*01:01"\` is an allele, \`"A\*01:01:AB"\` is
not a spelling the registry defines, and both come back unchanged with
\`is_mac = FALSE\`.

## See also

\[updateMACData()\], \[validateAllele()\], \[parseGLString()\]

## Examples

``` r
# Names that are not codes need no registry at all.
expandMAC(c("A*01:01", "B*07:02"), verbose = FALSE)
#>    allele is_mac code n_alleles n_dropped expansion
#> 1 A*01:01  FALSE <NA>        NA        NA          
#> 2 B*07:02  FALSE <NA>        NA        NA          

# \donttest{
# Expanding a code needs the cached registry, so this is skipped unless
# updateMACData() has been run on this machine.
if (file.exists(file.path(tools::R_user_dir("deepMatchR", "cache"),
                          "mac_cache.rds"))) {
  expandMAC("A*01:AB")
}
# }
```
