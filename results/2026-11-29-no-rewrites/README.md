# Replay without the rewrites of packages

Until [`f62e6be`](https://github.com/haskell/cabal/pull/11392/commits/f62e6be7593f3a4c72cf8b774a003e552d876f78), cabal rewrote the packages it built with mhs, as mcabal does: every component got a dependency on `ghc-compat`, and `array` and `random` became their forks `array-mhs` and `random-mhs`. After [review](https://github.com/haskell/cabal/pull/11392#discussion_r4688637729), the last two commits of [haskell/cabal#11392](https://github.com/haskell/cabal/pull/11392) remove both, and leave them to the project. These are replays of MicroHs's package list with cabal at those two commits, on one machine, with mhs 0.17.1.0 and the list of MicroHs at `29c206d` (the commit recorded in the results is that one with an unrelated change on top).

| cabal | The project of the replay | Build and run |
|---|---|---:|
| [`99e5560`](https://github.com/haskell/cabal/pull/11392/commits/99e556048079ecb3bd481914bec31cadf6971fa9): no swap for the forks, `ghc-compat` still added | names the forks as `source-repository-package`s, renamed as they are checked out | [88/91](forks-named/summary.md) |
| [`c06269c`](https://github.com/haskell/cabal/pull/11392/commits/c06269c87456642c1757e9020f398b64d21d1887): no `ghc-compat` either | the same, and nothing for `ghc-compat` (`--without-ghc-compat`) | [66/91](nothing/summary.md) |
| `c06269c` | the same, and `ghc-compat` installed into a directory that every package gives mhs with `-a`, the stopgap of cabal's user guide | [88/91](stopgap/summary.md) |

The three packages that fail in the first and last rows are not about the rewrites: `hspec-core`, and `hspec` above it, run into a stack overflow of mhs 0.17.1.0, and `terminfo` found no curses library on this machine, which CI installs. So naming the forks in the project loses nothing, and neither does the stopgap. Without it, 22 more packages fail: those that import modules of `ghc-compat`, such as `GHC.Stack` or `Language.Haskell.TH.Syntax`, without depending on it, and the packages above them.
