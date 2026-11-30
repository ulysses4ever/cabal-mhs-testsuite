## Replay of MicroHs's package list

**66 of 91 packages build and run.**

| Input | Value |
|---|---|
| cabal | `compiled using version 3.19.0.0 of the Cabal library` |
| mhs | `0.17.1.0` |
| mhs packages | `base-0.17.1.0` |
| cc | `gcc (GCC) 15.3.0` |
| MicroHs commit | `aff31253994bd7af4be7291a2dfdf337ea6e7225` |
| index-state | `2026-07-16T00:00:00Z` |
| date | `2026-11-29T17:51:05Z` |

| # | Package | First package that fails | Cause | Evidence |
|---|---|---|---|---|
| 5 | unordered-containers | unordered-containers-0 | a module of ghc-compat is missing | `Module not found: GHC.Exts` |
| 6 | async | unordered-containers-0 | a module of ghc-compat is missing | `Module not found: GHC.Exts` |
| 7 | call-stack | call-stack-0 | a module of ghc-compat is missing | `Module not found: GHC.Stack` |
| 9 | time | time-1 | a module of ghc-compat is missing | `Module not found: Language.Haskell.TH.Syntax` |
| 11 | cpphs | time-1 | a module of ghc-compat is missing | `Module not found: Language.Haskell.TH.Syntax` |
| 14 | exceptions | exceptions-0 | a module of ghc-compat is missing | `Module not found: GHC.Stack` |
| 15 | os-string | exceptions-0 | a module of ghc-compat is missing | `Module not found: GHC.Stack` |
| 16 | filepath | exceptions-0 | a module of ghc-compat is missing | `Module not found: GHC.Stack` |
| 19 | HUnit | call-stack-0 | a module of ghc-compat is missing | `Module not found: GHC.Stack` |
| 20 | hspec-expectations | call-stack-0 | a module of ghc-compat is missing | `Module not found: GHC.Stack` |
| 30 | splitmix | time-1 | a module of ghc-compat is missing | `Module not found: Language.Haskell.TH.Syntax` |
| 31 | random | time-1 | a module of ghc-compat is missing | `Module not found: Language.Haskell.TH.Syntax` |
| 32 | QuickCheck | time-1 | a module of ghc-compat is missing | `Module not found: Language.Haskell.TH.Syntax` |
| 33 | quickcheck-io | call-stack-0 | a module of ghc-compat is missing | `Module not found: Language.Haskell.TH.Syntax` |
| 34 | hspec-core | call-stack-0 | a module of ghc-compat is missing | `Module not found: GHC.Exts` |
| 35 | hspec-discover | exceptions-0 | a module of ghc-compat is missing | `Module not found: GHC.Stack` |
| 36 | hspec | call-stack-0 | a module of ghc-compat is missing | `Module not found: GHC.Exts` |
| 40 | tagsoup | tagsoup-0 | a module of ghc-compat is missing | `Module not found: GHC.Exts` |
| 49 | edit-distance | time-1 | a module of ghc-compat is missing | `Module not found: Language.Haskell.TH.Syntax` |
| 52 | vault | unordered-containers-0 | a module of ghc-compat is missing | `Module not found: GHC.Exts` |
| 73 | terminfo | terminfo-0 | configure script | `configure: error: in `work/dist-newstyle/tmp/src-34179300/terminfo-0.4.1.7/dist/build':` |
| 74 | bimap | exceptions-0 | a module of ghc-compat is missing | `Module not found: GHC.Stack` |
| 81 | dlist | dlist-1 | a module of ghc-compat is missing | `Module not found: GHC.Exts` |
| 88 | binary | binary-0 | a module of ghc-compat is missing | `Module not found: GHC.Fingerprint` |
| 90 | these | binary-0 | a module is missing | `Module not found: Data.ByteString.Builder.Prim` |

* a module of ghc-compat is missing: unordered-containers, async, call-stack, time, cpphs, exceptions, os-string, filepath, HUnit, hspec-expectations, splitmix, random, QuickCheck, quickcheck-io, hspec-core, hspec-discover, hspec, tagsoup, edit-distance, vault, bimap, dlist, binary
* configure script: terminfo
* a module is missing: these

