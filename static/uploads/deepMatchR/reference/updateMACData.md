# Download and cache the NMDP multiple-allele code registry

Fetches the NMDP MAC registry and caches it so \[expandMAC()\] can
resolve codes offline afterwards. The registry is around 50 MB
compressed and is not redistributable, so it is not shipped with the
package and this has to be run once before codes can be expanded.

## Usage

``` r
updateMACData(cache_dir = NULL, url = NULL, force = FALSE, verbose = TRUE)
```

## Arguments

- cache_dir:

  Directory for the cache. Defaults to the package cache.

- url:

  Registry URL. Defaults to NMDP's \`numer.v3.zip\`. A local path to an
  already-downloaded \`.zip\` or \`.txt\` is also accepted, which is how
  to load the registry on a machine with no outbound network.

- force:

  Logical. Re-download even when a cache is present.

- verbose:

  Logical. Report progress.

## Value

Invisibly, the cache directory.

## Details

The cache lives beside the WMDA cache, under
\`tools::R_user_dir("deepMatchR", "cache")\`, and holds one
code-to-subtype table plus the registry's own "LAST UPDATED" date.
Re-running refreshes it; \`force = FALSE\` returns early when a cache
already exists.

The NMDP publishes the registry under its own terms. Check them before
redistributing the cached table.

## See also

\[expandMAC()\], \[updateWmdaData()\]

## Examples

``` r
# \donttest{
# Needs a 50 MB download from hml.nmdp.org.
if (interactive()) {
  updateMACData()
}
# }
```
