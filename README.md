# spi-build-contract

The types the Swift Package Index server and its build worker share, so neither has to depend on the other's
dependency tree. Foundation only, no other dependencies.

## BuildContract

- `BuildWorkflowInput`: everything a build workflow needs, including the S3 targets for the build log and the
  documentation.
  The platform and the Swift version are plain strings (`"linux"`, `"6.1"`), because the build service has no fixed
  list of either.
- `BuildStorageLayout`: the build log key and the documentation folder in S3, as the server reads them.
- `BuildQueueRouting`: a default task queue plus a map from platform name to task queue.
- `BuildSearchAttribute` and `BuildState`: the Temporal search attributes the server counts pending and running
  builds with.

Decoding a `BuildWorkflowInput` ignores fields added by a newer server, so the contract can grow without
breaking an older worker. Changes are released as tags; the server and the worker each pin one.

## Developing

```bash
swift test
```

The server can build against a checkout of this package instead of a tag: set `SPI_BUILD_CONTRACT_PATH` to its
path (the directory must be named `spi-build-contract`). See the server's `Package.swift`.
