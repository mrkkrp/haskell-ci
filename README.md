# Haskell CI

This project aims to capture my typical CI workflow for open source Haskell
libraries. It is by no means suggested as a production CI workflow for
Haskell projects. In particular, in the case of open source library
development I do not bother pinning down all my dependencies—I welcome
testing against newer versions of dependencies as they appear. The present
workflow is intentionally built around Cabal and features checks that I find
meaningful for developing and publishing on Hackage.

## Quick Start

In your Haskell project, create `.github/workflows/ci.yaml`:

```yaml
name: CI
on:
  push:
    branches:
      - master
  pull_request:
    types:
      - opened
      - synchronize

jobs:
  ci:
    uses: mrkkrp/haskell-ci/.github/workflows/haskell-ci.yml@master
```

This GitHub action assumes the existence of a `cabal.project` file of this
form:

```
packages: .
tests: True      # recommended, will not be enabled by this action
benchmarks: True # similarly for benchmarks
constraints: my-package +dev # enable dev options for CI, such as -Wall -Werror
```

## Configuration

| Input | Description | Type | Default |
|-------|-------------|------|---------|
| `ghc-versions` | GHC versions to test (JSON array) | `string` | three latest major releases |
| `extra-ghc-versions` | GHC versions to test in addition to `ghc-versions` (JSON array) | `string` | `[]` |
| `cabal-version` | Cabal version | `string` | a recent release |
| `run-tilia` | Run the Tilia formatting check | `boolean` | `true` |
| `additional-packages` | Space-separated list of additional packages in subdirectories (e.g., test packages). These packages will have formatting checks, cabal check, and sdist creation applied to them in addition to the main package. | `string` | `""` |
| `test-windows` | Enable Windows testing | `boolean` | `false` |
| `system-dependencies` | System packages to install via apt-get (space-separated, Linux only) | `string` | `""` |
| `pre-test-script` | Script to run before tests | `string` | `""` |
| `run-benchmarks` | Run the benchmarks with the last GHC version in `ghc-versions`, Linux only | `boolean` | `false` |
| `timeout-minutes` | Minutes after which a job is cancelled | `number` | `60` |
| `cache-version` | Cache key version suffix | `string` | `0` |

None of these options is required.

## Workflow structure

The workflow runs a `lint` job once, on Linux with the newest GHC version,
and in parallel one build job for every GHC version on Linux, named like
`linux (9.14.1)`, and, with `test-windows`, one for every GHC version on
Windows, named like `windows (9.14.1)`.

The `lint` job:
1. Checks formatting of Cabal files with [Gild][gild]
2. Runs cabal check, including that `tested-with` lists `ghc-versions` and
   `extra-ghc-versions`
3. Checks formatting of Haskell files with [Tilia][tilia]
4. Creates source distributions

Each build job:
1. Sets up GHC and Cabal
2. Updates, freezes, and caches dependencies
3. Builds all packages with documentation (`cabal build all --enable-documentation`)
4. Runs the pre-test script (optional, Linux only)
5. Runs all tests (`cabal test all --enable-documentation`)
6. Runs all benchmarks (`cabal bench all --enable-documentation`) with the
   last GHC version in `ghc-versions` if `run-benchmarks` is set (Linux
   only)

## License

MIT

## Contributing

Issues and pull requests are welcome! Please test changes with the example
workflows.

[gild]: https://github.com/tfausak/cabal-gild
[tilia]: https://github.com/mrkkrp/tilia
