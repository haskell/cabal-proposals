# 3. What the compilers must implement {#s3}

The Cabal requires that the Haskell implementations be somewhat
package-aware. This section documents those requirements.

## 3.1. Building {++a package++} and registering {--a package--}{++its units++} {#s3-1}

Installing a package ultimately involves these steps{++, for each of its
*units*++}:

- *Compiling the source files*, by invoking the compiler. Even Hugs may require
  some processing (e.g running cpp or cpphs).

- *Copying the compiled files into some permanent place*. Typically the
  compiler places no pre-conditions on where "some place" is; instead one
  usually follows the conventions of the host operating system.

- *Registering the {--package--}{++unit++}*: telling the compiler about
  the existence of the {--package--}{++unit++}, and where its files are. To
  register the {--package--}{++unit++} one invokes a
  compiler-specific program `hc-pkg` (i.e. `ghc-pkg`, `hugs-pkg` etc),
  {++either ++}passing it {--an *installed package description (IPD)*
  describing the package--}{++the unit description (`hc-pkg register`), or
  after placing the unit description into a package database (`hc-pkg recache`,
  [Section 3.3](#s3-3))++}. The format of
  {--an IPD--}{++unit descriptions++} is given in [Section 3.4](#s3-4).

{--It must be possible to register many versions of the same
package.--}{++Units are registered in a package database by unit id. In
particular, multiple versions of the same library of a package can be registered
in a single package database.++}

::: {.critic-removed}
### {>>Stacks of package databases are now covered in [§3.3](#s3-3).<<}{--3.1.1. Global packages and user packages--} {#s3-1-1}

{--A package can be registered either as a *global package* or as a *user
package*. The former means that anyone invoking `hc` will see the new package.
The latter means that only the user who installed the package will see
it.--}

{--User packages *shadow* global packages, in the following
sense:--}

- {--A Haskell `import` for module M will seek M in a user package first.--}

- {--The `hc-pkg` commands that take package IDs will look for a user package
  first.--}

{--Each user has one package database per compiler and version. That is, the
user packages for GHC 6.2 are separate from those for GHC 6.2.1. If there are
multiple installations of a particular compiler version on the system, then
they will all use the same user packages, so the user should refrain from using
user packages with different installations of the same compiler version, unless
they can guarantee that the different installations are binary compatible, such
as if they were installed from identical binary distributions.--}

{--For instance, lets say that Joe User mounts his home directory on his Linux
machine and on his Solaris machine. He also uses ghc-6.2 on both machines. His
user packages are installed in \~/ghc-6.2-packages (or something) and are
compiled for Linux. Now he had better not use these packages with the Solaris
compiler, because they are in a spot where the Solaris compiler will find
them!--}
:::

### 3.1.2. Exposed {--packages--}{++units++} and hidden {--packages--}{++units++} {#s3-1-2}

An installed {--package--}{++unit++} can be *exposed* or *hidden*. An exposed
{--package--}{++unit++} populates the module name space, while a hidden
{--package--}{++unit++} does not. Hidden {--packages--}{++units++} are
nevertheless necessary. For example, the user might use package A-2.1 and
B-1.0; but B-1.0 might depend on A-1.9. So the latter must be installed (else
B-1.0 could not be installed), but should be hidden, so that user imports see
A-2.1. (However, note that the whole-program invariant described in
[Section 2.2](https://www.haskell.org/cabal/proposal/x138.html#PACKAGES-AND-HASKELL)
implies that a program using B-1.0 could not also use A-2.1, because then both
A-2.1 and A-1.9 would form part of the program, and they almost certainly use
the same module names.)

::: {.critic-removed}
{--The registration program `hc-pkg` provides operations to expose or hide an
already-installed package.{>>`hc-pkg expose` and `hc-pkg hide` are dropped because they modify units that are already registered. Mutating individual units in package databases has been widely regarded as a [bad move](https://well-typed.com/blog/2015/01/how-we-might-abolish-cabal-hell-part-2).<<} By default, installing a package installs it
exposed, and hides any existing installed package of the same name (and
presumably different version).--}

{--Hiding or exposing a package is an operation that can be performed, by
`hc-pkg`, on any package. It is quite distinct from the question of which
modules in a package are hidden or exposed (see
[Section 2.1](https://www.haskell.org/cabal/proposal/x138.html#PACKAGE-DESCR)),
which is a property of the package itself. Only the exposed modules of an
exposed package populate the module name space seen by a Haskell `import`
statement.{>>This rule is already stated in [§3.2](#s3-2).<<}--}
:::

::: {.critic-removed}
### {--3.1.3. Registration invariants--} {#s3-1-3}

{--The registration program `hc-pkg` checks the following
invariants:--}

- {--Before registering a package P, check all the packages that P depends on
  are already registered. If P is being registered as a global package, P's
  dependencies must also be global packages.{>>This check is now covered in [§3.3](#s3-3).<<}--}

- {--Before registering an exposed user package P, check that the modules that
  are exposed by P do not have the same names (in the hierarchical module name
  space) as any other module in an exposed user package Q. Similarly for system
  packages. (However, one may register a system package which exposes a module
  with the same name as a user package, and vice-versa.){>>This invariant is dropped. Instead, Haskell compilers are expected to defer this check, only
  reporting clashes during import resolution.<<}--}

- {--Before un-registering a package P, check that no package that depends on P
  is registered. The exception is that when un-registering a global package,
  `hc-pkg` cannot check that no user has a user package depending on P.{>>This check is now covered in [§3.3](#s3-3).<<}--}
:::

## 3.2. The `-package` compiler flag {#s3-2}

By default, the module namespace is populated only by the exposed modules of
exposed {--packages--}{++units++}. This can be overridden using the `-package`
flag, which temporarily exposes a particular {--package--}{++unit++}, hiding any
other {--packages--}{++units++} of the same {++package++} name.

Later options override earlier ones, so that for example
`-package hunit-1.2 -package hunit-1.3` will result in `hunit-1.3` being
exposed.

Additionally, compilers should provide a `-hide-package` flag, which does the
opposite of `-package`: it temporarily hides {--a package--}{++the units of a
package++} for this run of the
compiler.

When all the `-package` and `-hide-package` flags on the compiler's command
line have been processed, the resulting module namespace must not contain any
overlapping modules; the compiler should check this and report any errors.

## 3.3. The interface to `hc-pkg` {#s3-3}

Registering a {--package--}{++unit++} with a compiler records {--the package
information in some implementation-specific way; how it does so is not
constrained by the Cabal--}{++its unit description in a package database, as
specified below++}.{>>Build tools and distributions read and write package databases directly, so how a compiler stores unit descriptions must be specified.<<} Much of {--an IPD--}{++a unit description++} is
independent of the compiler, but it may also include compiler-specific fields.

::: {.critic-added}
{++A package database is specific to a given Haskell compiler. It is specified
as follows:++}

- {++A **unit id** is a textual identifier for a unit, containing only ASCII
  letters and digits and `.`, `_`, `+`, `-`.++}

- {++A **unit description** is a collection of field/value pairs describing a
  unit. It contains only one required field: `id`, its unit id. The units a
  unit depends on are those whose unit ids are listed in its `depends` field.
  The meaning of each field, and of its absence, is defined by Cabal.++}

  {++A unit description is represented on disk as a file `<unit-id>.conf`,
  where:++}

  - {++The value of the `id` field in `<unit-id>.conf` is exactly
    `<unit-id>`.++}{>>This allows tools to look up a unit description by unit id alone.<<}
  - {++The field/value pairs of a unit description are stored in the syntax
    given in [Section 3.4](#s3-4).++}

- {++A **package database** is a collection of unit descriptions, keyed by
  unit id.++}

  {++A package database is represented on disk as a directory. Its unit
  descriptions are the `<unit-id>.conf` files at its root.{>>This allows tools to find out which unit descriptions were added, replaced or removed since they last looked, without re-reading the whole package database.<<}++}

  {++Within unit descriptions, a value that is a path may begin with
  `${pkgroot}`. `${pkgroot}` stands for the file path of the directory
  containing the package database directory.{>>GHC's own global package database uses this for relocatable GHC installations.<<}++}

- {++A **package database stack** is an ordered list of package databases. A
  unit description in a later database shadows one with the same unit id in an
  earlier database.++}

{++Operations on package databases are specified as follows:++}

- {++A package database changes only by the following operations, each of
  which is atomic:{>>Atomicity ensures that a tool reading a package database never sees a partly written unit description, even while other tools are writing to it.<<}++}

  - {++**adding** a unit description,++}
  - {++**replacing** a unit description, as a whole, with one that has the same
    unit id,++}
  - {++**removing** a unit description.++}

  {++Adding and replacing are performed by atomically placing a
  `<unit-id>.conf` file, or by `hc-pkg register`/`hc-pkg update`. Removing is
  performed by deleting a `<unit-id>.conf` file, or by `hc-pkg unregister`.
  NB: `hc-pkg update` may also remove other unit descriptions (see
  Table 1).++}

  {++`hc-pkg register` and `hc-pkg update` check that every unit that the new
  unit depends on is registered, in that package database or in an earlier
  package database of the stack. `hc-pkg unregister` checks that no unit in that
  package database or in a later package database of the stack depends on the
  unit being removed. A tool that places or deletes `<unit-id>.conf` files
  directly is itself responsible for the dependencies of every unit remaining
  registered.++}

- {++The changes to each unit description are totally ordered by
  [modification order](https://en.cppreference.com/w/cpp/atomic/memory_order#Modification_order).++}

  {++`hc-pkg register`, `hc-pkg update`, `hc-pkg unregister` and
  `hc-pkg recache` bring the compiler's view of the package database up to
  date. When one of these operations
  [happened before](https://en.wikipedia.org/wiki/Happened-before) an
  invocation of the compiler, that invocation sees the operation's own change
  (if any) and everything that happened before the operation, possibly
  superseded by changes that are later in modification order.{>>This ensures that once a tool has registered a unit, the compiler sees it.<<} These operations
  can be run by any tool, concurrently. `hc-pkg recache` is
  idempotent.++}
:::

Each Haskell implementation `hc` must provide an associated program `hc-pkg`
which allows a user to make a new {--package--}{++unit++} known to the compiler,
and to ask what {--packages--}{++units++} it knows. Here is a summary of its interface

::: {.critic-added}
{++Each `hc-pkg` invocation specifies a package database stack, which consists of the
compiler's own package database++}{>>For GHC, this is what it calls the global package database.<<}{++, then, for each flag
`--package-db=<dir>` in the order given, the package database in the directory
`dir`.{>>This allows build tools to register units in package databases of their own (such as `cabal-install`'s store), stacked on top of the compiler's own package database.<<} The *top* of the stack is the last package database in this list.++}

{++Different commands *operate* on different parts of this stack:++}

  - {++`hc-pkg register`, `hc-pkg update` and `hc-pkg recache` act on the top
    package database in the stack.++}
  - {++`hc-pkg list`, `hc-pkg describe`, `hc-pkg field` and `hc-pkg unregister` only operate on the package databases passed with
    `--package-db` flags, unless none are passed in which case they operate on
    the compiler's own package database.++}
  - {++`hc-pkg unregister` acts on the topmost package database that it operates
    on that contains the unit being unregistered.++}
:::

+--------------------------------------+--------------------------------------------------------------+
| `hc-pkg register {filename | -}`     | Register the {--package--}{++unit++} using the specified     |
| {--`[--user | --global]`--}          | {--installed package description. The syntax for the         |
|                                      | latter is--}{++unit description, whose syntax is++} given    |
|                                      | in [Section 3.4](#s3-4). {++Fails if a unit with the same    |
|                                      | unit id is already registered.++}                            |
+--------------------------------------+--------------------------------------------------------------+
| `hc-pkg unregister [pkg-id]`         | Unregister {--the specified package--}{++each matching       |
|                                      | unit++}.                                                     |
+--------------------------------------+--------------------------------------------------------------+
| []{.critic-removed}                  | {--Expose the specified package.--}                          |
| {--`hc-pkg expose [pkg-id]`--}       |                                                              |
+--------------------------------------+--------------------------------------------------------------+
| []{.critic-removed}                  | {--Hide the specified package.--}                            |
| {--`hc-pkg hide [pkg-id]`--}         |                                                              |
+--------------------------------------+--------------------------------------------------------------+
| `hc-pkg list`                        | List all registered {--packages, both global and user,       |
|                                      | hidden and exposed--}{++units++}.                            |
+--------------------------------------+--------------------------------------------------------------+
| `hc-pkg describe {pkg-id}`           | Give the registered description {--for the specified         |
|                                      | package--}{++of each matching unit++}.                       |
|                                      | The description is returned in precisely the syntax          |
|                                      | required by `hc-pkg register`.                               |
+--------------------------------------+--------------------------------------------------------------+
| `hc-pkg field {pkg-id} {field}`      | Extract the specified field of the {--package--}{++unit++}   |
|                                      | description {--for the specified package--}{++of each        |
|                                      | matching unit++}.                                            |
+--------------------------------------+--------------------------------------------------------------+
| []{.critic-added}                    | {++Register the unit using the specified unit description,   |
| {++`hc-pkg update {filename | -}`++} | replacing any unit description with the same package name    |
|                                      | and version.++}                                              |
+--------------------------------------+--------------------------------------------------------------+
| []{.critic-added}                    | {++Bring the compiler's view of the package database up to   |
| {++`hc-pkg recache`++}               | date.++}                                                     |
+--------------------------------------+--------------------------------------------------------------+
| []{.critic-added}                    | {++Print the directory of each package database in the       |
| {++`hc-pkg path`++}                  | stack, one per line, in stack order, whether or not the      |
|                                      | directory exists.{>>This allows tools that read package      |
|                                      | databases directly to find every package database in the     |
|                                      | stack.<<}++}                                                 |
+--------------------------------------+--------------------------------------------------------------+

: Table 1. `hc-pkg` interface

A `pkg` argument can be a package ID, such as "`hunit-2.3`", or just a package
name, such as "`hunit`"{--.--}{++; with the `--unit-id` flag, it is a unit id
instead.++} {--To determine which package is meant, `hc-pkg` searches first the
registered user packages and then the global packages. If no such package
exists, the command fails; that is, it does nothing, returning a non-zero error
code. If only a name is specified, `hc-pkg` fails unless the name identifies a
unique package among the user packages, or among the global packages. As usual,
the user packages win.--}{++The command applies to every unit that matches the
argument.++}

## 3.4. Syntax of {--installed package description--}{++unit descriptions++} {#s3-4}

::: {.critic-added}
{++The field/value pairs of a unit description are stored as UTF-8 text, as a
sequence of fields in the syntax of the top-level fields of a `.cabal` file,
such as `name: hunit` (see the
[Cabal user guide](https://cabal.readthedocs.io/en/stable/cabal-package-description-file.html)).
This is the syntax accepted by `hc-pkg register` and produced by
`hc-pkg describe`.++}
:::
