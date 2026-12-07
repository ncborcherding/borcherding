# Export scRepertoire Clones for dowser / Immcantation

Reshapes a
[`combineTCR()`](https://www.borch.dev/uploads/scRepertoire/reference/combineTCR.md),
[`combineBCR()`](https://www.borch.dev/uploads/scRepertoire/reference/combineBCR.md),
or
[`combineExpression()`](https://www.borch.dev/uploads/scRepertoire/reference/combineExpression.md)
object into an AIRR-compliant data frame ready for
[`dowser::formatClones()`](https://rdrr.io/pkg/dowser/man/formatClones.html),
the entry point for B cell lineage / phylogenetic analysis in the
Immcantation framework.

## Usage

``` r
exportDowser(
  input.data,
  group.by = NULL,
  clone.call = "CTstrict",
  run.formatClones = FALSE,
  write.file = FALSE,
  dir = NULL,
  file.name = "dowser_clones.csv",
  ...
)
```

## Arguments

- input.data:

  The product of
  [`combineTCR()`](https://www.borch.dev/uploads/scRepertoire/reference/combineTCR.md),
  [`combineBCR()`](https://www.borch.dev/uploads/scRepertoire/reference/combineBCR.md),
  or
  [`combineExpression()`](https://www.borch.dev/uploads/scRepertoire/reference/combineExpression.md).

- group.by:

  The variable to use for grouping. If `NULL`, data are grouped by
  sample.

- clone.call:

  The clone definition column mapped to dowser's `clone_id`. Defaults to
  `"CTstrict"`.

- run.formatClones:

  If `TRUE`, calls
  [`dowser::formatClones()`](https://rdrr.io/pkg/dowser/man/formatClones.html)
  on the assembled data frame and returns its result (requires the
  `dowser` package). If `FALSE` (default), returns the AIRR data frame.

- write.file:

  If `TRUE`, writes the AIRR data frame to a CSV file.

- dir:

  The directory for the output file. Defaults to the working directory.

- file.name:

  The name of the output file.

- ...:

  Additional arguments passed to
  [`dowser::formatClones()`](https://rdrr.io/pkg/dowser/man/formatClones.html)
  when `run.formatClones = TRUE`.

## Value

An AIRR-compliant data frame (default) or, when
`run.formatClones = TRUE`, the object returned by
[`dowser::formatClones()`](https://rdrr.io/pkg/dowser/man/formatClones.html).

## Details

dowser builds lineage trees from full-length, IMGT-gapped sequences, so
the input must carry `sequence_alignment` and `germline_alignment`.
These come from an Immcantation/AIRR annotation pipeline (IgBLAST +
MakeDb + CreateGermlines) and must be retained through the combine step,
e.g.
`combineBCR(..., retain.sequences = c("sequence_alignment", "germline_alignment"))`.
Raw 10x Cell Ranger output does not contain these fields, and the
function errors with guidance when they are missing.

## Examples

``` r
if (FALSE) { # \dontrun{
# BCR data imported from an Immcantation pipeline, with alignments retained
combined <- combineBCR(immcantation_contigs,
                       retain.sequences = c("sequence_alignment",
                                            "germline_alignment"))
airr <- exportDowser(combined, write.file = FALSE)
clones <- dowser::formatClones(airr)
} # }
```
