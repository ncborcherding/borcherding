# Peptide-binding pocket positions

The positions that form each peptide-binding pocket, in IMGT
mature-protein numbering – the same numbering \[alleleResidues()\] and
\[hlaDosage()\] produce, so a pocket position and a residue position
mean the same thing.

## Usage

``` r
hlaPockets(locus = NULL, pocket = NULL, positions = NULL)
```

## Arguments

- locus:

  Character vector of loci to describe, or \`NULL\` for every locus a
  shipped table covers.

- pocket:

  Character vector of pocket names to keep, or \`NULL\` for all.

- positions:

  Integer vector. When given, only these positions are returned, which
  is the way to annotate the output of another verb: join this on
  \`locus\` and \`position\`.

## Value

A \`data.frame\` of \`locus\`, \`class\` (\`"I"\` or \`"II"\`),
\`chain\` (\`"alpha"\`, \`"beta"\`, or \`NA\` for class I, which has one
chain), \`pocket\` and \`position\`, sorted by locus, pocket and
position.

## Details

Class I has six pockets, A to F. B and F hold the primary anchors – the
peptide's second and C-terminal side chains – and A, C, D and E make
secondary contacts.

Class II pockets are numbered by the peptide position they bind: P1, P4,
P6, P7, P9 and P10. Both chains contribute, so a class II pocket has an
alpha-chain and a beta-chain half and the two are separate coordinate
systems. \`chain\` says which. \`P4\` and \`P7\` are beta only in the
source table, and the alpha table covers P1, P6 and P9.

Positions appear in more than one pocket, because the pockets are
subcavities of one groove and share walls: class I position 9 is in both
B and C, 97 in both C and E, 147 in both E and F. Counting mismatched
positions per pocket therefore counts a shared position once per pocket
it belongs to, which is the intended reading – one substitution really
does reshape two pockets.

Only loci the sources covered are present. Class I is \`A\`, \`B\` and
\`C\`; class II beta is \`DRB1\`, \`DRB3\`, \`DRB4\`, \`DRB5\`, \`DQB1\`
and \`DPB1\`; class II alpha is \`DRA\`, \`DQA1\`, \`DQA2\`, \`DPA1\`
and \`DPA2\`. The non-classical class I loci and MICA/MICB have no
shipped table, and \[pocketMismatch()\] reports them as uncovered rather
than borrowing the classical class I table for them.

One known discrepancy is carried deliberately. Class I pocket F includes
position 116 here: the source's Table 1 lists nine positions for F and
its own text lists ten, the extra being 116, which the text calls a key
determinant of C-terminal anchor specificity. To reproduce Table 1
exactly, drop it: \`p \<- hlaPockets("A"); p \<- p\[!(p\$pocket == "F" &
p\$position == 116), \]\`.

A second one is reported as found: class II alpha position 76 is listed
with P9 in the source and described as belonging to P10 in the sentence
after. It is recorded under P9.

## References

Nguyen AT, Szeto C, Gras S (2021). The pockets guide to HLA class I
molecules. \*Biochemical Society Transactions\* 49(5):2319-2331.
[doi:10.1042/BST20210410](https://doi.org/10.1042/BST20210410)

Sarri CA, Giannoulis T, Moutou KA, Mamuris Z (2018). Amino acid
signatures in the HLA class II peptide-binding region associated with
protection/susceptibility to the severe West Nile Virus disease. \*PLoS
One\* 13(10):e0205557.
[doi:10.1371/journal.pone.0205557](https://doi.org/10.1371/journal.pone.0205557)

## See also

\[pocketMismatch()\], \[alleleResidues()\], \[positionVariability()\]

## Examples

``` r
# Every class I pocket.
head(hlaPockets("A"), 10)
#>    locus class chain pocket position
#> 1      A     I  <NA>      A        5
#> 2      A     I  <NA>      A        7
#> 3      A     I  <NA>      A       59
#> 4      A     I  <NA>      A       63
#> 5      A     I  <NA>      A       66
#> 6      A     I  <NA>      A      159
#> 7      A     I  <NA>      A      163
#> 8      A     I  <NA>      A      167
#> 9      A     I  <NA>      A      171
#> 10     A     I  <NA>      B        7

# Just the primary-anchor pockets.
hlaPockets("B", pocket = c("B", "F"))
#>    locus class chain pocket position
#> 1      B     I  <NA>      B        7
#> 2      B     I  <NA>      B        9
#> 3      B     I  <NA>      B       24
#> 4      B     I  <NA>      B       34
#> 5      B     I  <NA>      B       45
#> 6      B     I  <NA>      B       63
#> 7      B     I  <NA>      B       66
#> 8      B     I  <NA>      B       67
#> 9      B     I  <NA>      B       70
#> 10     B     I  <NA>      B       99
#> 11     B     I  <NA>      F       77
#> 12     B     I  <NA>      F       80
#> 13     B     I  <NA>      F       81
#> 14     B     I  <NA>      F       84
#> 15     B     I  <NA>      F       95
#> 16     B     I  <NA>      F      116
#> 17     B     I  <NA>      F      123
#> 18     B     I  <NA>      F      143
#> 19     B     I  <NA>      F      146
#> 20     B     I  <NA>      F      147

# Annotate positions you already have: which of these is in a pocket?
hlaPockets("DRB1", positions = c(11, 13, 57, 71, 86, 100))
#>   locus class chain pocket position
#> 1  DRB1    II  beta     P1       86
#> 2  DRB1    II  beta     P4       13
#> 3  DRB1    II  beta     P6       11
#> 4  DRB1    II  beta     P7       71
#> 5  DRB1    II  beta     P9       57
#> 6  DRB1    II  beta    P10       57
```
