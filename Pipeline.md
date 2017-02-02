## Problem

- Passing custom functions, and structures to the cluster, that don't live inside a package

## Solution?

- `clustr` should be a _dumb_ package i.e. it should just provide the interface to the clustr (wrapper for `dide-win`)
- Ideally, all the functions that the cluster needs to run will be in a package that is loaded remotely

- In this instance, the cluster should download `CascadeDashboard` which should have in its `R/` the functions that will be called

- Then, all we do is have like `clustr::submit()`

```R

# So a simple set of functions for clustr

# login to dide-win
# mount network share
# return queue
clustr::login()

# umount network share
clustr::logout()

# submit job to cluster
# return job_id
clustr::submit()


#####

# What about?
# goal of minimal setup for the user...
# didewin and clustr should do all the hard work
clustr::login(
    remotewd = "/tmp/jjo11/clustr",
    sources = c("some_sources"),
    packages = c("some_packages"),
    cluster = c("MRC","DIDE"),
    log = TRUE
)

```

