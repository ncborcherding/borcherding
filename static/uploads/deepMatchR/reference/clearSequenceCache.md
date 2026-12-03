# Clear Sequence Cache

Utility function to clear the sequence cache, either in-memory or
filesystem-based.

## Usage

``` r
clearSequenceCache(cache_dir = NULL, type = NULL)
```

## Arguments

- cache_dir:

  If provided, clears the filesystem cache at this location. If NULL,
  clears the in-memory cache for the current session.

- type:

  If provided, only clears cache entries for this sequence type.
  Options: "PROT", "NUC", or NULL for all types.

## Value

Invisible NULL

## Examples

``` r
# Clear in-memory cache
clearSequenceCache()
#> Cleared the in-memory sequence cache (1 memoised lookup(s), 2 loaded IMGT set(s), 3 residue projection(s))

# Clear filesystem cache
clearSequenceCache(cache_dir = "~/.hla_cache")
#> Cache directory does not exist
```
