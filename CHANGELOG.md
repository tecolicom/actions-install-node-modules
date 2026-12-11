## v1.4

- group install output in the log
- use only the major version of node for cache key

## v1.3

- uses actions/cache@v6 (Node.js 24 runtime)
- use OS release (ID, VERSION_ID) and architecture instead of kernel
  information in the cache key hash, because hosted runners boot
  various kernels.  Existing caches are rebuilt once.
- show `uname -mrsv` output

## v1.2

- cache configured cache directory rather than `node_modules`

## v1.1

- Version 1.1

## v0.5

- use `$GITHUB_OUTPUT`

## v0.4

- install-and-{cache,archive} action takes run script

## v0.3

- Rename parameter "directory" to "path".

## v0

- Version 0 release.
