---
urls:
  - https://chatgpt.com/c/6a648dd8-677c-83eb-ae07-14535c01617c
  - https://chatgpt.com/c/6b06fe46-69fc-83ea-ac08-dfcb73d17b8b
---

# Registering SQLite extensions on each connection with MSVC

## 1. Purpose and build revisions

An application that opens a database with this SQLite build can immediately use the selected SQL functions, collations and virtual table modules. I use “auto-extension” here to describe that behavior. SQLite calls a generated dispatcher from its built-in initializer list on each connection. The public `sqlite3_auto_extension()` API maintains a separate list and uses a different callback signature.

The Windows/MSVC harness builds ordinary loadable extensions from `ext/misc` directly into `sqlite3.c`. Vec1 follows a second path. The compiler builds its implementation in separate objects so only one object needs AVX2 instructions. Both paths use the same dispatcher.

[Connection initialization](#2-connection-initialization-and-the-generated-dispatcher) · [CSV and Series](#3-preparing-ordinary-extensions) · [Bundling](#4-bundling-and-source-order) · [Vec1](#5-static-vec1-integration) · [Windows builds](#6-the-msvc-build-pipeline) · [Verification](#7-verifying-the-build) · [Conda and testing](#8-conda-and-extension-testing) · [Projects and scripts](#9-project-family-and-scripts)

### Revisions used in the examples

| Harness checkout | Full build | Which checks to run |
| --- | --- | --- |
| [Published harness at `ed7028f`][baseline] | 15 stock modules and four amalgamated project extensions | [Four project extensions](#build-and-verify-on-windows) |
| [PR #41][vec-pr] at [`707f48f`][vec-revision] | The same modules plus separately compiled Vec1 | The four original checks and [the five-name inventory and Vec1 tests](#verify-vec1) |

Use the indicated harness revision in a clean build base for each example. The build guides track the maintained branch. PR-specific links point to the reviewed revision. The driver downloads a [moving SQLite source snapshot][snapshot] or reuses the cached ZIP. The upstream source examples below refer to [SQLite `4f2185f`][source-revision]. Record the actual `sqlite_source_id()` when comparing builds.

The maintained MSVC batch script obtains SQLite, builds or reuses ZLIB, stages ICU from an active Conda environment, and prepares both stock and project extensions. It builds from a separate directory and collects the executable, libraries, headers and runtime DLLs. The [Windows/MSVC build guide][build-guide] covers the prerequisites and presets. The [Linux/GCC harness][gcc-guide] uses the same Tcl preparation tools. For a worked extension with SQL and C API tests, see [SQLiteExtensionTemplate][template].

These scripts are an experimental use of SQLite's build internals. Their compatibility depends on the SQLite source version being built. The note is intended both as implementation documentation and as a basis for technical review of the use of `SQLITE_EXTRA_AUTOEXT`, the source transformations, and the interaction between modules compiled into both `sqlite3.c` and `shell.c`.

### From core patches to staged sources

A few years ago, I experimented with a customized SQLite build process for integrating selected ordinary loadable extensions from `ext/misc` directly into the amalgamation and registering them as auto-extensions.

My primary target is the native Windows/MSVC build, although I have also used the same general approach with MinGW/MSYS2.

The original process required patching extension sources such as `ext/misc/csv.c`, patching `main.c`, and modifying parts of the build system, including `Makefile.msc` and `mksqlite3c.tcl`. It worked, but maintaining those changes across SQLite updates was unnecessarily cumbersome.

The current harness stages the files it changes outside the SQLite source tree. Both build paths leave SQLite's core sources, `Makefile.msc` and `mksqlite3c.tcl` unchanged.

## 2. Connection initialization and the generated dispatcher

The harness connects staged source files to each new database connection through three SQLite facilities.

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

### Two initialization paths on each connection

SQLite runs the built-in initializers first. If they all succeed, `openDatabase()` calls `sqlite3AutoLoadExtensions(db)` to run the automatic extensions registered through the public API. An error from a built-in initializer can fail the open and prevent the second phase. [Open sequence][open-sequence] · [Open error handling][open-error]

| Property | Compiled-in path used here | Public automatic-extension API |
| --- | --- | --- |
| Selection | The compiler places the dispatcher in `sqlite3BuiltinExtensions[]`. | An application or extension calls `sqlite3_auto_extension()`. |
| Effective callback | `int init(sqlite3 *db)` | `int init(sqlite3 *db, char **pzErrMsg, const sqlite3_api_routines *pApi)` |
| Error reporting | The initializer returns a SQLite status code. | The callback can also supply an allocated error message. |
| After `sqlite3_reset_auto_extension()` | The dispatcher still runs on the next connection. | The runtime list is empty until another registration. |

The public API declares its argument as a generic function pointer. SQLite invokes it with three arguments. Casting the one-argument dispatcher to that pointer type would leave the signatures incompatible. [Public API contract][auto-api] · [Runtime list and invocation][runtime-list]

For ordinary amalgamated extensions, using the built-in list reduces the required customization to preparation of the extension sources themselves. The remainder of the integration can be controlled through the build command line. The original discussion of Windows exports and `EXTRA_SRC` gives some background. [SQLite forum discussion][forum]

### Dispatcher generation

Consider a build with just CSV and Series. The [initializer patcher][patcher] generates `sqlite3ExtraAutoExtInit()` and the `SQLITE_AUTOEXT_LIST` macro in `misc_ext_init.c`. Module-specific `SQLITE_ENABLE_*` definitions control which initializers and names appear in the compiled program. The generated file has three blocks. The first declares the initializers, the second calls them and the third makes the selected names available to later C code.

For each selected module, it emits a guarded forward declaration. Here is the declaration for CSV.

```c
#ifdef SQLITE_ENABLE_CSV
int sqlite3CsvInit(sqlite3*);
#endif
```

It then emits the dispatcher referenced through `SQLITE_EXTRA_AUTOEXT`. With just CSV and Series in the registry, its body is as follows.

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

The `#ifdef` guards allow different build-time selections from the same prepared sources. Omitting `SQLITE_ENABLE_CSV` skips registration even when `csv.c` is present in the amalgamation. With both guards defined, CSV runs first. If CSV returns an error, the dispatcher skips Series and returns that error to SQLite's connection-opening code.

The third block uses the same guards as the calls. For CSV and Series, the patcher generates the following C.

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

With both guards defined, the compiler concatenates the adjacent string literals into the text `"csv","series",`. Each entry includes its own comma. The consumer supplies the array brackets, so it can append more entries first. If neither guard is defined, the concatenated string is empty.

The guards use `#ifdef`. Defining `SQLITE_ENABLE_CSV=0` still selects both the initializer and the name. Leave the macro undefined to omit both. The list records build selections even if an initializer later fails or the dispatcher stops before reaching it.

The batch settings are evaluated earlier. For example, `set "SQLITE_ENABLE_INFOSCHEMA=0"` tells the [InfoSchema hook][infoschema-hook] to skip staging and adding its compiler definition. Always check which program interprets a switch.

### How the patcher derives guard names

The generated guards follow the `SQLITE_ENABLE_<NAME>` convention. For a dynamic entry point such as `sqlite3_csv_init`, the guard is derived from `csv`. When only a core initializer is available, the patcher inserts underscores at lowercase-to-uppercase transitions in its CamelCase name. In a hypothetical file containing only `sqlite3StmtVtabInit`, this yields `SQLITE_ENABLE_STMT_VTAB`. The names come from the initializer. In the stock build, `rot13.c` uses `SQLITE_ENABLE_ROT` and `sha1.c` uses `SQLITE_ENABLE_SHA`.

SQLite's actual [`stmt.c`][stmt-source] also contains `sqlite3_stmt_init`. The patcher looks for a dynamic entry point first and would select `SQLITE_ENABLE_STMT` for that file. SQLite already [includes `stmt.c`][amalgamator-order] and uses its own guard `SQLITE_ENABLE_STMTVTAB` in [`main.c`][main-c]. Use the upstream guard for this built-in module.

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

I use two Tcl scripts for this preparation.

1. [`patch_sqlite_misc_autoext.tcl`][patcher] adapts the entry points and writes the dispatcher.
2. [`bundle_extra_src.tcl`][bundler] recursively expands literal includes of staged local headers and C sources. The compiler still needs any external headers and dependencies left in the source.

My earlier workflow patched the original files under `ext/misc` in the SQLite source checkout. The current harness first runs NMake's `.target_source` target from `out\build`. It then copies the selected modules from `out\sqlite\ext\misc` into `out\build\tsrc` and runs both helpers there with SQLite's `out\build\jimsh0.exe`. The original files in the SQLite checkout are available for comparison with each transformation below. [MSVC build script][build-script]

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

Some modules may be incorporated into both the SQLite amalgamation and the shell build.

If the same patched file is compiled both inside `sqlite3.c` and separately without `SQLITE_CORE`, both copies would otherwise define the same external initializer. The script inserts a conditional alias immediately before the initializer.

```c
#ifndef SQLITE_CORE
# define sqlite3CsvInit sqlite3CsvInit_Standalone
#endif
```

The initializer keeps its normal name when compiled as part of the SQLite core. A separately compiled copy receives a distinct symbol name.

The SQLite core defines `SQLITE_CORE`. Compiling a source into the shell generally leaves that macro undefined.

The current harness patches only the copies in `tsrc`. [SQLite's shell generator][shell-generator] reads the originals from `ext/misc`. The [shell source][shell-inputs] supplies its own definitions of `SQLITE_EXTENSION_INIT1` and `SQLITE_EXTENSION_INIT2`. The stock shell therefore never sees the alias in the staged copy.

Series illustrates the overlap. The core dispatcher calls `sqlite3SeriesInit(db)`. The [shell later calls][shell-register] its own `sqlite3_series_init(db, 0, 0)`. The two C symbols are distinct, yet either path can make `generate_series` available. CSV illustrates the transformation above and is absent from the stock shell's own list. The [library check](#check-stock-modules-in-a-library-connection) distinguishes these cases.

### Repeating the patch

The patching operation is intended to be idempotent. On a second pass, the patcher recognizes the converted initializer, conditional header block and collision alias. It reuses the existing wrapper.

Successive runs can process different groups of files. The patcher reads each forward declaration together with its original guard from `misc_ext_init.c`. This matters for names containing digits. For example, `sqlite3Json2TextInit` alone cannot tell the patcher whether the guard was `SQLITE_ENABLE_JSON2_TEXT` or `SQLITE_ENABLE_JSON2TEXT`.

The patcher merges entries by initializer name and regenerates all three blocks in the same sorted order. Adding Series on a second pass retains the CSV entry. Repeating either pass gives the same dispatcher contents. To remove registrations between configurations, start with a clean staging tree. [Patcher implementation][patcher]

### Patching CSV and Series in isolation

Run the patcher from `tsrc` with bare source filenames. It writes `misc_ext_init.c` there. The production directory is `out\build\tsrc`. To reproduce just the two entries above, use a separate directory with no previous dispatcher. Rerunning the pair in a populated stock directory retains the other 13 entries.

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

The bundler rewrites staged files in place. To continue the two-file exercise in the same CMD session, save any header-bearing copies needed for standalone tests now. Then run the bundler in the same `tsrc` directory as the patcher.

```cmd
pushd "%PAIR%\tsrc"
"%HARNESS%\out\build\jimsh0.exe" "%HARNESS%\tool\bundle_extra_src.tcl" csv.c series.c
popd
```

#### Complete include-graph validation

Before changing any file, the script scans the complete reachable local include graph.

* Each command-line target must be a bare `.c` or `.h` filename directly in `tsrc`. Discovered dependencies may be in subdirectories.
* Both `#include "name"` and `#include <name>` resolve relative to the root of `tsrc`, including directives inside nested headers. The bundler expands existing local files at each include site. A valid relative name absent from the staging tree passes through to the compiler. For example, `<unicode/ucol.h>` reaches the ICU include path. A nested header's quoted include may therefore resolve differently from the compiler's usual search relative to the including file.
* Absolute include paths and paths that escape the source tree through `..` or a resolved link are rejected.
* The local include graph must be acyclic. On a cycle, the diagnostic identifies the chain of files involved. Ordinary C include guards do not suppress a cycle during this scan.

The scanner recognizes literal include directives across backslash-newline splices, accounts for comments and quoted literals, and scans all conditional branches. Macro-based includes are left for the C preprocessor. A validation error stops the run before the first file is rewritten. [Bundler implementation][bundler]

#### Dependency-first expansion

The discovered graph is ordered with dependencies before their includers.

Each included file is therefore fully expanded before its contents are substituted into a parent file.

For example, suppose the staged files contain these directives.

| File | Contents | Processing order |
| --- | --- | ---: |
| `module.c` | `#include "module.h"` | 3 |
| `module.h` | `#include "helper.h"` | 2 |
| `helper.h` | Contains the leaf definitions | 1 |

When `module.h` is inserted into `module.c`, it already contains the expanded contents of `helper.h`. PackedBlob is a practical example. Its hook copies the FP16 include tree into `tsrc` so the bundler can follow includes such as `<fp16/fp16.h>`. [PackedBlob build hook][pblob-hook]

#### SQLite public headers

Two bare SQLite public-header names receive special treatment, including when those headers are present in `tsrc`.

```c
#include "sqlite3.h"
#include "sqlite3ext.h"
```

They are replaced with the comment `/* bundle_extra_src: sqlite public header already supplied */`. By the time a staged extension is appended to `sqlite3.c`, SQLite has already supplied the declarations needed in the core build.

#### Section boundaries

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

Only files whose contents change are rewritten. For each one, the script writes and closes a temporary sibling before installing it. Under Jim Tcl on Windows, it first moves the original to a backup. If installation fails, it tries to restore the original and reports the backup path if restoration also fails. Other supported environments use a forced rename of the staged file. The complete graph is validated up front, but installation proceeds one file at a time. Tracing goes to stderr by default. Set `BUNDLE_EXTRA_SRC_TRACE=0` to suppress it. The scanned and patched counts go to stdout.

In [PR #41][vec-pr], the patcher, bundler and Vec1 adapter share [`file_utils.tcl`][file-utils]. Keep it beside those scripts when copying them to another tool directory. The helper stages replacements for each file independently, including the generated dispatcher.

The scripts resolve the helper relative to their own location, independently of the working directory. The writer reserves numbered temporary siblings with exclusive creation, so it works with a bootstrap Jim that lacks `pid`. A successful install removes the backup. If restoration fails, recover the reported backup before retrying. The export generator operates on streams and needs no replacement helper.

### Combined source-preparation sequence

For ordinary amalgamated modules, I use the following sequence. The [Vec1 hook](#5-static-vec1-integration) shares the registration step but supplies its implementation at link time.

1. Run NMake's `.target_source` target from the build directory. Copy the selected `ext/misc` files into `tsrc` with SQLite's `tool/cp.tcl`. Stage any local headers and helper sources under the names used by their include directives.
2. Run `patch_sqlite_misc_autoext.tcl` on the staged extension entry points. This must happen while the original header prologues are still available to the patcher.
3. Run `bundle_extra_src.tcl` on the staged sources to inline their local dependencies.
4. If the stock stage is enabled, append its prepared sources to `EXTRA_SRC` followed by `misc_ext_init.c`. Set `SQLITE_EXTRA_AUTOEXT=sqlite3ExtraAutoExtInit` and the selected stock guards in `OPT_XTRA`.
5. Run the enabled project hooks in the same staging directory. Amalgamated hooks append their sources. Static hooks supply objects and makefile fragments. Both register their initializers with the patcher. With stock modules off, the driver prepends `misc_ext_init.c` and sets `SQLITE_EXTRA_AUTOEXT=sqlite3ExtraAutoExtInit` if either type of hook contributed build inputs.

Three kinds of order matter. `EXTRA_SRC` controls which definitions each source can see. The patcher sorts the dispatcher calls alphabetically by initializer name, independently of source order. SQLite then runs the built-in list, including this dispatcher, before the runtime list on each connection.

The following examples illustrate the consequences for compilation and linking.

- `regexpmatches.c` uses the compiler and internal types from the stock `regexp.c`, so `regexp.c` must come first. Both modules register their own SQL functions. [RegexpMatches integration][regexp-integration]
- `infoschema.c` reads `SQLITE_AUTOEXT_LIST` at compile time. For the `autoexts` view to exist, `misc_ext_init.c` must precede `infoschema.c`. The dispatcher's forward declarations let it call initializers defined later. Reversing those files can leave `isa()` and the other views working while silently omitting `autoexts`.
- `vec1.c` is compiled separately. The declaration of `sqlite3Vec1Init` lets the dispatcher call an external definition supplied at link time. The separate compiler invocation still needs the generated `sqlite3.h`.

### Adding a project extension

On Windows, `USE_EXTRAS=1` tells the driver to call each sibling `sqlite_ext_*` hook with no arguments. Each enabled amalgamation hook stages its inputs, runs the Tcl helpers and extends the caller's `EXTRA_SRC` and `OPT_XTRA`. For a project-only build (`SQLITE_EXTRA=0`), also set `SQLITE_ENABLE_REGEXPMATCHES=0` because RegexpMatches needs the stock `regexp.c`. If you turn off ICU (`USE_ICU=0`), also set `SQLITE_ENABLE_ICUEX=0`. [MSVC project hooks][hooks]

The Windows discovery pattern matches every sibling filename beginning with `sqlite_ext_`. Keep backups and documentation outside that pattern. The [configuration table](#which-files-go-where) shows the effect of enabling each group.

On Linux, the GCC driver sources sibling `sqlite_ext_*.sh` hooks in filename order after selecting the stock modules. Each hook checks its prerequisites and registers sources and SQL checks. The driver runs the patcher on the staged modules as one group and bundles the amalgamated sources. It places `misc_ext_init.c` between the stock and project sources in `EXTRA_SRC`, or first when only project sources are selected. [GCC project hooks][gcc-hooks]

### InfoSchema and the compiled extension list

InfoSchema illustrates a hook for an extension that already supplies a core initializer. The MSVC hook stages `infoschema.c` and adds `SQLITE_ENABLE_INFOSCHEMA`. It adds `-DSQLITE_ENABLE_ENVIRON` only when the `SQLITE_ENABLE_ENVIRON` setting is exactly `1`. Review the [full launcher’s access implications](#before-running-the-driver). The generated dispatcher calls `sqlite3InfoschemaInit(db)`, which registers the `isa()` activation function. With default settings, initialization also attaches a private in-memory database named `information_schema` and creates its public views. On that connection, `SELECT * FROM information_schema.functions` lists the registered SQL functions. [InfoSchema hook][infoschema-hook] · [InfoSchema implementation][infoschema-src]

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

[PR #41][vec-pr] demonstrates why it helps to separate **how SQLite calls an extension** from **how the compiler builds it**. [Vec1][vec-upstream] comes from `ext/vec1/vec1.c` in the SQLite source archive. One x86 or x64 binary can contain a baseline implementation and an AVX2 implementation. Compiling the same file twice with different options lets the rest of SQLite keep its baseline instruction set.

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

The optimized code uses fused multiply-add (FMA) instructions, so the adapter requires both AVX2 and FMA. MSVC checks CPU features and whether the operating system enables XMM/YMM register state. GCC uses its CPU feature built-ins. Keep global `CL`, `_CL_` and `CFLAGS` at the deployment baseline. Applying `/arch:AVX2`, `-mavx2`, `-mfma` or `-march=native` globally can introduce unsupported instructions before the selector runs.

The generic patcher registers `sqlite3Vec1Init` once under `SQLITE_ENABLE_VEC1`. On each connection, its return code goes back through `sqlite3ExtraAutoExtInit`. InfoSchema lists `vec1` once when enabled, regardless of which implementation runs.

### Choosing a Vec1 mode

With `USE_EXTRAS=1`, the [MSVC extension hook][vec-msvc-hook] defaults to `SQLITE_ENABLE_VEC1=1`. **If `VEC1_AVX2` is undefined, the hook automatically sets it to `1` for x86 and x64 targets and `0` otherwise.** The current MSVC preflight accepts x86 and x64. The [full launcher][vec-launcher] forces Vec1 on and preserves an explicit `VEC1_AVX2` setting. For a custom selection, run `sqlite_msbuild.bat` directly.

| Driver and hook settings | Result for each target |
| --- | --- |
| `USE_EXTRAS=0` or `SQLITE_ENABLE_VEC1=0` | No Vec1 objects or registration. The hook ignores the mode. |
| Vec1 enabled, `VEC1_AVX2=0` | One scalar object, with no reference to the AVX2 bridge. |
| Vec1 enabled, `VEC1_AVX2=1` | One baseline object and one optimized object. The selector chooses the implementation when the connection opens. |

Each build targets one architecture. For example, the dual x64 build contains two x64 implementations. The [GCC hook][vec-gcc-hook] checks the compiler target with `$CC -dumpmachine`. It defaults to dual mode for x86 and x86-64, defaults to scalar elsewhere and rejects an explicit AVX2 request on other targets.

### Compilation and linkage

The [MSVC hook][vec-msvc-hook] stages Vec1 and runs the generic patcher on it. The [GCC hook][vec-gcc-hook] registers a preparation callback and a separate source name in `separate_names`. Both harnesses skip include bundling for Vec1 and keep `vec1.c` out of `EXTRA_SRC`. The dispatcher remains in the amalgamation.

| Mode | MSVC object | GCC object | Additional definitions and flags |
| --- | --- | --- | --- |
| Dual, baseline and selector | `vec1-dispatch.lo` | `vec1-dispatch.o` | `VEC1SIMD=SCALAR` |
| Dual, optimized | `vec1-avx2.lo` | `vec1-avx2.o` | `VEC1SIMD=AVX2` and MSVC `/arch:AVX2` or GCC `-mavx2 -mfma` |
| Scalar only | `vec1-only.lo` | `vec1-only.o` | `VEC1_TEST_SCALAR` with `VEC1SIMD` undefined |

The [MSVC recipes][vec-msc] and [GCC recipes][vec-mk] define `SQLITE_CORE` to keep the standalone alias inactive and `VEC1_STATIC` to use SQLite's API directly. The GCC objects also use `-fPIC`. Each depends on the staged source and generated `sqlite3.h`.

MSVC uses SQLite's `LTCOMPILE` and `CORE_CCONV_OPTS` to inherit the compiler, CRT, debug settings and calling convention. The [MSVC hook][vec-msvc-hook] adds the selected object names to `STATIC_EXTRA` and a `/f` argument for `vec1.msc` to `STATIC_RULES`. The [driver][static-driver] consumes both lists without naming individual extensions. The [two final NMake calls](#how-nmake-links-the-static-objects) use the same inputs.

On Linux, the [GCC driver][gcc-verify] uses system Tcl when available and otherwise builds SQLite's Jim. It runs the hooks' preparation callbacks, regenerates the dispatcher for ordinary and separate sources together, checks each guard and bundles only ordinary sources. GNU Make reads the configured SQLite makefile, [`static_extra.mk`][static-mk] and [`vec1.mk`][vec-mk]. The generic fragment adds prerequisites for `libsqlite3.a`, `libsqlite3.so` and `sqlite3`. The libraries receive the objects through `LIBOBJS1`. The shell compiles `sqlite3.c` directly, so it receives the objects through a target-specific `LDFLAGS.libsqlite3` setting.

When recompiling the generated `sqlite3.c` yourself, retain the original compiler definitions, including `SQLITE_EXTRA_AUTOEXT=sqlite3ExtraAutoExtInit` and the selected initializer guards. Link the matching separate objects, C runtime and dependency libraries. With the Vec1 guard missing, a build can link successfully and omit registration. With the guard enabled and its objects missing, the linker cannot resolve the initializer.

## 6. The MSVC build pipeline

The maintained `sqlite_msbuild.bat` demonstrates the complete integration in a Windows/MSVC build. Its paths are relative to the directory containing the script. [MSVC build script][build-script] · [Build guide][build-guide]

### Before running the driver

Run Windows commands in `cmd.exe` from the directory containing `sqlite_msbuild.bat`. Each build base needs its own copy of the harness and its sibling tools. Use a separate base for each configuration or architecture. Avoid spaces in the full path because upstream NMake recipes use unquoted paths. Avoid `!` because the driver uses delayed expansion. For a full build, activate a Conda installation with ICU matching the target architecture. The full preset selects every bundled project hook. Use `sqlite_msbuild.bat` directly for a custom selection. [MSVC presets][presets]

> [!WARNING]
> Check `where link.exe` before starting the build. In a recognized Conda/MSYS layout, [linker recovery][link-recovery] can rename a conflicting `Library\usr\bin\link.exe` to `link_.exe` outside the build base. Reserve `out\bin` for generated files. The [collector][collector] attempts to delete files directly under that directory before copying new binaries. Old headers and libraries can remain under `out\include` and `out\lib`. A child CMD isolates the launcher's variable assignments. Filesystem changes persist.

> [!WARNING]
> The full MSVC launcher in [the published build][full-launcher] and [PR #41][vec-launcher] forces `SQLITE_ENABLE_ENVIRON=1`, overriding an inherited `0`. Database views and triggers can then read the host process's environment variables through `infoschema_environ`. Those variables may contain credentials. InfoSchema marks the module `SQLITE_VTAB_INNOCUOUS`, so `trusted_schema=OFF` still permits that access. The same option enables `infoschema_sqlite_path()` and binary path reporting in `stats`. To omit environment access and path reporting, set `SQLITE_ENABLE_ENVIRON=0` and run `sqlite_msbuild.bat` directly with the desired switches. [Access implications][environment]

### Which files go where

`SQLITE_EXTRA=1` selects the 15 stock `ext/misc` modules and forces ZLIB on. `USE_EXTRAS=1` runs the project hooks. Each hook can be disabled individually. Here, “project sources” means the selected amalgamated project files. The object column applies to [PR #41][vec-pr]. For Vec1, [`VEC1_AVX2`](#choosing-a-vec1-mode) selects the object set.

| MSVC configuration | `SQLITE_EXTRA` | `USE_EXTRAS` | Order in `EXTRA_SRC` | `STATIC_EXTRA` |
| --- | ---: | ---: | --- | --- |
| No extensions | 0 | 0 | Empty | Empty |
| Stock only | 1 | 0 | Stock sources, `misc_ext_init.c` | Empty |
| Project only, amalgamated | 0 | 1 | `misc_ext_init.c`, project sources | Empty |
| Combined, amalgamated | 1 | 1 | Stock sources, `misc_ext_init.c`, project sources | Empty |
| Vec1 only | 0 | 1 | `misc_ext_init.c` | Vec1 objects |
| Stock and Vec1 | 1 | 1 | Stock sources, `misc_ext_init.c` | Vec1 objects |
| Amalgamated project sources and Vec1 | 0 | 1 | `misc_ext_init.c`, project sources | Vec1 objects |
| Full PR build | 1 | 1 | Stock sources, `misc_ext_init.c`, project sources | Vec1 objects |

If all hooks are disabled individually, `USE_EXTRAS=1` contributes nothing. When stock modules are off, disable RegexpMatches because it needs the stock regex engine. If ICU is off, disable ICUex as well. In the Vec1-only case, [the driver][static-driver] sees a nonempty `STATIC_EXTRA` and supplies the dispatcher even though `EXTRA_SRC` was initially empty.

### Build stages and artifacts

1. Select the build switches and verify the MSVC toolchain and Windows SDK. The helper can activate an installed x64 toolchain. For x86, start in an initialized x86 Native Tools prompt.
2. Download or reuse the SQLite source snapshot in `out\cache` and extract it into `out\sqlite`. When ZLIB is enabled, the harness builds or reuses it under `out\sqlite\compat\zlib`. The stock stage enables ZLIB for modules such as SQLAR. SQLite links `zlib.lib` statically by default. The collector also copies `zlib1.dll` if present.
3. When ICU is enabled, stage its headers, import libraries and runtime DLLs from an active Conda installation matching the target architecture. The MSVC harness uses that installation as its ICU provider. On first use, the driver checks for `%CONDA_PREFIX%\python.exe` and `%CONDA_PREFIX%\Library\bin\icuinfo.exe`. It runs neither program. A later build revalidates the staged ICU tree and can reuse it even if the active prefix has changed.
4. Request `.target_source` using the upstream makefile, select the stock modules and their compile definitions, and run the patcher and bundler. Run the project hooks after the stock stage. Both stages use SQLite's generated Jim Tcl interpreter.
5. Build the initial `sqlite3.def` and its prerequisite static library in `out\build`. The harness passes the output of `dumpbin /linkermember:2 libsqlite3.lib` to [`generate_exports.tcl`][export-tool]. If the generated list lacks `sqlite3_open`, the build stops. Otherwise the driver replaces `sqlite3.def`, runs NMake for the requested target and regenerates the DLL import library with `lib.exe` for the target architecture. [Exports and import library][exports]
6. Collect the shell, SQLite DLL and available runtime DLLs in `out\bin`, the generated headers in `out\include`, `sqlite3.def` and the import library `sqlite3.lib` in `out\lib\import`, and the static library `libsqlite3.lib` in `out\lib\static`. Collection is best effort. A zero exit status does not guarantee that every copy succeeded. Check that the files your client uses are present and current. [Packaged artifacts][artifacts]

### How NMake links the static objects

The source-preparation target always uses SQLite's own `Makefile.msc`. The [two later NMake invocations][static-driver] take a different path only when `STATIC_EXTRA` contains objects. With no static objects, the driver continues to use the upstream makefile directly.

1. NMake reads [`static_extra.msc`][static-msc] first. The wrapper extends `TLIBS`, includes `$(TOP)\Makefile.msc` and adds prerequisites after the upstream rules. This preserves the upstream default target. NMake then processes the `/f` fragments from `STATIC_RULES`. Each fragment supplies its own compiler recipes.
2. `TLIBS` puts the objects on the [librarian][archive-rule], [DLL and shell command lines][link-rules]. The prerequisites on `libsqlite3.lib`, `$(SQLITE3DLL)` and `$(SQLITE3EXE)` tell NMake when to build them. The [normal shell build][shell-core] compiles its own copy of `sqlite3.c`. Adding the objects only to the archive would leave that link incomplete.
3. During the first call, `sqlite3.def` depends on `libsqlite3.lib`. The driver scans that archive and replaces the DEF. During the second call, the requested targets use the same wrapper and fragments. The driver then runs `lib.exe` for the target architecture to recreate `sqlite3.lib`. The integration covers the normal amalgamation, library and shell targets. Utility targets can have independent link commands.

### Rebuilding after a change

When the [`.target_source` recipe][nmake-rule] runs, it recreates `tsrc`. If the stamp is up to date, requesting the target can leave the existing tree in place. Replacing `out\cache\sqlite.zip` alone also leaves a completed extraction in place. If an old snapshot lacks `ext\vec1\vec1.c`, refresh the archive and extracted tree together. If the adapter rejects a changed source layout, compare the new initialization and CPU-detection code with [the adapter's expected fragments][vec-adapter].

The [upstream NMake rule][nmake-rule] passes `$(EXTRA_SRC)` to the generator as arguments. It omits those files from the prerequisites of `sqlite3.c`. A changed staged file can therefore leave the old amalgamation in place. When static objects are present, the PR #41 wrapper adds `tsrc\misc_ext_init.c` as a prerequisite of `sqlite3.c`. It does not list every appended file. A compiler switch change can also leave old objects in place.

Use a separate clean build base when changing the architecture, configuration, dependencies or source snapshot. To reset the same base, retain needed artifacts and move its generated `out` directory aside. `sqlite_msbuild.bat clean` forwards an NMake target and leaves caches and staged dependencies behind. Record `sqlite_source_id()`, the harness and extension revisions, dependency versions, target, toolset and effective compiler options. The SQLite source ID alone cannot identify appended sources. [Recovery and reproducibility][recovery]

### Four stock modules in the harness

This is an excerpt for use **inside the initialized batch driver** after `.target_source`. It relies on the harness paths and variables already in scope. It shows how four stock modules pass through staging and reach NMake. The production script selects all 15 stock modules, checks each helper's exit status and runs project hooks before the final build. The excerpt omits the production export replacement, import-library regeneration and artifact collection.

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

### A Vec1-only build on Windows

Use a clean [PR #41 checkout at `707f48f`][vec-revision] and a fresh x86 or x64 developer prompt in the directory containing `sqlite_msbuild.bat`. These switches disable the stock stage, ICU, ZLIB and the other project hooks. Use the driver directly because the [full launcher][vec-launcher] would override the hook selections.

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

In this configuration, `EXTRA_SRC` contains only `misc_ext_init.c`. Set `VEC1_AVX2=0` before invoking the driver in a separate clean base for a scalar-only comparison. Both modes use the same [verification queries](#verify-vec1).

## 7. Verifying the build

Use a fresh connection for each binary. The compiler settings, generated name list, linked objects and SQL interfaces answer different questions.

| Question | Check | Limitation |
| --- | --- | --- |
| Was the dispatcher configured? | `sqlite_compileoption_used` or `pragma_compile_options` | The option alone says nothing about individual guards. |
| Which names were selected? | `information_schema.autoexts` with InfoSchema active | The compiled list cannot establish that a call succeeded. |
| Does the connection expose the interface? | Module and function inventories, then functional SQL | The shell can register a stock module on its own. |
| What did the linker receive? | Archive symbols, DLL exports and separate clients | An export alone does not establish SQL registration. |
| Which implementation ran? | `vec1_info()` and a known-distance calculation | A scalar result can come from either build mode. |

### Build and verify on Windows

For the full preset, follow the [build precautions](#before-running-the-driver) and start in the directory containing `sqlite_msbuild.bat`. The first three commands clear the InfoSchema startup overrides in the current prompt so the checks use the default activation, schema name and suffix. `cmd /d /c` confines the launcher's settings to a child process. The shell runs only if the launcher succeeds.

The following example checks the four project extensions in the published harness. For the full PR #41 checkout, run the same commands and then the [five-extension and functional Vec1 checks](#verify-vec1). Compare the actual rows with the expected output. A query that returns fewer rows can still succeed.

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

For an exact check of the C identifier, compare the complete option string using binary collation. [SQLite's option comparison][option-match] ignores case and checks that the next character is outside the identifier. It accepts `sqlite3extraautoextinit` in the first query even though C distinguishes it from `sqlite3ExtraAutoExtInit`. The following query requires the literal spelling and should return `1`.

```sql
SELECT EXISTS (
    SELECT 1 FROM pragma_compile_options
    WHERE compile_options = 'EXTRA_AUTOEXT=sqlite3ExtraAutoExtInit' COLLATE BINARY
) AS dispatcher;
```

#### Diagnosing a missing `autoexts` view

If the dispatcher check returns `1` but the inventory query reports `no such table: information_schema.autoexts`, check registration and activation separately on that connection.

```sql
SELECT EXISTS (SELECT 1 FROM pragma_function_list WHERE name = 'isa') AS has_isa;
SELECT name FROM pragma_database_list ORDER BY seq;
```

- If `has_isa` is zero, check the InfoSchema hook, its guard and the SQLite binary the client is using.
- If `isa` exists but the default attachment is absent, check the [startup settings][startup]. Automatic activation may be disabled or the schema may have another name.
- If `information_schema` is attached, run `SELECT name FROM information_schema.sqlite_schema WHERE type = 'view' ORDER BY name;`. Check for a suffix before inspecting the cached InfoSchema version and the position of `misc_ext_init.c` relative to `infoschema.c`. An older build or reversed source order can leave other views working.

#### Checking the host binary and exports

To check the full launcher's optional features without displaying environment values, open `out\bin\sqlite3.exe :memory:` and run the following query. Expect `1` and the path of the binary containing SQLite.

```sql
SELECT EXISTS (
    SELECT 1 FROM pragma_module_list WHERE name = 'infoschema_environ'
) AS has_environ,
infoschema_sqlite_path() AS sqlite_path;
```

The default shell embeds SQLite and registers some stock modules itself. Its path normally identifies `sqlite3.exe`. To verify the packaged DLL, run the queries through a client that loads it.

The [export generator][export-tool] normalizes both `_sqlite3_open` and `sqlite3_open` to `sqlite3_open`. It also accepts names matching `sqlite3[0-9A-Za-z]+Init`, including `sqlite3ExtraAutoExtInit`. Use the SQL checks above to verify registration separately from DLL exports. On x86 and x64, inspect `dumpbin /exports out\bin\sqlite3.dll` for the expected names, then link and run a matching client with `out\lib\import\sqlite3.lib` and the packaged DLL. [Exports and import library][exports]

The filter also accepts C names with an alphanumeric prefix followed by an underscore and normalizes optional x86 decoration. Inspect the resulting export list before relying on a symbol in client code. For a build with `SQLITE_ENABLE_ENVIRON` omitted, test for absence with `pragma_module_list` and `pragma_function_list`. A direct call to the missing path function would fail at statement preparation.

### Check stock modules in a library connection

The [plain C client][c-client] accepts a SQL string and opens a fresh in-memory database without the shell's startup calls. For the MSVC DLL, save that source as `client.c` in the harness directory. From a matching developer prompt, compile it after the full build. Place the executable alongside the packaged DLL.

```cmd
cl /nologo /std:c11 /Iout\include client.c out\lib\import\sqlite3.lib /Feout\bin\check-modules.exe
out\bin\check-modules.exe "SELECT name FROM pragma_module_list WHERE name IN ('csv','generate_series') ORDER BY name;"
```

Expect `csv` and `generate_series`. The corresponding build inventory names are `csv` and `series`. Rebuild the client after collecting a new distribution because collection clears `out\bin`. To check static linkage, link `out\lib\static\libsqlite3.lib` and the [matching dependency libraries][static-link] instead. The [GCC guide][gcc-client] shows both forms of linkage on Linux.

For the default full build, the static client also needs `out\sqlite\compat\zlib\zlib.lib` plus `icuuc.lib` and `icuin.lib` from `out\sqlite\compat\icu\lib64` on x64 or `out\sqlite\compat\icu\lib` on x86. Keep the corresponding ICU runtime DLLs available. The default ZLIB link is static. Omit the inputs for disabled dependencies. The DLL client uses the import library at link time and the packaged DLL at runtime.

To exercise the CSV and Series modules in the dispatcher example, run the following statements on the same connection. With `client.c`, pass both statements in a single quoted argument on one line. CSV supplies the columns `c0` and `c1`. Series supplies the two values used in the join.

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

In a Linux control build with both sources present, `SQLITE_ENABLE_CSV=0` was defined and `SQLITE_ENABLE_SERIES` was undefined. The CSV guard passed because it uses `#ifdef`. The shell still returned both rows above. A C client using the same library saw only `csv` in the module query and reported `no such table: generate_series` for the join. A successful shell query alone cannot establish where Series was registered.

### Verify Vec1

For the [full preset in PR #41][vec-launcher], verify **all five** project hooks on a fresh connection with default InfoSchema activation. The four-name query above would also pass if Vec1 were missing.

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

For either the full or the Vec1-only build, check the registered interfaces and compute the cosine distance between two orthogonal unit vectors. These checks work without InfoSchema.

```sql
SELECT name FROM pragma_module_list WHERE name = 'vec1';
SELECT name, narg FROM pragma_function_list WHERE name = 'vec1_info' AND narg = 0;
SELECT vec1_info(),
       vec1_cos_distance(vec1_from_json('[1,0]'), vec1_from_json('[0,1]'));
```

Expect `vec1`, then `vec1_info|0` in list mode, then a version string containing `Scalar` or `AVX2` and a distance of `1.0`. Repeat the SQL through the client linked to the library you intend to ship. To check what was compiled on Windows, inspect the archive and DLL separately.

```cmd
dumpbin /linkermember:2 out\lib\static\libsqlite3.lib | findstr /i Vec1Init
dumpbin /exports out\bin\sqlite3.dll | findstr /i Vec1Init
```

A dual archive contains both `sqlite3Vec1Init` and `sqlite3Vec1InitAVX2`. A scalar-only archive contains only `sqlite3Vec1Init`. The export filter admits the initializer ending in `Init` and excludes the internal bridge ending in `InitAVX2`. A dual binary may report `Scalar` on a host without usable AVX2 and FMA.

For a scalar-only build, expect `Scalar` on every host. With Vec1 disabled, both inventory queries should return no rows. Skip the call to `vec1_info()` in that case. For automated Windows coverage, [the harness tests][native-tests] include separate static and import-library clients. In a matching developer prompt, run `python -m pytest -q -rs tests/test_vec1.py` with the cached SQLite ZIP available. Check for skipped native cases and inspect the final DLL exports separately.

#### Linux archive and runtime checks

Use a fresh Bash session in the directory containing `sqlite_build.sh` at the same PR revision. Clear inherited feature overrides and keep the build and subsequent checks pointed at the same output root.

```bash
root=./out
OUT_DIR="$root" ./sqlite_build.sh --preset full
"$root/bin/sqlite3" -batch -init /dev/null :memory: \
    "SELECT vec1_info(), vec1_cos_distance(vec1_from_json('[1,0]'), vec1_from_json('[0,1]'));"
ar t "$root/lib/libsqlite3.a" | grep '^vec1-'
nm -g --defined-only "$root/lib/libsqlite3.a" | grep sqlite3Vec1Init
```

For a scalar comparison, use `root=./out-scalar` and `VEC1_AVX2=0 OUT_DIR="$root" ./sqlite_build.sh --preset full`, then repeat the last three commands. Compare the archive members and symbols with the [selected mode](#choosing-a-vec1-mode).

### Using a registered virtual table in a view

`PRAGMA trusted_schema;` reports the effective setting on the connection that will run the query. SQLite's library default is `ON`. The compiler option `-DSQLITE_TRUSTED_SCHEMA=1` makes that default explicit. The upstream shell turns it `OFF` when opening a connection in normal mode, so a fresh shell and an application linked to the same build can report different values. An application can change its own setting with the pragma or `SQLITE_DBCONFIG_TRUSTED_SCHEMA`. [Compile-time option][trusted-build] · [PRAGMA trusted_schema][trusted-pragma] · [Shell connection setup][shell-open]

InfoSchema marks its helper modules with `SQLITE_VTAB_INNOCUOUS`. With `PRAGMA trusted_schema=OFF`, the public view `information_schema.functions` can still read its `infoschema_functions` helper, so the `abs` query above still returns `abs|1`. [InfoSchema implementation][infoschema-src]

The `autoexts` view reads a constant JSON5 array through SQLite's `json_each()`, which is usable with schema trust off. There is no `infoschema_autoexts` module. Check the view in `information_schema.sqlite_schema` or query it directly.

## 8. Conda and extension testing

### Use custom SQLite in a Conda environment

Conda Python's `sqlite3` normally loads the environment's SQLite shared library. To use the custom build with the existing interpreter, match its architecture and expected SQLite ABI and make its runtime dependencies available to the loader.

#### Windows DLL replacement

Use the target interpreter in a dedicated environment. Other processes that load the full launcher's DLL also gain the optional [InfoSchema environment access](#before-running-the-driver). To omit that feature, build with the direct driver before replacing the DLL. [Windows replacement procedure][conda-msvc]

1. From the directory containing `sqlite_msbuild.bat`, run `python tool\sqlite3_dll_path.py`. Continue only if it reports `%CONDA_PREFIX%\Library\bin\sqlite3.dll`. An interpreter with SQLite embedded cannot be switched by replacing this file.
2. Run `dumpbin /dependents out\bin\sqlite3.dll`. For an ICU-enabled build, check the named ICU DLLs and matching data DLL in `%CONDA_PREFIX%\Library\bin`. Updating Conda can change the available version without refreshing the staged ICU copy.
3. Close processes using the DLL. Rename the original to an unused backup name before copying `out\bin\sqlite3.dll` into its place. Renaming protects any hard link to Conda's package cache from an in-place overwrite.
4. In a fresh process, repeat the loaded-path check and run a [build-specific query](#checking-the-python-connection). If copying or importing fails, close affected processes, move any failed replacement aside and rename the backup to `sqlite3.dll`. Recheck the loaded path after restoration.

#### Linux wrapper

From the directory containing `sqlite_build_conda.sh`, run `./sqlite_build_conda.sh --preset full`. The wrapper rebuilds the requested preset in its selected output root and installs the library into its own prefix (`out/conda` by default). It replaces the real file behind `lib/libsqlite3.so.0` by rename, preserving symlinks and package-cache hard links. It checks the actual library mapped by the prefix's Python and compares its bytes with the build. If verification fails, it restores the previous target. [Conda wrapper][conda-wrapper] · [GCC setup and verification][conda-gcc]

Use `./out/conda/bin/python` with the default root. If you set `OUT_DIR`, use the Python in that same root's `conda/bin` directory. For example, with `root=./out-scalar`, run `VEC1_AVX2=0 OUT_DIR="$root" ./sqlite_build_conda.sh --preset full` and use `"$root/conda/bin/python"`. Environment switches override the GCC preset defaults.

#### Checking the Python connection

In a fresh Python process, open `db = sqlite3.connect(":memory:")` and query a feature specific to your build. For the full harness, `db.execute("SELECT str_casefold('ABC')").fetchone()` should return `('abc',)`. For the [Alphabet template][template-sql], `SELECT alpha_string('en', 0, 3)` should return `ABC`.

For a build made with the full MSVC launcher, you can also ask SQLite which binary serves the Python connection.

```python
import sqlite3
from contextlib import closing

with closing(sqlite3.connect(":memory:")) as db:
    print(db.execute("SELECT infoschema_sqlite_path()").fetchone()[0])
```

Compare the result with the DLL path reported by `tool\sqlite3_dll_path.py`. The function identifies the host SQLite binary even when InfoSchema is loaded separately. The GCC InfoSchema hook leaves this feature off by default. [SQLite binary path][sqlite-path]

### Alphabet and CTD in the extension template

SQLiteExtensionTemplate's Alphabet hook stages an extension whose initializer registers `alpha_string()` and the `letters` and `digits` virtual tables. Its CTD hook adds plain C routines for direct tests. CTD has no SQLite initializer and contributes no name to `SQLITE_AUTOEXT_LIST`.

The template's single `sqlite_msbuild_extra.bat` preset exposes both C test APIs with the stock stage disabled. Its full-suite build also enables the stock stage. Both configurations register Alphabet for [use from Python](#use-custom-sqlite-in-a-conda-environment) and support [direct C API tests](#test-the-c-api-with-cffi-and-pytest). [Alphabet hook][alphabet-hook] · [CTD hook][ctd-hook] · [Full-suite build instructions][template-build]

### Testing a template virtual table in a view

In the SQLiteExtensionTemplate build, Alphabet marks `digits` and `letters` with `SQLITE_VTAB_INNOCUOUS`. Run its view example on a fresh in-memory connection. The query returns `F` with trust off. [Alphabet view test][alphabet-view]

```sql
PRAGMA trusted_schema = OFF;
CREATE VIEW main.hex_digits AS SELECT digit FROM digits(16);
SELECT max(digit) FROM main.hex_digits;
```

### Test the C API with CFFI and pytest

[SQLiteExtensionTemplate][template-cffi] uses `USE_TEST=1` to export selected Alphabet and CTD functions from `sqlite3.dll`. In CFFI's **out-of-line API mode**, the builder compiles a Python binding against the component headers and links it to the DLL via `sqlite3.lib`. In **ABI mode**, `ffi.dlopen()` opens the library at runtime without a compiler checking the supplied declarations against those headers.

Pytest fixtures supply the compiled binding's `ffi` and `lib` objects, so tests can call the exports directly. The [callback test][callback-test] passes a Python callback and user data to `lib.ctd_apply_callback()`. With inputs 2 and 3 and a weight of 10, the callback computes `2 + 3 * 10`. The test checks `status == lib.CTD_OK` and `result[0] == 32` for the output pointer. [CFFI_Pytest_C_Testing][ctd-cffi] runs this test against standalone `ctd.dll`. The template runs it against CTD inside `sqlite3.dll`, without exposing CTD through SQL.

After the [template test build][template-build], run these commands from the **SQLiteExtensionTemplate repository root** with the same Python, an active MSVC toolchain and the template's test dependencies. Match the headers to the revision used to build the DLL. [Select the test DLL for Python][test-dll] before running pytest. The fixtures import `sqlite3` first, so a DLL beside the wrapper cannot replace an already loaded SQLite library.

Use the template's own checkout and settings for these commands. The wrapper builder needs the component headers (`alphabet.h` and `ctd.h`) and their `_api.h` catalogues. `USE_TEST` controls the template's C test exports. Vec1 registration uses the [harness hook](#choosing-a-vec1-mode) independently.

```cmd
copy /y "src\*.h" "out\include\"
python alphabet\src\alphabet\build_wrapper.py
python -m pytest alphabet\tests\test_cffi_usage_patterns.py
```

Run `python -m pytest alphabet\tests` for the entire suite. Direct C calls check the exported helpers. The SQL tests separately check what SQLite registers when a connection opens.

## 9. Project family and scripts

### Project family

| Project | What it provides |
| --- | --- |
| [SQLite-ICU-MinGW / Current][current] | The [Windows/MSVC][msvc] and [Linux/GCC][gcc] harnesses build SQLite with stock `ext/misc` modules and discover project extensions through sibling hooks. |
| [SQLiteExtensionTemplate][template] | A worked extension and test project. Alphabet registers `alpha_string()` and the `letters` and `digits` virtual tables. Its pytest suites exercise SQL through Python's `sqlite3` and call Alphabet and CTD C routines through CFFI. |
| [ICUex][icuex] | Adds the `UTF_CI` and `UTF_CI_AI` collations, `str_casefold()` and `str_normalize()`. Uses public SQLite and ICU APIs and supports both built-in and loadable builds. |
| [InfoSchema][infoschema] | Exposes connection and database metadata through read-only views in `information_schema`. `functions` lists SQL functions, `tables` includes ordinary, virtual and shadow tables in `main`, and `stats` reports database and connection measurements. `autoexts` lists compiled extensions in dispatcher builds. Optional environment access adds `environ`, `infoschema_sqlite_path()` and the `sqlite_path` measurement in `stats`. |
| [PackedBlob][pblob] | `pblob_pack()` and `pblob_unpack()` convert between one-dimensional numeric JSON arrays and packed IEEE binary16 or binary32 BLOBs in either byte order. Uses SQLite's internal JSON routines and FP16 headers. |
| [RegexpMatches][regexpmatches] | `regexp_matches()` and `regexpi_matches()` return successive non-overlapping matches as a JSON array. The module uses SQLite's JSON internals and the stock `ext/misc/regexp.c` compiler in the same translation unit. |
| [Vec1][vec-upstream] | SQLite supplies `ext/vec1/vec1.c`. The [PR #41 hook][vec-msvc-hook] registers it through the same dispatcher. If [`VEC1_AVX2`](#choosing-a-vec1-mode) is undefined, the hook automatically selects dual scalar/AVX2 objects for x86 and x64 and scalar alone otherwise. |

### Scripts and build rules

| Responsibility | Files and behavior |
| --- | --- |
| MSVC build and collection | [`sqlite_msbuild.bat`][build-script] manages preparation, NMake, export generation and packaging. [The PR driver][static-driver] adds generic static inputs. |
| Ordinary source preparation | [`patch_sqlite_misc_autoext.tcl`][patcher] adapts initializers and writes the dispatcher. [`bundle_extra_src.tcl`][bundler] expands local includes in amalgamated sources. |
| Vec1 selection and staging in PR #41 | [`sqlite_ext_vec1.bat`][vec-msvc-hook] and [`sqlite_ext_vec1.sh`][vec-gcc-hook] select objects and invoke or schedule [`patch_sqlite_vec1.tcl`][vec-adapter] before generic registration. |
| File installation in PR #41 | [`file_utils.tcl`][file-utils] supplies path checks, temporary files and rollback to the three Tcl preparation tools. |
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
[infoschema-src]: https://github.com/pchemguy/SQLiteInfoSchema/blob/main/src/infoschema.c
[infoschema-hook]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/sqlite_ext_infoschema.bat
[regexpmatches]: https://github.com/pchemguy/SQLiteRegexpMatches
[makefile]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/Makefile.msc
[amalgamator]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/tool/mksqlite3c.tcl
[main-c]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/src/main.c
[regexp-integration]: https://github.com/pchemguy/SQLiteRegexpMatches#integration
[build-script]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/sqlite_msbuild.bat
[patcher]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/tool/patch_sqlite_misc_autoext.tcl
[bundler]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/tool/bundle_extra_src.tcl
[export-tool]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/tool/generate_exports.tcl
[full-launcher]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/sqlite_msbuild_bare_icu_ext_extra.bat
[registry-example]: https://github.com/pchemguy/SQLiteInfoSchema/blob/main/README.md#extension-architecture
[registry]: https://github.com/pchemguy/SQLiteInfoSchema/blob/main/README.md#autoexts-optional
[registry-build]: https://github.com/pchemguy/SQLiteInfoSchema/blob/main/README.md#bundled-sqlite-core
[environment]: https://github.com/pchemguy/SQLiteInfoSchema/blob/main/README.md#enabling-process-environment-access
[sqlite-path]: https://github.com/pchemguy/SQLiteInfoSchema/blob/main/README.md#sqlite-binary-path
[hooks]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#project-extension-hooks
[alphabet-hook]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/main/sqlite_ext_alphabet.bat
[alphabet-view]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/main/alphabet/tests/test_virtual_tables.py
[ctd-hook]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/main/sqlite_ext_ctd.bat
[template-build]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/main/sqlite_msbuild.md#build-for-the-full-test-suite
[build-guide]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md
[presets]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#presets
[artifacts]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#packaged-artifacts
[forum]: https://sqlite.org/forum/info/903f721f3e7c0d25
[ext-header]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/src/sqlite3ext.h
[csv-source]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/ext/misc/csv.c
[pblob-hook]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/sqlite_ext_pblob.bat
[exports]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#exports-and-import-library
[stock]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#stock-sqlite-extensions
[registration]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#post-build-registration-checks
[trusted-build]: https://sqlite.org/compile.html#trusted_schema
[trusted-pragma]: https://sqlite.org/pragma.html#pragma_trusted_schema
[shell-open]: https://github.com/sqlite/sqlite/blob/acfc08509d16b1c8cc6923e72add62ca889cdc24/src/shell.c.in#L5575-L5582
[conda-msvc]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#use-sqlite-from-python-in-a-windows-conda-environment
[conda-wrapper]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/GCC/sqlite_build_conda.sh
[template-sql]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/main/README.md#run-sql-tests-with-the-active-python
[template-cffi]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/main/README.md#compile-the-cffi-wrapper-and-run-pytest
[ctd-cffi]: https://github.com/pchemguy/CFFI_Pytest_C_Testing/blob/main/README.md#practical-pytest-and-cffi-patterns
[baseline]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/ed7028f77400174c3f34d0c643c771152ac6235c/Current/MSVC/README.md#project-extension-hooks
[vec-pr]: https://github.com/pchemguy/SQLite-ICU-MinGW/pull/41
[vec-revision]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/MSVC/README.md#static-vec1-integration
[open-sequence]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/src/main.c#L3703-L3726
[open-error]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/src/main.c#L3745-L3776
[auto-api]: https://sqlite.org/c3ref/auto_extension.html
[runtime-list]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/src/loadext.c#L900-L960
[patch-patterns]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/ed7028f77400174c3f34d0c643c771152ac6235c/Current/MSVC/tool/patch_sqlite_misc_autoext.tcl#L69-L151
[series-source]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/ext/misc/series.c#L975-L990
[shell-generator]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/tool/mkshellc.tcl#L116-L138
[shell-inputs]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/src/shell.c.in#L276-L299
[shell-register]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/src/shell.c.in#L5776-L5789
[stmt-source]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/ext/misc/stmt.c#L322-L347
[amalgamator-order]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/tool/mksqlite3c.tcl#L493-L507
[gcc-verify]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/GCC/sqlite_build.sh#L450-L482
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
[static-msc]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/MSVC/tool/static_extra.msc
[static-mk]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/GCC/tool/static_extra.mk
[vec-launcher]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/MSVC/sqlite_msbuild_bare_icu_ext_extra.bat
[nmake-rule]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/Makefile.msc#L1962-L1974
[recovery]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#recovery-and-reproducibility
[collector]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/ed7028f77400174c3f34d0c643c771152ac6235c/Current/MSVC/sqlite_msbuild.bat#L845-L865
[link-recovery]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/ed7028f77400174c3f34d0c643c771152ac6235c/Current/MSVC/msbuild.bat#L357-L398
[option-match]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/src/main.c#L5335-L5362
[startup]: https://github.com/pchemguy/SQLiteInfoSchema/blob/main/README.md#startup-settings
[c-client]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/GCC/tests/client.c
[static-link]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#static-library-vs-import-library
[gcc-client]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/707f48f790b1f78e13e01428ab1555ff941836f5/Current/GCC/README.md#link-a-c-client
[callback-test]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/937a9ea394422c79bbf07504d0f4d7b7ad3bd794/alphabet/tests/test_cffi_usage_patterns.py#L9-L30
[test-dll]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/main/README.md#select-the-sqlite-dll-used-by-pytest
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
