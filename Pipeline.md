## Problem

- Passing custom functions, and structures to the cluster, that don't live inside a package

## Solution?

- What if you could download a package, say `clustr`, then in a directory, place the files you want the cluster to access.
- Push repo to github
- Cluster downloads `clustr` to remote network share
- Both local machine and network share are identical...
- `do_fun_stuff()`
