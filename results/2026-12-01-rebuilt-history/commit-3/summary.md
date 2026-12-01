## Replay of MicroHs's package list

**88 of 91 packages build and run.**

| Input | Value |
|---|---|
| cabal | `compiled using version 3.19.0.0 of the Cabal library` |
| mhs | `0.17.1.0` |
| mhs packages | `base-0.17.1.0` |
| cc | `gcc (GCC) 15.3.0` |
| MicroHs commit | `aff31253994bd7af4be7291a2dfdf337ea6e7225` |
| index-state | `2026-07-16T00:00:00Z` |
| date | `2026-12-01T01:22:37Z` |

| # | Package | First package that fails | Cause | Evidence |
|---|---|---|---|---|
| 34 | hspec-core | hspec-core-2 | other | `` |
| 36 | hspec | hspec-core-2 | other | `` |
| 73 | terminfo | terminfo-0 | configure script | `configure: error: in `work/dist-newstyle/tmp/src-12270280/terminfo-0.4.1.7/dist/build':` |

* other: hspec-core, hspec
* configure script: terminfo

The executables that call into their package print:

| # | Package | Last line of output |
|---|---|---|
| 9 | time | `time zone EST, now 2026-12-01 06:26:29.821519 EST` |
| 30 | splitmix | `splitmix 12667179255205165503` |
| 31 | random | `random 6` |
| 32 | QuickCheck | `+++ OK, passed 100 tests.` |
| 88 | binary | `binary (1099511627783,"binary") 42` |

