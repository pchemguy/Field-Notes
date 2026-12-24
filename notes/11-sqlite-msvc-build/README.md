---
urls:
  - https://chatgpt.com/c/6a648dd8-677c-83eb-ae07-14535c01617c
  - https://chatgpt.com/c/6b06fe46-69fc-83ea-ac08-dfcb73d17b8b
---

# How to turn ordinary loadable SQLite extensions into auto-extensions in MSVC amalgamation builds

## 1. Purpose and build configurations

SQLite has two mechanisms for initializing extensions automatically on each new database connection. **Both invoke the initializer at runtime**, whether the extension is part of the amalgamation or compiled separately and linked statically. In this field note, I use the [Windows/MSVC harness][msvc] to register ordinary loadable extensions through SQLite's built-in list.

1. **The built-in list.** SQLite uses [`sqlite3BuiltinExtensions[]`][main-c] for its own extensions. ICU and FTS5, for example, can be built as loadable modules or as part of SQLite. When built in, their initializers appear in this list.
2. **The public API.** An application or extension calls [`sqlite3_auto_extension(X)`][auto-api] to add the entry point `X` to a separate list. SQLite invokes these callbacks on each subsequent connection after the built-in initializers succeed.

The [SQLite forum discussion](https://sqlite.org/forum/info/00829394c74a670f) explains the motivation for extending the built-in list. A custom SQLite build can supply a common set of extensions to every host application through the [`SQLITE_EXTRA_AUTOEXT` hook in `main.c`][main-c]. At build time, the harness sets `SQLITE_EXTRA_AUTOEXT` to `sqlite3ExtraAutoExtInit`. This adds **one dispatcher entry** to the built-in list. When a connection opens, SQLite calls the generated dispatcher, which invokes the selected initializers.

To turn selected loadable extensions from SQLite's [`ext/misc/`](https://github.com/sqlite/sqlite/tree/master/ext/misc) directory into auto-extensions, the harness adapts the entry point in a staged copy of each module. It adds those copies to the amalgamation through `EXTRA_SRC` in SQLite's stock [`Makefile.msc`][makefile]. An application can use the extensions as soon as `sqlite3_open()` succeeds, without loading an extension DLL or calling `sqlite3_auto_extension()`.

I use [CSV][csv-source] to show the conversion and [Series][series-source] to show why I check the result in a library client. [Vec1](#5-static-vec1-integration) uses the same dispatcher with separately compiled scalar and AVX2 implementations. Both approaches leave SQLite's core sources, `Makefile.msc` and `mksqlite3c.tcl` unchanged.

### Following CSV from source to a working query

To follow the source transformation, start with the original entry point. To try it yourself, [build the selected `ext/misc` modules](#building-the-selected-extmisc-modules). This gives you the extracted SQLite sources and `out\build\jimsh0.exe` for the isolated exercise, plus a library with CSV and Series registered. If you already have the full build, you can use it for the same exercise.

1. [Compare the entry points](#converting-csv-with-patch_sqlite_misc_autoexttcl). The loader calls `sqlite3_csv_init(db, pzErrMsg, pApi)`. The built-in path needs `sqlite3CsvInit(db)`.
2. [Patch CSV and Series in isolation](#patching-csv-and-series-in-isolation). Save the header-bearing copies before [bundling](#sqlite-public-headers) if you want to build the loadable forms too.
3. [Inspect the dispatcher](#dispatcher-generation). Find the declaration and call guarded by `SQLITE_ENABLE_CSV`, then see [how SQLite reaches the dispatcher](#2-connection-initialization-and-the-generated-dispatcher).
4. Trace the guard and source pairs in the [four-module excerpt](#worked-excerpt-inside-the-driver--four-stock-modules) from the call to `stage_sources.bat` to the resulting `EXTRA_SRC` list. The driver stages fresh copies for the build. The files under `out\pair` are for inspection.
5. [Build the library client and run the CSV and Series join](#building-a-client-for-the-packaged-libraries) on a fresh connection. Look for `alpha|42|1` and `alpha|42|2`. The shell can register Series independently.

### Choosing a Windows build

Use a separate clean copy of the [MSVC harness][msvc] with its own `out` tree for each configuration.

| Configuration | Where to start | What to verify |
| --- | --- | --- |
| CSV and Series | [Build the 15 selected `ext/misc` modules](#building-the-selected-extmisc-modules) | Check both modules on a library connection and run the [two-row join](#checking-stock-modules-in-a-library-connection). |
| Full build | [Full Windows build](#full-windows-build) with matching ICU | Check the [16 stock SQLite extensions](#checking-the-stock-selection) and four project extensions selected through the dispatcher. Repeat the join and exercise the [Vec1 interfaces](#verifying-vec1). |
| Vec1 comparisons | [Dual and scalar builds](#a-vec1-only-build-on-windows) and [controls without Vec1](#building-without-vec1) | Compare runtime selection, archive symbols and DLL exports. Check the dispatcher separately when all harness extensions are disabled. |

The driver's [`:SQLITE_DOWNLOAD` step][build-script] downloads a SQLite source snapshot or reuses the cached ZIP. SQLite's build internals can change between versions. Record the result of `sqlite_source_id()` from the binary you test, along with the [build settings](#rebuilding-after-a-change).

## 2. Connection initialization and the generated dispatcher

The `SQLITE_EXTRA_AUTOEXT` hook requires a function with the signature `int init(sqlite3 *db)`. When the macro is defined, [`main.c`][main-c] declares `int SQLITE_EXTRA_AUTOEXT(sqlite3*)` and uses the macro as a function name in `sqlite3BuiltinExtensions[]`.

```c
#ifdef SQLITE_EXTRA_AUTOEXT
  SQLITE_EXTRA_AUTOEXT,
#endif
```

The build supplies the function name on the compiler command line.

```text
-DSQLITE_EXTRA_AUTOEXT=sqlite3ExtraAutoExtInit
```

The array entry now names `sqlite3ExtraAutoExtInit`, defined in the generated file `misc_ext_init.c`. During `openDatabase()`, SQLite passes the new `sqlite3 *db` to each initializer in the array while the return code is `SQLITE_OK`. Each connection therefore gets its own registrations.

### Built-in initializers and public automatic extensions

If all built-in initializers succeed, [`openDatabase()`][main-c] calls [`sqlite3AutoLoadExtensions(db)`][runtime-list]. An error in a built-in initializer can prevent the connection from opening and skip the callbacks registered through `sqlite3_auto_extension()`.

| Property | Compiled-in path used here | Public automatic-extension API |
| --- | --- | --- |
| Selection | The compiler places the dispatcher in `sqlite3BuiltinExtensions[]`. | An application or extension calls `sqlite3_auto_extension()`. |
| Effective callback | `int init(sqlite3 *db)` | `int init(sqlite3 *db, char **pzErrMsg, const sqlite3_api_routines *pApi)` |
| Error reporting | The initializer returns a SQLite status code. | The callback can also supply an allocated error message. |
| After `sqlite3_reset_auto_extension()` | The dispatcher still runs on the next connection. | The runtime list is empty until another registration. |

The [public API][auto-api] declares its argument as a generic function pointer. SQLite invokes it with three arguments. Casting the one-argument dispatcher to that pointer type would leave the signatures incompatible.

The [`SQLITE_EXTRA_INIT` hook][main-c] runs once per [library initialization cycle](https://sqlite.org/c3ref/initialize.html), while `SQLITE_EXTRA_AUTOEXT` runs once per new connection. As [upstream Vec1's `sqlite3_vec1_extra_init`][vec-upstream] illustrates, a library initializer can call `sqlite3_auto_extension(X)` to add `X` to the public list, which `sqlite3_reset_auto_extension()` clears.

### Dispatcher generation

For a build with just CSV and Series, the [initializer patcher][patcher] generates three blocks in `misc_ext_init.c`. It sorts the initializer stems (`Csv` and `Series`) once and uses that order for the declarations, calls and name fragments. The `SQLITE_ENABLE_*` definitions select which entries the compiler includes.

**Declarations.** A comment above each guarded declaration identifies the staged source that supplied the initializer.

```c
/* Source: csv.c */
#ifdef SQLITE_ENABLE_CSV
int sqlite3CsvInit(sqlite3*);
#endif
/* Source: series.c */
#ifdef SQLITE_ENABLE_SERIES
int sqlite3SeriesInit(sqlite3*);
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

With both guards defined, the compiler concatenates the adjacent string literals into the text `"csv","series",`. Each entry includes its own comma. If neither guard is defined, the concatenated string is empty. When [InfoSchema](#infoschema-and-the-compiled-extension-list) is included in a build, it appends the names of selected SQLite built-ins and encloses the list in brackets to form a JSON5 array.

The `#ifdef` guards let one set of prepared sources serve different builds. Defining `SQLITE_ENABLE_CSV=0` still selects both the initializer and the name. Leave the macro undefined to omit both, even when `csv.c` is present in the amalgamation. The list records build selections even if an initializer later fails or the dispatcher stops before reaching it.

The dispatcher calls `sqlite3CsvInit(db)`. Where does that one-argument function come from when the original CSV source defines only `sqlite3_csv_init(db, pzErrMsg, pApi)`?

## 3. Preparing ordinary extensions

### Converting CSV with `patch_sqlite_misc_autoext.tcl`

In [`ext/misc/csv.c`][csv-source], the loadable entry point receives a database connection, a place to return an error message and the host's SQLite API table.

```c
int sqlite3_csv_init(
  sqlite3 *db,
  char **pzErrMsg,
  const sqlite3_api_routines *pApi
)
```

The harness transforms a copy in `out\build\tsrc`. The [two-file exercise](#patching-csv-and-series-in-isolation) lets you inspect the same transformation in a disposable directory.

#### Static initializer conversion

The [patcher's `adapt_loader` procedure][patcher] keeps the registration body in a private function, `sqlite3CsvInitBody`. It generates two entry points that call this function. The following excerpt omits the comment above the loadable entry point.

```c
static int sqlite3CsvInitBody(sqlite3*, char**, const sqlite3_api_routines*);
#ifdef SQLITE_CORE
int sqlite3CsvInit(sqlite3 *db){
  char *zError = 0;
  int rc = sqlite3CsvInitBody(db, &zError, 0);
  sqlite3_free(zError);
  return rc;
}
#else
#ifdef _WIN32
__declspec(dllexport)
#endif
int sqlite3_csv_init(
  sqlite3 *db,
  char **pzErrMsg,
  const sqlite3_api_routines *pApi
){
  return sqlite3CsvInitBody(db, pzErrMsg, pApi);
}
#endif
```

With `SQLITE_CORE` defined, the dispatcher calls `sqlite3CsvInit(db)`. The wrapper passes the address of a local error pointer and a null API-table pointer to the private function. It frees any SQLite-allocated diagnostic and returns the status to the dispatcher. Here “static” describes how the extension is linked. The core entry point has external linkage. Only the shared helper is declared `static`.

In a loadable build, the exported `sqlite3_csv_init` forwards all three arguments, including the loader's error pointer. [Series][series-source] illustrates why this matters. Its version check can write an allocated diagnostic through `pzErrMsg` if the SQLite version is too old. The core wrapper supplies a valid address for that diagnostic, and the loadable wrapper passes the caller's address through unchanged.

#### API setup and loadable builds

The patcher leaves CSV's public-header setup in place.

```c
#include <sqlite3ext.h>
SQLITE_EXTENSION_INIT1
```

With virtual tables enabled, the private function sets up the SQLite API and registers the CSV module. The patcher preserves the original body, including comments, conditional code and unused-parameter casts. It also preserves registration calls that share a line with the API setup.

```c
SQLITE_EXTENSION_INIT2(pApi);
rc = sqlite3_create_module(db, "csv", &CsvModule, 0);
```

In a loadable build, [`sqlite3ext.h`][ext-header] defines `SQLITE_EXTENSION_INIT1` to declare the API-table pointer and `SQLITE_EXTENSION_INIT2(pApi)` to initialize it. Under `SQLITE_CORE`, the first macro expands to nothing and the second to `(void)pApi;`. The registration call uses SQLite's own functions directly.

To compile the loadable form, save a copy at this stage. The [bundler](#sqlite-public-headers) subsequently replaces the public-header includes with comments for inclusion in `sqlite3.c`.

#### Which entry points can be converted?

The [`inspect_module` procedure][patcher] looks for function definitions. It accepts a conventional loadable entry point, a core initializer such as `int sqlite3SampleInit(sqlite3 *db)`, or a matching pair. A core initializer can be registered directly. The loadable entry point must declare three distinct parameter names with the types in the order shown below. For example, `err` and `api` work in place of `pzErrMsg` and `pApi`.

```c
int sqlite3_sample_init(sqlite3 *db, char **err, const sqlite3_api_routines *api)
```

For a source with only a loadable entry point, include `sqlite3ext.h` and use `SQLITE_EXTENSION_INIT1` at file scope before the definition. Both quoted and angle-bracket includes work. The macro can follow an intervening directive such as the `#endif` in [`prefixes.c`][prefixes-source]. Call `SQLITE_EXTENSION_INIT2(api)` exactly once in the body. An unused-argument cast such as `(void)api;` is allowed. Direct use of the API table requires a dedicated adapter because the core wrapper passes a null pointer.

The scanner joins continued lines and ignores prototypes, comments, literals and preprocessing directives when locating definitions. It recognizes the usual Windows export block but does not evaluate `#if` conditions. It can therefore find two competing loadable entry points in one file even when one is conditional. The [Vec1 adapter](#from-the-upstream-entry-points-to-one-dispatcher-call) resolves this ambiguity before the generic patcher runs. Custom calling conventions also require an adapter. Keep the generated identifiers `sqlite3SampleInit` and `sqlite3SampleInitBody` free of conflicts with functions and macros.

#### How the patcher derives guard names

The patcher derives `SQLITE_ENABLE_<NAME>` from the initializer. For a loadable entry point such as `sqlite3_csv_init`, it uppercases the stem `csv` to obtain `SQLITE_ENABLE_CSV`. In [the stock selection][stock], `rot13.c` defines `sqlite3_rot_init` and needs `SQLITE_ENABLE_ROT`. Likewise, `sha1.c` defines `sqlite3_sha_init` and needs `SQLITE_ENABLE_SHA`. When a file defines a matching pair of entry points, the loadable name determines the guard.

For a core initializer alone, the patcher inserts underscores at lowercase-to-uppercase transitions in its CamelCase name. A hypothetical file containing only `sqlite3StmtVtabInit` would yield `SQLITE_ENABLE_STMT_VTAB`.

SQLite's actual [`stmt.c`][stmt-source] also defines `sqlite3_stmt_init`. Its loadable entry point yields the stem `Stmt` and its core initializer yields `StmtVtab`. The patcher stops with `mismatched loader and core initializers`. SQLite already [includes `stmt.c`][amalgamator] in the amalgamation. Use SQLite's own `SQLITE_ENABLE_STMTVTAB` guard in [`main.c`][main-c] for this module.

#### C symbol collisions and standalone aliases

In the converted CSV and Series sources, `#ifdef SQLITE_CORE` selects one of the two entry points. Neither file needs a standalone alias. A module that already exposes a core initializer outside such a guard can define the same external symbol in two translation units. To give the non-core copy a distinct name, the patcher inserts a conditional alias. For example, the patcher adds this alias to the adapted Vec1 source.

```c
#ifndef SQLITE_CORE
# define sqlite3Vec1Init sqlite3Vec1Init_Standalone
#endif
```

The harness compiles Vec1 with `SQLITE_CORE`, so the symbol remains `sqlite3Vec1Init`. The alias would apply to a separately compiled copy without that definition.

#### SQL registration in the shell and the library

SQL names can overlap even when the C symbols are distinct. [SQLite's shell generator][shell-generator] reads the original `ext/misc` files. The [shell source][shell] supplies its own `SQLITE_EXTENSION_INIT1` and `SQLITE_EXTENSION_INIT2` definitions. In a build with Series, the core dispatcher calls `sqlite3SeriesInit(db)` and the shell's `open_db()` later calls `sqlite3_series_init(p->db, 0, 0)`. Either path can make `generate_series` available. CSV is absent from the stock shell's own list. The [library check](#checking-stock-modules-in-a-library-connection) isolates the dispatcher's contribution.

### Repeating the patch

Rerunning the patcher on the same staged CSV and Series files before bundling leaves both sources and `misc_ext_init.c` byte-for-byte unchanged. The patcher recognizes the matching entry points and reuses the private bodies.

Successive runs can process different groups of files. For each declaration in `misc_ext_init.c`, the patcher reads the staged source name and the original guard. Preserving the guard matters for names containing digits. For example, `sqlite3Json2TextInit` alone cannot tell the patcher whether the guard was `SQLITE_ENABLE_JSON2_TEXT` or `SQLITE_ENABLE_JSON2TEXT`.

Before installing any edits, [`load_existing_registry`][patcher] verifies that the dispatcher's guarded calls and name fragments agree with its declarations. It also accepts a file consisting solely of complete guarded declarations without source comments. Such a declaration has no known owner, so the patcher cannot verify a retry that claims its symbol or guard.

For each input, `prepare_module` checks the definition and any expected guard. It inspects a proposed conversion again to verify that it yields the same registration without further edits. A retry must match the staged source, initializer and guard. If two sources claim the same initializer or guard, the patcher reports the conflict and stops. It reserves `sqlite3ExtraAutoExtInit` for the dispatcher.

The patcher validates the whole group before writing any replacements. Adding Series on a second pass retains the CSV entry. To remove registrations between configurations, start with a clean staging tree.

### Patching CSV and Series in isolation

To reproduce just CSV and Series in the [generated dispatcher](#dispatcher-generation), run the patcher with bare filenames in a disposable `tsrc` directory. The patcher writes `misc_ext_init.c` there. If the dispatcher already lists all 15 selected `ext/misc` modules, rerunning the pair retains the other 13 entries.

From the directory containing `sqlite_msbuild.bat`, use CMD after the harness has extracted SQLite and built `out\build\jimsh0.exe`. Use a fresh `out\pair` directory. If that name is already in use, choose a new one. If you need these files, follow the [`ext/misc` build instructions](#building-the-selected-extmisc-modules).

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

Compare `misc_ext_init.c` with the [CSV and Series dispatcher](#dispatcher-generation). Check the declarations, guarded calls and name fragments for both modules. In `csv.c`, locate `sqlite3CsvInit`, `sqlite3_csv_init` and `sqlite3CsvInitBody`. Find the corresponding wrappers and private body in `series.c`. Save both header-bearing copies now if you want to test the loadable forms.

In the same CMD session, expand the local includes in place.

```cmd
pushd "%PAIR%\tsrc"
"%HARNESS%\out\build\jimsh0.exe" "%HARNESS%\tool\bundle_extra_src.tcl" csv.c series.c
popd
```

Inspect the public-header replacement comments in `%PAIR%\tsrc\csv.c` and `%PAIR%\tsrc\series.c`. Confirm that `misc_ext_init.c` still lists both entries. The exercise ends at source inspection. The normal driver prepares its own sources in `out\build\tsrc`. The [four-module excerpt](#worked-excerpt-inside-the-driver--four-stock-modules) also starts from upstream files.

### Checks before adopting a module

A missing file, an unsupported initializer or a mismatch under `--expect-guards` makes the patcher return a nonzero status. The bundler also rejects a missing command-line target. After a successful run, verify the result at three levels.

1. Inspect the core entry point and, for a converted module, the loadable wrapper and shared body. Compare the registration calls and error handling with the original. Check that the body works with a null API-table pointer in the core build.
2. Verify that the dispatcher calls each intended initializer exactly once. Compare the guard on the declaration, call and list entry with the compiler definition.
3. Compile the selected configuration and exercise the SQL interface through a fresh library connection. If the loadable form matters, test a copy saved before bundling too.

### Applying the CSV method to your own extension

To include an ordinary extension in `sqlite3.c`, put `sqlite_ext_<name>.bat` beside `sqlite_msbuild.bat`. With `USE_EXTRAS=1`, the driver calls every sibling hook, including the five bundled with the harness. Follow the [MSVC hook conventions][hook-contract]. For a loadable entry point, first [check its signature and API setup](#which-entry-points-can-be-converted).

Choose a distinct initializer and guard for each extension. Two modules exporting `sqlite3_extension_init` both yield `sqlite3ExtensionInit` and `SQLITE_ENABLE_EXTENSION`, even if their filenames differ. Give the staged entry points [module-specific names](https://www.sqlite.org/loadext.html) before conversion, or write an adapter that supplies distinct core initializers.

For example, suppose `demo.c` sits beside the driver and defines `sqlite3_demo_init`. Save the following hook as `sqlite_ext_demo.bat`. It opts in when the caller sets `SQLITE_ENABLE_DEMO=1`. If `demo.c` includes a sibling `demo.h`, add `--header "%PROJDIR%\demo.h"` to the same call to [`stage_sources.bat`][stage].

```cmd
@echo off
if not "%SQLITE_ENABLE_DEMO%"=="1" exit /b 0
call "%TOOLDIR%\stage_sources.bat" "%~nx0" DEMO "%PROJDIR%\demo.c"
if not "%ERRORLEVEL%"=="0" exit /b %ERRORLEVEL%
exit /b 0
```

The helper takes the hook filename as the owner and `DEMO` as the expected guard suffix. On success, it appends `-DSQLITE_ENABLE_DEMO` to `OPT_XTRA` and the staged source path to `EXTRA_SRC`. Preserve the caller's settings and earlier hooks' contributions. The driver [places the dispatcher](#combined-source-preparation-sequence).

To add Demo to the CSV and Series build, start with a clean harness copy containing `demo.c` and `sqlite_ext_demo.bat`. Follow the [driver precautions](#before-running-the-driver) and run these commands from that directory in a fresh MSVC developer prompt. The [switches](#which-files-go-where) enable hook discovery for Demo and disable all five bundled hooks. In particular, disable ICUex because this build omits ICU.

```cmd
set "USE_ICU=0"
set "SQLITE_EXTRA=1"
set "USE_EXTRAS=1"
set "SQLITE_ENABLE_ICUEX=0"
set "SQLITE_ENABLE_INFOSCHEMA=0"
set "SQLITE_ENABLE_PBLOB=0"
set "SQLITE_ENABLE_REGEXPMATCHES=0"
set "SQLITE_ENABLE_VEC1=0"
set "SQLITE_ENABLE_DEMO=1"
sqlite_msbuild.bat
```

Expect the 15 selected `ext/misc` modules plus Demo. [Inspect the definition and dispatcher](#checks-before-adopting-a-module) for `SQLITE_ENABLE_DEMO` and the call to `sqlite3DemoInit(db)`. On a fresh connection, use the [plain library client](#building-a-client-for-the-packaged-libraries) to call a function or query a virtual table supplied by Demo.

## 4. Bundling and source order

The `sqlite3.c` rule in [`Makefile.msc`][makefile] passes `$(EXTRA_SRC)` to the amalgamation generator after its regular arguments. [`mksqlite3c.tcl`][amalgamator] processes the stock source list first, then appends the extra files in argument order. Its `copy_file_verbatim` routine trims trailing whitespace and emits file-boundary comments, leaving C include directives for the compiler.

### Staging sources for the amalgamation

After NMake prepares `out\build\tsrc`, the [driver][build-script] and the hooks for amalgamated extensions call [`tool\stage_sources.bat`][stage] once per group of source files. The first argument identifies the owner (`ext/misc` for the 15 modules from that directory or `%~nx0` for a hook). Each remaining pair specifies how to stage a file. For example, `ROT "rot13.c"` pairs `SQLITE_ENABLE_ROT` with the module that defines `sqlite3_rot_init`. Use `--plain "helper.c"` for C code that needs no SQLite registration. Both kinds of `.c` file are roots of the include graph. The [Alphabet and CTD hooks](#alphabet-and-ctd-in-the-extension-template) illustrate the two cases.

Pass `--header` pairs for the module's local headers, including transitive dependencies, in the same call as its C roots. The helper stages each file by basename, so include `src\helper.h` as `#include "helper.h"`. Use each basename once per driver run. The helper compares names across groups without regard to case. If you copy `helper.h` into `tsrc` first, the copier treats the unclaimed file as SQLite's own and rejects the declaration.

SQLite's `out\build\jimsh0.exe` runs the following steps.

1. **Copy.** [`copy_here.tcl`][copy-here] receives `--files-to "%TSRC%" --owner "%OWNER%"` and the literal source paths. Before copying, it reserves the group's basenames in `tsrc\.extension-owners`. This protects SQLite's own files, other extensions' sources and the reserved dispatcher name `misc_ext_init.c`. A retry must identify the same owner and original source path.
2. **Patch guarded sources.** The helper skips this step if the group has no guarded sources. From `tsrc`, [`patch_sqlite_misc_autoext.tcl`][patcher] receives `--expect-guards` followed by the guard and staged filename pairs. Each expected suffix must match the initializer in that particular file. For example, pairing `CSV` with `decimal.c` stops the group before the patcher installs any edits.
3. **Bundle.** The helper passes the C roots to [`bundle_staged.tcl`][staged-bundler], followed by `--headers` and the declared include basenames when present. This entry point runs [`bundle_extra_src.tcl`][bundler] in staged mode. After successful expansion the helper appends guard definitions to `OPT_XTRA`, guarded C paths to `EXTRA_SRC` and plain C paths to `PLAIN_SRC`. Headers enter the C sources through their includes.

A failed step stops the build and propagates the exit status. Files already copied, ownership reservations and earlier successful groups can remain in place. For a change of ownership or configuration, follow the [rebuild procedure](#rebuilding-after-a-change).

### Expanding local includes with `bundle_extra_src.tcl`

Suppose an extension originally includes a private header and the implementation of a helper. Both files sit beside the driver.

```c
#include "decimal.h"
#include "some_internal_helper.c"
```

Pass `--header "%PROJDIR%\decimal.h"` with the module's C source. The helper rejects `.c` files supplied as `--header`. For the second directive, choose one of two ways to bring the implementation into `sqlite3.c`.

* **Include the implementation at this point.** Rename the fragment to `some_internal_helper.inc`, change the directive to `#include "some_internal_helper.inc"` and add `--header "%PROJDIR%\some_internal_helper.inc"` to the same call.
* **Append the implementation as plain C.** Keep `some_internal_helper.c`, remove its `#include` and add `--plain "%PROJDIR%\some_internal_helper.c"` to the call. Make its declarations visible to the caller, for example through `decimal.h`. The driver appends the plain source after the guarded sources in the same translation unit.

Keeping the `#include` and also passing the file as `--plain` would insert the implementation twice. The compiler still needs any external headers left in the source.

#### Complete include-graph validation

Before rewriting a root, the bundler scans the complete reachable local include graph.

* In harness mode the roots must be bare `.c` filenames directly in `tsrc`. Each declared header must be reachable by literal includes from a root in that group. If the group declares `helper.h` but reaches only `inc/helper.h`, validation fails before the bundler writes any file.
* The [standalone invocation](#patching-csv-and-series-in-isolation) of `bundle_extra_src.tcl` accepts bare `.c` or `.h` targets directly in `tsrc`. In either mode, discovered dependencies may be in subdirectories.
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

The harness expands `module.h` in memory and inserts the result, including the contents of `helper.h`, into `module.c`. Both headers keep their original bytes. The [PackedBlob hook][pblob-hook] stages a whole directory so the bundler can follow `#include <fp16/fp16.h>` from `fp16.h`.

#### SQLite public headers

Two bare SQLite public-header names receive special treatment, including when those headers are present in `tsrc`.

```c
#include "sqlite3.h"
#include "sqlite3ext.h"
```

They are replaced with the comment `/* bundle_extra_src: sqlite public header already supplied */`. By the time a staged extension is appended to `sqlite3.c`, SQLite has already supplied the declarations needed in the core build.

#### File boundaries and repeated includes

Suppose `helper.h` contains `#pragma once` followed by a structure definition. The bundler surrounds the embedded copy with file-boundary comments and a guard.

```c
/************** Begin file helper.h ******************************************/
#ifndef SQLITE_BUNDLE_ONCE_helper_00002Eh
#define SQLITE_BUNDLE_ONCE_helper_00002Eh 1
struct Item { int id; };
#endif
/************** End of helper.h **********************************************/
```

The source header retains its pragma. In [`bundle_extra_src.tcl`][bundler], `once_guard` derives the guard name from the normalized path relative to `tsrc`. The period in `helper.h` becomes `_00002E`. The `expanded_file_data` procedure emits the `#define` at the pragma site.

If the first inclusion is inside `#if 0`, it leaves the guard undefined. Two other headers can then include `helper.h` and compile successfully. The first active copy defines the structure, and the second skips it. Independent source groups use the same guard for the same header. Conventional include guards also remain effective. Repeating an unguarded definition can still cause a compilation error, so include each implementation file only once. The include graph must still be acyclic.

#### File preservation and tracing

In harness mode only the selected C roots can be rewritten. Following an include leaves SQLite's own headers and other hooks' files untouched. A standalone call with bare filenames also rewrites changed dependencies in place, starting with the leaves. In both modes the bundler skips unchanged files and preserves bytes outside the replaced directives, including mixed line endings and the final-newline state. Lines inserted at an include site use that directive's line ending.

The bundler sends tracing to stderr by default. Set `BUNDLE_EXTRA_SRC_TRACE=0` to suppress it. Scanned and patched counts go to stdout.

### File replacement and recovery across the staging tools

The copy tool, patcher, bundler and Vec1 adapter load [`file_utils.tcl`][file-utils] from their own directory. Keep all five files together with [`bundle_staged.tcl`][staged-bundler], which loads `bundle_extra_src.tcl` from the same directory.

The patcher validates the whole group before writing. The helper installs replacements one file at a time, including the generated dispatcher. It uses exclusive creation to reserve a numbered temporary file in the destination directory, so it works with a bootstrap Jim that lacks `pid`. The writer closes the temporary file before installing it.

Under Jim Tcl on Windows, the writer first moves the original to a backup. A successful installation removes the backup. If installation fails, the writer tries to restore the original. If restoration also fails, recover the backup at the reported path before retrying. Other supported environments use a forced rename of the staged file.

The [PackedBlob hook][pblob-hook] installs `fp16.h` and the `fp16` directory as a pair before staging `pblob.c`. It calls [`copy_here.tcl`][copy-here] with `--header-tree-to "%TSRC%" --owner "%~nx0"` followed by the two source paths. The copier reserves both names together in `.extension-owners`. If another hook claims either basename with `--header`, the second hook to run fails before it can overwrite the first hook's files.

The copier stages both inputs before replacing either destination. It swaps the directory first and keeps the previous tree until the public header is installed. If the header installation fails, the copier tries to restore the previous tree or removes the newly installed directory on a first build. If rollback fails, inspect the staging path in the diagnostic before retrying. A retry must use the same owner and both original paths. If an older build left unclaimed FP16 files in `tsrc`, move `out\build` aside and [rebuild](#rebuilding-after-a-change).

### Combined source-preparation sequence

Even with both extension groups off, a normal MSVC build requests `.target_source`. The two group switches determine which steps follow.

1. **`ext/misc` stage (`SQLITE_EXTRA=1`).** In [`:EXTRA_SRC_STOCK`][build-script], the driver changes to `out\sqlite\ext\misc` and passes the 15 selected modules to [the staging helper](#staging-sources-for-the-amalgamation). It then appends `misc_ext_init.c` after those 15 files in `EXTRA_SRC` and defines `SQLITE_EXTRA_AUTOEXT=sqlite3ExtraAutoExtInit` in `OPT_XTRA`.
2. **Extension hooks (`USE_EXTRAS=1`).** The driver calls the [sibling hooks](#how-the-msvc-driver-discovers-hooks). Hooks with SQLite initializers register them in the same dispatcher. Amalgamated hooks stage their sources in turn. Static extension hooks supply objects and makefile fragments. If the `ext/misc` stage is off and either `EXTRA_SRC` or `STATIC_EXTRA` is defined after the hooks return, the driver prepends `misc_ext_init.c` to `EXTRA_SRC` and defines the dispatcher macro. It then appends any `PLAIN_SRC` paths to `EXTRA_SRC`, so plain C alone never requests a dispatcher.

The order in `EXTRA_SRC` determines which definitions are visible to later files at compile time. The [dispatcher](#dispatcher-generation) orders the calls by initializer stem, independently of source and hook order. For example, the stem `Foo` sorts before `FooBar`, so `sqlite3FooInit` runs before `sqlite3FooBarInit`.

Two extensions need definitions from earlier files in the amalgamation.

- `regexpmatches.c` reuses the regular-expression compiler and internal types in the stock module `regexp.c`, so `regexp.c` must come first. Both modules register their own SQL functions. [RegexpMatches integration][regexp-integration]
- `infoschema.c` reads `SQLITE_AUTOEXT_LIST` at compile time. For the `autoexts` view to exist, `misc_ext_init.c` must precede `infoschema.c`. The dispatcher's forward declarations let it call initializers defined later. Reversing those files can leave `isa()` and the other views working while silently omitting `autoexts`.

For a separately compiled extension such as [Vec1](#compilation-and-linkage), the linker resolves the dispatcher's call to the initializer.

### How the MSVC driver discovers hooks

With `USE_EXTRAS=1`, [`:EXTRA_SRC_THIRD`][build-script] calls each sibling file matching `sqlite_ext_*` without arguments. The pattern matches any file extension, so give backups and documentation a different prefix. Each [extension hook][hooks] checks its own switch before extending the caller's build settings. The [configuration matrix](#which-files-go-where) shows the resulting inputs.

### InfoSchema and the compiled extension list

InfoSchema illustrates a hook for an extension that already supplies a core initializer. The MSVC hook stages `infoschema.c` and adds `SQLITE_ENABLE_INFOSCHEMA`. The generated dispatcher calls `sqlite3InfoschemaInit(db)`, which registers the `isa()` activation function. With default settings, initialization also attaches a private in-memory database named `information_schema` and creates its public views. On that connection, `SELECT * FROM information_schema.functions` lists the registered SQL functions. [InfoSchema hook][infoschema-hook] · [InfoSchema implementation][infoschema-src]

InfoSchema 0.6.0 and later expect `SQLITE_AUTOEXT_LIST` to supply comma-terminated entries for a JSON5 array. For a minimal illustration, suppose I add InfoSchema to the CSV and Series example. Of the [eight supported SQLite built-ins][registry], I enable only FTS5. The dispatcher now supplies `"csv","infoschema","series",`. In `infoschema.c`, `IS_AUTOEXT_JSON` appends `"fts5",` and encloses the result in brackets. SQLite accepts the trailing comma in this JSON5 array. With default names, the resulting view is equivalent to the following SQL.

```sql
CREATE VIEW information_schema.autoexts AS
SELECT DISTINCT value AS name
FROM json_each('["csv","infoschema","series","fts5",]')
ORDER BY name;
```

The rows are `csv`, `fts5`, `infoschema` and `series`. SQLite initializes FTS5 itself. The dispatcher makes no extra call for it. Loading another extension at runtime leaves the list unchanged. [Registry construction in InfoSchema][registry-example]

The normal NMake configuration enables several of those eight built-ins. InfoSchema applies its own compile-time checks to decide which names to add. For example, SQLite [initializes ICU][main-c] when either `SQLITE_ENABLE_ICU` or `SQLITE_ENABLE_ICU_COLLATIONS` is defined. [InfoSchema][infoschema-src] adds `icu` for `SQLITE_ENABLE_ICU`. The standard MSVC build with `USE_ICU=1` [defines that macro][makefile] and the harness adds `SQLITE_ENABLE_ICU_COLLATIONS`. A custom build with only the latter can initialize ICU without listing `icu`.

If the generator supplies a complete array, the resulting JSON can be malformed. Check the cached `out\cache\SQLiteInfoSchema\src\infoschema.c` and regenerate `misc_ext_init.c` with the matching patcher in a clean staging tree. [Build compatibility][registry-build]

## 5. Static Vec1 integration

The MSVC harness compiles [Vec1][vec-upstream] separately from the amalgamation. In dual mode, the harness compiles the adapted `tsrc\vec1.c` twice with different compiler options to include both scalar and AVX2 implementations in a single x86 or x64 binary. Only the optimized object needs AVX2 instructions. SQLite and the selector keep their baseline instruction set.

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

[Upstream Vec1][vec-upstream] defines `sqlite3_extension_init` for dynamic loading. Under `VEC1_STATIC` it also defines `sqlite3_vec1_extra_init(const char *z)`, which calls `sqlite3_auto_extension()`. Neither has the one-argument connection signature the built-in list requires.

Why not just append `sqlite3Vec1Init(sqlite3 *db)`? Both upstream names match the generic patcher's `sqlite3_<name>_init` pattern. The scanner sees both definitions before it checks the parameter types, even across conditional branches. Appending the function leaves both definitions in place and produces `ambiguous loadable initializers`.

The [MSVC hook][vec-msvc-hook] first runs [`patch_sqlite_vec1.tcl`][vec-adapter] on the original `ext\vec1\vec1.c`. The adapter checks the upstream layout and replaces the final initialization block in memory, retaining the scalar and AVX2 implementations. It then uses `--owner "%~nx0"` to reserve `tsrc\vec1.c` before writing the staged copy. An unexpected layout or an already adapted input fails the check. SQLite's separate [`vec1.dll` target][makefile] builds the loadable form.

The adapter places the new entry point **after** the macro that redirects `initExtension` in the scalar half of a dual build. This is the block before the generic patcher adds the [standalone alias](#c-symbol-collisions-and-standalone-aliases).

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

The [upstream selector][vec-upstream] explains why the same expression works in both builds.

1. With `VEC1SIMD` undefined, `initExtension` names the local scalar implementation.
2. With `VEC1SIMD=SCALAR`, the preprocessor redirects the new call to `initMultiExtension`. The earlier call inside that selector appears before the macro definition, so its fallback still calls the local scalar implementation without recursing.
3. With `VEC1SIMD=AVX2`, the other object defines `sqlite3Vec1InitAVX2`. The selector calls this bridge when the optimized instructions are usable. The bridge calls the implementation compiled in its own translation unit.

From `tsrc`, the hook runs the generic patcher with `--expect-guards VEC1 vec1.c`. It emits one call to `sqlite3Vec1Init` under `SQLITE_ENABLE_VEC1`. If the initializer fails, the dispatcher returns its error code to SQLite. InfoSchema lists `vec1` once when enabled, regardless of which implementation runs.

In a dual build, the compiled selector checks the host at runtime. The optimized code uses fused multiply-add (FMA) instructions, so the adapter requires both AVX2 and FMA. The MSVC version checks CPU features and whether the operating system enables XMM/YMM register state.

### Compilation and linkage

The hook skips include bundling for Vec1 and keeps `vec1.c` out of `EXTRA_SRC`. The dispatcher remains in the amalgamation. Under `SQLITE_ENABLE_VEC1`, `misc_ext_init.c` declares `sqlite3Vec1Init`, and the linker resolves the call against the baseline or scalar-only object. The [NMake fragment][vec-msc] compiles the staged source once or twice according to the selected mode.

| Mode | MSVC object | Additional definitions and flags |
| --- | --- | --- |
| Dual, baseline and selector | `vec1-dispatch.lo` | `VEC1SIMD=SCALAR` |
| Dual, optimized | `vec1-avx2.lo` | `VEC1SIMD=AVX2` and `/arch:AVX2` |
| Scalar only | `vec1-only.lo` | `VEC1_TEST_SCALAR` with `VEC1SIMD` undefined |

The [MSVC recipes][vec-msc] use SQLite's `LTCOMPILE` and `CORE_CCONV_OPTS` to inherit the compiler, CRT, debug settings and calling convention. They define `SQLITE_CORE` to keep the standalone alias inactive and `VEC1_STATIC` to use SQLite's API directly. Each object depends on the staged source and generated `sqlite3.h`. Keep global `CL` and `_CL_` at the deployment baseline. Global `/arch:AVX2` can introduce unsupported instructions before the selector runs.

The hook selects one set of objects in `VEC1_OBJS` for [both the prerequisites and the link commands](#how-nmake-links-the-static-objects).

When recompiling the generated `sqlite3.c` yourself, retain the original compiler definitions, including `SQLITE_EXTRA_AUTOEXT=sqlite3ExtraAutoExtInit` and the selected initializer guards. Link the matching separate objects, C runtime and dependency libraries. With the Vec1 guard missing, a build can link successfully and omit registration. With the guard enabled and its objects missing, the linker cannot resolve the initializer.

### Optional comparison with the Linux build

The [Linux/GCC harness][gcc-guide] uses the same dispatcher. In [`sqlite_build.sh`][gcc-driver], `collect_extensions` selects the stock `ext/misc` modules first. With `USE_EXTRAS=1`, it then sources sibling `sqlite_ext_*.sh` files in filename order. Each [hook][gcc-hooks] checks prerequisites and registers sources and SQL checks. The [Vec1 hook][vec-gcc-hook] uses `$CC -dumpmachine` to detect the compiler target. It defaults to dual mode on x86 and x86-64 and to scalar elsewhere, rejecting explicit AVX2 requests on other targets.

The hook registers a preparation callback and adds `vec1.c` to `separate_names`. For selected extensions, `prepare_target_sources` checks staged paths and reserves the names. When staging is needed, it uses system Tcl or builds SQLite's Jim, runs the callbacks, checks each guard while patching both groups together and bundles only the amalgamated sources. When reusing the staged files, it verifies that they are private to the build. In `EXTRA_SRC`, `finalize_extension_list` places the dispatcher between the `ext/misc` and project sources, or first when only hooks contribute.

The [Vec1 recipes][vec-mk] use the same definitions as MSVC for each mode and add `-fPIC`. Each object depends on the staged `vec1.c` and generated `sqlite3.h`. A dual build uses `vec1-dispatch.o` and `vec1-avx2.o`. Only the latter gets `-mavx2 -mfma`. A scalar-only build uses `vec1-only.o`. The selector uses GCC's CPU feature built-ins. Keep `-mavx2`, `-mfma` and `-march=native` out of global `CFLAGS` so the baseline remains portable.

The hook calls [`add_static_rules`][gcc-register] to register `vec1.mk` and `VEC1_OBJS`. In [`compile_sqlite`][gcc-driver], GNU Make reads SQLite's configured `Makefile` first, followed by `vec1.mk`. The fragment adds object prerequisites to `libsqlite3.a`, `libsqlite3.so` and `sqlite3`. The libraries receive the objects through target-specific `private LIBOBJ += $(VEC1_OBJS)`. The shell compiles `sqlite3.c` directly and receives the objects through `private T.link += $(VEC1_OBJS)`. See the [Linux archive and runtime checks](#optional-linux-archive-and-runtime-checks).

## 6. The MSVC build pipeline

The [Windows/MSVC build guide][build-guide] covers prerequisites and presets for [`sqlite_msbuild.bat`][build-script].

### Before running the driver

Run Windows commands in `cmd.exe` from the directory containing `sqlite_msbuild.bat`, unless a step specifies another directory. Give each configuration and architecture its own build base. Keep the sibling [`tool` directory][layout] intact. Even for a bare build, the driver locates that directory by looking for `patch_sqlite_misc_autoext.tcl`.

Avoid spaces, `!` and `%` in the build path. Upstream NMake recipes use unquoted paths, and the driver uses delayed expansion. Under MSVC's bootstrap Jim, [`file_utils.tcl`][file-utils] rejects a redirected CMD directory listing path containing `!` or `%`. Use ordinary directories for staging. The tools check existing path components for reparse points, including directory junctions.

For a full build, activate a Conda installation with ICU matching the target architecture. The [full preset][presets] selects every bundled extension hook. Use `sqlite_msbuild.bat` directly for a custom selection.

> [!WARNING]
> Check `where link.exe` before starting the build. In a recognized Conda/MSYS layout, [`:VERIFY_MS_LINKER`][msbuild] can rename a conflicting `Library\usr\bin\link.exe` to `link_.exe` outside the build base. Reserve `out\bin` for generated files. The driver's [`:COLLECT_BINARIES`][build-script] routine attempts to delete files directly under that directory before copying new binaries. Old headers and libraries can remain under `out\include` and `out\lib`. A child CMD isolates the launcher's variable assignments. Filesystem changes persist.

> [!WARNING]
> The [full MSVC launcher][full-launcher] forces `SQLITE_ENABLE_ENVIRON=1`, overriding an inherited `0`. Database views and triggers can then read the host process's environment variables through `infoschema_environ`, even with [`trusted_schema=OFF`](#using-a-registered-virtual-table-in-a-view). Those variables may contain credentials. The same option enables `infoschema_sqlite_path()` and binary path reporting in `stats`. To omit [environment access][environment] and path reporting, start in a clean build base, set `SQLITE_ENABLE_ENVIRON=0` and run `sqlite_msbuild.bat` directly with the desired switches.

### Which files go where

`SQLITE_EXTRA=1` enables the `ext/misc` stage, which selects 15 stock SQLite extensions and forces ZLIB on. `USE_EXTRAS=1` runs the extension hooks. Of the five bundled hooks, four add project extensions. The fifth adds [Vec1][vec-upstream], the 16th SQLite-supplied extension in the full build's dispatcher. If all five hooks are disabled, they contribute no sources or objects.

Each hook checks the value of its batch switch. For example, with `set "SQLITE_ENABLE_INFOSCHEMA=0"`, the [InfoSchema hook][infoschema-hook] skips staging the source and omits the compiler definition. The [generated C guards](#dispatcher-generation) use `#ifdef`, so defining a compiler macro to `0` would still select its initializer.

When enabled, the InfoSchema hook adds `-DSQLITE_ENABLE_ENVIRON` to `OPT_XTRA` only if the batch variable `SQLITE_ENABLE_ENVIRON` is exactly `1`.

[`:BUILD_OPTIONS`][build-script] clears `EXTRA_SRC`, `PLAIN_SRC`, `OPT_XTRA`, `STATIC_EXTRA` and `STATIC_RULES`. It preserves the caller's `TLIBS`. An enabled static hook sets `STATIC_EXTRA=1` to request the dispatcher. Leave this flag unset if no static hook contributes. The driver tests `if defined STATIC_EXTRA`, so even `0` would request the dispatcher.

When `USE_EXTRAS=1`, disable RegexpMatches with `SQLITE_ENABLE_REGEXPMATCHES=0` if `SQLITE_EXTRA=0` because it needs `regexp.c` from `ext/misc`. Likewise, set `SQLITE_ENABLE_ICUEX=0` if `USE_ICU=0`. In the table, “project sources” are the files that the enabled project hooks add to the amalgamation.

| Configuration | `ext/misc` stage (`SQLITE_EXTRA`) | Extension hooks (`USE_EXTRAS`) | Enabled hooks | Order in `EXTRA_SRC` | `STATIC_EXTRA` |
| --- | ---: | ---: | --- | --- | --- |
| Neither group selected | 0 | 0 | None called | Empty | Unset |
| All bundled hooks disabled individually | 0 | 1 | None enabled | Empty | Unset |
| `ext/misc` only | 1 | 0 | None | `ext/misc` sources, `misc_ext_init.c` | Unset |
| Project only, amalgamated | 0 | 1 | Selected project hooks excluding RegexpMatches | `misc_ext_init.c`, project sources | Unset |
| Combined, amalgamated | 1 | 1 | Project hooks only | `ext/misc` sources, `misc_ext_init.c`, project sources | Unset |
| Vec1 only | 0 | 1 | Vec1 only | `misc_ext_init.c` | `1` |
| 16 stock extensions only | 1 | 1 | Vec1 only | `ext/misc` sources, `misc_ext_init.c` | `1` |
| Amalgamated project sources and Vec1 | 0 | 1 | Vec1 and selected project hooks excluding RegexpMatches | `misc_ext_init.c`, project sources | `1` |
| Full build | 1 | 1 | All four project hooks and Vec1 | `ext/misc` sources, `misc_ext_init.c`, project sources | `1` |

A Vec1-only build has exactly one entry in `EXTRA_SRC`, the dispatcher. The [`VEC1_AVX2` setting](#choosing-a-vec1-mode) selects the separately compiled objects.

### Build stages and artifacts

The [diagnostic targets][build-script] `env`, `tcl-test` and `tcl-env` exit before source preparation. A normal build proceeds in six stages.

1. Select the build switches and verify the MSVC toolchain and Windows SDK. The helper can activate an installed x64 toolchain. For x86, start in an initialized x86 Native Tools prompt.
2. Download or reuse the SQLite source snapshot in `out\cache` and extract it into `out\sqlite`. When ZLIB is enabled, the harness builds or reuses it under `out\sqlite\compat\zlib`. The `ext/misc` stage enables ZLIB for modules such as SQLAR. SQLite links `zlib.lib` statically by default. The collector also copies `zlib1.dll` if present.
3. When ICU is enabled, stage its headers, import libraries and runtime DLLs in `out\sqlite\compat\icu` using the active Conda installation. On first use, the driver checks for `%CONDA_PREFIX%\python.exe` and `%CONDA_PREFIX%\Library\bin\icuinfo.exe`. It runs neither program. On subsequent builds, it can [revalidate and reuse the staged tree][build-script] even if the active prefix has changed. On every ICU build, [`:CHECK_ICU_MACHINE`][msbuild] checks that the active prefix's versioned `icuuc` DLLs match the target architecture. The staged tree can still supply a different ICU version.
4. In [`:SQLITE_BUILD_INIT`][build-script], run NMake from `out\build` with the upstream makefile to prepare `.target_source`. Run the enabled [source-preparation stages](#combined-source-preparation-sequence) in order, using SQLite's generated Jim Tcl interpreter. The [four-module excerpt](#worked-excerpt-inside-the-driver--four-stock-modules) illustrates the `ext/misc` stage.
5. In `out\build`, use the [two final NMake calls and export step](#the-two-final-nmake-calls-and-export-step) to build the initial `sqlite3.def` and its prerequisite static library, replace the export list and build the requested targets. Then regenerate the import library with `lib.exe`.
6. Collect the shell, SQLite DLL and available runtime DLLs in `out\bin`, the generated headers in `out\include`, `sqlite3.def` and the import library `sqlite3.lib` in `out\lib\import`, and the static library `libsqlite3.lib` in `out\lib\static`. Collection is best effort. A zero exit status does not guarantee that every copy succeeded. Check that the files your client uses are present and current. [Packaged artifacts][artifacts]

#### Worked excerpt inside the driver — four stock modules

This excerpt illustrates step 4 inside the initialized batch driver, after `.target_source`. It shows a reduced [`:EXTRA_SRC_STOCK`][build-script] with four of the 15 guard and source pairs. The paths and variables are already in scope.

```cmd
cd /d "%SQLITEDIR%\ext\misc" || exit /b 1
call "%TOOLDIR%\stage_sources.bat" "ext/misc" ^
    CSV "csv.c" ^
    DECIMAL "decimal.c" ^
    REGEXP "regexp.c" ^
    SERIES "series.c"
if not "%ERRORLEVEL%"=="0" exit /b %ERRORLEVEL%
set "OPT_XTRA=%OPT_XTRA% -DSQLITE_EXTRA_AUTOEXT=sqlite3ExtraAutoExtInit"
set EXTRA_SRC=%EXTRA_SRC% ""%TSRC%\misc_ext_init.c""
```

On success, [`stage_sources.bat`][stage] has added `-DSQLITE_ENABLE_CSV`, `-DSQLITE_ENABLE_DECIMAL`, `-DSQLITE_ENABLE_REGEXP` and `-DSQLITE_ENABLE_SERIES` to `OPT_XTRA`. The four staged C paths appear in `EXTRA_SRC` in the order supplied. The last two lines select the dispatcher and append its source. The driver then runs any enabled hooks before entering step 5.

The full script also configures ordinary SQLite facilities independently of the registration mechanism, including `SESSION=1`, `RBU=1` and `API_ARMOR=1`. The build guide lists the [15 `ext/misc` modules and their compiler guards][stock].

#### The two final NMake calls and export step

In step 4, NMake reads only SQLite's `Makefile.msc` for `.target_source`. In step 5, [`:SQLITE_BUILD`][build-script] passes the complete `EXTRA_SRC` list and any extra makefiles to NMake. In the four-module example with hooks disabled, `STATIC_RULES` is empty.

The driver changes back to `%BUILDDIR%` for the two NMake calls. SQLite's `Makefile.msc` comes first, so each fragment can use its target names and compiler macros. The excerpt shows the handoff, including the intervening export step and the caller's requested targets in `%*`.

```cmd
cd /d "%BUILDDIR%" || exit /b !ERRORLEVEL!
nmake /nologo "EXTRA_SRC=%EXTRA_SRC%" "TOP=%SQLITEDIR%" /f "%SQLITE_MAKEFILE%" %STATIC_RULES% sqlite3.def
if not "%ERRORLEVEL%"=="0" exit /b %ERRORLEVEL%
call :SQLITE_EXPORTS
if not "%ERRORLEVEL%"=="0" exit /b %ERRORLEVEL%
nmake /nologo "EXTRA_SRC=%EXTRA_SRC%" "TOP=%SQLITEDIR%" /f "%SQLITE_MAKEFILE%" %STATIC_RULES% %*
if not "%ERRORLEVEL%"=="0" exit /b %ERRORLEVEL%
```

1. The first call requests `sqlite3.def`, which depends on `libsqlite3.lib`.
2. [`:SQLITE_EXPORTS`][build-script] captures the output of `dumpbin /linkermember:2 libsqlite3.lib` and passes it to [`generate_exports.tcl`][export-tool]. The generator reads standard input and writes standard output, so it needs no file replacement helper. If the generated list lacks `sqlite3_open`, the build stops. Otherwise, the driver replaces `sqlite3.def`. The SQLite forum discussion of [Windows exports with `EXTRA_SRC`][forum] explains why the build controls this list.
3. The second call builds the requested targets. The driver then runs `lib.exe` for the target architecture to recreate the DLL import library `sqlite3.lib`.

The integration covers the normal amalgamation, library and shell targets. Utility targets can have independent link commands. [Exports and import library][exports]

#### How NMake links the static objects

When Vec1 is enabled, its hook supplies the following inputs to both NMake calls.

| Input | Action in the [Vec1 hook][vec-msvc-hook] |
| --- | --- |
| Dispatcher | Set `STATIC_EXTRA=1` to request the [shared dispatcher](#which-files-go-where). |
| Compiler guard | Append `-DSQLITE_ENABLE_VEC1` to `OPT_XTRA` so the dispatcher calls `sqlite3Vec1Init`. |
| Object selection | Set `VEC1_OBJS` to `vec1-dispatch.lo vec1-avx2.lo` or `vec1-only.lo` according to the [selected mode](#choosing-a-vec1-mode). |
| Librarian and linker inputs | Append the selected objects with `set "TLIBS=%TLIBS% %VEC1_OBJS%"`, preserving the caller's inputs and earlier hooks' objects. |
| NMake rules | Append the fragment with `set STATIC_RULES=%STATIC_RULES% /f "%TOOLDIR%\vec1.msc"`. Each static hook contributes its own `/f` argument. |

[`vec1.msc`][vec-msc] adds `$(VEC1_OBJS)` as prerequisites of `libsqlite3.lib`, `$(SQLITE3DLL)` and `$(SQLITE3EXE)` and supplies the compilation recipes. These prerequisites tell NMake which objects to build first. In [`Makefile.msc`][makefile], the librarian and both link commands receive the objects through `TLIBS`. The normal shell build compiles its own copy of `sqlite3.c`, so adding the objects only to the archive would leave the shell's dispatcher calls unresolved.

### Building the selected `ext/misc` modules

For the CSV and Series walkthrough, start in a fresh x86 or x64 MSVC developer prompt in the directory containing `sqlite_msbuild.bat`. Follow the [driver precautions](#before-running-the-driver) and use a clean build base.

```cmd
set "USE_ICU=0"
set "SQLITE_EXTRA=1"
set "USE_EXTRAS=0"
sqlite_msbuild.bat
```

The driver enables ZLIB for the 15 selected `ext/misc` modules and skips all extension hooks. This build requires no ICU or Conda installation. After a successful build, you can [inspect CSV and Series in isolation](#patching-csv-and-series-in-isolation) or [build the library client and run the join](#building-a-client-for-the-packaged-libraries). Skip the InfoSchema inventory for this configuration.

### Full Windows build

Start in the directory containing `sqlite_msbuild.bat` with a fresh x86 or x64 developer prompt and the matching Conda installation with ICU. Review the [driver precautions](#before-running-the-driver), including the full launcher's environment access.

#### Preparing the inventory prompt

For the full build, the four-project control or the default DLL check, clear these three startup overrides in the prompt you will use for verification. InfoSchema will use its default activation, schema name and suffix.

```cmd
set "SQLITE_OMIT_INFOSCHEMA_AUTOACTIVATE="
set "SQLITE_INFOSCHEMA_NAME="
set "SQLITE_INFOSCHEMA_SUFFIX="
```

#### Running the full launcher

The [full launcher][full-launcher] enables all four project extensions and sets `SQLITE_ENABLE_VEC1=1`. It preserves an explicit `VEC1_AVX2` selection. `cmd /d /c` confines the launcher's settings to a child process. The shell runs only if the launcher succeeds.

```cmd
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

Review the [driver precautions](#before-running-the-driver). Use a clean build base and a fresh x86 or x64 developer prompt in the directory containing `sqlite_msbuild.bat`. These switches disable the `ext/misc` stage, ICU, ZLIB and the four project hooks. Use the driver directly because the [full launcher][full-launcher] would override the hook selections.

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

In this configuration, `EXTRA_SRC` contains only `misc_ext_init.c`. The dual build produces two objects and selects the implementation at runtime. For a scalar-only comparison, repeat the example in a separate clean base, replacing `set "VEC1_AVX2=1"` in the block with `set "VEC1_AVX2=0"`. The scalar build produces one object with no AVX2 bridge. For either mode, skip the InfoSchema inventory and go directly to the [live Vec1 checks](#verifying-vec1) and [symbol checks](#windows-archive-and-dll-symbols).

### Building without Vec1

#### Four project extensions without Vec1

This control checks which extensions the dispatcher selects when Vec1 is disabled. Follow the [driver precautions](#before-running-the-driver) and use a clean build base with a fresh MSVC developer prompt, matching Conda ICU and no inherited build overrides. The driver defaults enable ICU, the `ext/misc` stage and all four project extensions.

[Clear the InfoSchema startup overrides](#preparing-the-inventory-prompt), then run the driver directly. The full launcher would re-enable Vec1 and environment access.

```cmd
set "SQLITE_ENABLE_VEC1=0"
set "SQLITE_ENABLE_ENVIRON=0"
sqlite_msbuild.bat
```

The [packaged DLL probe](#checking-environment-access-and-binary-path-reporting) should return `0|0` even with InfoSchema active. The separate `SQLITE_ENABLE_ENVIRON=0` setting disables both environment access and binary path reporting.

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

A filter limited to `WHERE name IN ('icuex','infoschema','pblob','regexpmatches')` checks only the amalgamated subset. It gives the same result in the full build. Verify a [stock count of 15](#checking-the-stock-selection) and confirm that [both Vec1 interface lookups](#interface-lookups-for-every-configuration) return no rows, then exit with `.quit`.

#### All harness extensions disabled

For a negative control, start in a fresh matching developer prompt with a separate clean build base. Use the unmodified harness or disable any additional hooks, for example with `set "SQLITE_ENABLE_DEMO=0"` for Demo. Follow the [Vec1-only example](#a-vec1-only-build-on-windows) with `set "SQLITE_ENABLE_VEC1=0"` in place of `set "SQLITE_ENABLE_VEC1=1"`. Leave `USE_EXTRAS=1` so the driver calls each bundled hook and each returns without contributing an extension.

In the build log, look for a `Processing` line from [`:EXTRA_SRC_THIRD`][build-script] for each of `sqlite_ext_icuex.bat`, `sqlite_ext_infoschema.bat`, `sqlite_ext_pblob.bat`, `sqlite_ext_regexpmatches.bat` and `sqlite_ext_vec1.bat`. The disabled Vec1 hook returns silently. Setting `USE_EXTRAS=0` skips discovery and can give the same binary results without those log entries.

This configuration has no InfoSchema. [Build the library client](#building-a-client-for-the-packaged-libraries) for this package and check the dispatcher option.

```cmd
out\bin\check-modules.exe "SELECT sqlite_compileoption_used('EXTRA_AUTOEXT');"
```

Expect `0`. Then check that [both Vec1 interface lookups](#interface-lookups-for-every-configuration) return no rows and that [neither the archive nor the DLL](#windows-archive-and-dll-symbols) exposes a Vec1 initializer. Absence of Vec1 alone cannot establish that the dispatcher is absent. The `ext/misc` build, for example, has a dispatcher and no Vec1.

### Rebuilding after a change

When the [`.target_source` recipe][makefile] runs, it recreates `tsrc`. If the stamp is up to date, requesting the target can leave the existing tree in place. Replacing `out\cache\sqlite.zip` alone also leaves a completed extraction in place. If an old snapshot lacks `ext\vec1\vec1.c`, refresh the archive and extracted tree together. If the adapter rejects a changed source layout, compare the new initialization and CPU-detection code with [the adapter's expected fragments][vec-adapter].

The [upstream NMake rule][makefile] passes `$(EXTRA_SRC)` to the amalgamation generator as arguments. It omits those files from the prerequisites of `sqlite3.c`. A changed `tsrc\misc_ext_init.c` can therefore leave an old dispatcher in the amalgamation. Compiler switch changes can also leave old objects in place.

- **Only a separately compiled implementation changed.** Rerun the driver. The extension's fragment tracks its source and header prerequisites and the targets that consume its objects.
- **The dispatcher, an appended source or a bundled header changed in the same configuration.** Refresh the affected cached or extracted inputs, move `out\build` aside and rerun the driver. Edits made only in `tsrc` can be lost during staging. Check the regenerated `sqlite3.c` for the intended guard and call.
- **Hook selection, architecture, compiler settings, dependencies or the SQLite snapshot changed.** Use a separate clean build base. To reset the same base, retain needed artifacts and move its generated `out` directory aside.

With `sqlite_msbuild.bat clean`, the driver still builds and replaces `sqlite3.def` before forwarding `clean` to the last NMake invocation. SQLite's [clean rule][makefile] removes the DEF file. The driver's [next `lib.exe /def` command][build-script] can then fail because its input is missing. The caches and staged dependencies remain, and an older package may still be present.

The SQLite source ID alone cannot identify appended sources. When [recording a build][recovery], include the harness and extension sources, dependency versions, target, toolset and effective compiler options.

## 7. Verifying the build

Verify each binary you distribute on its own fresh connection. The shell, packaged DLL and statically linked client can expose different registrations. The compiler settings, generated name list, linked objects and SQL interfaces answer different questions.

| Question | Check | Limitation |
| --- | --- | --- |
| Was the dispatcher configured? | `sqlite_compileoption_used` or `pragma_compile_options` | The option alone says nothing about individual guards. |
| Which names were selected? | `information_schema.autoexts` with InfoSchema active | The compiled list cannot establish that a call succeeded. |
| Does the connection expose the interface? | Module and function inventories, then functional SQL | The shell can register a stock module on its own. |
| Which symbols are present, and can a client link and run? | Archive symbols, DLL exports and separate clients | An export alone does not establish SQL registration. |
| Which implementation ran? | `vec1_info()` and a known-distance calculation | A scalar result can come from either build mode. |

### Building a client for the packaged libraries

In the MSVC developer prompt, work from the directory containing `sqlite_msbuild.bat`. On x86 and x64, inspect `dumpbin /exports out\bin\sqlite3.dll` for the expected names. The [export generator][export-tool] accepts C names with an alphanumeric prefix followed by an underscore and names matching `sqlite3[0-9A-Za-z]+Init`, including `sqlite3ExtraAutoExtInit`. It strips optional x86 decoration, so `_sqlite3_open` and `sqlite3_open` both yield `sqlite3_open`. Export generation fails if that name is missing. [Exports and import library][exports]

The [plain C client][c-client] accepts one SQL string and opens a fresh in-memory database without the shell's startup calls. The source lives under `Current/GCC/tests` and builds with MSVC. For any packaged configuration, save the source as `client.c` in the harness directory. Use the matching toolchain to build the client alongside the DLL under test.

```cmd
cl /nologo /std:c11 /Iout\include client.c out\lib\import\sqlite3.lib /Feout\bin\check-modules.exe
```

The DLL client links against `out\lib\import\sqlite3.lib` and loads the packaged `sqlite3.dll` at runtime. Rebuild the client after collecting a new distribution because collection clears `out\bin`. Pass each SQL sequence on one line as a single double-quoted argument. Statements that need the same connection must share that argument.

To build a static client, link `out\lib\static\libsqlite3.lib` and the [matching dependency libraries][static-link]. The default full build requires `out\sqlite\compat\zlib\zlib.lib` plus `icuuc.lib` and `icuin.lib` from `out\sqlite\compat\icu\lib64` on x64 or `out\sqlite\compat\icu\lib` on x86. Keep the corresponding ICU runtime DLLs available. The default ZLIB link is static. Omit the inputs for disabled dependencies.

### Checking stock modules in a library connection

For any library built with the `ext/misc` stage enabled, including the full build, use the [library client](#building-a-client-for-the-packaged-libraries) to look up CSV and Series.

```cmd
out\bin\check-modules.exe "SELECT name FROM pragma_module_list WHERE name IN ('csv','generate_series') ORDER BY name;"
```

Expect `csv` and `generate_series`. Their build inventory names are `csv` and `series`.

The join uses a temporary table, so both statements must run on the same connection. CSV supplies `c0` and `c1`, and Series supplies the two values.

```sql
CREATE VIRTUAL TABLE temp.sample USING csv(data='alpha,42');
SELECT c0, c1, value
FROM sample CROSS JOIN generate_series(1, 2, 1)
ORDER BY value;
```

Run both statements in one invocation from the same prompt.

```cmd
out\bin\check-modules.exe "CREATE VIRTUAL TABLE temp.sample USING csv(data='alpha,42'); SELECT c0, c1, value FROM sample CROSS JOIN generate_series(1, 2, 1) ORDER BY value;"
```

| c0 | c1 | value |
| --- | --- | ---: |
| alpha | 42 | 1 |
| alpha | 42 | 2 |

In a Linux control build with both sources present, `SQLITE_ENABLE_CSV=0` was defined and `SQLITE_ENABLE_SERIES` was undefined. The CSV guard passed because it uses `#ifdef`. The shell still returned both rows above. A C client using the same build saw only `csv` in the module query and reported `no such table: generate_series` for the join. A successful shell query alone cannot establish where Series was registered.

### Checking the dispatcher and InfoSchema

**If the database fails to open**, no SQL probe can run. During automatic activation, InfoSchema can fail to initialize if the schema name or view suffix is invalid. Record the error and the three [startup settings][startup]. Keep the original prompt intact and try the same binary in a separate [prompt with the defaults](#preparing-the-inventory-prompt).

Once the database opens, choose which connection to inspect. The [full Windows command](#running-the-full-launcher) closes its shell connection after printing the results.

- **Reproduce the failure.** Start `out\bin\sqlite3.exe -init NUL -list -noheader :memory:` in the same prepared prompt and repeat the failing query. This opens a new connection with the same startup settings.
- **Inspect one specific connection.** Include the probes before the failing statement in the original shell invocation, or run the whole sequence interactively from the outset. A later process cannot inspect a closed connection.

For an exact check of the C identifier, compare the complete option string using binary collation. [SQLite's `sqlite3_compileoption_used()`][main-c] ignores case and checks that the next character is outside the identifier. It accepts `sqlite3extraautoextinit` in the full build's `sqlite_compileoption_used()` query even though C distinguishes it from `sqlite3ExtraAutoExtInit`. The following query requires the literal spelling and should return `1`.

```sql
SELECT EXISTS (
    SELECT 1 FROM pragma_compile_options
    WHERE compile_options = 'EXTRA_AUTOEXT=sqlite3ExtraAutoExtInit' COLLATE BINARY
) AS dispatcher;
```

#### Diagnosing a missing `autoexts` view

If the [dispatcher check in the full build](#running-the-full-launcher) returns `1` but the inventory query reports `no such table: information_schema.autoexts`, run both probes on the connection you are diagnosing. In a one-shot invocation, put them before the failing statement.

```sql
SELECT EXISTS (SELECT 1 FROM pragma_function_list WHERE name = 'isa') AS has_isa;
SELECT name FROM pragma_database_list ORDER BY seq;
```

- If `has_isa` is zero, check the InfoSchema hook, its guard and the SQLite binary the client is using.
- If InfoSchema is already active, find its attachment in `pragma_database_list`. Automatic activation uses the startup settings. Calling `isa()` again leaves the active schema name and view suffix unchanged.
- If startup activation was suppressed, the first successful call to `isa` on this connection determines the names. `SELECT isa();` uses `information_schema` and unsuffixed view names, even when the environment specifies `meta` and `_alt`. To use those names, run `SELECT isa('meta', '_alt');` instead.
- For the default attachment, run `SELECT name FROM information_schema.sqlite_schema WHERE type = 'view' ORDER BY name;`. For a custom attachment such as `meta`, use `meta.sqlite_schema` in that query. Look for `autoexts` or its suffixed name, such as `autoexts_alt`, in the result.
- If the view is missing from the active schema, check the cached InfoSchema version and the position of `misc_ext_init.c` relative to `infoschema.c`. An older build or reversed source order can leave other views working.

#### Checking the stock selection

For the full build or the [four-project-extension control](#four-project-extensions-without-vec1), run this optional query with InfoSchema active under its default name and suffix. Keep the [same startup settings](#preparing-the-inventory-prompt) and work in the build base under test. Start `out\bin\sqlite3.exe -init NUL -list -noheader :memory:` if the shell has exited.

```sql
SELECT count(*) AS selected_stock,
       count(*) FILTER (WHERE name = 'vec1') AS has_vec1
FROM information_schema.autoexts
WHERE name IN ('compress','csv','decimal','fuzzer','noop','prefixes','regexp',
               'remember','rot','series','sha','shathree','sqlar','uint','uuid','vec1');
```

The count covers the SQLite-supplied extensions selected through the dispatcher. The filter excludes the four project extensions and the [built-ins that InfoSchema adds](#infoschema-and-the-compiled-extension-list). Expect `16|1` in the full build and `15|0` in the control without Vec1. A result of `15|1` means Vec1 is present and one of the 15 selected `ext/misc` extensions is missing.

The [inventory][infoschema-src] contains distinct names, so the scalar and AVX2 implementations of Vec1 count as one extension. The [`ext/misc` sources][stock] `rot13.c` and `sha1.c` contribute `rot` and `sha`. The [CSV and Series example](#checking-stock-modules-in-a-library-connection) tests two representative interfaces on a library connection.

#### Checking environment access and binary path reporting

Use the [DLL client](#building-a-client-for-the-packaged-libraries) for the package under test. Choose the startup settings before opening the connection.

- **Checking the package defaults.** In a fresh MSVC prompt, [clear the three InfoSchema startup overrides](#preparing-the-inventory-prompt).
- **Diagnosing an existing configuration.** Keep the settings that produced the symptom. Clearing the overrides can re-enable automatic activation and hide the problem.

Run the following command in that prompt. It checks for both optional interfaces without reading any environment values. If opening the connection fails, start with the [connection checks](#checking-the-dispatcher-and-infoschema).

```cmd
out\bin\check-modules.exe "SELECT EXISTS(SELECT 1 FROM pragma_module_list WHERE name='infoschema_environ'), EXISTS(SELECT 1 FROM pragma_function_list WHERE name='infoschema_sqlite_path' AND narg=0);"
```

The first column tests for the `infoschema_environ` module, which [InfoSchema][infoschema-src] registers during activation. The second tests for the zero-argument function `infoschema_sqlite_path()`. When compiled in, the function is registered during initialization even if automatic activation is disabled.

| Result | Interpretation |
| --- | --- |
| `1\|1` | Expected with the full MSVC launcher and successful activation. Both interfaces are present. |
| `0\|0` | Expected when the InfoSchema hook omits `SQLITE_ENABLE_ENVIRON`. This is also the result if InfoSchema itself is absent. |
| `0\|1` | The path function is present. Check whether automatic activation was suppressed, for example by `SQLITE_OMIT_INFOSCHEMA_AUTOACTIVATE=1` in the client's environment. |
| `1\|0` | Unexpected with these hooks. Check the loaded DLL and the registration of both interfaces. |

If InfoSchema is required, use the [missing-view checks](#diagnosing-a-missing-autoexts-view) in `check-modules.exe` to confirm that the DLL registers `isa` and locate the views. Even a result of `1|1` leaves the schema name and suffix unknown. With automatic activation, query `information_schema.functions` with default names, `meta.functions` with `SQLITE_INFOSCHEMA_NAME=meta` alone, or `information_schema.functions_alt` with `SQLITE_INFOSCHEMA_SUFFIX=_alt` alone.

For `0|1`, confirm that `isa` exists, then activate InfoSchema and repeat the probe **in one invocation**. Each call to `check-modules.exe` opens a fresh connection, so put any view queries in the same argument after the activation call. Query `information_schema.functions` after the no-argument call below, or `meta.functions_alt` if you use `SELECT isa('meta', '_alt');` instead.

```cmd
out\bin\check-modules.exe "SELECT isa(); SELECT EXISTS(SELECT 1 FROM pragma_module_list WHERE name='infoschema_environ'), EXISTS(SELECT 1 FROM pragma_function_list WHERE name='infoschema_sqlite_path' AND narg=0);"
```

On success, `SELECT isa()` prints `NULL`. With both interfaces compiled in, the next row should be `1|1`. If the result remains mixed, check the DLL and its build options.

If the function lookup returned zero, skip the next query. Calling an absent function fails at statement preparation. Otherwise, pass the SQL to `check-modules.exe` as one argument on one line. If automatic activation is disabled, prepend `SELECT isa();` in that same argument. With both interfaces present, expect `1` and the path of the binary containing SQLite.

```sql
SELECT EXISTS (
    SELECT 1 FROM pragma_module_list WHERE name = 'infoschema_environ'
) AS has_environ,
infoschema_sqlite_path() AS sqlite_path;
```

The default shell embeds SQLite and registers some stock modules itself. Its path normally identifies `sqlite3.exe`. The DLL client should identify the packaged `sqlite3.dll`. The [path function][infoschema-src] reports the loader's spelling, which can be relative. If image metadata is unavailable, the registered function can return SQL `NULL`.

### Using a registered virtual table in a view

Run `PRAGMA trusted_schema;` on the connection that will query the view. SQLite's [library default][trusted-build] is `ON`. The compiler option `-DSQLITE_TRUSTED_SCHEMA=1` makes that default explicit. In normal mode the shell's [`open_db()`][shell] turns it `OFF`, so a fresh shell and an application linked to the same build can report different values. The application can change its own setting with the [pragma][trusted-pragma] or `SQLITE_DBCONFIG_TRUSTED_SCHEMA`.

[InfoSchema][infoschema-src] marks its helper modules with `SQLITE_VTAB_INNOCUOUS`. With `PRAGMA trusted_schema=OFF`, the public view `information_schema.functions` can still read `infoschema_functions`, so the [`abs` query](#running-the-full-launcher) returns `abs|1`. The same flag on `infoschema_environ` explains the [full launcher's environment access warning](#before-running-the-driver). Check whether the module is enabled with the [DLL probe](#checking-environment-access-and-binary-path-reporting).

The `autoexts` view reads a constant JSON5 array through SQLite's `json_each()`, which is usable with schema trust off. There is no `infoschema_autoexts` module. Check the view in `information_schema.sqlite_schema` or query it directly.

### Verifying Vec1

In CMD, start `out\bin\sqlite3.exe -init NUL -list -noheader :memory:` from the matching harness directory or use the shell already open for that build. Run the SQL there first, then repeat it through a [client linked to the library you intend to ship](#building-a-client-for-the-packaged-libraries). These queries work without InfoSchema.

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

In a matching MSVC developer prompt, change to the harness's `tests` directory. Choose the [smoke tests][vec-fast] for quick feedback or the [four native builds][vec-slow] to check the complete toolchain. The commands are independent.

```cmd
python -m pytest -q -rs test_vec1.py
python -m pytest -q -rs test_vec1_slow.py
```

The first file checks the adapter, staging, hook selection and build rules, including the native hook cases. The second needs `out\cache\sqlite.zip` under the harness root, `cl`, `nmake`, `dumpbin` and a temporary path without spaces. Check the [skip reasons][native-tests]. If necessary, give pytest an empty, disposable directory with `--basetemp`.

The four builds cover dual Vec1 alongside a second static hook, scalar-only Vec1, disabled Vec1 and the second hook alone. The test creates the second hook and its `alpha.c` source in a private harness copy. In the last case, it removes `sqlite_ext_vec1.bat` and `tool\vec1.msc` from that copy. The driver still builds the second extension, whose `alpha_probe()` returns `42`.

The tests check inherited `TLIBS` inputs, object selection, archive symbols, the DEF and SQL results in the shell. They also run `dumpbin /exports` on the DLL, require `sqlite3_open`, check the selected initializers and exclude `sqlite3Vec1InitAVX2`. Use the [manual symbol checks](#windows-archive-and-dll-symbols) to inspect your own package.

The static and import-library clients each open two fresh connections. Between them, the test program calls `sqlite3_reset_auto_extension()`. The second connection should still receive the compiled-in registrations.

#### Optional Linux archive and runtime checks

Use a fresh Bash session in the directory containing `sqlite_build.sh`. Clear inherited build overrides. The GCC package check queries `information_schema.functions`, so the subshell below also clears the three [InfoSchema startup overrides][startup] for this run. Give each configuration a dedicated, writable [output root][gcc-root] whose resolved path contains no spaces. The [GCC guide][gcc-client] shows how to link both shared and static clients.

> [!WARNING]
> On systems with APT or DNF, the full build's [dependency helper][gcc-deps] can install `pkg-config` and missing ICU and zlib development packages. It uses `sudo` for non-root users and can refresh the APT package index. To prevent the build from installing packages, prepare the dependencies in advance and ensure `pkg-config` can find `icu-i18n`, `icu-uc` and `zlib`.

A failed build can leave the previous package available under the same output root. Run the whole block as a standalone Bash subshell. The `-e` option stops the subshell if the build fails. With `pipefail`, a failure in `ar` or `nm` also stops the subshell even if `grep` finds a match. The options stay local to the subshell.

```bash
(
  set -e -o pipefail
  unset SQLITE_OMIT_INFOSCHEMA_AUTOACTIVATE SQLITE_INFOSCHEMA_NAME SQLITE_INFOSCHEMA_SUFFIX
  root=./out
  OUT_DIR="$root" ./sqlite_build.sh --preset full
  "$root/bin/sqlite3" -batch -init /dev/null :memory: \
      "SELECT vec1_info(), vec1_cos_distance(vec1_from_json('[1,0]'), vec1_from_json('[0,1]'));"
  ar t "$root/lib/libsqlite3.a" | grep '^vec1-'
  nm -g --defined-only "$root/lib/libsqlite3.a" | grep sqlite3Vec1Init
)
```

For a scalar comparison, repeat the **whole block** with `root=./out-scalar` and replace the build command with `VEC1_AVX2=0 OUT_DIR="$root" ./sqlite_build.sh --preset full`. Check the [GCC mode selection][gcc-mode] first. On a target where the hook defaults to scalar, both runs produce a scalar build.

Compare the archive members with the [GCC object names](#optional-comparison-with-the-linux-build). Both modes provide one dispatcher entry, `sqlite3Vec1Init`. Only the dual archive also contains the internal bridge `sqlite3Vec1InitAVX2`. A successful `grep` establishes only that at least one line matched.

**Optional scalar build for Conda.** To test the scalar build from Python, follow the [wrapper's installation precautions and command block](#optional-linux-wrapper). Keep the `unset` command and replace the last two commands inside the subshell. Build with `VEC1_AVX2=0 OUT_DIR=./out-scalar-conda ./sqlite_build_conda.sh --preset full`, then run the [Python check](#checking-the-python-connection) with `./out-scalar-conda/conda/bin/python check_sqlite.py`. Environment switches override the GCC preset defaults.

## 8. Conda and extension testing

### Use custom SQLite in a Conda environment

Conda Python's `sqlite3` normally loads the environment's SQLite shared library. The Windows procedure replaces the DLL used by the selected interpreter. The [optional Linux wrapper](#optional-linux-wrapper) prepares its own Conda prefix. In either case, match the interpreter's architecture and expected SQLite ABI and make the runtime dependencies available to the loader.

#### Windows DLL replacement

Activate the dedicated Conda installation you intend to update. Before installing the DLL, decide whether every process that loads it should allow [environment access and binary path reporting](#before-running-the-driver). A direct build can inherit a previous launcher's settings if you ran that launcher in the same prompt.

Run the [packaged DLL check](#checking-environment-access-and-binary-path-reporting) first. Require `0|0` if both optional interfaces must be absent. If you need InfoSchema, also confirm that `isa` is registered and that a metadata view works after activation. The full launcher with successful activation should give `1|1`. [Windows replacement procedure][conda-msvc]

1. From the directory containing `sqlite_msbuild.bat`, run the [DLL path helper][dll-path] with `"%CONDA_PREFIX%\python.exe" tool\sqlite3_dll_path.py`. Continue only if it reports `%CONDA_PREFIX%\Library\bin\sqlite3.dll`. An interpreter with SQLite embedded cannot be switched by replacing this file.
2. Run `dumpbin /dependents out\bin\sqlite3.dll`. For an ICU-enabled build, check the named ICU DLLs and matching data DLL in `%CONDA_PREFIX%\Library\bin`. Updating Conda can change the available version without refreshing the staged ICU copy. The [preflight architecture check][msbuild] alone cannot establish that the required runtime version is present.
3. Close processes using the DLL. Rename the original to an unused backup name before copying `out\bin\sqlite3.dll` into its place. Renaming protects any hard link to Conda's package cache from an in-place overwrite.
4. Repeat `"%CONDA_PREFIX%\python.exe" tool\sqlite3_dll_path.py` after replacement. Use the same interpreter in a fresh process to run a [build-specific query](#checking-the-python-connection). Accept the replacement only if the interpreter loads the intended DLL and the required features return the expected results.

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

The full Windows build should print `('abc',)` followed by the SQLite DLL path. The default GCC full build prints only `('abc',)` because its InfoSchema hook leaves path reporting off. If `('abc',)` is missing from either build's output, check ICUex.

The path function identifies the host SQLite binary even when InfoSchema is loaded separately. A relative path reflects the loader's spelling. Python prints `None` if the function returns SQL `NULL` because image metadata is unavailable. [SQLite binary path][sqlite-path]

For a Windows build with path reporting enabled, compare the path returned by `infoschema_sqlite_path()` with the path that `tool\sqlite3_dll_path.py` reports for this interpreter. If the Python check finishes without a path line, `has_path` was `0`. Compare that result with the second column of the [packaged DLL probe](#checking-environment-access-and-binary-path-reporting). A `1` there means the copy in `out\bin` exposes the function. Use the helper to identify the DLL Python actually loaded. If both lookups return `0`, check the InfoSchema hook and `SQLITE_ENABLE_ENVIRON`.

#### Optional Linux wrapper

The [Conda wrapper][conda-wrapper] uses Conda Bootstrap to create or reuse `$OUT_DIR/conda`, independently of the active prefix. The calling shell supplies the native toolchain and dependency search paths. Choose a dedicated, writable [output root without spaces][gcc-start] and save any managed build outputs you need.

> [!WARNING]
> The native build can install missing [system dependencies][gcc-dependencies] on APT and DNF systems. For non-root users it runs package operations under `sudo`. It can also refresh the APT package index. To avoid automatic installation, make sure `pkg-config` can find `icu-i18n`, `icu-uc` and `zlib` before running the wrapper.

After preparing the prefix, the wrapper removes the `bin` publication link and `build` directory under the selected root. It keeps the sources and download cache, then rebuilds and publishes the requested preset. This example uses `./out-conda` to preserve the native package in `./out`.

Start in the directory containing `sqlite_build_conda.sh` with a fresh Bash session and clear inherited build overrides. Save the [Python check](#checking-the-python-connection) as `check_sqlite.py` in that directory. The subshell clears the [InfoSchema startup overrides][startup] so the package check can query the default views. Run Python inside the same subshell to keep those defaults when it opens a new connection.

```bash
(
  set -e
  unset SQLITE_OMIT_INFOSCHEMA_AUTOACTIVATE SQLITE_INFOSCHEMA_NAME SQLITE_INFOSCHEMA_SUFFIX
  OUT_DIR=./out-conda ./sqlite_build_conda.sh --preset full
  ./out-conda/conda/bin/python check_sqlite.py
)
```

Once the native package is published, [`install_conda_sqlite`][conda-wrapper] replaces the real file behind `lib/libsqlite3.so.0` by rename, preserving symlinks and package-cache hard links. `verify_conda_sqlite` checks which library the prefix's Python actually mapped and compares its bytes with the build. If that verification fails, the wrapper restores the previous Conda library. The new native package remains published. [GCC setup and verification][conda-gcc]

The last command runs the example with the interpreter under `$OUT_DIR/conda/bin` and the verified `lib/libsqlite3.so.0` in that prefix. With `OUT_DIR` unset, the wrapper defaults to `./out` and the interpreter is `./out/conda/bin/python`. To repeat the default check later, run the `unset` and Python commands together in a new subshell. The calling shell retains its original settings for diagnosis.

### Alphabet and CTD in the extension template

Use a separate Windows checkout of [SQLiteExtensionTemplate][template] for these examples. The [Alphabet hook][alphabet-hook] stages an extension whose initializer registers `alpha_string()` and the `letters` and `digits` virtual tables. The [CTD hook][ctd-hook] adds plain C routines for direct tests. CTD has no SQLite initializer and contributes no name to `SQLITE_AUTOEXT_LIST`.

Both hooks use [the staging helper][template-stage] and supply their local headers with `--header`. Alphabet pairs `ALPHABET` with `alphabet.c`, so the [initializer patcher][template-patcher] checks `sqlite3AlphabetInit` and adds its guarded call to the dispatcher. CTD pairs `--plain` with `ctd.c`, so the helper copies and bundles it without invoking the patcher. In a [CTD-only build][template-ctd-only], `EXTRA_SRC` contains just `ctd.c` and `sqlite_compileoption_used('EXTRA_AUTOEXT')` returns `0`.

Before populating the cache, decide whether to build Alphabet and CTD alone or include the selected `ext/misc` modules. Use **a separate build base** for each configuration, architecture or dependency installation. Headers and libraries live outside `out\build`, and the CFFI builder copies runtime binaries beside the wrapper under `alphabet\src\alphabet`.

Match the cached C sources and headers to the checkout used by the CFFI builder. The hooks reuse cached files and fetch missing files from `main`. If the cache and the local API catalogues differ, the DLL and wrapper can have incompatible declarations.

To [populate the cache][template-cache] from your checkout, run these commands in CMD at the template repository root. In a batch file, use `%%F` in place of `%F`.

```cmd
if not exist "out\cache\SQLiteExtensionTemplate\src" mkdir "out\cache\SQLiteExtensionTemplate\src"
for %F in (alphabet.c alphabet.h alphabet_api.h ctd.c ctd.h ctd_api.h) do copy /y "src\%F" "out\cache\SQLiteExtensionTemplate\src\"
```

Check that all six files copied successfully. When rebuilding local changes in the **same configuration**, move the previous `out\build` aside so NMake regenerates the amalgamation and objects. Keep the seeded cache in place.

Build the configuration you selected for this checkout.

- **Alphabet and CTD only.** Run `cmd /d /c sqlite_msbuild_extra.bat`. The [template preset][template-preset] sets `USE_TEST=1` automatically.
- **Alphabet and CTD with the selected `ext/misc` modules.** Follow the [stock-enabled test configuration][template-build]. Set `USE_TEST=1` explicitly before calling `sqlite_msbuild.bat`. The template driver's defaults leave the C test exports off.

Both builds register Alphabet for [use from Python][template-sql], expose the Alphabet and CTD APIs for [direct C tests](#test-the-c-api-with-cffi-and-pytest) and support the entire test suite.

With the [template DLL selected for Python][test-dll], `SELECT alpha_string('en', 0, 3)` should return `ABC`.

#### Testing a template virtual table in a view

In the SQLiteExtensionTemplate build, Alphabet marks `digits` and `letters` with `SQLITE_VTAB_INNOCUOUS`. Run its view example on a fresh in-memory connection. The query returns `F` with [schema trust off](#using-a-registered-virtual-table-in-a-view). [Alphabet view test][alphabet-view]

```sql
PRAGMA trusted_schema = OFF;
CREATE VIEW main.hex_digits AS SELECT digit FROM digits(16);
SELECT max(digit) FROM main.hex_digits;
```

#### Test the C API with CFFI and pytest

With `USE_TEST=1`, the template DLL exports the Alphabet and CTD functions. The [CFFI build instructions][template-cffi] show how to compile the Python wrapper against those exports.

In CFFI's **out-of-line API mode**, the builder compiles a Python binding against the component headers and links it to the DLL via `sqlite3.lib`. In **ABI mode**, `ffi.dlopen()` opens the library at runtime without a compiler checking the supplied declarations against those headers.

Pytest fixtures supply the compiled binding's `ffi` and `lib` objects, so tests can call the exports directly. The [callback test][callback-test] passes a Python callback and user data to `lib.ctd_apply_callback()`. With inputs 2 and 3 and a weight of 10, the callback computes `2 + 3 * 10`. The test checks `status == lib.CTD_OK` and `result[0] == 32` for the output pointer. [CFFI_Pytest_C_Testing][ctd-cffi] runs this test against standalone `ctd.dll`. The template runs it against CTD inside `sqlite3.dll`, without exposing CTD through SQL.

After building the DLL with the template preset or the stock-enabled test configuration, work from the **SQLiteExtensionTemplate repository root** with an active MSVC toolchain and the template's test dependencies. Use one Windows Python interpreter for both the wrapper build and pytest. Match the component headers (`alphabet.h` and `ctd.h`), their `_api.h` catalogues and the import library to the template DLL built with `USE_TEST=1`. [Select that DLL for the test interpreter][test-dll] before running pytest. The fixtures import `sqlite3` first, so a DLL beside the wrapper cannot replace an already loaded SQLite library.

```cmd
copy /y "src\*.h" "out\include\"
python alphabet\src\alphabet\build_wrapper.py
python -m pytest alphabet\tests\test_cffi_usage_patterns.py
```

Run `python -m pytest alphabet\tests` for the entire suite. Direct C calls check the exported helpers. The SQL tests separately check what SQLite registers when a connection opens.

## 9. Project family and scripts

### Project family

| Project | Source and interfaces |
| --- | --- |
| [SQLite-ICU-MinGW / Current][current] | [Windows/MSVC][msvc] and [Linux/GCC][gcc] build drivers, stock `ext/misc` selections and sibling extension hooks. |
| [SQLiteExtensionTemplate][template] | [Alphabet][alphabet-hook] supplies `alpha_string()`, `letters` and `digits`. [CTD][ctd-hook] supplies C routines. [Template tests](#alphabet-and-ctd-in-the-extension-template) cover SQL through Python's `sqlite3` and both C APIs through CFFI and pytest. |
| [ICUex][icuex] | Adds the `UTF_CI` and `UTF_CI_AI` collations, `str_casefold()` and `str_normalize()`. Uses public SQLite and ICU APIs and supports both built-in and loadable builds. |
| [InfoSchema][infoschema] | [`infoschema.c`][infoschema-src] exposes read-only `information_schema` views. `functions` lists SQL functions, `tables` includes ordinary, virtual and shadow tables in `main`, and `stats` reports database and connection measurements. [`autoexts`](#infoschema-and-the-compiled-extension-list) lists compiled extensions in dispatcher builds. [`SQLITE_ENABLE_ENVIRON`](#checking-environment-access-and-binary-path-reporting) adds `environ`, `infoschema_sqlite_path()` and the `sqlite_path` measurement in `stats`. |
| [PackedBlob][pblob] | `pblob_pack()` and `pblob_unpack()` convert between one-dimensional numeric JSON arrays and packed IEEE binary16 or binary32 BLOBs in either byte order. Uses SQLite's internal JSON routines and FP16 headers. |
| [RegexpMatches][regexpmatches] | `regexp_matches()` and `regexpi_matches()` return successive non-overlapping matches as a JSON array. The module uses SQLite's JSON internals and the regular-expression compiler in `ext/misc/regexp.c`. The latter file must precede `regexpmatches.c` in the same translation unit. |

### Scripts and build rules

| MSVC file | Responsibility |
| --- | --- |
| [`sqlite_msbuild.bat`][build-script] | Selects the stock modules, runs the hooks, places the dispatcher, invokes NMake and the export generator, and collects the artifacts. |
| [`tool/stage_sources.bat`][stage] | Copies a group of sources and headers for one owner, patches guarded extensions, bundles the C sources and publishes definitions and paths on success. |
| [`tool/copy_here.tcl`][copy-here] | Reserves and copies sources and headers. For PackedBlob, `--header-tree-to` reserves and installs `fp16.h` and the `fp16` directory as a pair. |
| [`tool/patch_sqlite_misc_autoext.tcl`][patcher] | Adapts ordinary entry points and writes `misc_ext_init.c` for all selected initializers. |
| [`tool/bundle_staged.tcl`][staged-bundler] | Selects harness mode for all groups. The bundler checks declared headers and rewrites only the selected C roots. |
| [`tool/bundle_extra_src.tcl`][bundler] | Scans and expands the include graph in both modes. Standalone calls with bare filenames also rewrite changed dependencies. |
| [`tool/file_utils.tcl`][file-utils] | Provides path checks, temporary files and replacement recovery for the copy tool, patcher, bundler and Vec1 adapter. It also tracks ownership of staged sources. |
| [`sqlite_ext_vec1.bat`][vec-msvc-hook] | Stages Vec1, runs its adapter and the generic patcher, selects objects, requests the dispatcher and appends link inputs and the NMake fragment. |
| [`tool/patch_sqlite_vec1.tcl`][vec-adapter] | Adapts the upstream initialization and CPU checks and supplies the static entry point. |
| [`tool/vec1.msc`][vec-msc] | Adds object prerequisites to the archive, DLL and shell and defines the per-object compilation recipes. [GCC hook and GNU Make fragment](#optional-comparison-with-the-linux-build) |
| [`tool/generate_exports.tcl`][export-tool] | Reads the archive symbol listing and emits a replacement DEF. |

[current]: https://github.com/pchemguy/SQLite-ICU-MinGW/tree/master/Current/
[msvc]: https://github.com/pchemguy/SQLite-ICU-MinGW/tree/master/Current/MSVC
[gcc]: https://github.com/pchemguy/SQLite-ICU-MinGW/tree/master/Current/GCC
[gcc-guide]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/GCC/README.md
[gcc-hooks]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/GCC/README.md#project-extension-hooks
[gcc-start]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/GCC/README.md#quick-start
[gcc-dependencies]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/GCC/README.md#system-dependencies
[gcc-mode]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/GCC/README.md#choose-a-vec1-mode
[conda-gcc]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/GCC/README.md#use-the-build-from-conda-python
[template]: https://github.com/pchemguy/SQLiteExtensionTemplate
[pblob]: https://github.com/pchemguy/SQLitePackedBlob
[icuex]: https://github.com/pchemguy/SQLiteICUex
[infoschema]: https://github.com/pchemguy/SQLiteInfoSchema
[infoschema-src]: https://github.com/pchemguy/SQLiteInfoSchema/blob/main/src/infoschema.c
[infoschema-hook]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/sqlite_ext_infoschema.bat
[regexpmatches]: https://github.com/pchemguy/SQLiteRegexpMatches
[makefile]: https://github.com/sqlite/sqlite/blob/master/Makefile.msc
[amalgamator]: https://github.com/sqlite/sqlite/blob/master/tool/mksqlite3c.tcl
[main-c]: https://github.com/sqlite/sqlite/blob/master/src/main.c
[regexp-integration]: https://github.com/pchemguy/SQLiteRegexpMatches#integration
[build-script]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/sqlite_msbuild.bat
[patcher]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/tool/patch_sqlite_misc_autoext.tcl
[bundler]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/tool/bundle_extra_src.tcl
[staged-bundler]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/tool/bundle_staged.tcl
[export-tool]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/tool/generate_exports.tcl
[full-launcher]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/sqlite_msbuild_bare_icu_ext_extra.bat
[registry-example]: https://github.com/pchemguy/SQLiteInfoSchema/blob/main/README.md#extension-architecture
[registry]: https://github.com/pchemguy/SQLiteInfoSchema/blob/main/README.md#autoexts-optional
[registry-build]: https://github.com/pchemguy/SQLiteInfoSchema/blob/main/README.md#bundled-sqlite-core
[environment]: https://github.com/pchemguy/SQLiteInfoSchema/blob/main/README.md#enabling-process-environment-access
[sqlite-path]: https://github.com/pchemguy/SQLiteInfoSchema/blob/main/README.md#sqlite-binary-path
[hooks]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#project-extension-hooks
[hook-contract]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#adding-a-hook
[alphabet-hook]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/main/sqlite_ext_alphabet.bat
[alphabet-view]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/main/alphabet/tests/test_virtual_tables.py
[ctd-hook]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/main/sqlite_ext_ctd.bat
[template-preset]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/main/sqlite_msbuild_extra.bat
[template-build]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/main/sqlite_msbuild.md#build-for-the-full-test-suite
[template-cache]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/main/sqlite_msbuild.md#building-local-source-edits
[build-guide]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md
[presets]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#presets
[artifacts]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#packaged-artifacts
[forum]: https://sqlite.org/forum/info/903f721f3e7c0d25
[ext-header]: https://github.com/sqlite/sqlite/blob/master/src/sqlite3ext.h
[csv-source]: https://github.com/sqlite/sqlite/blob/master/ext/misc/csv.c
[pblob-hook]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/sqlite_ext_pblob.bat
[exports]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#exports-and-import-library
[stock]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#stock-sqlite-extensions
[registration]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#post-build-registration-checks
[trusted-build]: https://sqlite.org/compile.html#trusted_schema
[trusted-pragma]: https://sqlite.org/pragma.html#pragma_trusted_schema
[conda-msvc]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#use-sqlite-from-python-in-a-windows-conda-environment
[conda-wrapper]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/GCC/sqlite_build_conda.sh
[gcc-root]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/GCC/tool/build_root.sh
[gcc-deps]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/GCC/tool/dependencies.sh
[template-sql]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/main/README.md#run-sql-tests-with-the-active-python
[template-cffi]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/main/README.md#compile-the-cffi-wrapper-and-run-pytest
[ctd-cffi]: https://github.com/pchemguy/CFFI_Pytest_C_Testing/blob/main/README.md#practical-pytest-and-cffi-patterns
[auto-api]: https://sqlite.org/c3ref/auto_extension.html
[runtime-list]: https://github.com/sqlite/sqlite/blob/master/src/loadext.c
[series-source]: https://github.com/sqlite/sqlite/blob/master/ext/misc/series.c
[shell-generator]: https://github.com/sqlite/sqlite/blob/master/tool/mkshellc.tcl
[stmt-source]: https://github.com/sqlite/sqlite/blob/master/ext/misc/stmt.c
[gcc-register]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/GCC/tool/sources.sh
[file-utils]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/tool/file_utils.tcl
[vec-upstream]: https://github.com/sqlite/sqlite/blob/master/ext/vec1/vec1.c
[vec-adapter]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/tool/patch_sqlite_vec1.tcl
[vec-msvc-hook]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/sqlite_ext_vec1.bat
[vec-gcc-hook]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/GCC/sqlite_ext_vec1.sh
[vec-msc]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/tool/vec1.msc
[vec-mk]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/GCC/tool/vec1.mk
[recovery]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#recovery-and-reproducibility
[startup]: https://github.com/pchemguy/SQLiteInfoSchema/blob/main/README.md#startup-settings
[c-client]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/GCC/tests/client.c
[static-link]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#static-library-vs-import-library
[gcc-client]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/GCC/README.md#link-a-c-client
[callback-test]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/main/alphabet/tests/test_cffi_usage_patterns.py
[test-dll]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/main/README.md#select-the-sqlite-dll-used-by-pytest
[prefixes-source]: https://github.com/sqlite/sqlite/blob/master/ext/misc/prefixes.c
[native-tests]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#harness-tests
[layout]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#directory-layout
[template-patcher]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/main/tool/patch_sqlite_misc_autoext.tcl
[template-stage]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/main/tool/stage_sources.bat
[template-ctd-only]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/main/sqlite_msbuild.md#build-ctd-alone
[stage]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/tool/stage_sources.bat
[copy-here]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/tool/copy_here.tcl
[msbuild]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/msbuild.bat
[dll-path]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/tool/sqlite3_dll_path.py
[vec-fast]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/tests/test_vec1.py
[vec-slow]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/tests/test_vec1_slow.py
[gcc-driver]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/GCC/sqlite_build.sh
[shell]: https://github.com/sqlite/sqlite/blob/master/src/shell.c.in
