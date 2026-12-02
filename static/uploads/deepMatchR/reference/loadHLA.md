# Read HLA typing data into the normalized calls schema

Reads HLA typing from files, a directory, a data frame, a character
vector of GL Strings, or a named list of any of these, and returns one
normalized calls table per input. Pass the result to \[combineHLA()\] to
build an \`hla_genotype\` object.

## Usage

``` r
loadHLA(input, format = NULL, colmap = NULL, verbose = TRUE)
```

## Arguments

- input:

  One of: a path to a file, a path to a directory of files, a character
  vector of file paths, a character vector of GL Strings, a
  \`data.frame\`, or a named list whose elements are any of these.

- format:

  Character. Name of a registered format, or \`NULL\` to detect. A
  single value is applied to every input.

- colmap:

  Named list mapping parser targets to input column names. See Details.

- verbose:

  Logical. Message the format chosen for each input.

## Value

An object of class \`hla_calls_list\`: a named list of \`data.table\`s
in the normalized calls schema, each carrying \`hla_format\` and
\`hla_source\` attributes recording how it was read.

## Details

With \`format = NULL\` each input is scored against every registered
format (see \[hlaFormats()\]). A format is used only when it beats the
runner-up by a clear margin; otherwise the call errors and lists the
ranked candidates, so an ambiguous file is never read as a silent guess.
\[detectHLAFormat()\] runs the same scoring on its own if you want to
inspect it.

Formats are read per input, so a directory holding a wide CSV and a file
of GL Strings loads in one call.

\`colmap\` renames the input's columns to the ones a parser expects,
which is how a site-specific export is read without a dedicated reader -
for example \`colmap = list(sample_id = "MRN", locus = "Gene", allele =
"Typing")\` for a long table. Supported targets depend on the format:
the \`"long"\` parser takes \`sample_id\`, \`locus\`, \`allele\` and
\`copy\`; \`"wide"\` and \`"glstring"\` take \`sample_id\`.

## See also

\[combineHLA()\], \[hlaFormats()\], \[detectHLAFormat()\],
\[registerHLAFormat()\]

## Examples

``` r
# a wide data frame
wide <- data.frame(
  sample_id = c("P1", "P2"),
  A_1 = c("A*01:01", "A*02:01"), A_2 = c("A*03:01", "A*02:01"),
  B_1 = c("B*07:02", "B*08:01"), B_2 = c("B*44:02", "B*15:01")
)
calls <- loadHLA(wide, verbose = FALSE)
calls
#> HLA calls, as loaded
#> --------------------
#> Inputs: 1 
#> 
#>   input                format=wide      samples=2     calls=8      loci=A,B
#> 
#> Pass to combineHLA() to build an hla_genotype object.

# GL Strings
gl <- c(
  P1 = "HLA-A*01:01+HLA-A*03:01^HLA-B*07:02+HLA-B*44:02",
  P2 = "HLA-A*02:01+HLA-A*02:01^HLA-B*08:01+HLA-B*15:01"
)
loadHLA(gl, verbose = FALSE)
#> HLA calls, as loaded
#> --------------------
#> Inputs: 1 
#> 
#>   input                format=glstring  samples=2     calls=8      loci=A,B
#> 
#> Pass to combineHLA() to build an hla_genotype object.

# several inputs at once, then assemble
combineHLA(loadHLA(list(cohortA = wide), verbose = FALSE))
#> HLA Genotype Data
#> -----------------
#> Loci present: A, B 
#> Number of samples: 2 
#> 
#>       A_1     A_2     B_1     B_2
#> 1 A*01:01 A*03:01 B*07:02 B*44:02
#> 2 A*02:01 A*02:01 B*08:01 B*15:01
```
