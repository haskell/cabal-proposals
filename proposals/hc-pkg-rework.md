# Stabilise the package database layout

## Summary

The Cabal specification defines the *installed package description* as the way
for the build system to tell the compiler which libraries are available. What it
describes is nowadays called a *unit* (as it is not a package in Cabal's sense),
so in this document we will call these **unit descriptions**.

The specification has fallen behind practice: it only lets tools read unit
descriptions through the compiler's `hc-pkg` program, so tools such as Cabal end
up reading every unit description in a package database each time they run,
which becomes dramatically slow as package databases grow. Various tools have
also come to rely on how GHC lays out package databases on disk, even though 
the specification leaves the choice of layout to individual compilers.

This proposal formalises GHC's current layout and its properties as the
specification of how to store Haskell package databases on disk.
Tools can then depend on this layout, enabling them to answer package database
queries quickly from their own cached incremental views.
GHC's layout has exactly the properties that tools need: we compared it with
various [alternatives](#alternatives), each of which either requires more
changes to compilers or existing tools, or serves tools less well.

Existing tools keep working, with only minute changes for a few tools that write
`.conf` files themselves (see [§ Writers](#writers)).

## What the Cabal specification says

[Section 3 of the Cabal specification][cabal-spec-s3]
lays out the interface between Cabal and a Haskell compiler `hc`:

  - `hc` must provide an associated program `hc-pkg`, with the commands
    `register`, `unregister`, `expose`, `hide`, `list`, `describe` and `field`.

  - Unit descriptions are conveyed textually: `hc-pkg describe` returns a
    description "in precisely the syntax required by `hc-pkg register`".

  - How the compiler stores unit descriptions is its own business:
    "Registering a package with a compiler records the package information in
    some implementation-specific way; how it does so is not constrained by the
    Cabal."

The specification has fallen behind practice:

  - units are now identified by unit id (not by package name & version);
  - several tools read or write GHC's package databases directly;
  - tools work with stacks of package databases (not just the user/global
    package databases).

Moreover, the specification provides no reasonable means of querying many units
at once (`hc-pkg describe` and `hc-pkg field` take a single package), so tools
resort to `ghc-pkg dump`, which is outside the specification.

## Current practice

### Walkthrough of a build

Suppose we invoke `cabal-install` to build a library `q` which depends on
another library `p`. Today, that works as follows:

  1. Planning.

     `cabal-install`'s solver picks the exact version and flag assignment for
     each package that `q` transitively depends on.

     For each of these packages, the solver must know which units are already
     installed and what they depend on. For example, the only `ghc` library that
     can be used is the one bundled with the `ghc` executable, and using it
     means also using the exact `bytestring` and `containers` it was built
     against.

  2. Check what is already installed.

     The plan assigns a unit id to every unit that the build involves. Units
     the solver took from the global package database are already installed;
     for the others, `cabal-install` checks whether its store has an entry for
     that unit id, in which case there is nothing left to do for it.

     We assume that `p` is found to be already installed while `q` isn't.

  3. Configure `q`.

     Cabal is given `p`'s name and exact unit id, and must figure out `p`'s
     version. Once it knows that, it does not need to consult the package
     database at all (see [`--promised-dependency`][promised-dependency]).

     Other pieces of information are needed only for particular features. For
     example, `p`'s exposed modules list is needed for module re-exports, mixins,
     and Backpack.

  4. Build `q`.

     Cabal only needs to know a few things about `p` at this stage, such as its
     include and library paths (e.g. to run preprocessors, or for `RPATH`
     calculation).

     Then Cabal invokes a Haskell compiler to build `q`'s Haskell modules,
     telling it exactly which package databases to use and which units are
     involved. In turn, the compiler needs to know which modules `p` provides,
     where to find its interface files, etc.

     If `q` imports a module that none of these units provide, the compiler
     also asks which other installed units expose that module, so that its
     error message can name the package missing from `q`'s dependencies.

  5. Register `q` into a specific package database.

     Cabal writes down `q`'s unit description, for the benefit of whichever
     tool goes through these steps for a package that depends on `q`.

Only the last step involves writing to a package database. Everything else
requires reading information from the package database:

| Units selected by | Question | Asked by |
|---|---|---|
| Unit id | What is this unit's version? What modules does it expose? ... | Cabal |
| Unit ids and their dependencies | How do I link against these units? | `cabal-install`, Cabal, the compiler |
| Package name | Which units provide this package, and what do they depend on? | `cabal-install`'s solver |
| Module name | Which units expose this module? | the compiler |

### GHC's package database layout

Before GHC 6.12 (2009), GHC stored a package database as a single text file,
`package.conf`, which both `ghc-pkg` and `ghc` parsed. As parsing a single
text file [was slow][ghc-2089],
GHC 6.12 changed it to a directory of `.conf` files (one per unit) plus a
binary `package.cache` file that `ghc-pkg` regenerates each time the database
changes.

Since then, each unit description in a GHC package database has been a file
at the root of the package database directory, in the syntax of
`hc-pkg register`. `ghc-pkg` names each file `<unit-id>.conf` after its unit
id, so that a package database is keyed by unit id.

`ghc-pkg` makes changes to a package database as follows:

  - It writes a new unit description to a temporary file and renames it into
    place, and removes one by deleting its file.
  - Without `--enable-multi-instance`, `update` removes any unit with the same
    package name and version (where `register` would fail), including an
    earlier description of the same unit, whose file is deleted before the new
    one is written.

Since GHC 7.2, GHC also allows paths in a unit description to begin with
`${pkgroot}`, which stands for the directory containing the package database
directory.
GHC's own global package database uses this for relocatable GHC installations.

Initially, the `package.cache` file contained the Cabal `InstalledPackageInfo`
of each unit, as a `Binary`-encoded list.
To avoid depending on `Cabal` (e.g. to avoid locking users of the `ghc` library
into a single `Cabal` version), from GHC 7.10 the format changed: [GHC
got its own type][ghc-local-types] ([`GenericUnitInfo`/`DbUnitInfo`][ghc-unitinfo] in `ghc-boot`),
and the `package.cache` file has since had [two sections][ghc-cache-format],
both written by `ghc-pkg`, each private to the program that reads it:

  - GHC's section is defined by a type in `ghc-boot`, and is only readable by
    GHCs that ship with the same (or compatible) `ghc-boot`. Its layout has
    changed between GHC releases with no change to the file's version number.
  - `ghc-pkg`'s section is serialised using the `Binary InstalledPackageInfo`
    instance of the `Cabal-syntax` it was linked against.

### Reading package databases

GHC never goes through `hc-pkg`: it reads `package.cache` directly, in the form
that suits it. It does not parse the `.conf` files, nor does it check whether
`package.cache` is out of date with respect to them.

Other tools cannot do the same, as `package.cache` uses GHC's private format.
Theoretically, Cabal could query `hc-pkg` one unit at a time, but that means one
process invocation per unit; moreover `ghc-pkg` today is not very efficient at
answering repeated queries of this nature.  
In practice, Cabal asks for the unit descriptions of all units in the package
database at once using `ghc-pkg dump`, and then goes from there. `cabal-install`
does the same, reading all unit descriptions at once to build up its own
in-memory representation which it then indexes itself. Stack likewise reads
each package database with `ghc-pkg dump`.

All three do so each time they run: `ghc-pkg` renders every unit description as
text, the tool parses that text back, and the result is discarded when the tool
exits. They can't meaningfully keep this result, as they have no way to keep
track of what changed in the package database since they last ran.

### Registration

Build systems and distributions register units in one of two ways: through
`ghc-pkg register` (or `ghc-pkg update`), or by placing a `.conf` file into the
package database and calling `ghc-pkg recache`.

| Tool | Registration | Unregistration | Name of unit description file |
|---|---|---|---|
| `cabal-install` | Store: place `.conf` file, `ghc-pkg recache`<br>In-place units (local packages): `ghc-pkg update` | None | `<unit-id>.conf` |
| Cabal: `Setup register` | `ghc-pkg register`/`update` | `ghc-pkg unregister` (`Setup unregister`) | N/A |
| Debian, Fedora, Gentoo | Package manager places `.conf` file, then `ghc-pkg recache` | Package manager removes `.conf` file, then `ghc-pkg recache` | Debian: `<name>-<version>.conf`<br>Fedora: `<name>-<version>.conf` (packages with a single library), `<unit-id>.conf` (otherwise)<br>Gentoo: `<unit-id>.conf` |
| Arch | `ghc-pkg update` (via `Setup register --gen-script`) | `ghc-pkg unregister` (via `Setup unregister --gen-script`) | N/A |
| nix | Place `.conf` file, `ghc-pkg recache` | None | `<unit-id>.conf` |
| Bazel (`rules_haskell`) | Place `.conf` file, `ghc-pkg recache` | None | `<unit-id>.conf` |
| Stack | `Setup register` | Remove `.conf` file, `ghc-pkg recache` | N/A |
| Hadrian | `ghc-pkg register`/`update` | `ghc-pkg unregister` | N/A |
| Buck2 | `ghc-pkg register` | None | N/A |

All of them place `.conf` files atomically, or before anything can read the
package database: `cabal-install`, `dpkg` (Debian), `rpm` (Fedora) and Portage
(Gentoo) write each file under a temporary name and rename it into place, while
nix and Bazel assemble package databases that nothing reads until they are
complete.

Bazel reads the toolchain's global package database by parsing its `.conf`
files directly. For linking, it also creates a package database holding a
single pseudo-unit with no `id` field, whose only purpose is to pass the linker
flags of the target's C library dependencies to GHC through `-package`.

Placing a `.conf` file and calling `ghc-pkg recache` is exactly the right kind
of approach:

  - Placing a new file touches nothing but the new unit, and the mechanism
    extends naturally to concurrent registration.
  - `ghc-pkg recache` updates GHC's view of the database. This makes sense
    because each package database belongs to a single compiler, and it avoids
    GHC having to do any work at startup to figure out whether its view is
    up to date.

The problem with the second step is that, today, `ghc-pkg recache` regenerates
`package.cache` from scratch, re-parsing every `.conf` file in the package
database, although only one of them is new.

### Where build products live

The original Cabal specification places no constraint on where a unit's
build products are: their locations are recorded in fields of the unit
description (such as `library-dirs`). Cabal lets whoever installs a unit
choose these locations: installation directories follow the GNU (autoconf)
conventions (`--prefix`, `--libdir`, etc.), `Setup copy --destdir` installs
into a staging directory (as `make install DESTDIR=...` does), and
`Setup register --gen-script` defers registration to a script, which a
distribution package runs when it is installed on the target system.

This allows Haskell libraries to be installed or registered according to
different conventions:

  - Distributions install a unit's files into the system's directories, often
    split across several binary packages (e.g. the library, its profiling
    libraries and its documentation), and register the unit when the package
    is installed.
  - `nix` gives each package its own (read-only) store path, and similarly
    for `cabal-install`'s store.
  - `cabal-install` registers a project's local packages *in place*: their
    unit descriptions point to build products in the project's build tree.

## Motivation

### Benchmarks: package database reads & writes

We measured how much work (time/allocation) is spent reading off information
from a package database with an increasing amount of additional (irrelevant)
units, with the exact kind of queries GHC and Cabal perform, in the context of
real workloads:

| Additional units | none | 1,000 | 2,000 | 4,000 | 8,000 | 16,000 |
|---|---|---|---|---|---|---|
| `ghc -c` | 436 ms<br>395 MB | 477 ms<br>450 MB | 524 ms<br>507 MB | 696 ms<br>621 MB | 904 ms<br>853 MB | 1.59 s<br>1.3 GB |
| of which reading package databases | 0.2 ms (<1%)<br>2 MB (<1%) | 4.2 ms (1%)<br>24 MB (5%) | 12 ms (2%)<br>46 MB (9%) | 28 ms (4%)<br>91 MB (15%) | 58 ms (6%)<br>180 MB (21%) | 127 ms (8%)<br>357 MB (27%) |
| `Setup configure` | 366 ms<br>290 MB | 1.05 s<br>3.0 GB | 1.69 s<br>5.8 GB | 3.04 s<br>11.4 GB | 5.76 s<br>22.4 GB | 10.8 s<br>44.6 GB |
| of which reading package databases | 97 ms (27%)<br>181 MB (62%) | 750 ms (71%)<br>2.9 GB (97%) | 1.46 s (86%)<br>5.7 GB (98%) | 2.93 s (96%)<br>11.3 GB (99%) | 5.47 s (95%)<br>22.3 GB (>99%) | 10.6 s (99%)<br>44.6 GB (>99%) |

For this data, we used GHC 10.1 (commit 19ff36f2ae) and Cabal release 3.16.1.0,
on the codebase of `Cabal` itself:

  - For GHC, we ran `ghc -c` on `Distribution.Simple.Hpc`, and separately
    measured [`readPackageDbForGhc`][readPackageDbForGhc]
    by direct invocation.
  - For Cabal, we ran `Setup configure` on `Cabal`, and separately measured
    [`getInstalledPackages`][getInstalledPackages]
    by direct invocation (this leaves out `ghc-pkg`'s allocations).

(We also applied two custom patches to `ghc-pkg` to pick some low-hanging fruit,
improving its performance.)

The absolute figures don't matter much (they depend on the machine); what's
important here are the asymptotics and the relative cost of reading from package
databases. Package databases with thousands of units do arise in practice, e.g.
long-lived `cabal-install` stores.

`ghc -c` slows down as the package database grows, but reading the database
accounts for at most 10% of that runtime. The rest is GHC building its [`UnitState`][UnitState]
from every unit up front (including hidden units). To avoid this, GHC would need
to build up its `UnitState` using only the transitive dependencies of the units
it cares about.

The central observation is how much more Cabal pays than GHC to read the same
information from the package database: at 16,000 units, GHC spends 127 ms and
357 MB reading the databases, while Cabal spends 10.6 s and 44.6 GB (!),
and pays this again each time it runs.

Writes are less frequent than reads, but they suffer from the same problem:
calling `ghc-pkg register` (as `Setup register` does) or writing a `.conf` file
and running `ghc-pkg recache` (as `cabal-install` does) decodes and re-encodes
every unit in the package database (`recache` even re-parses every `.conf`
file), which is a cost builds pay each time a unit is registered:

| Additional units | 1,000 | 2,000 | 4,000 | 8,000 | 16,000 |
|---|---|---|---|---|---|
| `./Setup register`: `ghc-pkg update` | 180 ms | 381 ms | 741 ms | 1.52 s | 2.76 s |
| `cabal-install`: write `.conf` file, `ghc-pkg recache`| 646 ms | 1.27 s | 2.45 s | 5.16 s | 10.8 s |

(NB: `ghc-pkg update` is faster because it loads the existing units from
`package.cache` and parses only the new description, while `recache` regenerates
`package.cache` by re-parsing every `.conf` file.)

### Requirements for package databases

#### Reads & writes

  - Queries require work that depends only on the result of the query and on
    how much the database changed since the tool last ran, not on the size of
    the database.

    Preferably, queries can be answered without requiring a separate program
    invocation.

  - Registering a unit is cheap compared to building it, even in large
    package databases.
    (Sub-linear registration, i.e. $o(n)$ in the size of the database, is not
    a hard requirement.)

  - Writes can be concurrent and are atomic: several builds may install units
    into the same package database at once.

#### Adoption

  - Tools read and write the package databases of every Haskell compiler in
    the same way; they don't need special logic for each different Haskell
    compiler.

  - Existing released tools must keep working. This includes GHC (and other
    Haskell compilers), Cabal and `cabal-install`.

  - Other build systems (Bazel, nix, Buck2, Stack) and distributions should
    preferably keep working unchanged. Where one of them does need changes to
    keep working, the required change should be small.

  - Tools not written in Haskell (Bazel, nix, Buck2) should be able to adopt the
    proposal without particular difficulties, if they choose to do so.

## Approach

### Tools keep their own views

We want to provide tools with a mechanism to efficiently answer their queries
on package databases. But... which queries are those? Different tools make
different queries, and new tools and new features call for new queries, so any
interface or format designed up-front (even if informed by the queries tools
make today) would need extending each time.

Tools should therefore be put in the position the compiler is already in:
able to read unit descriptions directly, either looking up the ones they need
by unit id, or deriving their own view of a package database, in whatever form
suits the queries they make, and keeping it up to date cheaply. That is, tools
must be able to:

  - look up a unit description by unit id alone,
  - find out which unit descriptions were added, replaced or removed since they
    last looked,
  - register a unit without disturbing other units or concurrent writers.

Given the package database locations (as given by e.g. `ghc --print-global-package-db`),
[GHC's package database layout](#ghcs-package-database-layout) already provides
everything:

  - each unit description is a file named after its unit id;
  - unit description files are only ever added, replaced or removed as a
    whole, so a change to the package database is a change to individual
    files;
  - each unit is its own file, placed atomically.

There are two caveats: some writers today do not name `.conf` files after
their unit id (see [§ Registration](#registration)), and `ghc-pkg` itself does
not yet uphold these properties in every case (see
[§ Changes to `ghc-pkg`](#changes-to-ghc-pkg)).

Every view, including GHC's own `package.cache`, can then be kept up to date in
the same way, by processing only the unit descriptions that have changed.

All that's missing is to stabilise this layout so that tools can rely on it
across compilers and compiler versions, instead of it being an implementation
detail of GHC. `package.cache` is not part of it: it is GHC's own view, and
remains private to it.

### Other changes to the specification

Other parts of the original specification no longer fit how package databases
are used, and are dropped:

  - The concept of global and user package databases: build tools handle
    package database stacks themselves using `--package-db=<dir>`.
  - `hc-pkg expose` and `hc-pkg hide`: they change the description of a
    registered unit. Mutating individual units in package databases has been
    widely regarded as a
    [bad move][cabal-hell-2].
  - The invariant that no two exposed packages expose a module with the same
    name: clashes are instead reported by GHC when resolving import declarations.

## Proposal

We propose changing [§3 of the Cabal specification][cabal-spec-s3].
The proposal is reworked to be phrased in terms of units (and unit descriptions)
instead of packages; the changes can be viewed
[here](https://sheaf.github.io/hc-pkg-rework/quarto/pkg-spec-section3.html).

## Impact

This proposal affects everyone that interacts with Haskell package databases:

  - Haskell compilers,
  - build tools (Cabal & `cabal-install`, Stack, Hadrian,
    Bazel's `rules_haskell`, Buck2),
  - distributors (Debian, Fedora, Gentoo, Arch, nixpkgs, haskell.nix, etc).

### Changes to `ghc-pkg`

These changes are required for `ghc-pkg` to implement the proposal:

  - `ghc-pkg` gains the `path` command.

  - `register`, `update` and `recache` fail on a `<unit-id>.conf` file whose
    `id` field is not `<unit-id>`, and on unit ids with characters other than
    ASCII letters and digits and `.`, `_`, `+`, `-`.

  - When `update` replaces a unit description with one that has the same unit
    id, it does so with a single rename, instead of deleting the old file
    first.

  - `update` replaces the description of an already registered unit in
    `package.cache` too, not only its `.conf` file.

  - A `<unit-id>.conf` file that `ghc-pkg` finds when listing the package
    database directory, but that no longer exists when it reads the file, is
    treated as removed instead of causing an error.

  - Commands that write `package.cache` list the package database directory
    and read unit description files while holding their lock.

  - `expose`, `hide`, `trust` and `distrust` are deprecated, and GHC's
    documentation points to the `-trust` and `-distrust` flags instead.

Independently of the specification, `ghc-pkg` should bring `package.cache` up
to date in `recache`, `register`, `update` and `unregister` by processing only
the unit descriptions that have changed, instead of regenerating it from
scratch, as this is what makes registration cheap in large package databases.

We don't require `ghc-pkg` to stop introducing the `--user` package database
into package database stacks; in practice tools can continue to opt out (when
they wish to) with `--no-user-package-db`.

### Writers

Writers add or replace a unit description either with `hc-pkg register` or
`hc-pkg update`, or by renaming a `<unit-id>.conf` file into place from the
same filesystem and then calling `hc-pkg recache`. They remove one either with
`hc-pkg unregister`, or by deleting its `<unit-id>.conf` file and then calling
`hc-pkg recache` (see [§ Appendix: atomic file operations](#appendix-atomic-file-operations)
for how to do this atomically on POSIX and on Windows). If a writer is
interrupted before calling `hc-pkg recache`,
the change is in the package database but not yet visible to the compiler; any
tool may call `hc-pkg recache` to bring the compiler's view up to date.

When two writers add the same unit concurrently, one of them succeeds. For the
other, `hc-pkg register` fails, as the unit is already registered; a writer
placing `<unit-id>.conf` itself can use the variant of the rename that stops
on a conflict (see [§ Appendix: atomic file operations](#appendix-atomic-file-operations)).

`hc-pkg update` replaces any unit with the same package name and version. To
register several instances of a package version side by side, a writer places
the `.conf` files itself, as `cabal-install` does for its store.

These are the mechanisms in use today. The only change required is that writers
placing `.conf` files themselves name each file after its `id` field: Debian
names its files `<name>-<version>.conf`, as does Fedora for packages with a
single library, and Bazel's `rules_haskell` writes `.conf` files with no `id`
field for C libraries.

### Readers

Readers can read `<unit-id>.conf` files directly. Since files are only ever
added, replaced or removed as a whole, a reader can tell **whether** anything
changed from the modification time of the database directory, and **what**
changed from the identity and change time of each file.
NB: as timestamps have a limited resolution, a reader should only record one
that is at least one tick old when it looks (otherwise, a new modification may
happen within the same tick).

Readers can obtain the directories underlying a package database stack using
`hc-pkg path`. This returns the location of the compiler's own package database,
together with any passed in `--package-db=<dir>` directories. Readers must then
resolve shadowing in the package database stack themselves.

Readers expand `${pkgroot}` themselves, in every field whose value is a path,
from the location of the package database.

Cabal keeps using `hc-pkg` as it does today for compilers that do not
implement the proposal. For compilers that do implement the proposal, Cabal
reads unit descriptions directly, instead of calling `ghc-pkg dump`,
and keeps no view of its own: given its dependencies by unit id (as
`cabal-install`, Stack and nix do), it reads only the unit descriptions of
those units and of their transitive dependencies, each found by its unit id.
(When dependencies are only given by package name, it has to read every unit
description instead.)

`cabal-install` keeps its own view of each package database, in a format of
its choosing, and brings it up to date on each run.

### Haskell compilers

No changes are required to GHC itself. Other Haskell compilers can opt in to
the proposal, giving other tools direct access to their package databases.

## Benchmark results

We measured the ideas outlined in this proposal on the same package databases,
with the same GHC, Cabal and units being queried as in
[§ Benchmarks: package database reads & writes](#benchmarks-package-database-reads--writes).

The prototype contained the following work:

  - **`ghc-pkg recache`**, made incremental. It lists the
    package database, compares the identity and change time of every
    `<unit-id>.conf` file with those it recorded in its own section of
    `package.cache`, and parses (with `Cabal`'s parser) only the unit
    descriptions that are new or changed.  
    It then writes GHC's section of `package.cache` in GHC's existing format.  
    GHC itself is unmodified.
  - **Cabal configure**: Cabal's existing parser reads the unit descriptions of
    the dependency closure, directly from the file system by unit id lookup.
  - **`cabal-install`'s view** we implemented as a single file per package
    database, containing:
      - for each unit, only the fields that are needed for the queries,
      - an index of the units by unit id (recording the identity and change
        time of each unit description file),
      - an index of the units by package name,
      - the modification time of the package database directory when the view
        was made.
    For building or updating the view, we used `Cabal`'s parser but also a much
    faster plain-syntax parser that skips fields it doesn't need (by looking at
    line starts) and keeps the fields it wants as slices of the input.

### Reads

The main issue with the status quo is that lookups require loading the whole
database, and this work is repeated due to lack of incrementality.
The proposal addresses this by allowing tools to directly browse the package
database (giving `Cabal` the ability to look up by unit id directly), and by
providing proper incrementality so that tools can update their own views of the
database while only paying for the full parse once.

| Additional units | 1,000 | 2,000 | 4,000 | 8,000 | 16,000 |
|---|---|---|---|---|---|
| **Today** | | | | | |
| Cabal configure pkg-db reads | 750 ms<br>2.9 GB | 1.46 s<br>5.7 GB | 2.93 s<br>11.3 GB | 5.47 s<br>22.3 GB | 10.6 s<br>44.6 GB |
| GHC start-up pkg-db reads | 4.2 ms<br>24 MB | 12 ms<br>46 MB | 28 ms<br>91 MB | 58 ms<br>180 MB | 127 ms<br>357 MB |
| **Proposal**: `cabal-install` | | | | | |
| View from scratch (Cabal's parser) | 721 ms<br>3.4 GB | 1.41 s<br>6.6 GB | 2.57 s<br>13.0 GB | 5.56 s<br>25.8 GB | 11.2 s<br>51.6 GB |
| View from scratch (plain-syntax reader) | 8.3 ms<br>11 MB | 18 ms<br>22 MB | 32 ms<br>43 MB | 72 ms<br>85 MB | 157 ms<br>170 MB |
| Refresh view, nothing changed | 18 µs | 20 µs | 14 µs | 16 µs | 12 µs |
| Refresh view, one new unit | 4.0 ms<br>3.8 MB | 8.8 ms<br>7.6 MB | 17.6 ms<br>15 MB | 34.9 ms<br>31 MB | 72 ms<br>62 MB |

We see that `cabal-install` can create its view from scratch from textual unit
descriptions in about the same time as it takes GHC today to read its binary
cache, as long as we use an appropriate parser.  
The more important part is that we no longer need to pay this cost for every
startup, as `cabal-install` would have its own cache that it could cheaply keep
up to date.

| Additional units | 1,000 | 2,000 | 4,000 | 8,000 | 16,000 |
|---|---|---|---|---|---|
| **Today** | | | | | |
| Cabal configure pkg-db reads | 750 ms<br>2.9 GB | 1.46 s<br>5.7 GB | 2.93 s<br>11.3 GB | 5.47 s<br>22.3 GB | 10.6 s<br>44.6 GB |
| **Proposal** | | | | | |
| Cabal configure query (28 units) | 17 ms<br>77 MB | 17 ms<br>77 MB | 17 ms<br>77 MB | 15 ms<br>77 MB | 15 ms<br>77 MB |
| `cabal-install`: solver query | 76 µs | 93 µs | 83 µs | 90 µs | 87 µs |

The solver query includes the time to open the views (one for each package
database involved) by memory mapping them; it reads off just what it needs.

The upshot is that, with the proposal, queries no longer depend on the size of
the package database.

### Writes

Today, writes are slow because `ghc-pkg` needs to regenerate `package.cache`;
with `recache` it is regenerated from scratch by re-parsing every `.conf` file.
This is unnecessary: `ghc-pkg` could instead keep, in its own section of
`package.cache`, the identity and change time of each unit description file it
has processed, and re-parse only those that are new or changed. The numbers
below measure this change.

| Additional units | 1,000 | 2,000 | 4,000 | 8,000 | 16,000 |
|---|---|---|---|---|---|
| **Today** | | | | | |
| `ghc-pkg register` | 180 ms | 381 ms | 741 ms | 1.52 s | 2.76 s |
| write `.conf` file and call `ghc-pkg recache` | 646 ms | 1.27 s | 2.45 s | 5.16 s | 10.8 s |
| **With incrementality** | | | | | |
| `ghc-pkg recache`, nothing changed | 6.6 ms | 11 ms | 21 ms | 33 ms | 70 ms |
| Rename `<unit-id>.conf` into place, `ghc-pkg recache` | 15 ms | 18 ms | 34 ms | 55 ms | 104 ms |
| `ghc-pkg unregister` | 11 ms | 18 ms | 34 ms | 51 ms | 107 ms |

The write protocol itself (write the unit description, rename it into place,
call `ghc-pkg recache`) is unchanged from today's; only `ghc-pkg recache`
changes.

Note that `ghc-pkg recache` could be further improved to avoid needing to
perform a full filesystem scan.

## Alternatives

Here are some alternatives we considered. The following bullet points do not
mention the cost to external tools (e.g. whether they break and how expensive
it is to adapt to the change); that's summarised in a separate table below.

  - **Status quo**, but improve `ghc-pkg recache` and Cabal's parser for unit
    descriptions (which this proposal relies on anyway).

    - **Pros**

      - No change to the specification, nor to the layout of package
        databases.
      - Writes become cheap, as `recache` only processes the unit descriptions
        that have changed.
      - Reads become faster (by a constant factor).

    - **Cons**

      - Reads still go through `ghc-pkg dump`, at a cost which grows with the
        size of the package database, and which is paid each time a tool runs.
      - Tools still cannot rely on the layout of package databases to keep
        their own view, as it remains an implementation detail of GHC.

  - **One directory per unit**: place unit descriptions in `<db>/<unit-id>/unit.conf`,
    and insist that the unit's build products appear alongside in that folder.
    (A new variable such as `${unitroot}` would be allowed in unit descriptions.)

    - **Pros**

      - Possible to install a unit description together with the build products
        it refers to in a single atomic step.
      - Units become self contained and can be relocated individually.

    - **Cons**

      - Build products need not be in the package database
        (see [§ Where build products live](#where-build-products-live)), so a
        package database only needs to hold unit descriptions, which the
        current layout does with a single file each.
      - Build products can only stay where installers put them (read-only
        system directories, nix store paths, build trees for in-place units) if
        a unit's directory may be a symlink, but at that point we're not really
        any better off than individual `<unit-id>.conf` files. Otherwise, we
        would need every tool that installs units to adapt.
      - Replacing or removing a unit is no longer atomic: a directory cannot
        be renamed over a non-empty one or deleted atomically, and on Windows
        it cannot be renamed while its files are in use.

  - **Extend `hc-pkg` with selective queries**
    format.

    - **Pros**

      - The package database format remains fully private to the compiler,
        as the original Cabal specification intended.
      - Fast queries, limited only by the cost of invoking `hc-pkg`.
      - Tools don't need to build their own caches, so avoid paying
        a startup cost.
      - `hc-pkg` can answer queries across a whole stack of package databases,
        so tools do not need to reimplement how the compiler combines package
        databases.

    - **Cons**

      - One process invocation per query.
      - Every new kind of query needs a change to every compiler's `hc-pkg`
        (see [§ Tools keep their own views](#tools-keep-their-own-views)).

  - **A shared binary database format** (e.g. Apache Arrow, SQLite) that every
    tool reads directly.

    - **Pros**

      - Very fast queries (e.g. the Cabal configure query with 16k additional
        units could take 400µs instead of the proposal's 15ms).
      - Whenever a unit is registered, the database is brought up to date for
        every tool at once.

    - **Cons**

      - Requires every compiler and every tool to agree on a single
        binary format going into the future. Tools not written in Haskell need
        their own implementation of it.
      - A single format has to serve the queries of every tool
        (see [§ Tools keep their own views](#tools-keep-their-own-views)).
      - Supporting concurrent writers comes at a price:

          - A columnar file format such as Arrow needs a great deal of machinery
            on top of it (as in Delta Lake, Iceberg, or Lance).
          - A database engine such as SQLite handles that well, but is a heavy
            dependency for Cabal and `ghc-pkg` to take on. Moreover, SQLite
            does not provide determinism (the contents of a SQLite database
            depend on the order in which rows were inserted).

| Alternative | Cost for `Cabal`, `ghc-pkg` | Cost for external tools to work | Cost for external tools to benefit |
|-------------|-----------------------------|---------------------------------|------------------------------------|
| Just improve `ghc-pkg recache` and Cabal's parser | `ghc-pkg` makes `recache` incremental, and Cabal implements a faster parser for unit descriptions. | None. | None. |
| Proposal | The above, and Cabal reads unit descriptions directly; `ghc-pkg` makes the changes listed in [§ Changes to `ghc-pkg`](#changes-to-ghc-pkg). | Debian and Fedora name `.conf` files after the unit id; Bazel's `rules_haskell` gives the `.conf` files it writes for C libraries an `id` field. | Read `<unit-id>.conf` files directly. |
| One directory per unit | As for the proposal, and Cabal installs build products into the unit's directory; `ghc-pkg` handles the new layout and `${unitroot}`. | Every tool that installs units must install them in the new layout. | Read `<unit-id>/unit.conf` files directly. |
| `hc-pkg` provides selective queries | Cabal uses the new queries. `ghc-pkg` implements them, and changes how it stores package databases so that it can answer them cheaply. | None. | Use the new queries. |
| Common binary database format | Both rely on a new boot library that implements the format and queries on it. `ghc-pkg` creates the database and keeps it up to date. | None. | Use an implementation of the format, in their own language. |

## Open questions

None at this time.

## Implementation plan

The core of the proposal is the revised Cabal specification, which needs no
implementation work (for the most part, it only blesses existing practice).

Assuming the proposal is accepted, the next step would be to update existing
tools to leverage the agreed on-disk package database format. For this part,
Well-Typed would seek funding (e.g. from the Haskell Foundation) to carry out
the changes to `ghc-pkg`, Cabal and `cabal-install`, and help other tools adapt.

## Appendix: atomic file operations

This appendix describes how a writer can atomically place and remove
`<unit-id>.conf` files, on POSIX systems and on Windows. It is not part of the
specification.

To add or replace a unit description:

  1. Write the unit description to a temporary file in the package database
     directory, under a name that does not end in `.conf` (e.g.
     `<unit-id>.conf.tmp-<random>`).
  2. Optionally, flush the file to disk: `fsync` on POSIX, `FlushFileBuffers`
     on Windows.
  3. Rename the temporary file to `<unit-id>.conf`.

     Two variants: one allows replacing a unit description:

       - on POSIX, with `rename`;
       - on Windows, by opening the temporary file with `DELETE` access and
         calling `SetFileInformationByHandle` with `FileRenameInfoEx` and the
         flags `FILE_RENAME_FLAG_REPLACE_IF_EXISTS | FILE_RENAME_FLAG_POSIX_SEMANTICS`
         (Windows 10 1607 and later)

     and one stops in case of a conflict:

      - on POSIX, with `renameat2` and `RENAME_NOREPLACE`, or with `link`
        followed by removing the temporary file;
      - on Windows, with `MoveFileExW` without `MOVEFILE_REPLACE_EXISTING`.

  4. Optionally, on POSIX, flush the package database directory to disk.
  5. Call `hc-pkg recache`.

To remove a unit description:

  1. Remove `<unit-id>.conf`:
       - on POSIX, with `unlink`;
       - on Windows, by opening the file with `DELETE` access and calling
         `SetFileInformationByHandle` with `FileDispositionInfoEx` and the
         flags `FILE_DISPOSITION_FLAG_DELETE | FILE_DISPOSITION_FLAG_POSIX_SEMANTICS`
         (Windows 10 1607 and later).
  2. Optionally, on POSIX, flush the package database directory to disk.
  3. Call `hc-pkg recache`.

On Windows, readers must open `.conf` files with `FILE_SHARE_READ | FILE_SHARE_DELETE`.

### Explanation

Writing a file in place is not atomic (concurrent readers may see a partially
written file). Renaming a file into place is atomic, on POSIX and on Windows,
but only within a single file system.

Flushing to disk only matters for durability across a crash or power loss;
concurrent readers see the complete file either way.

`renameat2` with `RENAME_NOREPLACE` is not supported by all file systems, in
which case `link` can be used instead, on file systems that support hard links.
Where neither is available, writers can fall back to replacing.

On Windows, `MoveFileExW` with `MOVEFILE_REPLACE_EXISTING` fails whenever
any other process has the target open
([MS-FSA](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-fsa/87f86c9b-6c2a-4803-84b7-131a74a434fa)),
and [`ReplaceFileW`](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-replacefilew)
is not atomic. `MoveFileExW` without `MOVEFILE_REPLACE_EXISTING` fails if
the target exists, but is not documented as atomic against another process
creating the same name concurrently.
A rename or deletion with POSIX semantics succeeds even while readers have the
target open, as long as they opened it with `FILE_SHARE_DELETE`. Where POSIX
semantics are unavailable (e.g. FAT, or on Windows before 10 1607), only
`MoveFileExW` is available, which must then be retried while the target is in use.

On Windows, [`DeleteFileW`](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-deletefilew) may leave the name in place until the last handle to the
file is closed, during which no new file can be created under that name. A
deletion with POSIX semantics removes the name immediately. Where POSIX
semantics are unavailable, a writer can instead first rename the file to a
unique name that does not end in `.conf`, and then delete it with `DeleteFileW`.

## References

  - [Cabal specification, §3: What the compilers must implement][cabal-spec-s3]
  - [Cabal user guide: `Setup configure --promised-dependency`][promised-dependency]
  - [GHC #2089: reading the package db is slow (2008)][ghc-2089]
  - [GHC commit 27d6c089: Use ghc-local types for packages, rather than Cabal types (2014)][ghc-local-types]
  - [GHC source: `GenericUnitInfo`/`DbUnitInfo`][ghc-unitinfo]
  - [GHC commit 8d7a1dcd: Introduce new file format for the package database binary cache (2014)][ghc-cache-format]
  - [GHC source: `readPackageDbForGhc`][readPackageDbForGhc]
  - [Cabal source: `getInstalledPackages`][getInstalledPackages]
  - [GHC source: `UnitState`][UnitState]
  - [Well-Typed blog: How we might abolish Cabal Hell, part 2 (2015)][cabal-hell-2]

[cabal-spec-s3]: https://www.haskell.org/cabal/proposal/x272.html
[promised-dependency]: https://cabal.readthedocs.io/en/latest/setup-commands.html#cmdoption-runhaskell-Setup.hs-configure-promised-dependency
[ghc-2089]: https://gitlab.haskell.org/ghc/ghc/-/work_items/2089
[ghc-local-types]: https://gitlab.haskell.org/ghc/ghc/-/commit/27d6c089549a2ee815940e6630a54cb372bbbcd2
[ghc-unitinfo]: https://gitlab.haskell.org/ghc/ghc/-/blob/5b841d824afba607de31f9dafae3afca9ce528b9/libraries/ghc-boot/GHC/Unit/Database.hs#L103-113
[ghc-cache-format]: https://gitlab.haskell.org/ghc/ghc/-/commit/8d7a1dcdbee47a980d0ecc8fa8e9336866a75d1b
[readPackageDbForGhc]: https://gitlab.haskell.org/ghc/ghc/-/blob/aefa0c1b9034e1d50950efbf4f40eb24394bd10d/libraries/ghc-boot/GHC/Unit/Database.hs#L397
[getInstalledPackages]: https://github.com/haskell/cabal/blob/8d1f5a33662be0db0654061fb53fb00e3f4417e0/Cabal/src/Distribution/Simple/GHC.hs#L470
[UnitState]: https://gitlab.haskell.org/ghc/ghc/-/blob/19ff36f2aede0ca2e554016ff22c71e73aa9803b/compiler/GHC/Unit/State.hs#L355
[cabal-hell-2]: https://well-typed.com/blog/2015/01/how-we-might-abolish-cabal-hell-part-2
