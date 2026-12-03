# Register an input format for loadHLA()

Adds a named format to the registry used by \[loadHLA()\], so a
laboratory information system export can be read without modifying the
package.

## Usage

``` r
registerHLAFormat(
  name,
  detect,
  parse,
  description = NA_character_,
  overwrite = FALSE
)
```

## Arguments

- name:

  Character. Format name, used as the \`format\` argument of
  \[loadHLA()\].

- detect:

  Function of one argument returning a score in \`\[0, 1\]\`.

- parse:

  Function of the input and \`colmap\` returning a calls table.

- description:

  Character. One-line description shown by \[hlaFormats()\].

- overwrite:

  Logical. Allow replacing an existing registration.

## Value

Invisibly, \`name\`.

## Details

\`detect\` receives the object as read from disk - a \`data.frame\` for
tabular files, a character vector for line-oriented ones - and must
return a single finite number in \`\[0, 1\]\`. Return \`0\` when the
input is clearly not this format. Scores near \`1\` claim
near-certainty; \[loadHLA()\] requires the best score to beat the
runner-up by a margin before it will proceed without an explicit
\`format\`.

\`parse\` receives the same object plus the \`colmap\` passed to
\[loadHLA()\], and must return a \`data.frame\` or \`data.table\` in the
package's normalized calls schema: one row per sample / locus / copy.
The columns are \`sample_id\`, \`locus\`, \`copy\`, \`allele\`,
\`allele_raw\`, \`call_type\`, \`resolution\`, \`candidates\` and
\`locus_src\`; see \[hlaCalls()\]. Any missing column is filled in, so a
minimal parser need only return \`sample_id\`, \`locus\`, \`copy\` and
\`allele_raw\`.

## See also

\[loadHLA()\], \[hlaFormats()\], \[detectHLAFormat()\]

## Examples

``` r
# A toy format: one allele per row, locus taken from the allele name.
# The detector is deliberately narrow, since a detector that fires on
# anything vague will collide with the formats that ship with the package.
registerHLAFormat(
  name = "single_column",
  detect = function(x) {
    if (is.data.frame(x) && identical(colnames(x), "hla_call")) 0.9 else 0
  },
  parse = function(x, colmap = NULL) {
    data.frame(
      sample_id = paste0("sample", seq_len(nrow(x))),
      locus = sub("[*].*", "", x$hla_call),
      copy = 1L,
      allele_raw = x$hla_call
    )
  },
  description = "One allele per row, locus taken from the allele name",
  overwrite = TRUE
)
hlaFormats()
#>          format                                                description
#> 1      glstring           GL String, the ASHI/IHIWS genotype list standard
#> 2           hml       HML, the NMDP XML container (needs the xml2 package)
#> 3          long            One row per call, with locus and allele columns
#> 4      serology    Legacy serologic archive with A1/A2/B1/B2 style columns
#> 5 single_column       One allele per row, locus taken from the allele name
#> 6          wide One row per sample, <locus>_<copy> columns of allele names

loadHLA(data.frame(hla_call = c("A*01:01", "B*07:02")), verbose = FALSE)
#> HLA calls, as loaded
#> --------------------
#> Inputs: 1 
#> 
#>   input                format=single_column samples=2     calls=2      loci=A,B
#> 
#> Pass to combineHLA() to build an hla_genotype object.
```
