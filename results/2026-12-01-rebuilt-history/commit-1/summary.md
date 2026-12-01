## Replay of MicroHs's package list

**48 of 91 packages build and run.**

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
| 6 | async | async-2 | other | `` |
| 7 | call-stack | call-stack-0 | undefined name | `undefined type: HasCallStack` |
| 9 | time | exe:corpus | other | `` |
| 10 | polyparse | polyparse-1 | type error | `superflous instance binding` |
| 11 | cpphs | polyparse-1 | type error | `superflous instance binding` |
| 12 | transformers | transformers-0 | other | `` |
| 13 | mtl | transformers-0 | other | `` |
| 14 | exceptions | transformers-0 | other | `` |
| 15 | os-string | transformers-0 | other | `` |
| 16 | filepath | transformers-0 | other | `` |
| 20 | hspec-expectations | hspec-expectations-0 | other | `` |
| 22 | nanospec | nanospec-0 | other | `` |
| 23 | parsec | transformers-0 | other | `` |
| 25 | prettyprinter | prettyprinter-1 | #error | `#error "MIN_VERSION_base macro not defined!"` |
| 26 | prettyprinter-ansi-terminal | prettyprinter-1 | #error | `#error "MIN_VERSION_base macro not defined!"` |
| 27 | prettyprinter-compat-annotated-wl-pprint | prettyprinter-1 | #error | `#error "MIN_VERSION_base macro not defined!"` |
| 28 | prettyprinter-compat-ansi-wl-pprint | prettyprinter-1 | #error | `#error "MIN_VERSION_base macro not defined!"` |
| 29 | prettyprinter-compat-wl-pprint | prettyprinter-1 | #error | `#error "MIN_VERSION_base macro not defined!"` |
| 31 | random | transformers-0 | other | `` |
| 32 | QuickCheck | transformers-0 | other | `` |
| 33 | quickcheck-io | transformers-0 | other | `` |
| 34 | hspec-core | async-2 | other | `` |
| 35 | hspec-discover | transformers-0 | other | `` |
| 36 | hspec | async-2 | other | `` |
| 41 | optparse-applicative | prettyprinter-1 | #error | `#error "MIN_VERSION_base macro not defined!"` |
| 45 | fingertree | fingertree-0 | other | `` |
| 46 | fgl | transformers-0 | other | `` |
| 49 | edit-distance | transformers-0 | other | `` |
| 50 | StateVar | transformers-0 | other | `` |
| 51 | unliftio-core | transformers-0 | other | `` |
| 56 | transformers-compat | transformers-0 | other | `` |
| 57 | mmorph | transformers-0 | other | `` |
| 61 | indexed-traversable | transformers-0 | other | `` |
| 67 | contravariant | transformers-0 | other | `` |
| 68 | distributive | transformers-0 | other | `` |
| 69 | comonad | transformers-0 | other | `` |
| 73 | terminfo | terminfo-0 | configure script | `configure: error: in `work/dist-newstyle/tmp/src-11983390/terminfo-0.4.1.7/dist/build':` |
| 74 | bimap | transformers-0 | other | `` |
| 81 | dlist | dlist-1 | type error | `superflous instance binding` |
| 86 | transformers-base | transformers-0 | other | `` |
| 87 | tardis | transformers-0 | other | `` |
| 88 | binary | binary-0 | other | `` |
| 90 | these | binary-0 | a module is missing | `Module not found: Data.ByteString.Builder.Prim` |

* other: async, time, transformers, mtl, exceptions, os-string, filepath, hspec-expectations, nanospec, parsec, random, QuickCheck, quickcheck-io, hspec-core, hspec-discover, hspec, fingertree, fgl, edit-distance, StateVar, unliftio-core, transformers-compat, mmorph, indexed-traversable, contravariant, distributive, comonad, bimap, transformers-base, tardis, binary
* #error: prettyprinter, prettyprinter-ansi-terminal, prettyprinter-compat-annotated-wl-pprint, prettyprinter-compat-ansi-wl-pprint, prettyprinter-compat-wl-pprint, optparse-applicative
* type error: polyparse, cpphs, dlist
* undefined name: call-stack
* configure script: terminfo
* a module is missing: these

The executables that call into their package print:

| # | Package | Last line of output |
|---|---|---|
| 30 | splitmix | `splitmix 5207429011115854367` |

