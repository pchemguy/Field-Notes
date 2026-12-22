---
urls:
  - https://chatgpt.com/c/6a648dd8-677c-83eb-ae07-14535c01617c
  - https://chatgpt.com/c/6b06fe46-69fc-83ea-ac08-dfcb73d17b8b
---

# How to turn ordinary loadable SQLite extensions into auto-extensions in MSVC amalgamation builds

## 1. Purpose and build configurations

SQLite has two mechanisms for initializing extensions automatically on every new database connection. **Both invoke the initializer at runtime**, whether the extension is part of the amalgamation or is compiled separately and linked statically.

1. **The built-in list.** SQLite originally used [`sqlite3BuiltinExtensions[]`][builtins] for its own extensions. ICU and FTS5, for example, can be built as loadable modules or as part of SQLite. When built in, their initializers appear in this list.
2. **The public API.** An application or extension calls [`sqlite3_auto_extension(X)`][auto-api] to add the entry point `X` to a separate list. SQLite [invokes these callbacks][open-sequence] on each subsequent connection after the built-in initializers succeed.

**This field note and the [MSVC build harness][harness] use the built-in list.** The [proposal for a built-in auto-extension hook](https://sqlite.org/forum/info/00829394c74a670f) explains why a custom build might need an alternative to calling `sqlite3_auto_extension()` in each host application. [Stephan Beal's Fossil check-in](https://sqlite.org/src/info/423e77277a61d7fe) introduced `SQLITE_EXTRA_AUTOEXT` so the build could supply a “builtin auto-extension” without modifying SQLite's core sources.

The hook first shipped in SQLite 3.44.0. At build time, the harness sets `SQLITE_EXTRA_AUTOEXT` to `sqlite3ExtraAutoExtInit`. At runtime, SQLite passes each new connection to this generated dispatcher, which calls the selected extensions' initializers.

To turn selected loadable extensions from SQLite's [`ext/misc/`](https://github.com/sqlite/sqlite/tree/4f2185f595b57b2c003b2420b8bd225ea8905c81/ext/misc) directory into auto-extensions, the harness adapts the entry point in a staged copy of each module. It adds those copies to the amalgamation through the `EXTRA_SRC` option in SQLite's stock `Makefile.msc`. The application can use these extensions as soon as `sqlite3_open()` succeeds, without loading an extension DLL or calling `sqlite3_auto_extension()`. I use [SQLite's CSV extension][csv-source] to show how to adapt the entry point and verify automatic registration.

### Following CSV from source to a working query

For a source walkthrough, start with the entry points below. To run the examples, first complete the [full Windows build](#full-windows-build). The isolated patching exercise uses its SQLite sources and `out\build\jimsh0.exe`.

1. [Compare the entry points](#static-initializer-conversion). The loader calls `sqlite3_csv_init(db, pzErrMsg, pApi)`. The built-in path needs `sqlite3CsvInit(db)`.
2. [Patch CSV and Series in isolation](#patching-csv-and-series-in-isolation). Save the header-bearing copies before [bundling](#4-bundling-and-source-order) if you want to build the loadable forms too.
3. [Inspect the dispatcher](#dispatcher-generation). Find the declaration and call guarded by `SQLITE_ENABLE_CSV`, then see [how SQLite reaches the dispatcher](#2-connection-initialization-and-the-generated-dispatcher).
4. [Trace the stock build](#worked-excerpt-inside-the-driver--four-stock-modules) from `MISC_EXT` to `EXTRA_SRC`. The driver stages fresh copies for the build. The files under `out\pair` are for inspection.
5. [Run the CSV and Series join](#checking-stock-modules-in-a-library-connection) on a fresh library connection. Look for `alpha|42|1` and `alpha|42|2`. The shell can register Series independently.

[Vec1](#5-static-vec1-integration) · [Windows builds](#6-the-msvc-build-pipeline) · [Verification](#7-verifying-the-build) · [Conda and testing](#8-conda-and-extension-testing) · [Projects and scripts](#9-project-family-and-scripts)

### From core patches to staged sources

A few years ago, I experimented with a customized SQLite build process for integrating selected ordinary loadable extensions from `ext/misc` directly into the amalgamation and registering them as auto-extensions.

My primary target is the native Windows/MSVC build, although I have also used the same general approach with MinGW/MSYS2.

The original process required patching extension sources such as `ext/misc/csv.c`, patching `main.c`, and modifying parts of the build system, including `Makefile.msc` and `mksqlite3c.tcl`. It worked, but maintaining those changes across SQLite updates was unnecessarily cumbersome.

The MSVC harness patches staged copies in `out\build\tsrc`. In the full build, it adds the selected `ext/misc` sources to the amalgamation and compiles Vec1 separately. Both paths leave SQLite's core sources, `Makefile.msc` and `mksqlite3c.tcl` unchanged.

The SQLite forum thread on [Windows exports with `EXTRA_SRC`][forum] explains why the build also needs to control which symbols the DLL exports.

### Choosing a Windows build

The examples use the [MSVC harness at `8ef082e`][harness]. Use a separate clean checkout or copy of the harness with its own `out` tree for each configuration.

| Configuration | Where to start | What to verify |
| --- | --- | --- |
| Full build | [Full Windows build](#full-windows-build) with matching ICU | Check the [16 stock extensions](#checking-the-stock-selection), including Vec1, and the four project extensions. Exercise [CSV and Series](#checking-stock-modules-in-a-library-connection) and the [live Vec1 interfaces](#verifying-vec1). |
| Vec1 only, dual | [Direct driver](#a-vec1-only-build-on-windows) with `VEC1_AVX2=1` on x86 or x64 | Check for two Vec1 objects and [run the calculation](#calculation-and-runtime-selection-with-vec1-enabled). The host determines which implementation runs. |
| Vec1 only, scalar | [Direct driver](#a-vec1-only-build-on-windows) with `VEC1_AVX2=0` | Expect one scalar object, scalar execution and no [AVX2 bridge](#windows-archive-and-dll-symbols). |
| All harness extensions disabled | [Negative control](#all-harness-extensions-disabled) with the Vec1-only switches and `SQLITE_ENABLE_VEC1=0` | Expect [both interface lookups](#interface-lookups-for-every-configuration) to return no rows and [both symbol checks](#windows-archive-and-dll-symbols) to find no Vec1 initializer. |

These experimental scripts depend on SQLite's build internals, which can change between source versions. The upstream examples use [SQLite `4f2185f`][source-revision]. The driver downloads a [moving SQLite source snapshot][snapshot] or reuses the cached ZIP. Record the actual `sqlite_source_id()` when comparing builds. Implementation links identify the revisions examined here. The [maintained MSVC guide][build-guide] follows `master`.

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

SQLite runs the built-in initializers first. If they all succeed, `openDatabase()` calls `sqlite3AutoLoadExtensions(db)` to run the automatic extensions registered through the public API. An error in a built-in initializer can prevent the connection from opening and skip the runtime callbacks. [Open sequence][open-sequence] · [Open error handling][open-error]

| Property | Compiled-in path used here | Public automatic-extension API |
| --- | --- | --- |
| Selection | The compiler places the dispatcher in `sqlite3BuiltinExtensions[]`. | An application or extension calls `sqlite3_auto_extension()`. |
| Effective callback | `int init(sqlite3 *db)` | `int init(sqlite3 *db, char **pzErrMsg, const sqlite3_api_routines *pApi)` |
| Error reporting | The initializer returns a SQLite status code. | The callback can also supply an allocated error message. |
| After `sqlite3_reset_auto_extension()` | The dispatcher still runs on the next connection. | The runtime list is empty until another registration. |

The public API declares its argument as a generic function pointer. SQLite invokes it with three arguments. Casting the one-argument dispatcher to that pointer type would leave the signatures incompatible. [Public API contract][auto-api] · [Runtime list and invocation][runtime-list]

The [`SQLITE_EXTRA_INIT` hook][library-init] runs once per [library initialization cycle](https://sqlite.org/c3ref/initialize.html), while `SQLITE_EXTRA_AUTOEXT` runs once per new connection. As [upstream Vec1's `sqlite3_vec1_extra_init`][vec-extra-init] illustrates, a library initializer can call `sqlite3_auto_extension(X)` to add `X` to the runtime list, which `sqlite3_reset_auto_extension()` clears.

For ordinary amalgamated extensions, using the built-in list reduces the required customization to preparation of the extension sources themselves. The remainder of the integration can be controlled through the build command line.

### Dispatcher generation

For a build with just CSV and Series, the [initializer patcher][patcher] generates three blocks in `misc_ext_init.c`. Module-specific `SQLITE_ENABLE_*` definitions select the calls in `sqlite3ExtraAutoExtInit()` and the names in `SQLITE_AUTOEXT_LIST`.

**Declarations.** A comment above each guarded declaration identifies the staged source that supplied the initializer.

```c
/* Source: csv.c */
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

I use two Tcl scripts for this preparation. Keep [`file_utils.tcl`][file-utils] beside them and the [Vec1 adapter][vec-adapter]. All three scripts load this [shared helper](#file-preservation-and-replacement) relative to their own location, regardless of the working directory.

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

The patcher removes `SQLITE_EXTENSION_INIT2(pApi)` and the unused-parameter cast `(void)pzErrMsg;` when present. It preserves comments and registration calls that follow on the same line. Calls in the body, such as `sqlite3_create_module(db, "csv", ...)`, still register against the supplied connection. Here “static” describes how the module is linked. The C function itself has external linkage.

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

Rerunning the patcher on the same staged inputs before bundling regenerates `misc_ext_init.c` with identical contents. The patcher recognizes the converted initializer, conditional header block and collision alias. It reuses the existing wrapper.

Successive runs can process different groups of files. For each declaration in `misc_ext_init.c`, the patcher reads the staged source name and the original guard. Preserving the guard matters for names containing digits. For example, `sqlite3Json2TextInit` alone cannot tell the patcher whether the guard was `SQLITE_ENABLE_JSON2_TEXT` or `SQLITE_ENABLE_JSON2TEXT`.

Before writing any files, the [patcher][registry-check] checks the current group against itself and earlier registrations. A repeated source with the same initializer and guard contributes one entry. If two sources claim the same initializer or guard, the patcher stops and reports both sources, symbols and guards. It reserves `sqlite3ExtraAutoExtInit` for the dispatcher itself.

The patcher regenerates all three blocks in the same sorted order. Adding Series on a second pass retains the CSV entry. To remove registrations between configurations, start with a clean staging tree. [Patcher implementation][patcher]

### Patching CSV and Series in isolation

To reproduce just CSV and Series in the [generated dispatcher](#dispatcher-generation), run the patcher with bare filenames in a disposable `tsrc` directory. The patcher writes `misc_ext_init.c` there. If the dispatcher already lists all 15 selected `ext/misc` modules, rerunning the pair retains the other 13 entries.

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

1. Inspect the staged source for one matching core definition and, for a converted module, one non-core wrapper. Compare the registration calls and their return handling with the original. Check that the body works without the loader arguments.
2. Verify that the dispatcher calls each intended initializer exactly once. Compare the guard on the declaration, call and list entry with the compiler definition.
3. Compile the selected configuration and exercise the SQL interface through a fresh library connection. If the loadable form matters, test a copy saved before bundling too.

### Applying the CSV method to your own extension

To include an ordinary extension in `sqlite3.c`, put `sqlite_ext_<name>.bat` beside `sqlite_msbuild.bat` and enable `USE_EXTRAS=1`. Follow the [MSVC hook conventions][hook-contract] and the [InfoSchema hook][hook-example] for staging and build settings. InfoSchema already has a core initializer. For a loadable entry point, first [check whether the patcher can convert its signature](#which-entry-points-can-be-converted).

Choose a distinct initializer and guard for each extension. Two modules exporting `sqlite3_extension_init` both yield `sqlite3ExtensionInit` and `SQLITE_ENABLE_EXTENSION`, even if their filenames differ. Give the staged entry points [module-specific names](https://www.sqlite.org/loadext.html) before conversion or use a dedicated adapter such as [the one for Vec1](#from-the-upstream-entry-points-to-one-dispatcher-call).

1. Copy the source and its local dependencies into `%TSRC%`. Change to that directory and run the patcher on the entry-point file.
2. [Inspect the definition](#checks-before-adopting-a-module) in the patched file and the corresponding guard and call in `misc_ext_init.c`. Run the bundler on the source to expand local includes.
3. Append the compiler definition for the guard to `OPT_XTRA` and the prepared C file’s path to `EXTRA_SRC`. For CSV, the definition is `-DSQLITE_ENABLE_CSV`. Preserve earlier hooks' contributions and leave the updated variables in the driver's environment. The driver [places the dispatcher](#combined-source-preparation-sequence).
4. Build from a clean base. On a fresh connection, use the [plain library client](#building-a-client-for-the-packaged-libraries) to call a function or query a virtual table supplied by your extension.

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

The bundler validates the complete graph up front and rewrites only files whose contents change. The [shared file helper][file-utils] stages each replacement independently, including the dispatcher written by the patcher. It reserves a numbered temporary sibling with exclusive creation, so it works with a bootstrap Jim that lacks `pid`. The writer closes the temporary file before installing it.

Under Jim Tcl on Windows, the writer first moves the original to a backup. A successful installation removes the backup. If installation fails, the writer tries to restore the original. If restoration also fails, recover the backup at the reported path before retrying. Other supported environments use a forced rename of the staged file.

The [export generator][export-tool] reads and writes streams and needs no file replacement helper.

The bundler sends tracing to stderr by default. Set `BUNDLE_EXTRA_SRC_TRACE=0` to suppress it. Scanned and patched counts go to stdout.

### Combined source-preparation sequence

Even when both extension groups are off, a normal MSVC build requests `.target_source`. The [diagnostic targets][msvc-diagnostics] `env`, `tcl-test` and `tcl-env` exit before source preparation. Two group switches control the extension stages. See the [configuration matrix](#which-files-go-where) for the final inputs.

1. **Stock stage (`SQLITE_EXTRA=1`).** Copy the 15 selected `ext/misc` files into `tsrc` with SQLite's `tool/cp.tcl`. Stage any local headers and helper sources under the names used by their include directives. Run `patch_sqlite_misc_autoext.tcl` on the staged entry points while the original header prologues are available. Then run `bundle_extra_src.tcl` to inline local dependencies. Append the prepared stock sources followed by `misc_ext_init.c` to `EXTRA_SRC`. Set `SQLITE_EXTRA_AUTOEXT=sqlite3ExtraAutoExtInit` and the selected stock guards in `OPT_XTRA`.
2. **Extension hooks (`USE_EXTRAS=1`).** The driver calls the [sibling hooks](#how-the-msvc-driver-discovers-hooks). Each enabled hook registers its initializer with the patcher. Amalgamated hooks append prepared source paths to `EXTRA_SRC`. Static hooks such as [Vec1](#5-static-vec1-integration) contribute object names and makefile fragments. With the stock stage off, the driver prepends `misc_ext_init.c` and sets `SQLITE_EXTRA_AUTOEXT=sqlite3ExtraAutoExtInit` if either type of hook contributed build inputs.

`EXTRA_SRC` controls which definitions each source can see. The patcher sorts the [dispatcher calls](#dispatcher-generation) alphabetically by initializer name, independently of source order.

Two extensions need definitions from earlier files in the amalgamation.

- `regexpmatches.c` reuses the regular-expression compiler and internal types in the stock module `regexp.c`, so `regexp.c` must come first. Both modules register their own SQL functions. [RegexpMatches integration][regexp-integration]
- `infoschema.c` reads `SQLITE_AUTOEXT_LIST` at compile time. For the `autoexts` view to exist, `misc_ext_init.c` must precede `infoschema.c`. The dispatcher's forward declarations let it call initializers defined later. Reversing those files can leave `isa()` and the other views working while silently omitting `autoexts`.

Vec1 has a link-time dependency. Under `SQLITE_ENABLE_VEC1`, `misc_ext_init.c` declares `sqlite3Vec1Init`. The linker resolves the dispatcher's call against a separately compiled Vec1 object. Compiling `vec1.c` still requires the generated `sqlite3.h`.

### How the MSVC driver discovers hooks

With `USE_EXTRAS=1`, [the driver][static-driver] calls each sibling file matching `sqlite_ext_*` without arguments. The pattern matches any file extension, so give backups and documentation a different prefix. Each [extension hook][hooks] checks its own switch before extending the caller's build settings. The [configuration table](#which-files-go-where) shows the resulting inputs.

### InfoSchema and the compiled extension list

InfoSchema illustrates a hook for an extension that already supplies a core initializer. The MSVC hook stages `infoschema.c` and adds `SQLITE_ENABLE_INFOSCHEMA`. The generated dispatcher calls `sqlite3InfoschemaInit(db)`, which registers the `isa()` activation function. With default settings, initialization also attaches a private in-memory database named `information_schema` and creates its public views. On that connection, `SELECT * FROM information_schema.functions` lists the registered SQL functions. [InfoSchema hook][infoschema-hook] · [InfoSchema implementation][infoschema-src]

The hook adds `-DSQLITE_ENABLE_ENVIRON` only when `SQLITE_ENABLE_ENVIRON` is exactly `1`. Review [the full launcher's access implications](#before-running-the-driver) before enabling this option.

InfoSchema 0.6.0 and later expect `SQLITE_AUTOEXT_LIST` to supply comma-terminated entries for a JSON5 array. For a minimal illustration, suppose I add InfoSchema to the CSV and Series example. Of the [eight supported SQLite built-ins][registry], I enable only FTS5. The dispatcher now supplies `"csv","infoschema","series",`. In `infoschema.c`, `IS_AUTOEXT_JSON` appends `"fts5",` and encloses the result in brackets. SQLite accepts the trailing comma in this JSON5 array. With default names, the resulting view is equivalent to the following SQL.

```sql
CREATE VIEW information_schema.autoexts AS
SELECT DISTINCT value AS name
FROM json_each('["csv","infoschema","series","fts5",]')
ORDER BY name;
```

The rows are `csv`, `fts5`, `infoschema` and `series`. SQLite initializes FTS5 itself. The dispatcher makes no extra call for it. Loading another extension at runtime leaves the list unchanged. [Registry construction in InfoSchema][registry-example]

The [normal NMake configuration][nmake-features] enables several of those eight built-ins. InfoSchema applies its own compile-time checks to decide which names to add. For example, SQLite [initializes ICU][builtins] when either `SQLITE_ENABLE_ICU` or `SQLITE_ENABLE_ICU_COLLATIONS` is defined. [InfoSchema][inventory-src] adds `icu` for `SQLITE_ENABLE_ICU`. The standard MSVC build with `USE_ICU=1` [defines that macro][icu-flag] and the harness adds `SQLITE_ENABLE_ICU_COLLATIONS`. A custom build with only the latter can initialize ICU without listing `icu`.

If the generator supplies a complete array, the resulting JSON can be malformed. Check the cached `out\cache\SQLiteInfoSchema\src\infoschema.c` and regenerate `misc_ext_init.c` with the matching patcher in a clean staging tree. [Build compatibility][registry-build]

## 5. Static Vec1 integration

The MSVC harness compiles [Vec1][vec-upstream] separately from the amalgamation. Compiling `ext/vec1/vec1.c` from the SQLite source archive twice with different options puts a baseline implementation and an AVX2 implementation in one x86 or x64 binary. Only the optimized object needs AVX2 instructions. SQLite and the selector keep their baseline instruction set.

### Choosing a Vec1 mode

With `USE_EXTRAS=1`, the [MSVC extension hook][vec-msvc-hook] defaults to `SQLITE_ENABLE_VEC1=1`. **When Vec1 is enabled and `VEC1_AVX2` is undefined, the hook automatically sets it to `1` for x86 and x64 targets and `0` otherwise.** The current MSVC preflight accepts x86 and x64. The [full launcher][full-launcher] forces Vec1 on and preserves an explicit `VEC1_AVX2` setting. For a custom selection, run `sqlite_msbuild.bat` directly.

| Driver and hook settings | Result for each target |
| --- | --- |
| `USE_EXTRAS=0` | The driver skips all extension hooks. No Vec1 objects or registration. |
| `USE_EXTRAS=1` and `SQLITE_ENABLE_VEC1=0` | The Vec1 hook returns before checking `VEC1_AVX2`. No Vec1 objects or registration. |
| Vec1 enabled, `VEC1_AVX2=0` | One scalar object, with no reference to the AVX2 bridge. |
| Vec1 enabled, `VEC1_AVX2=1` | One baseline object and one optimized object. The selector chooses the implementation when the connection opens. |

Each build targets one architecture. For example, the dual x64 build contains two x64 implementations.

### From the upstream entry points to one dispatcher call

Upstream provides `sqlite3_extension_init` for dynamic loading and, under `VEC1_STATIC`, `sqlite3_vec1_extra_init(const char *z)` for registration through `sqlite3_auto_extension()`. Neither has the one-argument connection signature the harness needs. The [adapter][vec-adapter] checks the expected upstream layout, replaces that final block in a staged copy and leaves the scalar and AVX2 implementation code in place. If the expected code has changed, staging stops for review.

Order matters here. The generic patcher looks for a dynamic entry point first. Simply appending `sqlite3Vec1Init` would leave the [generic `sqlite3_extension_init` match](#applying-the-csv-method-to-your-own-extension) intact. The hook therefore gives `patch_sqlite_vec1.tcl` the upstream file and a separate `tsrc\vec1.c` destination **before** running the generic patcher. Always start from the original. Applying the adapter to an already adapted copy fails its layout check. SQLite's separate [`vec1.dll` target][vec-dynamic] builds the loadable form.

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

In a dual build, the compiled selector checks the host at runtime. The optimized code uses fused multiply-add (FMA) instructions, so the adapter requires both AVX2 and FMA. The MSVC version checks CPU features and whether the operating system enables XMM/YMM register state.

### Compilation and linkage

The [MSVC hook][vec-msvc-hook] stages Vec1 with [`patch_sqlite_vec1.tcl`][vec-adapter], then runs the generic patcher to register its initializer. It skips include bundling and keeps `vec1.c` out of `EXTRA_SRC`. The dispatcher remains in the amalgamation.

| Mode | MSVC object | Additional definitions and flags |
| --- | --- | --- |
| Dual, baseline and selector | `vec1-dispatch.lo` | `VEC1SIMD=SCALAR` |
| Dual, optimized | `vec1-avx2.lo` | `VEC1SIMD=AVX2` and `/arch:AVX2` |
| Scalar only | `vec1-only.lo` | `VEC1_TEST_SCALAR` with `VEC1SIMD` undefined |

The [MSVC recipes][vec-msc] use SQLite's `LTCOMPILE` and `CORE_CCONV_OPTS` to inherit the compiler, CRT, debug settings and calling convention. They define `SQLITE_CORE` to keep the standalone alias inactive and `VEC1_STATIC` to use SQLite's API directly. Each object depends on the staged source and generated `sqlite3.h`. Keep global `CL` and `_CL_` at the deployment baseline. Global `/arch:AVX2` can introduce unsupported instructions before the selector runs.

The hook selects one set of objects in `VEC1_OBJS` for [both the prerequisites and the link commands](#how-nmake-links-the-static-objects).

When recompiling the generated `sqlite3.c` yourself, retain the original compiler definitions, including `SQLITE_EXTRA_AUTOEXT=sqlite3ExtraAutoExtInit` and the selected initializer guards. Link the matching separate objects, C runtime and dependency libraries. With the Vec1 guard missing, a build can link successfully and omit registration. With the guard enabled and its objects missing, the linker cannot resolve the initializer.

### Optional comparison with the Linux build

The [GCC driver][gcc-guide] sources sibling `sqlite_ext_*.sh` files in filename order after selecting the `ext/misc` modules. Each [hook][gcc-hooks] checks prerequisites and registers sources and SQL checks. The [Vec1 hook][vec-gcc-hook] uses `$CC -dumpmachine` to detect the compiler target. It defaults to dual mode on x86 and x86-64 and to scalar elsewhere, rejecting explicit AVX2 requests on other targets.

The hook registers a preparation callback and puts `vec1.c` in `separate_names`. When staging sources, the driver uses system Tcl or builds SQLite's Jim. It [runs the callbacks][gcc-verify], patches both groups together, checks each guard and bundles only the amalgamated sources. It [places the dispatcher][gcc-assemble] between the `ext/misc` and project sources in `EXTRA_SRC`, or first when only hooks contribute.

The [Vec1 recipes][vec-mk] use the same definitions as MSVC for each mode and add `-fPIC`. Each object depends on the staged `vec1.c` and generated `sqlite3.h`. A dual build uses `vec1-dispatch.o` and `vec1-avx2.o`. Only the latter gets `-mavx2 -mfma`. A scalar-only build uses `vec1-only.o`. The selector uses GCC's CPU feature built-ins. Keep `-mavx2`, `-mfma` and `-march=native` out of global `CFLAGS` so the baseline remains portable.

The hook [registers `vec1.mk` and `VEC1_OBJS`][gcc-register]. [GNU Make][gcc-invoke] reads SQLite's configured `Makefile` first, followed by `vec1.mk`. The fragment adds object prerequisites to `libsqlite3.a`, `libsqlite3.so` and `sqlite3`. The libraries receive the objects through target-specific `private LIBOBJ += $(VEC1_OBJS)`. The shell compiles `sqlite3.c` directly and receives the objects through `private T.link += $(VEC1_OBJS)`. See the [Linux archive and runtime checks](#optional-linux-archive-and-runtime-checks).

## 6. The MSVC build pipeline

The [Windows/MSVC build guide][build-guide] covers prerequisites and presets for [`sqlite_msbuild.bat`][build-script]. [SQLiteExtensionTemplate][template] provides a worked extension with SQL and C API tests.

### Before running the driver

Run Windows commands in `cmd.exe` from the directory containing `sqlite_msbuild.bat`. Each build base needs its own copy of the harness and its sibling tools. Use a separate base for each configuration or architecture. Avoid spaces in the full path because upstream NMake recipes use unquoted paths. Avoid `!` because the driver uses delayed expansion. For a full build, activate a Conda installation with ICU matching the target architecture. The full preset selects every bundled extension hook. Use `sqlite_msbuild.bat` directly for a custom selection. [MSVC presets][presets]

> [!WARNING]
> Check `where link.exe` before starting the build. In a recognized Conda/MSYS layout, [linker recovery][link-recovery] can rename a conflicting `Library\usr\bin\link.exe` to `link_.exe` outside the build base. Reserve `out\bin` for generated files. The [collector][collector] attempts to delete files directly under that directory before copying new binaries. Old headers and libraries can remain under `out\include` and `out\lib`. A child CMD isolates the launcher's variable assignments. Filesystem changes persist.

> [!WARNING]
> The [full MSVC launcher][full-launcher] forces `SQLITE_ENABLE_ENVIRON=1`, overriding an inherited `0`. Database views and triggers can then read the host process's environment variables through `infoschema_environ`. Those variables may contain credentials. InfoSchema marks the module `SQLITE_VTAB_INNOCUOUS`, so `trusted_schema=OFF` still permits that access. The same option enables `infoschema_sqlite_path()` and binary path reporting in `stats`. To omit environment access and path reporting, start in a clean build base, set `SQLITE_ENABLE_ENVIRON=0` and run `sqlite_msbuild.bat` directly with the desired switches. [Access implications][environment]

Choose a [Windows build](#choosing-a-windows-build) before setting the switches. To keep the four amalgamated project extensions and exclude Vec1, use the [direct driver](#four-project-extensions-without-vec1).

### Which files go where

`SQLITE_EXTRA=1` selects 15 stock SQLite extensions from `ext/misc` and forces ZLIB on. Vec1, the 16th stock extension in the full build, comes from [`ext/vec1/vec1.c`][vec-upstream]. `USE_EXTRAS=1` runs the Vec1 hook and the four project hooks. Each hook can be disabled individually. If all hooks are disabled, `USE_EXTRAS=1` contributes nothing.

[`:BUILD_OPTIONS`][driver-options] clears `EXTRA_SRC`, `OPT_XTRA`, `STATIC_EXTRA` and `STATIC_RULES`. It preserves the caller's `TLIBS`. An enabled static hook sets `STATIC_EXTRA=1` to request the dispatcher. Leave this flag unset if no static hook contributes. The driver tests `if defined STATIC_EXTRA`, so even `0` would request the dispatcher.

With `SQLITE_EXTRA=0`, set `SQLITE_ENABLE_REGEXPMATCHES=0` because RegexpMatches needs the stock `regexp.c`. With `USE_ICU=0`, set `SQLITE_ENABLE_ICUEX=0` as well. In the table, “project sources” are the files that the enabled project hooks add to the amalgamation.

| Configuration | Group `SQLITE_EXTRA` | Group `USE_EXTRAS` | Enabled hooks | Order in `EXTRA_SRC` | `STATIC_EXTRA` |
| --- | ---: | ---: | --- | --- | --- |
| No harness extensions | 0 | 0 | None | Empty | Unset |
| `ext/misc` only | 1 | 0 | None | `ext/misc` sources, `misc_ext_init.c` | Unset |
| Project only, amalgamated | 0 | 1 | Selected project hooks excluding RegexpMatches | `misc_ext_init.c`, project sources | Unset |
| Combined, amalgamated | 1 | 1 | Project hooks only | `ext/misc` sources, `misc_ext_init.c`, project sources | Unset |
| Vec1 only | 0 | 1 | Vec1 only | `misc_ext_init.c` | `1` |
| All 16 stock extensions | 1 | 1 | Vec1 only | `ext/misc` sources, `misc_ext_init.c` | `1` |
| Amalgamated project sources and Vec1 | 0 | 1 | Vec1 and selected project hooks excluding RegexpMatches | `misc_ext_init.c`, project sources | `1` |
| Full build | 1 | 1 | All four project hooks and Vec1 | `ext/misc` sources, `misc_ext_init.c`, project sources | `1` |

When the stock stage is off, [the driver][static-driver] prepends `misc_ext_init.c` if either `EXTRA_SRC` or `STATIC_EXTRA` is defined. This is why a Vec1-only build includes exactly one extra source. The [`VEC1_AVX2` setting](#choosing-a-vec1-mode) selects the separately compiled objects.

### Build stages and artifacts

1. Select the build switches and verify the MSVC toolchain and Windows SDK. The helper can activate an installed x64 toolchain. For x86, start in an initialized x86 Native Tools prompt.
2. Download or reuse the SQLite source snapshot in `out\cache` and extract it into `out\sqlite`. When ZLIB is enabled, the harness builds or reuses it under `out\sqlite\compat\zlib`. The stock stage enables ZLIB for modules such as SQLAR. SQLite links `zlib.lib` statically by default. The collector also copies `zlib1.dll` if present.
3. When ICU is enabled, stage its headers, import libraries and runtime DLLs in `out\sqlite\compat\icu` using the active Conda installation. On first use, the driver checks for `%CONDA_PREFIX%\python.exe` and `%CONDA_PREFIX%\Library\bin\icuinfo.exe`. It runs neither program. On subsequent builds, it can [revalidate and reuse the staged tree][icu-reuse] even if the active prefix has changed. On every ICU build, [preflight][icu-machine] checks that the active prefix's versioned `icuuc` DLLs match the target architecture. The staged tree can still supply a different ICU version.
4. [Request `.target_source`][target-source] with the upstream makefile. Run the enabled [source-preparation stages](#combined-source-preparation-sequence) in order, using SQLite's generated Jim Tcl interpreter. The [four-module excerpt](#worked-excerpt-inside-the-driver--four-stock-modules) illustrates the stock stage.
5. In `out\build`, build the initial `sqlite3.def` and its prerequisite static library. Replace the export list, build the requested targets and regenerate the import library in the [production link steps](#how-nmake-links-the-static-objects).
6. Collect the shell, SQLite DLL and available runtime DLLs in `out\bin`, the generated headers in `out\include`, `sqlite3.def` and the import library `sqlite3.lib` in `out\lib\import`, and the static library `libsqlite3.lib` in `out\lib\static`. Collection is best effort. A zero exit status does not guarantee that every copy succeeded. Check that the files your client uses are present and current. [Packaged artifacts][artifacts]

#### Worked excerpt inside the driver — four stock modules

This excerpt illustrates step 4 inside the initialized batch driver, after `.target_source`. It uses the harness paths and variables already in scope. The final command shows how the four staged modules reach NMake.

The [production script][stock-stage] prepares all 15 modules in `MISC_EXT`, checks each helper's exit status and runs the extension hooks before the final build. The excerpt omits the production export replacement, import-library regeneration and artifact collection.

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

The full script also configures ordinary SQLite facilities independently of the registration mechanism, including `SESSION=1`, `RBU=1` and `API_ARMOR=1`. The build guide lists the [15 `ext/misc` modules and their compiler guards][stock].

#### How NMake links the static objects

In step 4, NMake reads only SQLite's `Makefile.msc` for `.target_source`. The driver then runs the selected preparation stages. Each enabled static hook supplies its inputs for step 5.

| Input | Action in the [Vec1 hook][vec-inputs] |
| --- | --- |
| Dispatcher | Set `STATIC_EXTRA=1` to request the [shared dispatcher](#which-files-go-where). |
| Compiler guard | Append `-DSQLITE_ENABLE_VEC1` to `OPT_XTRA` so the dispatcher calls `sqlite3Vec1Init`. |
| Object selection | Set `VEC1_OBJS` to `vec1-dispatch.lo vec1-avx2.lo` or `vec1-only.lo` according to the [selected mode](#choosing-a-vec1-mode). |
| Librarian and linker inputs | Append the selected objects with `set "TLIBS=%TLIBS% %VEC1_OBJS%"`, preserving the caller's inputs and earlier hooks' objects. |
| NMake rules | Append the fragment with `set STATIC_RULES=%STATIC_RULES% /f "%TOOLDIR%\vec1.msc"`. Each static hook contributes its own `/f` argument. |

[Both NMake calls][static-driver] in step 5 use `/f "%SQLITE_MAKEFILE%" %STATIC_RULES%`. SQLite's `Makefile.msc` comes first, so each fragment can use its target names and compiler macros. With no fragments, NMake reads only the upstream makefile.

[`vec1.msc`][vec-msc] adds `$(VEC1_OBJS)` as prerequisites of `libsqlite3.lib`, `$(SQLITE3DLL)` and `$(SQLITE3EXE)` and supplies the object compilation recipes. These prerequisites tell NMake which objects to build first. The [librarian][archive-rule] and [both link commands][link-rules] receive the objects through `TLIBS`. The [normal shell build][shell-core] compiles its own copy of `sqlite3.c`, so adding the objects only to the archive would leave the shell's dispatcher calls unresolved.

1. The first call requests `sqlite3.def`, which depends on `libsqlite3.lib`.
2. [The driver][export-step] captures the output of `dumpbin /linkermember:2 libsqlite3.lib` and passes it to [`generate_exports.tcl`][export-tool]. If the generated list lacks `sqlite3_open`, the build stops. Otherwise, the driver replaces `sqlite3.def`.
3. The second call receives the requested targets. The driver then [runs `lib.exe`][msvc-import] for the target architecture to recreate the DLL import library `sqlite3.lib`.

The integration covers the normal amalgamation, library and shell targets. Utility targets can have independent link commands. [Exports and import library][exports]

### Full Windows build

Start in the directory containing `sqlite_msbuild.bat` with a fresh x86 or x64 developer prompt and the matching Conda installation with ICU. Review the [driver precautions](#before-running-the-driver), including the full launcher's environment access.

The [full launcher][full-launcher] enables all four project extensions and sets `SQLITE_ENABLE_VEC1=1`. It preserves an explicit `VEC1_AVX2` selection. The first three commands clear the InfoSchema startup overrides in the current prompt so the checks use the default activation, schema name and suffix. `cmd /d /c` confines the launcher's settings to a child process. The shell runs only if the launcher succeeds.

```cmd
set "SQLITE_OMIT_INFOSCHEMA_AUTOACTIVATE="
set "SQLITE_INFOSCHEMA_NAME="
set "SQLITE_INFOSCHEMA_SUFFIX="
cmd /d /c sqlite_msbuild_bare_icu_ext_extra.bat && ^
out\bin\sqlite3.exe -batch -init NUL -list -noheader :memory: ^
  "SELECT sqlite_compileoption_used('EXTRA_AUTOEXT=sqlite3ExtraAutoExtInit') AS dispatcher;" ^
  "SELECT name FROM information_schema.autoexts WHERE name IN ('icuex','infoschema','pblob','regexpmatches','vec1') ORDER BY name;" ^
  "SELECT name, narg FROM information_schema.functions WHERE builtin = 1 AND name = 'abs' AND narg = 1;" ^
  "SELECT str_casefold('ABC'), length(pblob_pack('[1,2]', '<f4')), regexp_matches('[0-9]+', 'a12b3');"
```

Compare the output on this fresh connection with all eight rows below. A query can succeed even when a selected name is missing.

```text
1
icuex
infoschema
pblob
regexpmatches
vec1
abs|1
abc|12|["12","3"]
```

The first row checks the dispatcher option and value case-insensitively. The next five rows identify the extensions selected through hooks. The first four are the project extensions ICUex, InfoSchema, PackedBlob and RegexpMatches. The fifth is Vec1, a stock SQLite extension.

The remaining queries exercise the extensions on the open connection. InfoSchema reports the one-argument built-in `abs`. The final row exercises ICUex, PackedBlob and RegexpMatches. The `12` counts eight bytes for two binary32 elements and four bytes for the PackedBlob trailer. [MSVC registration checks][registration]

The shell exits after printing the results. If the inventory fails, follow the [diagnostic procedure](#checking-the-dispatcher-and-infoschema). To verify automatic registration, run the [CSV and Series join](#checking-stock-modules-in-a-library-connection) through a library client and the [live Vec1 checks](#verifying-vec1). The inventory alone cannot establish which implementation runs.

### A Vec1-only build on Windows

Review the [driver precautions](#before-running-the-driver). Use a clean build base and a fresh x86 or x64 developer prompt in the directory containing `sqlite_msbuild.bat`. These switches disable the stock stage, ICU, ZLIB and the four project hooks. Use the driver directly because the [full launcher][full-launcher] would override the hook selections.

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

#### Four project extensions without Vec1

Use a clean build base and a fresh developer prompt with matching ICU. Keep the default stock stage and all four project hooks enabled. Clear the three InfoSchema startup overrides as in the [full Windows build](#full-windows-build). Run `set "SQLITE_ENABLE_VEC1=0"` followed by `sqlite_msbuild.bat` directly. The full launcher would re-enable Vec1.

After a successful build, start `out\bin\sqlite3.exe -init NUL -list -noheader :memory:` in the same prompt. Use the same five-name filter as the full build. A fifth row for `vec1` means the build selected Vec1.

```sql
SELECT name FROM information_schema.autoexts
WHERE name IN ('icuex', 'infoschema', 'pblob', 'regexpmatches', 'vec1')
ORDER BY name;
```

Expect exactly four names.

```text
icuex
infoschema
pblob
regexpmatches
```

A filter limited to `WHERE name IN ('icuex','infoschema','pblob','regexpmatches')` checks only the amalgamated subset. It gives the same result in the full build. Confirm that [both Vec1 interface lookups](#interface-lookups-for-every-configuration) return no rows, then exit with `.quit`.

#### All harness extensions disabled

For a negative control, use a separate clean base and a fresh matching developer prompt. Follow the [Vec1-only example](#a-vec1-only-build-on-windows) with `set "SQLITE_ENABLE_VEC1=0"` in place of `set "SQLITE_ENABLE_VEC1=1"`. This configuration has no InfoSchema. Skip the inventory and check the [Vec1 interfaces](#interface-lookups-for-every-configuration) and [archive and DLL symbols](#windows-archive-and-dll-symbols) directly.

### Rebuilding after a change

When the [`.target_source` recipe][nmake-rule] runs, it recreates `tsrc`. If the stamp is up to date, requesting the target can leave the existing tree in place. Replacing `out\cache\sqlite.zip` alone also leaves a completed extraction in place. If an old snapshot lacks `ext\vec1\vec1.c`, refresh the archive and extracted tree together. If the adapter rejects a changed source layout, compare the new initialization and CPU-detection code with [the adapter's expected fragments][vec-adapter].

The [upstream NMake rule][nmake-rule] passes `$(EXTRA_SRC)` to the amalgamation generator as arguments. It omits those files from the prerequisites of `sqlite3.c`. A changed `tsrc\misc_ext_init.c` can therefore leave an old dispatcher in the amalgamation. Compiler switch changes can also leave old objects in place.

- **Only a separately compiled implementation changed.** Rerun the driver. The extension's fragment tracks its source and header prerequisites and the targets that consume its objects.
- **The dispatcher, an appended source or a bundled header changed in the same configuration.** Refresh the affected cached or extracted inputs, move `out\build` aside and rerun the driver. Edits made only in `tsrc` can be lost during staging. Check the regenerated `sqlite3.c` for the intended guard and call.
- **Hook selection, architecture, compiler settings, dependencies or the SQLite snapshot changed.** Use a separate clean build base. To reset the same base, retain needed artifacts and move its generated `out` directory aside.

With `sqlite_msbuild.bat clean`, the driver still builds and replaces `sqlite3.def` before forwarding `clean` to the last NMake invocation. SQLite's [clean rule][nmake-clean] removes the DEF file. The driver's [next `lib.exe /def` command][msvc-import] can then fail because its input is missing. The caches and staged dependencies remain, and an older package may still be present.

Record `sqlite_source_id()`, the harness and extension revisions, dependency versions, target, toolset and effective compiler options. The SQLite source ID alone cannot identify appended sources. [Recovery and reproducibility][recovery]

## 7. Verifying the build

Verify each binary you distribute on its own fresh connection. The shell, packaged DLL and statically linked client can expose different registrations. The compiler settings, generated name list, linked objects and SQL interfaces answer different questions.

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

For the full build or the [four-project-extension control](#four-project-extensions-without-vec1), run this optional query with InfoSchema active under its default name and suffix. Use the [prepared prompt](#full-windows-build) and start `out\bin\sqlite3.exe -init NUL -list -noheader :memory:` if the one-shot shell has exited.

```sql
SELECT count(*) AS selected_stock,
       count(*) FILTER (WHERE name = 'vec1') AS has_vec1
FROM information_schema.autoexts
WHERE name IN ('compress','csv','decimal','fuzzer','noop','prefixes','regexp',
               'remember','rot','series','sha','shathree','sqlar','uint','uuid','vec1');
```

Expect `16|1` in the full build and `15|0` in the control without Vec1. A result of `15|1` means Vec1 is present and one of the 15 selected `ext/misc` extensions is missing.

The [inventory][inventory-src] contains distinct names, so the scalar and AVX2 implementations of Vec1 count as one extension. The [stock sources][stock] `rot13.c` and `sha1.c` contribute `rot` and `sha`. The [CSV and Series example](#checking-stock-modules-in-a-library-connection) tests two representative interfaces on a library connection.

### Building a client for the packaged libraries

The [export generator][export-tool] accepts C names with an alphanumeric prefix followed by an underscore and names matching `sqlite3[0-9A-Za-z]+Init`, including `sqlite3ExtraAutoExtInit`. It strips optional x86 decoration, so `_sqlite3_open` and `sqlite3_open` both yield `sqlite3_open`. Export generation fails if that name is missing.

On x86 and x64, inspect `dumpbin /exports out\bin\sqlite3.dll` for the expected names. Check SQL registration separately through the matching client. [Exports and import library][exports]

The [plain C client][c-client] accepts one SQL string and opens a fresh in-memory database without the shell's startup calls. The source lives under `Current/GCC/tests` and builds with MSVC. For any packaged configuration, save the source as `client.c` in the harness directory. From a matching MSVC developer prompt, build the client alongside the DLL under test.

```cmd
cl /nologo /std:c11 /Iout\include client.c out\lib\import\sqlite3.lib /Feout\bin\check-modules.exe
```

The DLL client links against `out\lib\import\sqlite3.lib` and loads the packaged `sqlite3.dll` at runtime. Rebuild the client after collecting a new distribution because collection clears `out\bin`. Pass each SQL sequence on one line as a single double-quoted argument. Statements that need the same connection must share that argument.

To build a static client, link `out\lib\static\libsqlite3.lib` and the [matching dependency libraries][static-link]. The default full build requires `out\sqlite\compat\zlib\zlib.lib` plus `icuuc.lib` and `icuin.lib` from `out\sqlite\compat\icu\lib64` on x64 or `out\sqlite\compat\icu\lib` on x86. Keep the corresponding ICU runtime DLLs available. The default ZLIB link is static. Omit the inputs for disabled dependencies.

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

For any configuration, start `out\bin\sqlite3.exe -init NUL -list -noheader :memory:` from the matching harness directory or use the shell already open for that build. Repeat the SQL through a [client linked to the library you intend to ship](#building-a-client-for-the-packaged-libraries). These queries work without InfoSchema.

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

From the harness directory in a matching MSVC developer prompt, run `python -m pytest -q -rs tests/test_vec1.py`. The [native tests][native-tests] require `out\cache\sqlite.zip`, `cl`, `nmake`, `dumpbin` and a [temporary path without spaces][vec-test-path]. Check the skip reasons. If needed, give pytest an empty, disposable directory with `--basetemp`.

The [four configurations][vec-test-cases] cover dual Vec1 alongside a second static hook, scalar-only Vec1, disabled Vec1 and the second hook alone. In the last case, the test removes `sqlite_ext_vec1.bat` and `tool\vec1.msc` from its private harness copy. The driver can still build the second extension, whose `alpha_probe()` returns `42`. This fixture is separate from the [Alphabet template](#alphabet-and-ctd-in-the-extension-template).

The [assertions][vec-test-assertions] check inherited `TLIBS` inputs, object selection, archive symbols, initializer names in the DEF and SQL results in the shell.

The [static and import-library clients][vec-test-clients] each open two fresh connections. Between them, the [test program][vec-test-reset] calls `sqlite3_reset_auto_extension()`. The second connection should still receive the compiled-in registrations. Inspect the final DLL exports separately.

#### Optional Linux archive and runtime checks

Use a fresh Bash session in the directory containing `sqlite_build.sh`. Clear inherited feature overrides. Give each configuration a dedicated, writable [output root][gcc-root] whose resolved path contains no spaces. The [GCC guide][gcc-client] shows how to link both shared and static clients.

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

For a scalar comparison, repeat the **whole block** with `root=./out-scalar` and replace the build command with `VEC1_AVX2=0 OUT_DIR="$root" ./sqlite_build.sh --preset full`. Compare the archive members with the [GCC object names](#optional-comparison-with-the-linux-build) and the symbols with the [selected mode](#choosing-a-vec1-mode). A dual archive should contain both initializers. A scalar-only archive should contain only `sqlite3Vec1Init`. A successful `grep` establishes only that at least one line matched.

## 8. Conda and extension testing

### Use custom SQLite in a Conda environment

Conda Python's `sqlite3` normally loads the environment's SQLite shared library. The Windows procedure replaces the DLL used by the selected interpreter. The [optional Linux wrapper](#optional-linux-wrapper) prepares its own Conda prefix. In either case, match the interpreter's architecture and expected SQLite ABI and make the runtime dependencies available to the loader.

#### Windows DLL replacement

Use the target interpreter in a dedicated environment. Before installing the DLL, decide whether every process that loads it should allow [environment access and binary path reporting](#before-running-the-driver). A direct build can inherit a previous launcher's settings in the same prompt.

Run the [packaged DLL check](#checking-environment-access-and-binary-path-reporting) first. Require `0|0` if both optional interfaces must be absent. If you need InfoSchema, also confirm that `isa` is registered and that a metadata view works after activation. The full launcher with successful activation should give `1|1`. [Windows replacement procedure][conda-msvc]

1. From the directory containing `sqlite_msbuild.bat`, run `python tool\sqlite3_dll_path.py`. Continue only if it reports `%CONDA_PREFIX%\Library\bin\sqlite3.dll`. An interpreter with SQLite embedded cannot be switched by replacing this file.
2. Run `dumpbin /dependents out\bin\sqlite3.dll`. For an ICU-enabled build, check the named ICU DLLs and matching data DLL in `%CONDA_PREFIX%\Library\bin`. Updating Conda can change the available version without refreshing the staged ICU copy. The [preflight architecture check][icu-machine] alone cannot establish that the required runtime version is present.
3. Close processes using the DLL. Rename the original to an unused backup name before copying `out\bin\sqlite3.dll` into its place. Renaming protects any hard link to Conda's package cache from an in-place overwrite.
4. In a fresh process using `%CONDA_PREFIX%\python.exe`, repeat the loaded-path check and run a [build-specific query](#checking-the-python-connection). Accept the replacement only if the interpreter loads the intended DLL and the required features return the expected results.

If the copy or import fails, or if the loaded path or a required query result differs from what you expect, stop using the replacement. Identify the DLL Python loaded if the import succeeded. Close affected processes, move the replacement aside if present and rename the backup to `sqlite3.dll` in the original directory. Recheck the loaded path after restoration.

#### Checking the Python connection

Use the selected interpreter to run this script in a fresh process. The script checks each function's name and argument count independently, so it can report the SQLite path even without ICUex. For a custom build, choose a query that exercises a required feature even when both probe functions are unavailable. The script can exit successfully when both optional functions are absent, so compare its output with the selected configuration.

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

The full Windows build should print `('abc',)` and the SQLite DLL path. If the first result is missing, check ICUex. Compare the path returned by `infoschema_sqlite_path()` with the DLL path reported by `tool\sqlite3_dll_path.py`. If the path result is missing, check the loaded DLL and its [InfoSchema configuration](#checking-environment-access-and-binary-path-reporting).

The path function identifies the host SQLite binary even when InfoSchema is loaded separately. A relative path reflects the loader's spelling. Python prints `None` if the function returns SQL `NULL` because image metadata is unavailable. [SQLite binary path][sqlite-path]

#### Optional Linux wrapper

Before running the [Conda wrapper][conda-wrapper], review the [Linux output root and package installation warning](#optional-linux-archive-and-runtime-checks). Save any managed build outputs you need. The wrapper uses Conda Bootstrap to create or reuse `$OUT_DIR/conda` (`out/conda` by default), independently of the active prefix. The calling shell supplies the native toolchain and dependency search paths.

From the directory containing `sqlite_build_conda.sh`, run `./sqlite_build_conda.sh --preset full`. After preparing the prefix, the wrapper removes the `bin` publication link and `build` directory under the selected output root, keeps the sources and download cache, and rebuilds the requested preset.

Once the native package is published, the wrapper [replaces the real file][conda-install] behind `lib/libsqlite3.so.0` by rename, preserving symlinks and package-cache hard links. It checks which library the prefix's Python actually mapped and compares its bytes with the build. If that verification fails, the wrapper restores the previous Conda library. The new native package remains published. [GCC setup and verification][conda-gcc]

After the wrapper succeeds, use `./out/conda/bin/python` with the default output root. If you set `OUT_DIR`, use the Python in that root's `conda/bin` directory. Test that interpreter with the verified `lib/libsqlite3.so.0` in its own prefix.

For a scalar-only build, run `VEC1_AVX2=0 OUT_DIR=./out-scalar ./sqlite_build_conda.sh --preset full`. If the wrapper succeeds, use `./out-scalar/conda/bin/python`. Environment switches override the GCC preset defaults.

Run the [Python check](#checking-the-python-connection) with the wrapper's interpreter. The default GCC full build prints only `('abc',)` because its InfoSchema hook leaves path reporting off.

### Alphabet and CTD in the extension template

Use a separate Windows checkout of [SQLiteExtensionTemplate][template] for these examples. The [Alphabet hook][alphabet-hook] stages an extension whose initializer registers `alpha_string()` and the `letters` and `digits` virtual tables. The [CTD hook][ctd-hook] adds plain C routines for direct tests. CTD has no SQLite initializer and contributes no name to `SQLITE_AUTOEXT_LIST`.

**Before building the template DLL**, choose the source revision. The hooks reuse cached C files and headers and fetch missing files from `main`. The CFFI builder reads the API catalogues in the checkout. A stale cache or a download from a different revision can leave the DLL and wrapper with incompatible declarations.

For local edits or a pinned checkout, [populate the cache][template-cache] from that checkout. Run these commands in CMD at the template repository root. In a batch file, use `%%F` in place of `%F`.

```cmd
if not exist "out\cache\SQLiteExtensionTemplate\src" mkdir "out\cache\SQLiteExtensionTemplate\src"
for %F in (alphabet.c alphabet.h alphabet_api.h ctd.c ctd.h ctd_api.h) do copy /y "src\%F" "out\cache\SQLiteExtensionTemplate\src\"
```

Check that all six files copied successfully. Move any previous `out\build` aside so NMake regenerates the amalgamation and objects. Keep the seeded cache in place.

Both template builds register Alphabet for [use from Python][template-sql], expose the Alphabet and CTD APIs for [direct C tests](#test-the-c-api-with-cffi-and-pytest) and support the entire test suite. Use the [`sqlite_msbuild_extra.bat` preset][template-preset] for Alphabet and CTD alone. Choose the [stock-enabled build][template-build] to include the selected `ext/misc` modules as well.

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

After either [template test build](#alphabet-and-ctd-in-the-extension-template), work from the **SQLiteExtensionTemplate repository root** with an active MSVC toolchain and the template's test dependencies. Use one Windows Python interpreter for both the wrapper build and pytest. Match the component headers (`alphabet.h` and `ctd.h`), their `_api.h` catalogues and the import library to the template DLL built with `USE_TEST=1`. [Select that DLL for the test interpreter][test-dll] before running pytest. The fixtures import `sqlite3` first, so a DLL beside the wrapper cannot replace an already loaded SQLite library.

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
| [Vec1][vec-upstream] | SQLite's `ext/vec1/vec1.c` supplies `vec1` and `vec1_info()`. When Vec1 is enabled, the [MSVC hook][vec-msvc-hook] automatically sets [`VEC1_AVX2`](#choosing-a-vec1-mode) if it is undefined. |

### Scripts and build rules

| MSVC file | Responsibility |
| --- | --- |
| [`sqlite_msbuild.bat`][build-script] | Stages the `ext/misc` sources, runs the hooks, places the dispatcher, invokes NMake and the export generator, and collects the artifacts. |
| [`tool/patch_sqlite_misc_autoext.tcl`][patcher] | Adapts ordinary entry points and writes `misc_ext_init.c` for all selected initializers. |
| [`tool/bundle_extra_src.tcl`][bundler] | Expands local includes in the staged sources destined for `sqlite3.c`. |
| [`tool/file_utils.tcl`][file-utils] | Provides path checks, temporary files and replacement recovery for the patcher, bundler and Vec1 adapter. |
| [`sqlite_ext_vec1.bat`][vec-msvc-hook] | Stages Vec1, runs its adapter and the generic patcher, selects objects, requests the dispatcher and appends link inputs and the NMake fragment. |
| [`tool/patch_sqlite_vec1.tcl`][vec-adapter] | Adapts the upstream initialization and CPU checks and supplies the static entry point. |
| [`tool/vec1.msc`][vec-msc] | Adds object prerequisites to the archive, DLL and shell and defines the per-object compilation recipes. |
| [`tool/generate_exports.tcl`][export-tool] | Reads the archive symbol listing and emits a replacement DEF. |

For the corresponding Linux hook and GNU Make fragment, see the [GCC comparison](#optional-comparison-with-the-linux-build).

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
[infoschema-hook]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/MSVC/sqlite_ext_infoschema.bat
[regexpmatches]: https://github.com/pchemguy/SQLiteRegexpMatches
[makefile]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/Makefile.msc
[amalgamator]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/tool/mksqlite3c.tcl
[main-c]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/src/main.c
[library-init]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/src/main.c#L307-L357
[vec-extra-init]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/ext/vec1/vec1.c#L13325-L13331
[regexp-integration]: https://github.com/pchemguy/SQLiteRegexpMatches#integration
[build-script]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/MSVC/sqlite_msbuild.bat
[patcher]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/MSVC/tool/patch_sqlite_misc_autoext.tcl
[registry-check]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/MSVC/tool/patch_sqlite_misc_autoext.tcl#L209-L285
[bundler]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/MSVC/tool/bundle_extra_src.tcl
[export-tool]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/MSVC/tool/generate_exports.tcl
[full-launcher]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/MSVC/sqlite_msbuild_bare_icu_ext_extra.bat
[registry-example]: https://github.com/pchemguy/SQLiteInfoSchema/blob/5068949778710a00895d26a37dffab5625cfb9ec/README.md#extension-architecture
[registry]: https://github.com/pchemguy/SQLiteInfoSchema/blob/5068949778710a00895d26a37dffab5625cfb9ec/README.md#autoexts-optional
[registry-build]: https://github.com/pchemguy/SQLiteInfoSchema/blob/5068949778710a00895d26a37dffab5625cfb9ec/README.md#bundled-sqlite-core
[environment]: https://github.com/pchemguy/SQLiteInfoSchema/blob/5068949778710a00895d26a37dffab5625cfb9ec/README.md#enabling-process-environment-access
[sqlite-path]: https://github.com/pchemguy/SQLiteInfoSchema/blob/5068949778710a00895d26a37dffab5625cfb9ec/README.md#sqlite-binary-path
[hooks]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#project-extension-hooks
[hook-contract]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/MSVC/README.md#L761-L773
[hook-example]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/MSVC/sqlite_ext_infoschema.bat#L69-L107
[alphabet-hook]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/937a9ea394422c79bbf07504d0f4d7b7ad3bd794/sqlite_ext_alphabet.bat
[alphabet-view]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/937a9ea394422c79bbf07504d0f4d7b7ad3bd794/alphabet/tests/test_virtual_tables.py
[ctd-hook]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/937a9ea394422c79bbf07504d0f4d7b7ad3bd794/sqlite_ext_ctd.bat
[template-preset]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/937a9ea394422c79bbf07504d0f4d7b7ad3bd794/sqlite_msbuild_extra.bat
[template-build]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/937a9ea394422c79bbf07504d0f4d7b7ad3bd794/sqlite_msbuild.md#build-for-the-full-test-suite
[template-cache]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/937a9ea394422c79bbf07504d0f4d7b7ad3bd794/sqlite_msbuild.md#L130-L139
[build-guide]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md
[presets]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#presets
[artifacts]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#packaged-artifacts
[forum]: https://sqlite.org/forum/info/903f721f3e7c0d25
[ext-header]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/src/sqlite3ext.h
[csv-source]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/ext/misc/csv.c
[pblob-hook]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/MSVC/sqlite_ext_pblob.bat
[exports]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#exports-and-import-library
[stock]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#stock-sqlite-extensions
[registration]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#post-build-registration-checks
[trusted-build]: https://sqlite.org/compile.html#trusted_schema
[trusted-pragma]: https://sqlite.org/pragma.html#pragma_trusted_schema
[shell-open]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/src/shell.c.in#L5767-L5774
[conda-msvc]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#use-sqlite-from-python-in-a-windows-conda-environment
[conda-wrapper]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/GCC/sqlite_build_conda.sh
[conda-install]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/GCC/sqlite_build_conda.sh#L100-L149
[gcc-root]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/GCC/tool/build_root.sh#L3-L17
[gcc-deps]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/GCC/tool/dependencies.sh#L3-L51
[template-sql]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/937a9ea394422c79bbf07504d0f4d7b7ad3bd794/README.md#run-sql-tests-with-the-active-python
[template-cffi]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/937a9ea394422c79bbf07504d0f4d7b7ad3bd794/README.md#compile-the-cffi-wrapper-and-run-pytest
[ctd-cffi]: https://github.com/pchemguy/CFFI_Pytest_C_Testing/blob/d5df9f4c8519bc83d398e161dfaa746d18a483fa/README.md#practical-pytest-and-cffi-patterns
[harness]: https://github.com/pchemguy/SQLite-ICU-MinGW/tree/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/MSVC
[open-sequence]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/src/main.c#L3703-L3726
[open-error]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/src/main.c#L3745-L3776
[auto-api]: https://sqlite.org/c3ref/auto_extension.html
[runtime-list]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/src/loadext.c#L900-L959
[patch-patterns]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/MSVC/tool/patch_sqlite_misc_autoext.tcl#L54-L139
[series-source]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/ext/misc/series.c#L975-L990
[shell-generator]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/tool/mkshellc.tcl#L116-L138
[shell-inputs]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/src/shell.c.in#L276-L299
[shell-register]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/src/shell.c.in#L5776-L5789
[stmt-source]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/ext/misc/stmt.c#L322-L347
[amalgamator-order]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/tool/mksqlite3c.tcl#L493-L507
[gcc-verify]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/GCC/sqlite_build.sh#L441-L475
[gcc-register]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/GCC/tool/sources.sh#L44-L53
[gcc-assemble]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/GCC/sqlite_build.sh#L308-L320
[gcc-invoke]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/GCC/sqlite_build.sh#L482-L493
[file-utils]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/MSVC/tool/file_utils.tcl
[builtins]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/src/main.c#L57-L86
[inventory-src]: https://github.com/pchemguy/SQLiteInfoSchema/blob/5068949778710a00895d26a37dffab5625cfb9ec/src/infoschema.c#L538-L602
[icu-flag]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/Makefile.msc#L1179-L1187
[vec-upstream]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/ext/vec1/vec1.c
[vec-adapter]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/MSVC/tool/patch_sqlite_vec1.tcl
[vec-dispatch]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/ext/vec1/vec1.c#L13237-L13333
[vec-msvc-hook]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/MSVC/sqlite_ext_vec1.bat
[vec-inputs]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/MSVC/sqlite_ext_vec1.bat#L34-L49
[vec-gcc-hook]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/GCC/sqlite_ext_vec1.sh
[vec-msc]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/MSVC/tool/vec1.msc
[vec-mk]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/GCC/tool/vec1.mk
[static-driver]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/MSVC/sqlite_msbuild.bat#L757-L815
[driver-options]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/MSVC/sqlite_msbuild.bat#L297-L307
[target-source]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/MSVC/sqlite_msbuild.bat#L648-L656
[stock-stage]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/MSVC/sqlite_msbuild.bat#L669-L745
[export-step]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/MSVC/sqlite_msbuild.bat#L831-L850
[msvc-diagnostics]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/MSVC/sqlite_msbuild.bat#L385-L400
[msvc-import]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/MSVC/sqlite_msbuild.bat#L806-L816
[icu-machine]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/MSVC/msbuild.bat#L410-L433
[icu-reuse]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/MSVC/sqlite_msbuild.bat#L539-L634
[nmake-rule]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/Makefile.msc#L1962-L1974
[nmake-clean]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/Makefile.msc#L2960-L2974
[recovery]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#recovery-and-reproducibility
[collector]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/MSVC/sqlite_msbuild.bat#L856-L876
[link-recovery]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/MSVC/msbuild.bat#L357-L398
[option-match]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/src/main.c#L5335-L5362
[startup]: https://github.com/pchemguy/SQLiteInfoSchema/blob/5068949778710a00895d26a37dffab5625cfb9ec/README.md#startup-settings
[info-activate]: https://github.com/pchemguy/SQLiteInfoSchema/blob/5068949778710a00895d26a37dffab5625cfb9ec/src/infoschema.c#L1508-L1528
[info-init]: https://github.com/pchemguy/SQLiteInfoSchema/blob/5068949778710a00895d26a37dffab5625cfb9ec/src/infoschema.c#L1705-L1719
[path-lookup]: https://github.com/pchemguy/SQLiteInfoSchema/blob/5068949778710a00895d26a37dffab5625cfb9ec/src/infoschema.c#L1233-L1283
[c-client]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/GCC/tests/client.c
[static-link]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#static-library-vs-import-library
[gcc-client]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/GCC/README.md#link-a-c-client
[callback-test]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/937a9ea394422c79bbf07504d0f4d7b7ad3bd794/alphabet/tests/test_cffi_usage_patterns.py#L9-L30
[test-dll]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/937a9ea394422c79bbf07504d0f4d7b7ad3bd794/README.md#select-the-sqlite-dll-used-by-pytest
[snapshot]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/MSVC/sqlite_msbuild.bat#L411-L449
[source-revision]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/VERSION#L1
[prefixes-source]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/ext/misc/prefixes.c#L22-L27
[init-macros]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/src/sqlite3ext.h#L733-L743
[nmake-features]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/Makefile.msc#L384-L395
[vec-dynamic]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/Makefile.msc#L2485-L2513
[archive-rule]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/Makefile.msc#L1834-L1835
[link-rules]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/Makefile.msc#L1872-L1885
[shell-core]: https://github.com/sqlite/sqlite/blob/4f2185f595b57b2c003b2420b8bd225ea8905c81/Makefile.msc#L710-L723
[native-tests]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/MSVC/README.md#harness-tests
[vec-test-path]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/MSVC/tests/test_vec1.py#L203-L216
[vec-test-cases]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/MSVC/tests/test_vec1.py#L203-L229
[vec-test-assertions]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/MSVC/tests/test_vec1.py#L251-L292
[vec-test-reset]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/MSVC/tests/test_vec1.py#L231-L250
[vec-test-clients]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/8ef082ea547f87e9381118fb68a100e34f2b5922/Current/MSVC/tests/test_vec1.py#L287-L292
