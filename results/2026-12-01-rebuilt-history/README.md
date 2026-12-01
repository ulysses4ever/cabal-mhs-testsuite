# Replay of each commit of the rebuilt history

The history of [haskell/cabal#11392](https://github.com/haskell/cabal/pull/11392) was rebuilt after review, as five commits on `master` that show the design as it is: `cabal` does not rewrite the packages it builds with mhs. These are replays of MicroHs's package list with `cabal` at each commit that changes code, on one machine, with mhs 0.17.1.0 and the list of MicroHs at `29c206d` (the commit recorded in the results is that one with an unrelated change on top). The project of the replay names the forks of `array` and `random` and lets mhs find `ghc-compat`, as the last commit documents.

| Commit | Build and run |
|---|---:|
| [`939117a`](https://github.com/haskell/cabal/pull/11392/commits/939117ad63a4d78720ad5d0e803b5cfee533d6c9) Build, install and register packages with MicroHs | [48/91](commit-1/summary.md) |
| [`d65f483`](https://github.com/haskell/cabal/pull/11392/commits/d65f483ce2b86a18169412e0c32620448c5edb21) Pass the version macros of cabal_macros.h to mhs | [85/91](commit-2/summary.md) |
| [`ec9f1c3`](https://github.com/haskell/cabal/pull/11392/commits/ec9f1c3885809789083c54200bd6075981b26fbc) Compile the C sources of libraries with mhs | [88/91](commit-3/summary.md) |
| [`837194f`](https://github.com/haskell/cabal/pull/11392/commits/837194f35a518265aad66a5c780e23a4084497c1) Install libraries for mhs with cabal install --lib | [88/91](commit-4/summary.md) |

The fifth commit, [`8be72c6`](https://github.com/haskell/cabal/pull/11392/commits/8be72c6b5cda3f806d141c64ac25bb7a6022755e), adds documentation and a test, and builds the same `cabal` as the fourth.

Two things about these runs:

* `terminfo` fails in all of them because this machine has no curses library. CI installs it, and gets one more.
* The replay installs `ghc-compat` with `cabal install --lib`, which works with mhs from the fourth commit on. For the first three, the directory that the `cabal` of the fourth commit installed was used.

Without the version macros, `transformers` takes the branch for an ancient `base` and lacks its `Semigroup` instances, which blocks 23 packages, and `prettyprinter` stops at its own `#error "MIN_VERSION_base macro not defined!"`. Without the C sources of libraries, `time`, `binary` and `these` miss the headers of C sources. The two that remain at the end, `hspec-core` and `hspec` above it, run into a stack overflow of mhs 0.17.1.0.
