---
urls:
  - https://chatgpt.com/c/6a648dd8-677c-83eb-ae07-14535c01617c
  - https://chatgpt.com/c/6b06fe46-69fc-83ea-ac08-dfcb73d17b8b
---

# Registering SQLite extensions on each connection with MSVC

## 1. Purpose and build revisions

The Windows/MSVC harness builds SQLite so that an application can use the selected SQL functions, collations and virtual table modules as soon as it opens a database. I use “auto-extension” here to describe that behavior. SQLite calls a generated dispatcher on each new connection.

The harness incorporates ordinary loadable extensions from `ext/misc` into `sqlite3.c` and compiles Vec1 separately in [PR #41][vec-pr]. In a dual build, only one Vec1 object needs AVX2 instructions. Both compilation paths use the same dispatcher.

[Connection initialization](#2-connection-initialization-and-the-generated-dispatcher) · [CSV and Series](#3-preparing-ordinary-extensions) · [Bundling](#4-bundling-and-source-order) · [Vec1](#5-static-vec1-integration) · [Windows builds](#6-the-msvc-build-pipeline) · [Verification](#7-verifying-the-build) · [Conda and testing](#8-conda-and-extension-testing) · [Projects and scripts](#9-project-family-and-scripts)

### From core patches to staged sources

A few years ago, I experimented with a customized SQLite build process for integrating selected ordinary loadable extensions from `ext/misc` directly into the amalgamation and registering them as auto-extensions.

My primary target is the native Windows/MSVC build, although I have also used the same general approach with MinGW/MSYS2.

The original process required patching extension sources such as `ext/misc/csv.c`, patching `main.c`, and modifying parts of the build system, including `Makefile.msc` and `mksqlite3c.tcl`. It worked, but maintaining those changes across SQLite updates was unnecessarily cumbersome.

The MSVC harness patches staged copies of extension sources in `out\build\tsrc`. Both compilation paths leave SQLite's core sources, `Makefile.msc` and `mksqlite3c.tcl` unchanged.

The [SQLite forum discussion][forum] gives the background on Windows exports and `EXTRA_SRC`.

### Revisions used in the examples

For MSVC, use a separate clean checkout or copy of the harness with its own `out` tree for each configuration. On Linux, you can compare builds in one checkout by giving each configuration a separate [`OUT_DIR`](#linux-archive-and-runtime-checks).

| Harness checkout and configuration | Where to start | What to verify |
| --- | --- | --- |
| [Published harness at `ed7028f`][baseline], full | [Full Windows build](#full-windows-build) | Verify the four amalgamated project extensions. [Exercise CSV and Series](#checking-stock-modules-in-a-library-connection) in a library client. Optionally, [confirm all 15 stock names](#checking-the-stock-selection). |
| [PR #41 at `707f48f`][vec-revision], full | [Same full Windows build](#full-windows-build) | Use the same stock checks as above. With separately compiled Vec1, verify [five project names](#five-project-extensions) and the [live Vec1 interfaces](#verifying-vec1). |
| PR #41, Vec1 only | [Isolated Windows build](#a-vec1-only-build-on-windows) | Check the [Vec1 interfaces and calculation](#verifying-vec1) without InfoSchema. |
| PR #41, Vec1 disabled | [Direct driver with Vec1 disabled](#building-without-vec1) | Expect [both interface lookups](#verifying-vec1) to return no rows and [both symbol checks](#windows-archive-and-dll-symbols) to find no Vec1 initializer. |

These experimental scripts depend on SQLite's build internals, which can change between source versions. The driver downloads a [moving SQLite source snapshot][snapshot] or reuses the cached ZIP. The upstream examples use [SQLite `4f2185f`][source-revision]. Record the actual `sqlite_source_id()` when comparing builds. Implementation links identify the revisions examined here. The maintained build guides track the development branch.

## 2. Connection initialization and the generated dispatcher

Which callback signature does `SQLITE_EXTRA_AUTOEXT` require, and how does SQLite reach the dispatcher? The harness uses three SQLite facilities.

1. The `sqlite3.c` rule in `Makefile.msc` passes `$(EXTRA_SRC)` to the amalgamation generator after its regular arguments. [Makefile.msc][makefile]
2. `mksqlite3c.tcl` processes its stock source list and then appends the extra files in argument order. Its `copy_file_verbatim` routine trims trailing whitespace and emits file-boundary comments. It leaves C include directives for the compiler. [Amalgamation generator][amalgamator]
3. When `SQLITE_EXTRA_AUTOEXT` is defined, `main.c` declares `int SQLITE_EXTRA_AUTOEXT(sqlite3*)`. The `sqlite3BuiltinExtensions` array uses that same macro as a function name. [Connection initialization][main-c]

```c
#ifdef SQLITE_EXTRA_AUTOEXT
  SQLITE_EXTRA_AUTOEXT,
#endif
```

The build supplies the function name on the compiler command line.

```text
-DSQLITE_EXTRA_AUTOEXT=sqlite3ExtraAutoExtInit
```

With that definition, the array entry names `sqlite3ExtraAutoExtInit`. Its implementation is supplied through an extra source file, `misc_ext_init.c`. During `openDatabase()`, SQLite passes the new `sqlite3 *db` to each initializer in the array while the return code is `SQLITE_OK`. Each new connection therefore gets its own registrations.

### Built-in initializers and public automatic extensions

SQLite calls the initializers for both amalgamated modules and separately compiled Vec1 through its built-in list. The public `sqlite3_auto_extension()` API maintains a separate runtime list.

SQLite runs the built-in initializers first. If they all succeed, `openDatabase()` calls `sqlite3AutoLoadExtensions(db)` to run the automatic extensions registered through the public API. An error in a built-in initializer can prevent the connection from opening and skip the runtime callbacks. [Open sequence][open-sequence] · [Open error handling][open-error]

| Property | Compiled-in path used here | Public automatic-extension API |
| --- | --- | --- |
| Selection | The compiler places the dispatcher in `sqlite3BuiltinExtensions[]`. | An application or extension calls `sqlite3_auto_extension()`. |
| Effective callback | `int init(sqlite3 *db)` | `int init(sqlite3 *db, char **pzErrMsg, const sqlite3_api_routines *pApi)` |
| Error reporting | The initializer returns a SQLite status code. | The callback can also supply an allocated error message. |
| After `sqlite3_reset_auto_extension()` | The dispatcher still runs on the next connection. | The runtime list is empty until another registration. |

The public API declares its argument as a generic function pointer. SQLite invokes it with three arguments. Casting the one-argument dispatcher to that pointer type would leave the signatures incompatible. [Public API contract][auto-api] · [Runtime list and invocation][runtime-list]

For ordinary amalgamated extensions, using the built-in list reduces the required customization to preparation of the extension sources themselves. The remainder of the integration can be controlled through the build command line.

### Dispatcher generation

For a build with just CSV and Series, the [initializer patcher][patcher] generates three blocks in `misc_ext_init.c`. Module-specific `SQLITE_ENABLE_*` definitions select the calls in `sqlite3ExtraAutoExtInit()` and the names in `SQLITE_AUTOEXT_LIST`.

**Declarations.** Each initializer has a guarded declaration. For CSV, the first block contains the following lines.

```c
#ifdef SQLITE_ENABLE_CSV
int sqlite3CsvInit(sqlite3*);
#endif
```

**Calls.** The second block defines the dispatcher named by `SQLITE_EXTRA_AUTOEXT`.

```c
int sqlite3ExtraAutoExtInit(sqlite3 *db){
  int rc = SQLITE_OK;

#ifdef SQLITE_ENABLE_CSV
  if( rc==SQLITE_OK ) rc = sqlite3CsvInit(db);
#endif

#ifdef SQLITE_ENABLE_SERIES
  if( rc==SQLITE_OK ) rc = sqlite3SeriesInit(db);
#endif

  return rc;
}
```

With both guards defined, CSV runs first. If CSV returns an error, the dispatcher skips Series and returns that error to SQLite's connection-opening code.

**Names.** The third block uses the same guards as the calls.

```c
#ifdef SQLITE_ENABLE_CSV
# define SQLITE_AUTOEXT_ITEM_CSV "\"csv\","
#else
# define SQLITE_AUTOEXT_ITEM_CSV ""
#endif
#ifdef SQLITE_ENABLE_SERIES
# define SQLITE_AUTOEXT_ITEM_SERIES "\"series\","
#else
# define SQLITE_AUTOEXT_ITEM_SERIES ""
#endif

#define SQLITE_AUTOEXT_LIST \
    SQLITE_AUTOEXT_ITEM_CSV \
    SQLITE_AUTOEXT_ITEM_SERIES
```

With both guards defined, the compiler concatenates the adjacent string literals into the text `"csv","series",`. Each entry includes its own comma. [InfoSchema](#infoschema-and-the-compiled-extension-list) appends its own built-in names before enclosing the list in brackets to form a JSON5 array. If neither guard is defined, the concatenated string is empty.

The `#ifdef` guards let one set of prepared sources serve different builds. Defining `SQLITE_ENABLE_CSV=0` still selects both the initializer and the name. Leave the macro undefined to omit both, even when `csv.c` is present in the amalgamation. The list records build selections even if an initializer later fails or the dispatcher stops before reaching it.

The [InfoSchema hook][infoschema-hook] checks the value of the batch variable before compilation. With `set "SQLITE_ENABLE_INFOSCHEMA=0"`, it skips staging InfoSchema and adding its compiler definition. The CSV guard in the generated C tests only whether its macro is defined.

## 3. Preparing ordinary extensions

### Why the extension sources need preparation

`mksqlite3c.tcl` appends extra sources to the amalgamation after the SQLite core source.

An ordinary `ext/misc` loadable extension is generally written for a different compilation model.

* It includes `sqlite3ext.h`.
* It uses `SQLITE_EXTENSION_INIT1` and `SQLITE_EXTENSION_INIT2` to access the host's SQLite API table.
* It exports an entry point such as `sqlite3_csv_init()`.
* It may include private headers or auxiliary C sources.
* SQLite may also compile the same module into `shell.c`. If both translation units use a patched copy, their external initializer names can collide. Even with distinct symbols, the shell can register the same SQL name again.

The extension sources therefore need to be adapted before they are passed through `EXTRA_SRC`.

I use two Tcl scripts for this preparation. The published versions are linked below. In PR #41, the [patcher][pr-patcher] and [bundler][pr-bundler] also require the shared [file replacement helper](#file-preservation-and-replacement).

1. [`patch_sqlite_misc_autoext.tcl`][patcher] adapts the entry points and writes the dispatcher.
2. [`bundle_extra_src.tcl`][bundler] recursively expands literal includes of staged local headers and C sources. The compiler still needs any external headers and dependencies left in the source.

To prepare sources for a normal build, the MSVC driver requests NMake's `.target_source` target from `out\build`. With the stock stage enabled, it copies the selected modules from `out\sqlite\ext\misc` into `out\build\tsrc` and runs both helpers there with SQLite's `out\build\jimsh0.exe`. The original files in the SQLite checkout are available for comparison with each transformation below. [MSVC build script][build-script]

### Converting CSV with `patch_sqlite_misc_autoext.tcl`

The patcher converts CSV's loadable entry point into an initializer that the generated dispatcher can call from SQLite's built-in initializer list. For the [two-file exercise](#patching-csv-and-series-in-isolation), start with fresh copies of the upstream sources.

#### Conditional public-header setup

The patcher recognizes the usual loadable-extension prologue with either a quoted or an angle-bracket include. The quoted form reads as follows.

```c
#include "sqlite3ext.h"
SQLITE_EXTENSION_INIT1
```

The replacement selects the public header for the compilation mode.

```c
#ifndef SQLITE_CORE
  #include "sqlite3ext.h"
  SQLITE_EXTENSION_INIT1
#else
  #include "sqlite3.h"
#endif
```

When the source is incorporated into `sqlite3.c`, the extension uses the core SQLite declarations.

When it is compiled as a loadable extension, `SQLITE_EXTENSION_INIT1` declares the module's API-table pointer. The exported wrapper initializes it from the host's `pApi` argument before any registration calls. [SQLite extension API header][ext-header]

The header matcher expects `SQLITE_EXTENSION_INIT1` immediately after the include, allowing whitespace. In [`prefixes.c`][prefixes-source], an intervening `#endif` prevents that substitution. The macro survives bundling and expands to a [no-op under `SQLITE_CORE`][init-macros]. Check the resulting prologue when adopting a new module.

#### Static initializer conversion

The CSV module has the conventional three-argument loadable-extension entry point. [Upstream CSV source][csv-source]

```c
int sqlite3_csv_init(
  sqlite3 *db,
  char **pzErrMsg,
  const sqlite3_api_routines *pApi
)
```

The patcher gives the registration body the one-argument signature expected by the built-in registry.

```c
int sqlite3CsvInit(sqlite3 *db)
```

The script removes the dynamic-loading setup that is no longer applicable inside the amalgamation, including `SQLITE_EXTENSION_INIT2(pApi)`. Calls in the body, such as `sqlite3_create_module(db, "csv", ...)`, still register against the supplied connection. Here “static” describes how the module is linked. The C function itself has external linkage.

The script also recognizes modules that already provide an initializer in the `sqlite3<Name>Init()` form. Such modules can be registered without converting an exported `sqlite3_<name>_init()` entry point.

#### Which entry points can be converted?

The patcher matches C source text. Detection looks for an entry-point name, while the signature replacement expects the types **and parameter names** shown above. For example, this valid function signature uses different names.

```c
int sqlite3_sample_init(sqlite3 *db, char **err, const sqlite3_api_routines *api)
```

With those names, the patcher can report success, leave the original definition intact and append a second loadable wrapper that calls a missing `sqlite3SampleInit`. A dispatcher declaration alone cannot establish that the corresponding definition exists. [Detection and replacement patterns][patch-patterns]

#### How the patcher derives guard names

The generated guards follow the `SQLITE_ENABLE_<NAME>` convention. For a dynamic entry point such as `sqlite3_csv_init`, the guard is derived from `csv`. When only a core initializer is available, the patcher inserts underscores at lowercase-to-uppercase transitions in its CamelCase name. In a hypothetical file containing only `sqlite3StmtVtabInit`, this yields `SQLITE_ENABLE_STMT_VTAB`. The names come from the initializer. Among the harness's selected `ext/misc` modules, `rot13.c` uses `SQLITE_ENABLE_ROT` and `sha1.c` uses `SQLITE_ENABLE_SHA`.

SQLite's actual [`stmt.c`][stmt-source] also contains `sqlite3_stmt_init`. The patcher looks for a dynamic entry point first and would select `SQLITE_ENABLE_STMT` for that file. SQLite already [includes `stmt.c`][amalgamator-order] and uses its own guard `SQLITE_ENABLE_STMTVTAB` in [`main.c`][main-c]. Use the upstream guard for this built-in module.

#### Preservation of loadable-extension support

For converted modules, the script appends a non-core wrapper that restores the conventional exported entry point.

```c
#ifndef SQLITE_CORE
#ifdef _WIN32
__declspec(dllexport)
#endif
int sqlite3_csv_init(
  sqlite3 *db,
  char **pzErrMsg,
  const sqlite3_api_routines *pApi
){
  (void)pzErrMsg;
  SQLITE_EXTENSION_INIT2(pApi);
  return sqlite3CsvInit(db);
}
#endif
```

At this stage, the patched CSV source can still be built as an ordinary loadable extension against SQLite's public headers. On Windows, the wrapper carries `__declspec(dllexport)`. The separate bundling step below prepares the copy for inclusion in `sqlite3.c` and removes its public-header includes. Use the header-bearing copy for a standalone build.

The wrapper discards the loader's `pzErrMsg`. If the patched body still mentions that parameter, the script can supply a local `char **pzErrMsg = 0;`. In [Series][series-source], the version check tests that pointer before writing a diagnostic, so the converted body skips that branch. A body that writes through the pointer unconditionally needs a custom adapter. Check for other uses of `pApi` as well. The generated wrapper preserves the entry-point interface but can change error handling.

#### Avoiding collisions between `sqlite3.c` and `shell.c`

What happens when `sqlite3.c` and `shell.c` both include the same module? If the same patched file is compiled both inside `sqlite3.c` and separately without `SQLITE_CORE`, both copies would otherwise define the same external initializer. The script inserts a conditional alias immediately before the initializer.

```c
#ifndef SQLITE_CORE
# define sqlite3CsvInit sqlite3CsvInit_Standalone
#endif
```

The initializer keeps its normal name when compiled as part of the SQLite core. A separately compiled copy receives a distinct symbol name. The SQLite core defines `SQLITE_CORE`. Compiling a source into the shell generally leaves that macro undefined.

[SQLite's shell generator][shell-generator] reads the originals from `ext/misc`. The [shell source][shell-inputs] supplies its own definitions of `SQLITE_EXTENSION_INIT1` and `SQLITE_EXTENSION_INIT2`. The harness patches only the copies in `tsrc`, so the stock shell never sees the alias.

Series illustrates the overlap. The core dispatcher calls `sqlite3SeriesInit(db)`. The [shell later calls][shell-register] its own `sqlite3_series_init(db, 0, 0)`. The two C symbols are distinct, yet either path can make `generate_series` available. CSV illustrates the transformation above and is absent from the stock shell's own list. The [library check](#checking-stock-modules-in-a-library-connection) distinguishes these cases.

### Repeating the patch

Running the generic patcher again on the same staged inputs before bundling leaves the dispatcher unchanged. The patcher recognizes the converted initializer, conditional header block and collision alias. It reuses the existing wrapper.

Successive runs can process different groups of files. The patcher reads each forward declaration together with its original guard from `misc_ext_init.c`. This matters for names containing digits. For example, `sqlite3Json2TextInit` alone cannot tell the patcher whether the guard was `SQLITE_ENABLE_JSON2_TEXT` or `SQLITE_ENABLE_JSON2TEXT`.

The patcher merges entries by initializer name and regenerates all three blocks in the same sorted order. Adding Series on a second pass retains the CSV entry. To remove registrations between configurations, start with a clean staging tree. [Patcher implementation][patcher]

### Patching CSV and Series in isolation

To reproduce just CSV and Series in the [generated dispatcher](#dispatcher-generation), run the patcher with bare filenames in a disposable `tsrc` directory. The patcher writes `misc_ext_init.c` there. Rerunning the pair in a populated stock directory would retain the other 13 entries.

From the directory containing `sqlite_msbuild.bat`, use CMD after the harness has extracted SQLite and built `out\build\jimsh0.exe`. Use a fresh `out\pair` directory. If that name is already in use, choose a new one. Review the [build precautions](#before-running-the-driver) before running a build to prepare these files.

```cmd
set "HARNESS=%CD%"
set "PAIR=%HARNESS%\out\pair"
mkdir "%PAIR%\tsrc"
copy "%HARNESS%\out\sqlite\ext\misc\csv.c" "%PAIR%\tsrc\"
copy "%HARNESS%\out\sqlite\ext\misc\series.c" "%PAIR%\tsrc\"
pushd "%PAIR%\tsrc"
"%HARNESS%\out\build\jimsh0.exe" "%HARNESS%\tool\patch_sqlite_misc_autoext.tcl" csv.c series.c
type misc_ext_init.c
popd
```

Compare `misc_ext_init.c` with the [CSV and Series dispatcher](#dispatcher-generation). Check the declarations, guarded calls and name fragments for both CSV and Series. In each patched source, locate the core definition and its non-core wrapper. Save header-bearing copies now if you want to test the loadable forms.

In the same CMD session, expand the local includes in place.

```cmd
pushd "%PAIR%\tsrc"
"%HARNESS%\out\build\jimsh0.exe" "%HARNESS%\tool\bundle_extra_src.tcl" csv.c series.c
popd
```

Inspect the public-header replacement comments in `%PAIR%\tsrc\csv.c` and `%PAIR%\tsrc\series.c`. Confirm that `misc_ext_init.c` still lists both entries. The exercise ends at source inspection. The normal driver prepares its own sources in `out\build\tsrc`. The [four-module excerpt](#worked-excerpt-inside-the-driver--four-stock-modules) also starts from upstream files.

### Checks before adopting a module

The patcher can warn about a missing file or an unrecognized initializer, skip that input and still exit successfully. The bundler rejects a missing command-line target. Check the following before relying on the build.

1. Inspect the staged source for one matching core definition and, for a converted module, one non-core wrapper. Check that the body works without the loader arguments.
2. Compare the guard on the generated declaration, call and list entry with the compiler definition. The [GCC driver][gcc-verify] checks for each guard after generation.
3. Compile the selected configuration and exercise the SQL interface through a fresh library connection. If the loadable form matters, test a copy saved before bundling too.

## 4. Bundling and source order

### Expanding local includes with `bundle_extra_src.tcl`

The bundler prepares sources that depend on local headers or auxiliary C files.

Extra sources are inserted into the amalgamation as individual source bodies. A module may still contain local includes of this form.

```c
#include "decimal.h"
#include "some_internal_helper.c"
```

Those files must be available when the compiler reaches the appended source. An extension may also depend on the order in which their declarations and definitions become visible.

#### Complete include-graph validation

Before changing any file, the script scans the complete reachable local include graph.

* Each command-line target must be a bare `.c` or `.h` filename directly in `tsrc`. Discovered dependencies may be in subdirectories.
* Both `#include "name"` and `#include <name>` resolve relative to the root of `tsrc`, including directives inside nested headers. The bundler expands existing local files at each include site. A valid relative name absent from the staging tree passes through to the compiler. For example, `<unicode/ucol.h>` reaches the ICU include path. A nested header's quoted include may therefore resolve differently from the compiler's usual search relative to the including file.
* Absolute include paths and paths that escape the source tree through `..` or a resolved link are rejected.
* The local include graph must be acyclic. On a cycle, the diagnostic identifies the chain of files involved. Ordinary C include guards do not suppress a cycle during this scan.

The scanner recognizes literal include directives across backslash-newline splices, accounts for comments and quoted literals, and scans all conditional branches. Macro-based includes are left for the C preprocessor. A validation error stops the run before the first file is rewritten. [Bundler implementation][bundler]

#### Dependency-first expansion

The bundler expands each dependency before inserting it into its parent file. For example, suppose the staged files contain these directives.

| File | Contents | Processing order |
| --- | --- | ---: |
| `module.c` | `#include "module.h"` | 3 |
| `module.h` | `#include "helper.h"` | 2 |
| `helper.h` | Contains the leaf definitions | 1 |

When `module.h` is inserted into `module.c`, it already contains the expanded contents of `helper.h`. The PackedBlob hook copies the FP16 include tree into `tsrc` so the bundler can follow includes such as `<fp16/fp16.h>`. [PackedBlob build hook][pblob-hook]

#### SQLite public headers

Two bare SQLite public-header names receive special treatment, including when those headers are present in `tsrc`.

```c
#include "sqlite3.h"
#include "sqlite3ext.h"
```

They are replaced with the comment `/* bundle_extra_src: sqlite public header already supplied */`. By the time a staged extension is appended to `sqlite3.c`, SQLite has already supplied the declarations needed in the core build.

#### File boundaries and repeated includes

Expanded files are surrounded by amalgamator-style comments.

```c
/************** Begin file helper.h ******************************************/
/* contents */
/************** End of helper.h **********************************************/
```

The boundary comments identify the original files in the generated amalgamation. A literal `#pragma once` becomes a comment in the embedded copy. The source header keeps its own pragma.

Expansion takes place at every include site. If two headers include a common header protected only by `#pragma once`, both copies of its definitions can reach the compiler. A repeated structure definition, for example, will fail to compile even though the graph was acyclic. Use conventional macro guards for shared headers and arrange for each implementation file to be included once.

#### File preservation and replacement

The script preserves bytes outside the replaced directives, including mixed line endings and the final-newline state. Lines inserted at an include site use that directive's line ending.

Only files whose contents change are rewritten. The bundler validates the complete graph up front, then installs one file at a time. It writes and closes a temporary sibling for each replacement.

Under Jim Tcl on Windows, the writer first moves the original to a backup. A successful installation removes the backup. If installation fails, the writer tries to restore the original. If restoration also fails, recover the backup at the reported path before retrying. Other supported environments use a forced rename of the staged file.

In [PR #41][vec-pr], the [patcher][pr-patcher], [bundler][pr-bundler] and [Vec1 adapter][vec-adapter] share [`file_utils.tcl`][file-utils]. Keep it beside the three scripts. They resolve its path relative to their own location, independently of the working directory. The helper stages each replacement independently, including the generated dispatcher. It reserves numbered temporary siblings with exclusive creation, so it works with a bootstrap Jim that lacks `pid`. The export generator operates on streams and needs no replacement helper.

The bundler sends tracing to stderr by default. Set `BUNDLE_EXTRA_SRC_TRACE=0` to suppress it. Scanned and patched counts go to stdout.

### Combined source-preparation sequence

Even when both extension groups are off, a normal MSVC build requests `.target_source`. The [diagnostic targets][msvc-diagnostics] `env`, `tcl-test` and `tcl-env` exit before source preparation. Two group switches control the extension stages. See the [configuration matrix](#which-files-go-where) for the final inputs.

1. **Stock modules (`SQLITE_EXTRA=1`).** Copy the selected `ext/misc` files into `tsrc` with SQLite's `tool/cp.tcl`. Stage any local headers and helper sources under the names used by their include directives. Run `patch_sqlite_misc_autoext.tcl` on the staged entry points while the original header prologues are available. Then run `bundle_extra_src.tcl` to inline local dependencies. Append the prepared stock sources followed by `misc_ext_init.c` to `EXTRA_SRC`. Set `SQLITE_EXTRA_AUTOEXT=sqlite3ExtraAutoExtInit` and the selected stock guards in `OPT_XTRA`.
2. **Project hooks (`USE_EXTRAS=1`).** Run the enabled hooks in the same staging directory. Amalgamated hooks append sources. Static hooks such as [Vec1](#5-static-vec1-integration) supply objects and makefile fragments. Both register their initializers with the patcher. With stock modules off, the driver prepends `misc_ext_init.c` and sets `SQLITE_EXTRA_AUTOEXT=sqlite3ExtraAutoExtInit` if either type of hook contributed build inputs.

`EXTRA_SRC` controls which definitions each source can see. The patcher sorts the dispatcher calls alphabetically by initializer name, independently of source order. SQLite then runs the built-in list, including this dispatcher, before the runtime list on each connection.

Two extensions need definitions from earlier files in the amalgamation. The linker resolves the dispatcher's call to `sqlite3Vec1Init` using a separately compiled Vec1 object.

- `regexpmatches.c` reuses the regular-expression compiler and internal types in the stock module `regexp.c`, so `regexp.c` must come first. Both modules register their own SQL functions. [RegexpMatches integration][regexp-integration]
- `infoschema.c` reads `SQLITE_AUTOEXT_LIST` at compile time. For the `autoexts` view to exist, `misc_ext_init.c` must precede `infoschema.c`. The dispatcher's forward declarations let it call initializers defined later. Reversing those files can leave `isa()` and the other views working while silently omitting `autoexts`.
- Under `SQLITE_ENABLE_VEC1`, `misc_ext_init.c` declares `sqlite3Vec1Init` for the dispatcher. Compiling `vec1.c` separately still requires the generated `sqlite3.h`.

### How the drivers discover hooks

On Windows, `USE_EXTRAS=1` tells the driver to call each sibling `sqlite_ext_*` hook with no arguments. Each enabled amalgamation hook stages its inputs, runs the Tcl helpers and extends the caller's `EXTRA_SRC` and `OPT_XTRA`. [MSVC project hooks][hooks]

The Windows discovery pattern matches every sibling filename beginning with `sqlite_ext_`. Keep backups and documentation outside that pattern. The [configuration table](#which-files-go-where) shows the effect of enabling each group.

On Linux, the GCC driver sources sibling `sqlite_ext_*.sh` hooks in filename order after selecting the stock modules. Each [project hook][gcc-hooks] checks its prerequisites and registers sources and SQL checks.

For source preparation, the driver uses system Tcl when available and otherwise builds SQLite's Jim. In PR #41, it [runs the preparation callbacks][gcc-verify], patches ordinary and separate sources together, checks each guard and bundles only the amalgamated sources. It places `misc_ext_init.c` [between the stock and project sources][gcc-assemble] in `EXTRA_SRC`, or first when only project sources are selected.

### InfoSchema and the compiled extension list

InfoSchema illustrates a hook for an extension that already supplies a core initializer. The MSVC hook stages `infoschema.c` and adds `SQLITE_ENABLE_INFOSCHEMA`. The generated dispatcher calls `sqlite3InfoschemaInit(db)`, which registers the `isa()` activation function. With default settings, initialization also attaches a private in-memory database named `information_schema` and creates its public views. On that connection, `SELECT * FROM information_schema.functions` lists the registered SQL functions. [InfoSchema hook][infoschema-hook] · [InfoSchema implementation][infoschema-src]

The hook adds `-DSQLITE_ENABLE_ENVIRON` only when `SQLITE_ENABLE_ENVIRON` is exactly `1`. Review [the full launcher's access implications](#before-running-the-driver) before enabling this option.

Since version 0.6.0, InfoSchema also uses the generated list. For a minimal illustration, suppose I add InfoSchema to the CSV and Series example. Of the [eight supported SQLite built-ins][registry], I enable only FTS5. The dispatcher now supplies `"csv","infoschema","series",`. In `infoschema.c`, `IS_AUTOEXT_JSON` appends `"fts5",` and encloses the result in brackets. SQLite accepts the trailing comma in this JSON5 array. With default names, the resulting view is equivalent to the following SQL.

```sql
CREATE VIEW information_schema.autoexts AS
SELECT DISTINCT value AS name
FROM json_each('["csv","infoschema","series","fts5",]')
ORDER BY name;
```

The rows are `csv`, `fts5`, `infoschema` and `series`. SQLite initializes FTS5 itself. The dispatcher makes no extra call for it. Loading another extension at runtime leaves the list unchanged. [Registry construction in InfoSchema][registry-example]

The [normal NMake configuration][nmake-features] enables several of those eight built-ins. InfoSchema applies its own compile-time checks to decide which names to add. For example, SQLite [initializes ICU][builtins] when either `SQLITE_ENABLE_ICU` or `SQLITE_ENABLE_ICU_COLLATIONS` is defined. [InfoSchema][inventory-src] adds `icu` for `SQLITE_ENABLE_ICU`. The standard MSVC build with `USE_ICU=1` [defines that macro][icu-flag] and the harness adds `SQLITE_ENABLE_ICU_COLLATIONS`. A custom build with only the latter can initialize ICU without listing `icu`.

When upgrading, check the cached `out\cache\SQLiteInfoSchema\src\infoschema.c` and regenerate `misc_ext_init.c` with the matching patcher in a clean staging tree. An older generator that supplied a complete array can produce malformed JSON with the current consumer. [Build compatibility][registry-build]

## 5. Static Vec1 integration

In [PR #41][vec-pr], the harness compiles [Vec1][vec-upstream] separately from the amalgamation. Compiling `ext/vec1/vec1.c` from the SQLite source archive twice with different options puts a baseline implementation and an AVX2 implementation in one x86 or x64 binary. The rest of SQLite keeps its baseline instruction set.

### Choosing a Vec1 mode

With `USE_EXTRAS=1`, the [MSVC extension hook][vec-msvc-hook] defaults to `SQLITE_ENABLE_VEC1=1`. **When Vec1 is enabled and `VEC1_AVX2` is undefined, the hook automatically sets it to `1` for x86 and x64 targets and `0` otherwise.** The current MSVC preflight accepts x86 and x64. The [full launcher][vec-launcher] forces Vec1 on and preserves an explicit `VEC1_AVX2` setting. For a custom selection, run `sqlite_msbuild.bat` directly.

| Driver and hook settings | Result for each target |
| --- | --- |
| `USE_EXTRAS=0` | The driver skips all project hooks. No Vec1 objects or registration. |
| `USE_EXTRAS=1` and `SQLITE_ENABLE_VEC1=0` | The Vec1 hook returns before checking `VEC1_AVX2`. No Vec1 objects or registration. |
| Vec1 enabled, `VEC1_AVX2=0` | One scalar object, with no reference to the AVX2 bridge. |
| Vec1 enabled, `VEC1_AVX2=1` | One baseline object and one optimized object. The selector chooses the implementation when the connection opens. |

Each build targets one architecture. For example, the dual x64 build contains two x64 implementations. The [GCC hook][vec-gcc-hook] checks the compiler target with `$CC -dumpmachine`. It defaults to dual mode for x86 and x86-64, defaults to scalar elsewhere and rejects an explicit AVX2 request on other targets.

### From the upstream entry points to one dispatcher call

Upstream provides `sqlite3_extension_init` for dynamic loading and, under `VEC1_STATIC`, `sqlite3_vec1_extra_init(const char *z)` for registration through `sqlite3_auto_extension()`. Neither has the one-argument connection signature the harness needs. The [adapter][vec-adapter] checks the expected upstream layout, replaces that final block in a staged copy and leaves the scalar and AVX2 implementation code in place. If the expected code has changed, staging stops for review.

Order matters here. The generic patcher looks for a dynamic entry point first. Given the original `sqlite3_extension_init`, it derives `sqlite3ExtensionInit` and `SQLITE_ENABLE_EXTENSION`. Simply appending `sqlite3Vec1Init` leaves that match intact. The hook therefore gives `patch_sqlite_vec1.tcl` the upstream file and a separate `tsrc\vec1.c` destination **before** running the generic patcher. Always start from the original. Applying the adapter to an already adapted copy fails its layout check. SQLite's separate [`vec1.dll` target][vec-dynamic] builds the loadable form.

The new entry point appears **after** the upstream macro that redirects `initExtension` in the scalar half of a dual build. The adapter emits the following block before the generic patcher adds its alias.

```c
#if !defined(VEC1SIMD) || VEC1SIMD==SCALAR
#ifdef __AVX2__
# error "Compile the SQLite and Vec1 baseline without AVX2"
#endif
int sqlite3Vec1Init(sqlite3 *db){
  return initExtension(db, 0, 0);
}
#elif !defined(__AVX2__)
# error "Vec1 AVX2 object requires AVX2 code generation"
#endif
```

The [upstream selector][vec-dispatch] explains why the same expression works in both builds.

1. With `VEC1SIMD` undefined, `initExtension` names the local scalar implementation.
2. With `VEC1SIMD=SCALAR`, the preprocessor redirects the new call to `initMultiExtension`. The earlier call inside that selector appears before the macro definition, so its fallback still calls the local scalar implementation without recursing.
3. With `VEC1SIMD=AVX2`, the other object defines `sqlite3Vec1InitAVX2`. The selector calls this bridge when the optimized instructions are usable. The bridge calls the implementation compiled in its own translation unit.

The generic patcher emits one call to `sqlite3Vec1Init` guarded by `SQLITE_ENABLE_VEC1`. On each connection, the initializer returns a SQLite status code through `sqlite3ExtraAutoExtInit`. InfoSchema lists `vec1` once when enabled, regardless of which implementation runs.

In a dual build, the compiled selector checks the host at runtime. The optimized code uses fused multiply-add (FMA) instructions, so the adapter requires both AVX2 and FMA. The MSVC version checks CPU features and whether the operating system enables XMM/YMM register state. The GCC version uses its CPU feature built-ins.

### Compilation and linkage

The [MSVC hook][vec-msvc-hook] stages Vec1 and runs the generic patcher on it. The [GCC hook][vec-gcc-hook] registers a preparation callback and a separate source name in `separate_names`. Both harnesses skip include bundling for Vec1 and keep `vec1.c` out of `EXTRA_SRC`. The dispatcher remains in the amalgamation.

| Mode | MSVC object | GCC object | Additional definitions and flags |
| --- | --- | --- | --- |
| Dual, baseline and selector | `vec1-dispatch.lo` | `vec1-dispatch.o` | `VEC1SIMD=SCALAR` |
| Dual, optimized | `vec1-avx2.lo` | `vec1-avx2.o` | `VEC1SIMD=AVX2` and MSVC `/arch:AVX2` or GCC `-mavx2 -mfma` |
| Scalar only | `vec1-only.lo` | `vec1-only.o` | `VEC1_TEST_SCALAR` with `VEC1SIMD` undefined |

The [MSVC recipes][vec-msc] and [GCC recipes][vec-mk] define `SQLITE_CORE` to keep the standalone alias inactive and `VEC1_STATIC` to use SQLite's API directly. The GCC objects also use `-fPIC`. Each depends on the staged source and generated `sqlite3.h`.

Keep global `CL`, `_CL_` and `CFLAGS` at the deployment baseline. Applying `/arch:AVX2`, `-mavx2`, `-mfma` or `-march=native` globally can introduce unsupported instructions before the selector runs.

MSVC uses SQLite's `LTCOMPILE` and `CORE_CCONV_OPTS` to inherit the compiler, CRT, debug settings and calling convention. The [MSVC hook][vec-msvc-hook] adds the selected object names to `STATIC_EXTRA` and a `/f` argument for `vec1.msc` to `STATIC_RULES`. The [driver][static-driver] consumes both lists without naming individual extensions. The [two final NMake calls](#how-nmake-links-the-static-objects) use the same inputs.

On Linux, the GCC driver keeps `separate_names` out of the amalgamation. The hook [registers the object targets and compilation fragment][gcc-register]. The driver [assembles the selected inputs][gcc-assemble] and [invokes GNU Make][gcc-invoke] with the configured SQLite makefile, [`static_extra.mk`][static-mk] and [`vec1.mk`][vec-mk], in that order.

The generic fragment adds prerequisites for `libsqlite3.a`, `libsqlite3.so` and `sqlite3`. The libraries receive the objects through `LIBOBJS1`. The shell compiles `sqlite3.c` directly, so it receives the objects through a target-specific `LDFLAGS.libsqlite3` setting.

When recompiling the generated `sqlite3.c` yourself, retain the original compiler definitions, including `SQLITE_EXTRA_AUTOEXT=sqlite3ExtraAutoExtInit` and the selected initializer guards. Link the matching separate objects, C runtime and dependency libraries. With the Vec1 guard missing, a build can link successfully and omit registration. With the guard enabled and its objects missing, the linker cannot resolve the initializer.

## 6. The MSVC build pipeline

The maintained [Windows/MSVC build guide][build-guide] covers prerequisites and presets for the [published driver][build-script]. The [Linux/GCC guide][gcc-guide] describes how the GCC harness uses the same Tcl tools. [SQLiteExtensionTemplate][template] provides a worked extension with SQL and C API tests.

### Before running the driver

Run Windows commands in `cmd.exe` from the directory containing `sqlite_msbuild.bat`. Each build base needs its own copy of the harness and its sibling tools. Use a separate base for each configuration or architecture. Avoid spaces in the full path because upstream NMake recipes use unquoted paths. Avoid `!` because the driver uses delayed expansion. For a full build, activate a Conda installation with ICU matching the target architecture. The full preset selects every bundled project hook. Use `sqlite_msbuild.bat` directly for a custom selection. [MSVC presets][presets]

> [!WARNING]
> Check `where link.exe` before starting the build. In a recognized Conda/MSYS layout, [linker recovery][link-recovery] can rename a conflicting `Library\usr\bin\link.exe` to `link_.exe` outside the build base. Reserve `out\bin` for generated files. The [collector][collector] attempts to delete files directly under that directory before copying new binaries. Old headers and libraries can remain under `out\include` and `out\lib`. A child CMD isolates the launcher's variable assignments. Filesystem changes persist.

> [!WARNING]
> The full MSVC launcher in [the published build][full-launcher] and [PR #41][vec-launcher] forces `SQLITE_ENABLE_ENVIRON=1`, overriding an inherited `0`. Database views and triggers can then read the host process's environment variables through `infoschema_environ`. Those variables may contain credentials. InfoSchema marks the module `SQLITE_VTAB_INNOCUOUS`, so `trusted_schema=OFF` still permits that access. The same option enables `infoschema_sqlite_path()` and binary path reporting in `stats`. To omit environment access and path reporting, start in a clean build base, set `SQLITE_ENABLE_ENVIRON=0` and run `sqlite_msbuild.bat` directly with the desired switches. [Access implications][environment]

Choose one of the following Windows builds. The [full build](#full-windows-build) works with either revision. The [Vec1-only build](#a-vec1-only-build-on-windows) and [build without Vec1](#building-without-vec1) use PR #41.

### Which files go where

The two group switches control entire build stages. `SQLITE_EXTRA=1` selects the 15 stock `ext/misc` modules and forces ZLIB on. `USE_EXTRAS=1` runs the project hooks. Each hook can be disabled individually. “Ordinary” refers to the selected amalgamated project hooks that are compatible with the build. Their files appear as “project sources” in the table. The Vec1 hook and the `STATIC_EXTRA` column apply to [PR #41][vec-pr]. [`VEC1_AVX2`](#choosing-a-vec1-mode) selects the object set.

| Configuration | Group `SQLITE_EXTRA` | Group `USE_EXTRAS` | Enabled project hooks | Order in `EXTRA_SRC` | `STATIC_EXTRA` |
| --- | ---: | ---: | --- | --- | --- |
| No harness extensions | 0 | 0 | None | Empty | Empty |
| Stock only | 1 | 0 | None | Stock sources, `misc_ext_init.c` | Empty |
| Project only, amalgamated | 0 | 1 | Ordinary only | `misc_ext_init.c`, project sources | Empty |
| Combined, amalgamated | 1 | 1 | Ordinary only | Stock sources, `misc_ext_init.c`, project sources | Empty |
| Vec1 only | 0 | 1 | Vec1 only | `misc_ext_init.c` | Vec1 objects |
| Stock and Vec1 | 1 | 1 | Vec1 only | Stock sources, `misc_ext_init.c` | Vec1 objects |
| Amalgamated project sources and Vec1 | 0 | 1 | Ordinary and Vec1 | `misc_ext_init.c`, project sources | Vec1 objects |
| Full PR build | 1 | 1 | All four ordinary hooks and Vec1 | Stock sources, `misc_ext_init.c`, project sources | Vec1 objects |

If all hooks are disabled individually, `USE_EXTRAS=1` contributes nothing. With `SQLITE_EXTRA=0`, set `SQLITE_ENABLE_REGEXPMATCHES=0` because RegexpMatches needs the stock `regexp.c`. With `USE_ICU=0`, set `SQLITE_ENABLE_ICUEX=0` as well. In the Vec1-only case, [the driver][static-driver] sees a nonempty `STATIC_EXTRA` and supplies the dispatcher even though `EXTRA_SRC` was initially empty.

### Build stages and artifacts

1. Select the build switches and verify the MSVC toolchain and Windows SDK. The helper can activate an installed x64 toolchain. For x86, start in an initialized x86 Native Tools prompt.
2. Download or reuse the SQLite source snapshot in `out\cache` and extract it into `out\sqlite`. When ZLIB is enabled, the harness builds or reuses it under `out\sqlite\compat\zlib`. The stock stage enables ZLIB for modules such as SQLAR. SQLite links `zlib.lib` statically by default. The collector also copies `zlib1.dll` if present.
3. When ICU is enabled, stage its headers, import libraries and runtime DLLs in `out\sqlite\compat\icu` using the active Conda installation. On first use, the driver checks for `%CONDA_PREFIX%\python.exe` and `%CONDA_PREFIX%\Library\bin\icuinfo.exe`. It runs neither program. On subsequent builds, it can [revalidate and reuse the staged tree][icu-reuse] even if the active prefix has changed. On every ICU build, [preflight][icu-machine] checks that the active prefix's versioned `icuuc` DLLs match the target architecture. The staged tree can still supply a different ICU version.
4. Request `.target_source` with the upstream makefile. Run the enabled [source-preparation stages](#combined-source-preparation-sequence) in order, using SQLite's generated Jim Tcl interpreter. The [four-module excerpt](#worked-excerpt-inside-the-driver--four-stock-modules) illustrates the stock stage.
5. In `out\build`, build the initial `sqlite3.def` and its prerequisite static library. Replace the export list, build the requested targets and regenerate the import library in the [production link steps](#how-nmake-links-the-static-objects).
6. Collect the shell, SQLite DLL and available runtime DLLs in `out\bin`, the generated headers in `out\include`, `sqlite3.def` and the import library `sqlite3.lib` in `out\lib\import`, and the static library `libsqlite3.lib` in `out\lib\static`. Collection is best effort. A zero exit status does not guarantee that every copy succeeded. Check that the files your client uses are present and current. [Packaged artifacts][artifacts]

#### Worked excerpt inside the driver — four stock modules

This excerpt illustrates step 4 inside the initialized batch driver, after `.target_source`. It uses the harness paths and variables already in scope. The final command shows how the four staged modules reach NMake.

The production script selects all 15 stock modules, checks each helper's exit status and runs project hooks before the final build. The excerpt omits the production export replacement, import-library regeneration and artifact collection.

```cmd
set "MISC_EXT=csv.c decimal.c regexp.c series.c"
set OPT_XTRA=%OPT_XTRA% ^
    -DSQLITE_EXTRA_AUTOEXT=sqlite3ExtraAutoExtInit ^
    -DSQLITE_ENABLE_CSV ^
    -DSQLITE_ENABLE_DECIMAL ^
    -DSQLITE_ENABLE_REGEXP ^
    -DSQLITE_ENABLE_SERIES

cd /d "%SQLITEDIR%\ext\misc"
"%TCLSH_CMD%" "%SQLITEDIR%\tool\cp.tcl" %MISC_EXT% "%TSRC%"

cd /d "%TSRC%"
"%TCLSH_CMD%" "%TOOLDIR%\patch_sqlite_misc_autoext.tcl" %MISC_EXT%
"%TCLSH_CMD%" "%TOOLDIR%\bundle_extra_src.tcl" %MISC_EXT%

set EXTRA_SRC=%EXTRA_SRC% ^
    ""%TSRC%\csv.c"" ^
    ""%TSRC%\decimal.c"" ^
    ""%TSRC%\regexp.c"" ^
    ""%TSRC%\series.c"" ^
    ""%TSRC%\misc_ext_init.c""

cd /d "%BUILDDIR%"
nmake /nologo "EXTRA_SRC=%EXTRA_SRC%" "TOP=%SQLITEDIR%" /f "%SQLITE_MAKEFILE%"
```

The full script also configures ordinary SQLite facilities independently of the registration mechanism, including `SESSION=1`, `RBU=1` and `API_ARMOR=1`. The build guide lists the stock modules and the precise guard for each. [Stock SQLite extensions][stock]

#### How NMake links the static objects

Step 4 uses SQLite's own `Makefile.msc` for source preparation. In step 5, [both NMake calls][static-driver] use that makefile directly when `STATIC_EXTRA` is empty. When a hook supplies static objects, both calls use the following rules.

1. NMake reads [`static_extra.msc`][static-msc] first. The wrapper extends `TLIBS`, includes `$(TOP)\Makefile.msc` and adds prerequisites after the upstream rules. This preserves the upstream default target. NMake then processes the `/f` fragments from `STATIC_RULES`. Each fragment supplies its own compiler recipes.
2. The [librarian][archive-rule] and [both link commands][link-rules] receive the objects through `TLIBS`. The prerequisites on `libsqlite3.lib`, `$(SQLITE3DLL)` and `$(SQLITE3EXE)` tell NMake when to build them. The [normal shell build][shell-core] compiles its own copy of `sqlite3.c`. Adding the objects only to the archive would leave that link incomplete.

The first NMake call in step 5 builds `sqlite3.def`, which depends on `libsqlite3.lib`. The harness passes the output of `dumpbin /linkermember:2 libsqlite3.lib` to [`generate_exports.tcl`][export-tool]. If the generated list lacks `sqlite3_open`, the build stops.

Otherwise, the driver replaces `sqlite3.def` and runs NMake again with the same makefile selection. Only this last invocation receives the requested build targets. The driver then runs `lib.exe` for the target architecture to recreate the DLL import library `sqlite3.lib`. The integration covers the normal amalgamation, library and shell targets. Utility targets can have independent link commands. [Exports and import library][exports]

### Full Windows build

Choose one configuration per clean build base. Start with a fresh x86 or x64 developer prompt and the matching Conda installation with ICU. Review the [driver precautions](#before-running-the-driver), including the full launcher's environment access, before running either full preset.

For both revisions, start in the directory containing `sqlite_msbuild.bat`. The first three commands clear the InfoSchema startup overrides in the current prompt so the checks use the default activation, schema name and suffix. `cmd /d /c` confines the launcher's settings to a child process. In PR #41, the launcher inherits any explicit `VEC1_AVX2` selection. The shell runs only if the launcher succeeds.

The following example checks the four project extensions in the published harness. For the full PR #41 checkout, run the same commands and then the [five-name inventory](#five-project-extensions) and [live Vec1 checks](#verifying-vec1). Compare the actual rows with the expected output. A query that returns fewer rows can still succeed.

```cmd
set "SQLITE_OMIT_INFOSCHEMA_AUTOACTIVATE="
set "SQLITE_INFOSCHEMA_NAME="
set "SQLITE_INFOSCHEMA_SUFFIX="
cmd /d /c sqlite_msbuild_bare_icu_ext_extra.bat && ^
out\bin\sqlite3.exe -batch -init NUL -list -noheader :memory: ^
  "SELECT sqlite_compileoption_used('EXTRA_AUTOEXT=sqlite3ExtraAutoExtInit') AS dispatcher;" ^
  "SELECT name FROM information_schema.autoexts WHERE name IN ('icuex','infoschema','pblob','regexpmatches') ORDER BY name;" ^
  "SELECT name, narg FROM information_schema.functions WHERE builtin = 1 AND name = 'abs' AND narg = 1;" ^
  "SELECT str_casefold('ABC'), length(pblob_pack('[1,2]', '<f4')), regexp_matches('[0-9]+', 'a12b3');"
```

The shell should print these rows on a fresh connection.

```text
1
icuex
infoschema
pblob
regexpmatches
abs|1
abc|12|["12","3"]
```

The first row checks the dispatcher option and value case-insensitively. The next four rows verify the compiled selections for ICUex, InfoSchema, PackedBlob and RegexpMatches.

The remaining queries exercise the extensions on the open connection. InfoSchema reports the one-argument built-in `abs`. The final row exercises ICUex, PackedBlob and RegexpMatches. The `12` counts eight bytes for two binary32 elements and four bytes for the PackedBlob trailer. [MSVC registration checks][registration]

#### Five project extensions

The SQLite shell exits after printing the results. For the [full preset in PR #41][vec-launcher], start `out\bin\sqlite3.exe -init NUL -list -noheader :memory:` from the same prepared prompt. With default InfoSchema activation, verify all five project hooks. The four-name query would also pass if Vec1 were missing.

```sql
SELECT name FROM information_schema.autoexts
WHERE name IN ('icuex', 'infoschema', 'pblob', 'regexpmatches', 'vec1')
ORDER BY name;
```

```text
icuex
infoschema
pblob
regexpmatches
vec1
```

Continue with the [live Vec1 checks](#verifying-vec1) in this shell. Use [the diagnostic procedure](#checking-the-dispatcher-and-infoschema) if the inventory fails. Exit with `.quit` before returning to CMD.

### A Vec1-only build on Windows

This is an alternative to the full build. Review the [driver precautions](#before-running-the-driver) first. Use a clean [PR #41 checkout at `707f48f`][vec-revision] and a fresh x86 or x64 developer prompt in the directory containing `sqlite_msbuild.bat`. These switches disable the stock stage, ICU, ZLIB and the other project hooks. Use the driver directly because the [full launcher][vec-launcher] would override the hook selections.

```cmd
set "USE_ICU=0"
set "USE_ZLIB=0"
set "SQLITE_EXTRA=0"
set "USE_EXTRAS=1"
set "SQLITE_ENABLE_ICUEX=0"
set "SQLITE_ENABLE_INFOSCHEMA=0"
set "SQLITE_ENABLE_PBLOB=0"
set "SQLITE_ENABLE_REGEXPMATCHES=0"
set "SQLITE_ENABLE_VEC1=1"
set "VEC1_AVX2=1"
sqlite_msbuild.bat
```

In this configuration, `EXTRA_SRC` contains only `misc_ext_init.c`. For a scalar-only comparison, repeat the example in a separate clean base, replacing `set "VEC1_AVX2=1"` in the block with `set "VEC1_AVX2=0"`. For either mode, skip the InfoSchema inventory and go directly to the [live Vec1 checks](#verifying-vec1).

### Building without Vec1

For a negative control, use a separate clean PR #41 base and a fresh matching developer prompt. Follow the [Vec1-only example](#a-vec1-only-build-on-windows) with `set "SQLITE_ENABLE_VEC1=0"` in place of `set "SQLITE_ENABLE_VEC1=1"`. Run the direct driver and check [both interface lookups](#verifying-vec1). This configuration has no harness extensions.

### Rebuilding after a change

When the [`.target_source` recipe][nmake-rule] runs, it recreates `tsrc`. If the stamp is up to date, requesting the target can leave the existing tree in place. Replacing `out\cache\sqlite.zip` alone also leaves a completed extraction in place. If an old snapshot lacks `ext\vec1\vec1.c`, refresh the archive and extracted tree together. If the adapter rejects a changed source layout, compare the new initialization and CPU-detection code with [the adapter's expected fragments][vec-adapter].

The [upstream NMake rule][nmake-rule] passes `$(EXTRA_SRC)` to the generator as arguments. It omits those files from the prerequisites of `sqlite3.c`. A changed staged file can therefore leave the old amalgamation in place. When static objects are present, the PR #41 wrapper adds `tsrc\misc_ext_init.c` as a prerequisite of `sqlite3.c`. It does not list every appended file. A compiler switch change can also leave old objects in place.

Use a separate clean build base when changing the architecture, configuration, dependencies or source snapshot. To reset the same base, retain needed artifacts and move its generated `out` directory aside.

With `sqlite_msbuild.bat clean`, the driver still builds and replaces `sqlite3.def` before forwarding `clean` to the last NMake invocation. SQLite's [clean rule][nmake-clean] removes the DEF file. The driver's [next `lib.exe /def` command][msvc-import] can then fail because its input is missing. The caches and staged dependencies remain, and an older package may still be present.

Record `sqlite_source_id()`, the harness and extension revisions, dependency versions, target, toolset and effective compiler options. The SQLite source ID alone cannot identify appended sources. [Recovery and reproducibility][recovery]

## 7. Verifying the build

Use a fresh connection for each binary. The compiler settings, generated name list, linked objects and SQL interfaces answer different questions.

| Question | Check | Limitation |
| --- | --- | --- |
| Was the dispatcher configured? | `sqlite_compileoption_used` or `pragma_compile_options` | The option alone says nothing about individual guards. |
| Which names were selected? | `information_schema.autoexts` with InfoSchema active | The compiled list cannot establish that a call succeeded. |
| Does the connection expose the interface? | Module and function inventories, then functional SQL | The shell can register a stock module on its own. |
| Which symbols are present, and can a client link and run? | Archive symbols, DLL exports and separate clients | An export alone does not establish SQL registration. |
| Which implementation ran? | `vec1_info()` and a known-distance calculation | A scalar result can come from either build mode. |

### Checking the dispatcher and InfoSchema

The [full Windows command](#full-windows-build) runs the shell once and closes its connection. Choose how to investigate before running the following SQL.

- **Reproduce the failure.** Start `out\bin\sqlite3.exe -init NUL -list -noheader :memory:` in the same prepared prompt and repeat the failing query. This opens a new connection with the same startup settings.
- **Inspect one specific connection.** Include the probes before the failing statement in the original shell invocation, or run the whole sequence interactively from the outset. A later process cannot inspect a closed connection.

For an exact check of the C identifier, compare the complete option string using binary collation. [SQLite's option comparison][option-match] ignores case and checks that the next character is outside the identifier. It accepts `sqlite3extraautoextinit` in the full build's `sqlite_compileoption_used()` query even though C distinguishes it from `sqlite3ExtraAutoExtInit`. The following query requires the literal spelling and should return `1`.

```sql
SELECT EXISTS (
    SELECT 1 FROM pragma_compile_options
    WHERE compile_options = 'EXTRA_AUTOEXT=sqlite3ExtraAutoExtInit' COLLATE BINARY
) AS dispatcher;
```

#### Diagnosing a missing `autoexts` view

If the [dispatcher check in the full build](#full-windows-build) returns `1` but the inventory query reports `no such table: information_schema.autoexts`, check registration and activation separately on that connection.

```sql
SELECT EXISTS (SELECT 1 FROM pragma_function_list WHERE name = 'isa') AS has_isa;
SELECT name FROM pragma_database_list ORDER BY seq;
```

- If `has_isa` is zero, check the InfoSchema hook, its guard and the SQLite binary the client is using.
- If `isa` exists but the default attachment is absent, check the [startup settings][startup]. Automatic activation may be disabled or the schema may have another name.
- If `information_schema` is attached, run `SELECT name FROM information_schema.sqlite_schema WHERE type = 'view' ORDER BY name;`. Check for a suffix before inspecting the cached InfoSchema version and the position of `misc_ext_init.c` relative to `infoschema.c`. An older build or reversed source order can leave other views working.

#### Checking the stock selection

For either full build, run this optional query with InfoSchema active under its default name and suffix. Use the [prepared prompt](#full-windows-build) and start `out\bin\sqlite3.exe -init NUL -list -noheader :memory:` if the one-shot shell has exited.

```sql
SELECT count(*) AS selected_stock
FROM information_schema.autoexts
WHERE name IN ('compress','csv','decimal','fuzzer','noop','prefixes','regexp',
               'remember','rot','series','sha','shathree','sqlar','uint','uuid');
```

Expect `15`. The [inventory][inventory-src] contains distinct names. The [stock sources][stock] `rot13.c` and `sha1.c` contribute `rot` and `sha`. The count confirms selection of all 15 names. The [CSV and Series example](#checking-stock-modules-in-a-library-connection) tests two representative interfaces on a library connection.

### Building a client for the packaged libraries

The [export generator][export-tool] accepts C names with an alphanumeric prefix followed by an underscore and names matching `sqlite3[0-9A-Za-z]+Init`, including `sqlite3ExtraAutoExtInit`. It strips optional x86 decoration, so `_sqlite3_open` and `sqlite3_open` both yield `sqlite3_open`. Export generation fails if that name is missing.

On x86 and x64, inspect `dumpbin /exports out\bin\sqlite3.dll` for the expected names. Check SQL registration separately through the matching client. [Exports and import library][exports]

The [plain C client][c-client] accepts one SQL string and opens a fresh in-memory database without the shell's startup calls. For any packaged configuration, including Vec1 only and Vec1 disabled, save the source as `client.c` in the harness directory. From a matching MSVC developer prompt, build the client alongside the DLL under test.

```cmd
cl /nologo /std:c11 /Iout\include client.c out\lib\import\sqlite3.lib /Feout\bin\check-modules.exe
```

The DLL client links against `out\lib\import\sqlite3.lib` and loads the packaged `sqlite3.dll` at runtime. Rebuild the client after collecting a new distribution because collection clears `out\bin`. Pass each SQL sequence on one line as a single double-quoted argument. Statements that need the same connection must share that argument.

To build a static client, link `out\lib\static\libsqlite3.lib` and the [matching dependency libraries][static-link]. The default full build requires `out\sqlite\compat\zlib\zlib.lib` plus `icuuc.lib` and `icuin.lib` from `out\sqlite\compat\icu\lib64` on x64 or `out\sqlite\compat\icu\lib` on x86. Keep the corresponding ICU runtime DLLs available. The default ZLIB link is static. Omit the inputs for disabled dependencies. The [GCC guide][gcc-client] shows both forms of linkage on Linux.

#### Checking environment access and binary path reporting

Use the [client built for this package](#building-a-client-for-the-packaged-libraries). For the standard check, clear the three [InfoSchema startup overrides][startup] in the prompt that launches the client. The query checks for both optional interfaces without reading any environment values.

```cmd
set "SQLITE_OMIT_INFOSCHEMA_AUTOACTIVATE="
set "SQLITE_INFOSCHEMA_NAME="
set "SQLITE_INFOSCHEMA_SUFFIX="
out\bin\check-modules.exe "SELECT EXISTS(SELECT 1 FROM pragma_module_list WHERE name='infoschema_environ'), EXISTS(SELECT 1 FROM pragma_function_list WHERE name='infoschema_sqlite_path' AND narg=0);"
```

The first column tests for the `infoschema_environ` module, which InfoSchema registers during [activation][info-activate]. The second tests for the zero-argument function `infoschema_sqlite_path()`, which InfoSchema [registers during initialization][info-init] when compiled in, even if automatic activation is disabled.

| Result | Interpretation |
| --- | --- |
| `1\|1` | Expected with the full MSVC launcher and successful activation. Both interfaces are present. |
| `0\|0` | Expected when the InfoSchema hook omits `SQLITE_ENABLE_ENVIRON`. This is also the result if InfoSchema itself is absent. |
| `0\|1` | The path function is present. Check whether automatic activation was suppressed, for example by `SQLITE_OMIT_INFOSCHEMA_AUTOACTIVATE=1` in the client's environment. |
| `1\|0` | Unexpected with these hooks. Check the loaded DLL and the registration of both interfaces. |

If InfoSchema is required, run the [missing-view checks](#diagnosing-a-missing-autoexts-view) through `check-modules.exe` to confirm that the DLL registers `isa`. Use the client to query a known view such as `information_schema.functions` on the connection where InfoSchema is active.

To diagnose `0|1`, use the startup settings that produced it. Once you have confirmed that `isa` exists, activate InfoSchema and repeat the probe **in one invocation**.

```cmd
out\bin\check-modules.exe "SELECT isa(); SELECT EXISTS(SELECT 1 FROM pragma_module_list WHERE name='infoschema_environ'), EXISTS(SELECT 1 FROM pragma_function_list WHERE name='infoschema_sqlite_path' AND narg=0);"
```

On success, `SELECT isa()` prints `NULL`. With both interfaces compiled in, the next row should be `1|1`. If the result remains mixed, check the DLL and its build options.

Skip the following SQL if the function lookup returned zero. Calling an absent function fails at statement preparation. With both interfaces present, the client should print `1` and the path of the binary containing SQLite. If automatic activation is disabled, put `SELECT isa();` before the query in the same argument.

```sql
SELECT EXISTS (
    SELECT 1 FROM pragma_module_list WHERE name = 'infoschema_environ'
) AS has_environ,
infoschema_sqlite_path() AS sqlite_path;
```

The default shell embeds SQLite and registers some stock modules itself. Its path normally identifies `sqlite3.exe`. The DLL client should identify the packaged `sqlite3.dll`. The [path function][path-lookup] reports the loader's spelling, which can be relative. If image metadata is unavailable, the registered function can return SQL `NULL`.

### Using a registered virtual table in a view

`PRAGMA trusted_schema;` reports the effective setting on the connection that will run the query. SQLite's library default is `ON`. The compiler option `-DSQLITE_TRUSTED_SCHEMA=1` makes that default explicit. The upstream shell turns it `OFF` when opening a connection in normal mode, so a fresh shell and an application linked to the same build can report different values. An application can change its own setting with the pragma or `SQLITE_DBCONFIG_TRUSTED_SCHEMA`. [Compile-time option][trusted-build] · [PRAGMA trusted_schema][trusted-pragma] · [Shell connection setup][shell-open]

InfoSchema marks its helper modules with `SQLITE_VTAB_INNOCUOUS`. With `PRAGMA trusted_schema=OFF`, the public view `information_schema.functions` can still read its `infoschema_functions` helper, so the [`abs` query in the full build](#full-windows-build) still returns `abs|1`. InfoSchema also marks `infoschema_environ` as innocuous when that module is enabled, so stored views and triggers can read process variables. Use the module lookup above to check whether that access is available. [InfoSchema implementation][infoschema-src]

The `autoexts` view reads a constant JSON5 array through SQLite's `json_each()`, which is usable with schema trust off. There is no `infoschema_autoexts` module. Check the view in `information_schema.sqlite_schema` or query it directly.

### Checking stock modules in a library connection

For a full build, use the [packaged library client](#building-a-client-for-the-packaged-libraries) to look up CSV and Series.

```cmd
out\bin\check-modules.exe "SELECT name FROM pragma_module_list WHERE name IN ('csv','generate_series') ORDER BY name;"
```

Expect `csv` and `generate_series`. Their build inventory names are `csv` and `series`.

To exercise the CSV and Series modules in the dispatcher example, run the following statements on the same connection. With `client.c`, keep both statements together. CSV supplies the columns `c0` and `c1`. Series supplies the two values used in the join.

```sql
CREATE VIRTUAL TABLE temp.sample USING csv(data='alpha,42');
SELECT c0, c1, value
FROM sample CROSS JOIN generate_series(1, 2, 1)
ORDER BY value;
```

| c0 | c1 | value |
| --- | --- | ---: |
| alpha | 42 | 1 |
| alpha | 42 | 2 |

In a Linux control build with both sources present, `SQLITE_ENABLE_CSV=0` was defined and `SQLITE_ENABLE_SERIES` was undefined. The CSV guard passed because it uses `#ifdef`. The shell still returned both rows above. A C client using the same build saw only `csv` in the module query and reported `no such table: generate_series` for the join. A successful shell query alone cannot establish where Series was registered.

### Verifying Vec1

For a full, isolated or disabled build, use `out\bin\sqlite3.exe -init NUL -list -noheader :memory:` from the matching harness directory or continue in the [full PR shell](#five-project-extensions). Repeat the SQL through a [client linked to the library you intend to ship](#building-a-client-for-the-packaged-libraries). These queries work without InfoSchema.

#### Interface lookups for every configuration

```sql
SELECT name FROM pragma_module_list WHERE name = 'vec1';
SELECT name, narg FROM pragma_function_list WHERE name = 'vec1_info' AND narg = 0;
```

With Vec1 disabled, both the `vec1` module lookup and the zero-argument `vec1_info` function lookup should return no rows. Skip the calculation and check any remaining extensions independently.

With Vec1 enabled, expect `vec1` and then `vec1_info|0` in list mode.

#### Calculation and runtime selection with Vec1 enabled

Compute the cosine distance between two orthogonal unit vectors.

```sql
SELECT vec1_info(),
       vec1_cos_distance(vec1_from_json('[1,0]'), vec1_from_json('[0,1]'));
```

Expect a version string containing `Scalar` or `AVX2` and a distance of `1.0`. A scalar-only build reports `Scalar` on every host. A dual build can also report `Scalar` on a host without usable AVX2 and FMA.

#### Windows archive and DLL symbols

Return to CMD to inspect what was compiled for this build.

```cmd
dumpbin /linkermember:2 out\lib\static\libsqlite3.lib | findstr /i Vec1Init
dumpbin /exports out\bin\sqlite3.dll | findstr /i Vec1Init
```

A dual archive contains both `sqlite3Vec1Init` and `sqlite3Vec1InitAVX2`. A scalar-only archive contains only `sqlite3Vec1Init`. The export filter admits the initializer ending in `Init` and excludes the internal bridge ending in `InitAVX2`.

With Vec1 disabled, neither symbol should appear in the archive or the DLL exports. If a filter prints nothing, run the corresponding `dumpbin` command without `findstr` and check that it read the intended file successfully. A failed inspection can also produce no matches.

#### Optional Windows tests

From the harness directory in a matching MSVC developer prompt, run `python -m pytest -q -rs tests/test_vec1.py`. The [native cases][native-tests] require `out\cache\sqlite.zip`, `cl`, `nmake`, `dumpbin` and a [temporary path without spaces][vec-test-path]. Check the skip reasons. If needed, give pytest an empty, disposable directory with `--basetemp`.

The [static and import-library clients][vec-test-clients] each open two fresh connections. Between them, the [test program][vec-test-reset] calls `sqlite3_reset_auto_extension()`. The second connection should still receive the compiled-in registrations. Inspect the final DLL exports separately.

#### Linux archive and runtime checks

Use a fresh Bash session in the directory containing `sqlite_build.sh` at the same PR revision. Clear inherited feature overrides. Give each configuration a dedicated, writable [output root][gcc-root] whose resolved path contains no spaces.

> [!WARNING]
> On systems with APT or DNF, the full build's [dependency helper][gcc-deps] can install `pkg-config` and missing ICU and zlib development packages. It uses `sudo` for non-root users and can refresh the APT package index. To prevent the build from installing packages, prepare the dependencies in advance and ensure `pkg-config` can find `icu-i18n`, `icu-uc` and `zlib`.

A failed build can leave the previous package available under the same output root. Run the whole block as a standalone Bash subshell. The `-e` option stops the subshell if the build fails. With `pipefail`, a failure in `ar` or `nm` also stops the subshell even if `grep` finds a match. The options stay local to the subshell.

```bash
(
  set -e -o pipefail
  root=./out
  OUT_DIR="$root" ./sqlite_build.sh --preset full
  "$root/bin/sqlite3" -batch -init /dev/null :memory: \
      "SELECT vec1_info(), vec1_cos_distance(vec1_from_json('[1,0]'), vec1_from_json('[0,1]'));"
  ar t "$root/lib/libsqlite3.a" | grep '^vec1-'
  nm -g --defined-only "$root/lib/libsqlite3.a" | grep sqlite3Vec1Init
)
```

For a scalar comparison, repeat the **whole block** with `root=./out-scalar` and replace the build command with `VEC1_AVX2=0 OUT_DIR="$root" ./sqlite_build.sh --preset full`. Compare the archive members with the [object table](#compilation-and-linkage) and the symbols with the [selected mode](#choosing-a-vec1-mode). A dual archive should contain both initializers. A scalar-only archive should contain only `sqlite3Vec1Init`. A successful `grep` establishes only that at least one line matched.

The amalgamated modules and the separate Vec1 objects reach the same connection initializer. Verify each binary you distribute on its own fresh connection. The shell, the packaged DLL and a statically linked client can expose different registrations.

## 8. Conda and extension testing

### Use custom SQLite in a Conda environment

Conda Python's `sqlite3` normally loads the environment's SQLite shared library. On Windows, the procedure below replaces the DLL used by the selected interpreter. On Linux, the wrapper prepares its own Conda prefix. In either case, match the interpreter's architecture and expected SQLite ABI and make the runtime dependencies available to the loader.

#### Windows DLL replacement

Use the target interpreter in a dedicated environment. Other processes that load the full launcher's DLL also gain the optional [InfoSchema environment access](#before-running-the-driver). [Windows replacement procedure][conda-msvc]

To omit environment access and SQLite binary path reporting, start in a clean build base, select the desired switches, run `set "SQLITE_ENABLE_ENVIRON=0"` and then run `sqlite_msbuild.bat` directly. The full launcher overrides an inherited zero. The direct driver can inherit a previous launcher's settings in the same prompt.

Before installing the DLL, compare the result of the [packaged DLL check](#checking-environment-access-and-binary-path-reporting) with the configuration you selected. If you chose to omit environment access and binary path reporting, require `0|0`. With the full launcher and successful InfoSchema activation, expect `1|1`.

A DLL without InfoSchema also returns `0|0`. If you need InfoSchema, confirm that `isa` is registered and that you can query a metadata view after activation.

1. From the directory containing `sqlite_msbuild.bat`, run `python tool\sqlite3_dll_path.py`. Continue only if it reports `%CONDA_PREFIX%\Library\bin\sqlite3.dll`. An interpreter with SQLite embedded cannot be switched by replacing this file.
2. Run `dumpbin /dependents out\bin\sqlite3.dll`. For an ICU-enabled build, check the named ICU DLLs and matching data DLL in `%CONDA_PREFIX%\Library\bin`. Updating Conda can change the available version without refreshing the staged ICU copy. The [preflight architecture check][icu-machine] alone cannot establish that the required runtime version is present.
3. Close processes using the DLL. Rename the original to an unused backup name before copying `out\bin\sqlite3.dll` into its place. Renaming protects any hard link to Conda's package cache from an in-place overwrite.
4. In a fresh process using `%CONDA_PREFIX%\python.exe`, repeat the loaded-path check and run a [build-specific query](#checking-the-python-connection). If copying or importing fails, close affected processes, move any failed replacement aside and rename the backup to `sqlite3.dll`. Recheck the loaded path after restoration.

#### Linux wrapper

Before running the [Conda wrapper][conda-wrapper], review the [Linux output root and package installation warning](#linux-archive-and-runtime-checks). Save any managed build outputs you need. The wrapper uses Conda Bootstrap to create or reuse `$OUT_DIR/conda` (`out/conda` by default), independently of the active prefix. The calling shell supplies the native toolchain and dependency search paths.

From the directory containing `sqlite_build_conda.sh`, run `./sqlite_build_conda.sh --preset full`. After preparing the prefix, the wrapper removes the `bin` publication link and `build` directory under the selected output root, keeps the sources and download cache, and rebuilds the requested preset.

Once the native package is published, the wrapper [replaces the real file][conda-install] behind `lib/libsqlite3.so.0` by rename, preserving symlinks and package-cache hard links. It checks which library the prefix's Python actually mapped and compares its bytes with the build. If that verification fails, the wrapper restores the previous Conda library. The new native package remains published. [GCC setup and verification][conda-gcc]

After the wrapper succeeds, use `./out/conda/bin/python` with the default output root. If you set `OUT_DIR`, use the Python in that root's `conda/bin` directory. Test that interpreter with the verified `lib/libsqlite3.so.0` in its own prefix.

For a scalar-only build, run `VEC1_AVX2=0 OUT_DIR=./out-scalar ./sqlite_build_conda.sh --preset full`. If the wrapper succeeds, use `./out-scalar/conda/bin/python`. Environment switches override the GCC preset defaults.

#### Checking the Python connection

Use the selected interpreter to run this script in a fresh process. The script checks each function's name and argument count independently, so it can report the SQLite path even without ICUex. For a custom build, replace the ICUex `str_casefold` test with a query for a feature you enabled or use the path check alone.

```python
import sqlite3
from contextlib import closing

with closing(sqlite3.connect(":memory:")) as db:
    has_casefold, has_path = db.execute(
        "SELECT EXISTS(SELECT 1 FROM pragma_function_list "
        "WHERE name='str_casefold' AND narg=1), "
        "EXISTS(SELECT 1 FROM pragma_function_list "
        "WHERE name='infoschema_sqlite_path' AND narg=0)"
    ).fetchone()
    if has_casefold:
        print(db.execute("SELECT str_casefold('ABC')").fetchone())
    if has_path:
        print(db.execute("SELECT infoschema_sqlite_path()").fetchone()[0])
    if not (has_casefold or has_path):
        print("Neither probe function is available.")
```

With either full preset, the script should print `('abc',)`. If that value is missing, check ICUex. The full MSVC launcher also enables path reporting. Compare the path returned by `infoschema_sqlite_path()` with the DLL path reported by `tool\sqlite3_dll_path.py`. If the path result is missing, check the loaded DLL and its [InfoSchema configuration](#checking-environment-access-and-binary-path-reporting). The default GCC full build prints only the ICUex result because its InfoSchema hook leaves path reporting off.

The path function identifies the host SQLite binary even when InfoSchema is loaded separately. A relative path reflects the loader's spelling. Python prints `None` if the function returns SQL `NULL` because image metadata is unavailable. [SQLite binary path][sqlite-path]

### Alphabet and CTD in the extension template

Use a separate Windows checkout of [SQLiteExtensionTemplate][template] for these examples. The [Alphabet hook][alphabet-hook] stages an extension whose initializer registers `alpha_string()` and the `letters` and `digits` virtual tables. The [CTD hook][ctd-hook] adds plain C routines for direct tests. CTD has no SQLite initializer and contributes no name to `SQLITE_AUTOEXT_LIST`.

**Before building the template DLL**, choose the source revision. The hooks reuse cached C files and headers and fetch missing files from `main`. The CFFI builder reads the API catalogues in the checkout. A stale cache or a download from a different revision can leave the DLL and wrapper with incompatible declarations.

For local edits or a pinned checkout, [populate the cache][template-cache] from that checkout. Run these commands in CMD at the template repository root. In a batch file, use `%%F` in place of `%F`.

```cmd
if not exist "out\cache\SQLiteExtensionTemplate\src" mkdir "out\cache\SQLiteExtensionTemplate\src"
for %F in (alphabet.c alphabet.h alphabet_api.h ctd.c ctd.h ctd_api.h) do copy /y "src\%F" "out\cache\SQLiteExtensionTemplate\src\"
```

Check that all six files copied successfully. Move any previous `out\build` aside so NMake regenerates the amalgamation and objects. Keep the seeded cache in place.

Build the template DLL using one of the following configurations. The template's `sqlite_msbuild_extra.bat` preset exposes both C test APIs with the stock stage disabled. The [full-suite build][template-build] also enables the stock stage. Both configurations register Alphabet for [use from Python][template-sql] and support [direct C API tests](#test-the-c-api-with-cffi-and-pytest).

With the [template DLL selected for Python][test-dll], `SELECT alpha_string('en', 0, 3)` should return `ABC`.

#### Testing a template virtual table in a view

In the SQLiteExtensionTemplate build, Alphabet marks `digits` and `letters` with `SQLITE_VTAB_INNOCUOUS`. Run its view example on a fresh in-memory connection. The query returns `F` with [schema trust off](#using-a-registered-virtual-table-in-a-view). [Alphabet view test][alphabet-view]

```sql
PRAGMA trusted_schema = OFF;
CREATE VIEW main.hex_digits AS SELECT digit FROM digits(16);
SELECT max(digit) FROM main.hex_digits;
```

#### Test the C API with CFFI and pytest

[SQLiteExtensionTemplate][template-cffi] uses `USE_TEST=1` to export selected Alphabet and CTD functions from `sqlite3.dll`. This template switch is independent of [Vec1 mode selection](#choosing-a-vec1-mode).

In CFFI's **out-of-line API mode**, the builder compiles a Python binding against the component headers and links it to the DLL via `sqlite3.lib`. In **ABI mode**, `ffi.dlopen()` opens the library at runtime without a compiler checking the supplied declarations against those headers.

Pytest fixtures supply the compiled binding's `ffi` and `lib` objects, so tests can call the exports directly. The [callback test][callback-test] passes a Python callback and user data to `lib.ctd_apply_callback()`. With inputs 2 and 3 and a weight of 10, the callback computes `2 + 3 * 10`. The test checks `status == lib.CTD_OK` and `result[0] == 32` for the output pointer. [CFFI_Pytest_C_Testing][ctd-cffi] runs this test against standalone `ctd.dll`. The template runs it against CTD inside `sqlite3.dll`, without exposing CTD through SQL.

After the [template test build][template-build], work from the **SQLiteExtensionTemplate repository root** with an active MSVC toolchain and the template's test dependencies. Use one Windows Python interpreter for both the wrapper build and pytest. Match the component headers (`alphabet.h` and `ctd.h`), their `_api.h` catalogues and the import library to the template DLL built with `USE_TEST=1`. [Select that DLL for the test interpreter][test-dll] before running pytest. The fixtures import `sqlite3` first, so a DLL beside the wrapper cannot replace an already loaded SQLite library.

```cmd
copy /y "src\*.h" "out\include\"
python alphabet\src\alphabet\build_wrapper.py
python -m pytest alphabet\tests\test_cffi_usage_patterns.py
```

Run `python -m pytest alphabet\tests` for the entire suite. Direct C calls check the exported helpers. The SQL tests separately check what SQLite registers when a connection opens.

## 9. Project family and scripts

### Project family

The project links locate the source repositories. The script table below identifies which files to inspect when a build step changes.

| Project | Source and interfaces |
| --- | --- |
| [SQLite-ICU-MinGW / Current][current] | [Windows/MSVC][msvc] and [Linux/GCC][gcc] build drivers, stock `ext/misc` selections and sibling extension hooks. |
| [SQLiteExtensionTemplate][template] | [Alphabet][alphabet-hook] supplies `alpha_string()`, `letters` and `digits`. [CTD][ctd-hook] supplies C routines. [Template tests](#alphabet-and-ctd-in-the-extension-template) cover SQL through Python's `sqlite3` and both C APIs through CFFI and pytest. |
| [ICUex][icuex] | Adds the `UTF_CI` and `UTF_CI_AI` collations, `str_casefold()` and `str_normalize()`. Uses public SQLite and ICU APIs and supports both built-in and loadable builds. |
| [InfoSchema][infoschema] | [`infoschema.c`][infoschema-src] exposes read-only `information_schema` views. `functions` lists SQL functions, `tables` includes ordinary, virtual and shadow tables in `main`, and `stats` reports database and connection measurements. [`autoexts`](#infoschema-and-the-compiled-extension-list) lists compiled extensions in dispatcher builds. [`SQLITE_ENABLE_ENVIRON`](#checking-environment-access-and-binary-path-reporting) adds `environ`, `infoschema_sqlite_path()` and the `sqlite_path` measurement in `stats`. |
| [PackedBlob][pblob] | `pblob_pack()` and `pblob_unpack()` convert between one-dimensional numeric JSON arrays and packed IEEE binary16 or binary32 BLOBs in either byte order. Uses SQLite's internal JSON routines and FP16 headers. |
| [RegexpMatches][regexpmatches] | `regexp_matches()` and `regexpi_matches()` return successive non-overlapping matches as a JSON array. The module uses SQLite's JSON internals and the regular-expression compiler in `ext/misc/regexp.c`. The latter file must precede `regexpmatches.c` in the same translation unit. |
| [Vec1][vec-upstream] | SQLite's `ext/vec1/vec1.c` supplies `vec1` and `vec1_info()`. When Vec1 is enabled, the [PR #41 hook][vec-msvc-hook] automatically sets [`VEC1_AVX2`](#choosing-a-vec1-mode) if it is undefined. |

### Scripts and build rules

| Responsibility | Files and behavior |
| --- | --- |
| MSVC build and collection | [`sqlite_msbuild.bat`][build-script] manages preparation, NMake, export generation and packaging. [The PR driver][static-driver] adds generic static inputs. |
| Published source preparation | [`patch_sqlite_misc_autoext.tcl`][patcher] adapts initializers and writes the dispatcher. [`bundle_extra_src.tcl`][bundler] expands local includes in amalgamated sources. |
| Vec1 selection and staging in PR #41 | [`sqlite_ext_vec1.bat`][vec-msvc-hook] and [`sqlite_ext_vec1.sh`][vec-gcc-hook] select objects and invoke or schedule [`patch_sqlite_vec1.tcl`][vec-adapter] before generic registration. |
| File installation in PR #41 | [`file_utils.tcl`][file-utils] supplies path checks, temporary files and rollback to the [PR patcher][pr-patcher], [PR bundler][pr-bundler] and [Vec1 adapter][vec-adapter]. |
| MSVC compilation and linkage in PR #41 | [`vec1.msc`][vec-msc] defines per-object recipes. [`static_extra.msc`][static-msc] extends the upstream targets and link inputs. |
| GCC compilation and linkage in PR #41 | [`vec1.mk`][vec-mk] defines per-object recipes. [`static_extra.mk`][static-mk] integrates the objects into the library and shell targets. |
| Windows exports | [`generate_exports.tcl`][export-tool] reads the archive symbol listing and emits a replacement DEF. |

[current]: https://github.com/pchemguy/SQLite-ICU-MinGW/tree/master/Current/
[msvc]: https://github.com/pchemguy/SQLite-ICU-MinGW/tree/master/Current/MSVC
[gcc]: https://github.com/pchemguy/SQLite-ICU-MinGW/tree/master/Current/GCC
[gcc-guide]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/GCC/README.md
[gcc-hooks]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/GCC/README.md#project-extension-hooks
[conda-gcc]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/GCC/README.md#use-the-build-from-conda-python
[template]: https://github.com/pchemguy/SQLiteExtensionTemplate
[pblob]: https://github.com/pchemguy/SQLitePackedBlob
[icuex]: https://github.com/pchemguy/SQLiteICUex
[infoschema]: https://github.com/pchemguy/SQLiteInfoSchema
[infoschema-src]: https://github.com/pchemguy/SQLiteInfoSchema/blob/5068949778710a00895d26a37dffab5625cfb9ec/src/infoschema.c
[infoschema-hook]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/ed7028f77400174c3f34d0c643c771152ac6235c/Current/MSVC/sqlite_ext_infoschema.bat
[regexpmatches]: https://github.com/pchemguy/SQLiteRegexpMatches
[makefile]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/Makefile.msc
[amalgamator]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/tool/mksqlite3c.tcl
[main-c]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/src/main.c
[regexp-integration]: https://github.com/pchemguy/SQLiteRegexpMatches#integration
[build-script]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/ed7028f77400174c3f34d0c643c771152ac6235c/Current/MSVC/sqlite_msbuild.bat
[patcher]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/ed7028f77400174c3f34d0c643c771152ac6235c/Current/MSVC/tool/patch_sqlite_misc_autoext.tcl
[pr-patcher]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/MSVC/tool/patch_sqlite_misc_autoext.tcl
[bundler]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/ed7028f77400174c3f34d0c643c771152ac6235c/Current/MSVC/tool/bundle_extra_src.tcl
[pr-bundler]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/MSVC/tool/bundle_extra_src.tcl
[export-tool]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/ed7028f77400174c3f34d0c643c771152ac6235c/Current/MSVC/tool/generate_exports.tcl
[full-launcher]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/ed7028f77400174c3f34d0c643c771152ac6235c/Current/MSVC/sqlite_msbuild_bare_icu_ext_extra.bat
[registry-example]: https://github.com/pchemguy/SQLiteInfoSchema/blob/5068949778710a00895d26a37dffab5625cfb9ec/README.md#extension-architecture
[registry]: https://github.com/pchemguy/SQLiteInfoSchema/blob/5068949778710a00895d26a37dffab5625cfb9ec/README.md#autoexts-optional
[registry-build]: https://github.com/pchemguy/SQLiteInfoSchema/blob/5068949778710a00895d26a37dffab5625cfb9ec/README.md#bundled-sqlite-core
[environment]: https://github.com/pchemguy/SQLiteInfoSchema/blob/5068949778710a00895d26a37dffab5625cfb9ec/README.md#enabling-process-environment-access
[sqlite-path]: https://github.com/pchemguy/SQLiteInfoSchema/blob/5068949778710a00895d26a37dffab5625cfb9ec/README.md#sqlite-binary-path
[hooks]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#project-extension-hooks
[alphabet-hook]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/937a9ea394422c79bbf07504d0f4d7b7ad3bd794/sqlite_ext_alphabet.bat
[alphabet-view]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/937a9ea394422c79bbf07504d0f4d7b7ad3bd794/alphabet/tests/test_virtual_tables.py
[ctd-hook]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/937a9ea394422c79bbf07504d0f4d7b7ad3bd794/sqlite_ext_ctd.bat
[template-build]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/937a9ea394422c79bbf07504d0f4d7b7ad3bd794/sqlite_msbuild.md#build-for-the-full-test-suite
[template-cache]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/937a9ea394422c79bbf07504d0f4d7b7ad3bd794/sqlite_msbuild.md#L130-L139
[build-guide]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md
[presets]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#presets
[artifacts]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#packaged-artifacts
[forum]: https://sqlite.org/forum/info/903f721f3e7c0d25
[ext-header]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/src/sqlite3ext.h
[csv-source]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/ext/misc/csv.c
[pblob-hook]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/ed7028f77400174c3f34d0c643c771152ac6235c/Current/MSVC/sqlite_ext_pblob.bat
[exports]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#exports-and-import-library
[stock]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#stock-sqlite-extensions
[registration]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#post-build-registration-checks
[trusted-build]: https://sqlite.org/compile.html#trusted_schema
[trusted-pragma]: https://sqlite.org/pragma.html#pragma_trusted_schema
[shell-open]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/src/shell.c.in#L5767-L5774
[conda-msvc]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#use-sqlite-from-python-in-a-windows-conda-environment
[conda-wrapper]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/GCC/sqlite_build_conda.sh
[conda-install]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/GCC/sqlite_build_conda.sh#L100-L149
[gcc-root]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/GCC/tool/build_root.sh#L3-L17
[gcc-deps]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/GCC/tool/dependencies.sh#L3-L51
[template-sql]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/937a9ea394422c79bbf07504d0f4d7b7ad3bd794/README.md#run-sql-tests-with-the-active-python
[template-cffi]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/937a9ea394422c79bbf07504d0f4d7b7ad3bd794/README.md#compile-the-cffi-wrapper-and-run-pytest
[ctd-cffi]: https://github.com/pchemguy/CFFI_Pytest_C_Testing/blob/d5df9f4c8519bc83d398e161dfaa746d18a483fa/README.md#practical-pytest-and-cffi-patterns
[baseline]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/ed7028f77400174c3f34d0c643c771152ac6235c/Current/MSVC/README.md#project-extension-hooks
[vec-pr]: https://github.com/pchemguy/SQLite-ICU-MinGW/pull/41
[vec-revision]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/MSVC/README.md#static-vec1-integration
[open-sequence]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/src/main.c#L3703-L3726
[open-error]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/src/main.c#L3745-L3776
[auto-api]: https://sqlite.org/c3ref/auto_extension.html
[runtime-list]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/src/loadext.c#L900-L959
[patch-patterns]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/ed7028f77400174c3f34d0c643c771152ac6235c/Current/MSVC/tool/patch_sqlite_misc_autoext.tcl#L69-L151
[series-source]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/ext/misc/series.c#L975-L990
[shell-generator]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/tool/mkshellc.tcl#L116-L138
[shell-inputs]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/src/shell.c.in#L276-L299
[shell-register]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/src/shell.c.in#L5776-L5789
[stmt-source]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/ext/misc/stmt.c#L322-L347
[amalgamator-order]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/tool/mksqlite3c.tcl#L493-L507
[gcc-verify]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/GCC/sqlite_build.sh#L450-L482
[gcc-register]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/GCC/tool/sources.sh#L44-L51
[gcc-assemble]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/GCC/sqlite_build.sh#L308-L326
[gcc-invoke]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/GCC/sqlite_build.sh#L489-L499
[file-utils]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/MSVC/tool/file_utils.tcl
[builtins]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/src/main.c#L57-L86
[inventory-src]: https://github.com/pchemguy/SQLiteInfoSchema/blob/5068949778710a00895d26a37dffab5625cfb9ec/src/infoschema.c#L538-L602
[icu-flag]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/Makefile.msc#L1179-L1187
[vec-upstream]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/ext/vec1/vec1.c
[vec-adapter]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/MSVC/tool/patch_sqlite_vec1.tcl
[vec-dispatch]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/ext/vec1/vec1.c#L13237-L13333
[vec-msvc-hook]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/MSVC/sqlite_ext_vec1.bat
[vec-gcc-hook]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/GCC/sqlite_ext_vec1.sh
[vec-msc]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/MSVC/tool/vec1.msc
[vec-mk]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/GCC/tool/vec1.mk
[static-driver]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/MSVC/sqlite_msbuild.bat#L752-L804
[msvc-diagnostics]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/MSVC/sqlite_msbuild.bat#L380-L392
[msvc-import]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/MSVC/sqlite_msbuild.bat#L790-L815
[icu-machine]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/MSVC/msbuild.bat#L410-L433
[icu-reuse]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/MSVC/sqlite_msbuild.bat#L539-L603
[static-msc]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/MSVC/tool/static_extra.msc
[static-mk]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/GCC/tool/static_extra.mk
[vec-launcher]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/MSVC/sqlite_msbuild_bare_icu_ext_extra.bat
[nmake-rule]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/Makefile.msc#L1962-L1974
[nmake-clean]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/Makefile.msc#L2960-L2974
[recovery]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#recovery-and-reproducibility
[collector]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/ed7028f77400174c3f34d0c643c771152ac6235c/Current/MSVC/sqlite_msbuild.bat#L845-L865
[link-recovery]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/ed7028f77400174c3f34d0c643c771152ac6235c/Current/MSVC/msbuild.bat#L357-L398
[option-match]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/src/main.c#L5335-L5362
[startup]: https://github.com/pchemguy/SQLiteInfoSchema/blob/5068949778710a00895d26a37dffab5625cfb9ec/README.md#startup-settings
[info-activate]: https://github.com/pchemguy/SQLiteInfoSchema/blob/5068949778710a00895d26a37dffab5625cfb9ec/src/infoschema.c#L1508-L1528
[info-init]: https://github.com/pchemguy/SQLiteInfoSchema/blob/5068949778710a00895d26a37dffab5625cfb9ec/src/infoschema.c#L1705-L1719
[path-lookup]: https://github.com/pchemguy/SQLiteInfoSchema/blob/5068949778710a00895d26a37dffab5625cfb9ec/src/infoschema.c#L1233-L1283
[c-client]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/GCC/tests/client.c
[static-link]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#static-library-vs-import-library
[gcc-client]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/GCC/README.md#link-a-c-client
[callback-test]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/937a9ea394422c79bbf07504d0f4d7b7ad3bd794/alphabet/tests/test_cffi_usage_patterns.py#L9-L30
[test-dll]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/937a9ea394422c79bbf07504d0f4d7b7ad3bd794/README.md#select-the-sqlite-dll-used-by-pytest
[snapshot]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/MSVC/sqlite_msbuild.bat#L408-L415
[source-revision]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/VERSION#L1
[prefixes-source]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/ext/misc/prefixes.c#L22-L27
[init-macros]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/src/sqlite3ext.h#L733-L743
[nmake-features]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/Makefile.msc#L384-L395
[vec-dynamic]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/Makefile.msc#L2485-L2513
[archive-rule]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/Makefile.msc#L1834-L1835
[link-rules]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/Makefile.msc#L1872-L1885
[shell-core]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/Makefile.msc#L710-L723
[native-tests]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/MSVC/README.md#L818-L834
[vec-test-path]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/MSVC/tests/test_vec1.py#L131-L137
[vec-test-reset]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/MSVC/tests/test_vec1.py#L155-L168
[vec-test-clients]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/MSVC/tests/test_vec1.py#L194-L199
