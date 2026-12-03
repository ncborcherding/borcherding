# HLA-DPB1 T-Cell Epitope Group Assignments

The reference assignment of HLA-DPB1 alleles to T-cell-epitope (TCE)
immunogenicity groups, used by
[`dpb1TCE`](https://www.borch.dev/uploads/deepMatchR/reference/dpb1TCE.md)
to classify a DPB1 mismatch as permissive or non-permissive. Group 1 is
the most immunogenic and group 3 the least.

## Usage

``` r
data(deepMatchR_dpb1_tce)
```

## Format

A \`data.table\` with one row per two-field DPB1 protein:

- allele:

  \`character\`. Two-field protein name, e.g. \`"DPB1\*04:01"\`.

- tce_group:

  \`integer\`. TCE group, 1, 2 or 3.

- core:

  \`character\`. For group 3 only, \`"core"\` or \`"non-core"\`; \`NA\`
  for groups 1 and 2.

The IPD-IMGT/HLA release the table was built from is on the
\`imgt_version\` attribute.

## Source

IPD-IMGT/HLA, \`tce/dpb_tce.csv\`
(<https://github.com/ANHIG/IMGTHLA/tree/Latest/tce>). Built by
\`data-raw/build-dpb1-tce.R\`.

## Details

The assignments are read from IPD-IMGT/HLA and are not derivable from
the allele name or from the sequence by any publicly specified rule,
which is why they are tabulated rather than computed. The table is
stored at two-field (protein) grain because the assignment is constant
within a protein – the build script checks that rather than assuming it.

Null alleles are deliberately absent. They express no protein and carry
no group, and
[`dpb1TCE`](https://www.borch.dev/uploads/deepMatchR/reference/dpb1TCE.md)
recognises them from the \`N\` suffix on the full allele name, which
keeps working for null alleles added after this snapshot.

The \`core\` / \`non-core\` split on group 3 comes from version 3.0 of
the algorithm. It is carried here as data;
[`dpb1TCE`](https://www.borch.dev/uploads/deepMatchR/reference/dpb1TCE.md)
implements version 2.0 and does not use it to classify.

## References

Fleischhauer K, Shaw BE, Gooley T, et al. (2012). Effect of
T-cell-epitope matching at HLA-DPB1 in recipients of unrelated-donor
haemopoietic-cell transplantation: a retrospective study. \*Lancet
Oncology\* 13:366-374.

## See also

[`dpb1TCE`](https://www.borch.dev/uploads/deepMatchR/reference/dpb1TCE.md)

## Examples

``` r
data(deepMatchR_dpb1_tce)
dim(deepMatchR_dpb1_tce)
#> [1] 1816    3
head(deepMatchR_dpb1_tce, 3)
#> Key: <allele>
#>        allele tce_group     core
#>        <char>     <int>   <char>
#> 1: DPB1*01:01         3 non-core
#> 2: DPB1*02:01         3     core
#> 3: DPB1*02:02         3     core
```
