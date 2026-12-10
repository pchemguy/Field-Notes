---
urls:
  - https://chatgpt.com/c/6a648dd8-677c-83eb-ae07-14535c01617c
  - https://chatgpt.com/c/6b06fe46-69fc-83ea-ac08-dfcb73d17b8b
---

# Integrating Ordinary Loadable Extensions into the Amalgamation as Auto-Extensions

## Summary

This note documents a Windows/MSVC build pipeline for integrating selected ordinary SQLite loadable extensions from `ext/misc` directly into the SQLite amalgamation and registering them as auto-extensions. An application linked to the resulting library can use their SQL functions, collations and virtual table modules as soon as it opens a connection.

Three parts of the build connect the extension sources to each new database connection.

- `EXTRA_SRC` supplies additional sources to the amalgamation workflow.
- `SQLITE_EXTRA_AUTOEXT` adds a generated aggregate initializer to `sqlite3BuiltinExtensions`.
- Module-specific `SQLITE_ENABLE_*` definitions control which prepared extensions are registered.

Two Tcl utilities prepare the selected extension sources.

- `patch_sqlite_misc_autoext.tcl` converts loadable-extension entry points into core-callable initializers, preserves non-core loadable-extension wrappers, avoids symbol collisions with shell-integrated copies, and generates the aggregate `sqlite3ExtraAutoExtInit()` dispatcher. It also defines `SQLITE_AUTOEXT_LIST` so later sources in the amalgamation can report which extensions the build selected.
- `bundle_extra_src.tcl` recursively expands local header and C-source dependencies so each extra source is self-contained when appended to the amalgamation.

The maintained MSVC batch script obtains SQLite, builds or reuses ZLIB, stages ICU from an active Conda environment, and prepares both stock and project extensions. It builds from a separate directory and collects the executable, libraries, headers and runtime DLLs. The [Windows/MSVC build guide][build-guide] covers the prerequisites and presets. The [Linux/GCC harness][gcc-guide] uses the same Tcl tools. For a worked extension with SQL and C API tests, see [SQLiteExtensionTemplate][template].

These scripts are an experimental use of SQLite's build internals. Their compatibility depends on the SQLite source version being built. The note is intended both as implementation documentation and as a basis for technical review of the use of `SQLITE_EXTRA_AUTOEXT`, the source transformations, and the interaction between modules compiled into both `sqlite3.c` and `shell.c`.

---

A few years ago, I experimented with a customized SQLite build process for integrating selected ordinary loadable extensions from `ext/misc` directly into the amalgamation and registering them as auto-extensions.

My primary target is the native Windows/MSVC build, although I have also used the same general approach with MinGW/MSYS2.

The original process required patching extension sources such as `ext/misc/csv.c`, patching `main.c`, and modifying parts of the build system, including `Makefile.msc` and `mksqlite3c.tcl`. It worked, but maintaining those changes across SQLite updates was unnecessarily cumbersome.

After revisiting the current source tree and build machinery, it appears that the integration can now be performed without modifying SQLite core sources or build files.

Three facilities in the SQLite source tree make this possible.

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

With that definition, the array entry names `sqlite3ExtraAutoExtInit`. Its implementation is supplied through an extra source file, `misc_ext_init.c`. During `openDatabase()`, SQLite passes the new `sqlite3 *db` to each initializer in the array while the return code is `SQLITE_OK`. This is why the extension registers separately on each connection.

This reduces the required customization to preparation of the extension sources themselves. The remainder of the integration can be controlled through the build command line. The original discussion of Windows exports and `EXTRA_SRC` gives some background. [SQLite forum discussion][forum]

## Why the extension sources need preparation

`mksqlite3c.tcl` appends extra sources to the amalgamation after the SQLite core source.

An ordinary `ext/misc` loadable extension is generally written for a different compilation model.

* It includes `sqlite3ext.h`.
* It uses `SQLITE_EXTENSION_INIT1` and `SQLITE_EXTENSION_INIT2` to access the host's SQLite API table.
* It exports an entry point such as `sqlite3_csv_init()`.
* It may include private headers or auxiliary C sources.
* It may also be compiled separately into `shell.c`, creating the possibility of duplicate internal initializer names.

The extension sources therefore need to be adapted before they are passed through `EXTRA_SRC`.

I use two Tcl scripts for this preparation.

1. [`patch_sqlite_misc_autoext.tcl`][patcher] adapts the entry points and writes the dispatcher.
2. [`bundle_extra_src.tcl`][bundler] expands local header and C-source dependencies in the staged files.

My earlier workflow patched the original files under `ext/misc` in the SQLite source checkout. The current harness first runs NMake's `.target_source` target from `out\build`. It then copies the selected modules from `out\sqlite\ext\misc` into `out\build\tsrc` and runs both helpers there with SQLite's `out\build\jimsh0.exe`. The original files in the SQLite checkout are available for comparison with each transformation below. [MSVC build script][build-script]

## `patch_sqlite_misc_autoext.tcl`

The first script converts ordinary loadable-extension entry points into initializers that can be called from the built-in auto-extension registry.

It performs the following operations for each selected module.

### Conditional public-header setup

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

### Static initializer conversion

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

### Preservation of loadable-extension support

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

At this stage the patched CSV source can still be built as an ordinary loadable extension against SQLite's public headers. On Windows the wrapper carries `__declspec(dllexport)`. The separate bundling step below prepares the copy for inclusion in `sqlite3.c` and removes its public-header includes. Use the header-bearing copy for a standalone build.

### Avoiding collisions between `sqlite3.c` and `shell.c`

Some modules may be incorporated into both the SQLite amalgamation and the shell build.

To prevent a non-core copy from defining the same internal initializer as the copy already present in `sqlite3.c`, the script inserts a conditional alias immediately before the initializer.

```c
#ifndef SQLITE_CORE
# define sqlite3CsvInit sqlite3CsvInit_Standalone
#endif
```

The initializer keeps its normal name when compiled as part of the SQLite core. A separately compiled copy receives a distinct symbol name.

This is relevant because `SQLITE_CORE` is defined while building the SQLite library core, but is not generally defined merely because a source is being compiled into the shell.

### Dispatcher generation

After processing the requested modules, the script generates `misc_ext_init.c` in three blocks. The first declares the initializers, the second calls them, and the third makes their names available to later C code.

For each selected module it emits a guarded forward declaration. Here is the declaration for CSV.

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

The generated guards follow the `SQLITE_ENABLE_<NAME>` convention. For a dynamic entry point such as `sqlite3_csv_init`, the guard is derived from `csv`. When only a core initializer is available, the patcher splits its CamelCase name. For example, `sqlite3StmtVtabInit` yields `SQLITE_ENABLE_STMT_VTAB`. These names come from the initializer. In the stock build, the file `rot13.c` uses `SQLITE_ENABLE_ROT`.

This allows the same prepared source set to be used with different build-time module selections. Omitting `SQLITE_ENABLE_CSV` skips its registration even when `csv.c` was appended to the amalgamation. With both guards defined, CSV runs first. If it returns an error, the dispatcher skips Series and returns that error to SQLite's connection-opening code.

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

### Idempotence

The patching operation is intended to be idempotent. On a second pass the patcher recognizes the converted initializer, conditional header block and collision alias. It reuses the existing wrapper.

Successive runs can process different groups of files. The patcher reads each forward declaration together with its original guard from `misc_ext_init.c`. This matters for names containing digits. For example, `sqlite3Json2TextInit` alone cannot tell the patcher whether the guard was `SQLITE_ENABLE_JSON2_TEXT` or `SQLITE_ENABLE_JSON2TEXT`.

The patcher merges entries by initializer name and regenerates all three blocks in the same sorted order. Adding Series on a second pass retains the CSV entry. Repeating either pass gives the same dispatcher contents. To remove registrations between configurations, start with a clean staging tree. [Patcher implementation][patcher]

### Usage

Run the patcher with `tsrc` as its working directory and pass the staged source filenames. It writes `misc_ext_init.c` in that directory. For example, after the stock sources have been copied, run these commands from the harness root.

```cmd
cd /d out\build\tsrc
..\jimsh0.exe ..\..\..\tool\patch_sqlite_misc_autoext.tcl csv.c series.c
```

The patcher reports a missing file or an unrecognized initializer and skips that input. Inspect the generated declarations when adding a module with a different entry-point convention.

## `bundle_extra_src.tcl`

The second script prepares sources that depend on local headers or auxiliary C files.

Extra sources are inserted into the amalgamation as individual source bodies. A module may still contain local includes of this form.

```c
#include "decimal.h"
#include "some_internal_helper.c"
```

Those files must be available when the compiler reaches the appended source. An extension may also depend on the order in which their declarations and definitions become visible.

`bundle_extra_src.tcl` recursively expands such local includes in place. Run it from the same `tsrc` directory after patching. For the two modules above, the invocation is `..\jimsh0.exe ..\..\..\tool\bundle_extra_src.tcl csv.c series.c`.

### Complete include-graph validation

Before changing any file, the script scans the complete reachable local include graph.

* Each command-line target must be a bare `.c` or `.h` filename directly in `tsrc`. Discovered dependencies may be in subdirectories.
* Both `#include "name"` and `#include <name>` resolve relative to the root of `tsrc`, including directives inside nested headers. The bundler expands existing local files at each include site. A valid relative name absent from the staging tree passes through to the compiler. For example, `<unicode/ucol.h>` reaches the ICU include path.
* Absolute include paths and paths that escape the source tree through `..` or a resolved link are rejected.
* The local include graph must be acyclic. On a cycle the diagnostic identifies the chain of files involved.

The scanner recognizes literal include directives across backslash-newline splices, accounts for comments and quoted literals, and scans all conditional branches. Macro-based includes are left for the C preprocessor. A validation error stops the run before the first file is rewritten. [Bundler implementation][bundler]

### Dependency-first expansion

The discovered graph is ordered with dependencies before their includers.

Each included file is therefore fully expanded before its contents are substituted into a parent file.

For example, suppose the staged files contain these directives.

| File | Contents | Processing order |
| --- | --- | ---: |
| `module.c` | `#include "module.h"` | 3 |
| `module.h` | `#include "helper.h"` | 2 |
| `helper.h` | Contains the leaf definitions | 1 |

When `module.h` is inserted into `module.c`, it already contains the expanded contents of `helper.h`. PackedBlob is a practical example. Its hook copies the FP16 include tree into `tsrc` so the bundler can follow includes such as `<fp16/fp16.h>`. [PackedBlob build hook][pblob-hook]

### SQLite public headers

Two bare SQLite public-header names receive special treatment, including when those headers are present in `tsrc`.

```c
#include "sqlite3.h"
#include "sqlite3ext.h"
```

They are replaced with the comment `/* bundle_extra_src: sqlite public header already supplied */`. By the time a staged extension is appended to `sqlite3.c`, SQLite has already supplied the declarations needed in the core build.

### Section boundaries

Expanded files are surrounded by amalgamator-style comments.

```c
/************** Begin file helper.h ******************************************/
/* contents */
/************** End of helper.h **********************************************/
```

This preserves some visibility into the original source structure when inspecting the generated amalgamation. A literal `#pragma once` becomes a comment in the embedded copy. The source header keeps its own pragma.

### File preservation and replacement

The script preserves bytes outside the replaced directives, including mixed line endings and the final-newline state. Lines inserted at an include site use that directive's line ending.

Only files whose contents change are rewritten. For each one, the script writes and closes a temporary sibling before installing it. Under Jim Tcl on Windows it first moves the original to a backup. If installation fails, it tries to restore the original and reports the backup path if restoration also fails. Other supported environments use a forced rename of the staged file. The complete graph is validated up front, but installation proceeds one file at a time. Tracing goes to stderr by default. Set `BUNDLE_EXTRA_SRC_TRACE=0` to suppress it. The scanned and patched counts go to stdout.

## Combined source-preparation sequence

For the modules I currently integrate, the order is significant.

1. Run NMake's `.target_source` target from the build directory. Copy the selected `ext/misc` files into `tsrc` with SQLite's `tool/cp.tcl`. Stage any local headers and helper sources under the names used by their include directives.
2. Run `patch_sqlite_misc_autoext.tcl` on the staged extension entry points. This must happen while the original header prologues are still available to the patcher.
3. Run `bundle_extra_src.tcl` on the staged sources to inline their local dependencies.
4. If the stock stage is enabled, append its prepared sources to `EXTRA_SRC` followed by `misc_ext_init.c`. Set `SQLITE_EXTRA_AUTOEXT=sqlite3ExtraAutoExtInit` and the selected stock guards in `OPT_XTRA`.
5. Run the enabled project hooks in the same staging directory. They update the dispatcher and append their own sources. If only project extensions are selected, prepend the generated dispatcher to those sources and set `SQLITE_EXTRA_AUTOEXT` before invoking NMake.

The order of files in `EXTRA_SRC` controls which definitions each source can see. Two dependencies illustrate why order matters.

- `regexpmatches.c` uses the compiler and internal types from the stock `regexp.c`, so `regexp.c` must come first. Both modules register their own SQL functions. [RegexpMatches integration][regexp-integration]
- `infoschema.c` reads `SQLITE_AUTOEXT_LIST` at compile time. For the `autoexts` view to exist, `misc_ext_init.c` must precede `infoschema.c`. The dispatcher's forward declarations let it call initializers defined later. Reversing those files can leave `isa()` and the other views working while silently omitting `autoexts`.

### Adding a project extension

On Windows, `USE_EXTRAS=1` tells the driver to call each sibling `sqlite_ext_*` hook with no arguments. Each enabled hook stages its inputs, runs the Tcl helpers and extends the caller's `EXTRA_SRC` and `OPT_XTRA`. For a project-only build (`SQLITE_EXTRA=0`), also set `SQLITE_ENABLE_REGEXPMATCHES=0` because RegexpMatches needs the stock `regexp.c`. [MSVC project hooks][hooks]

On Linux, the GCC driver sources sibling `sqlite_ext_*.sh` hooks in filename order after selecting the stock modules. Each hook checks its prerequisites and registers sources and SQL checks. The driver runs the Tcl helpers on the staged modules as one group. It places `misc_ext_init.c` between the stock and project sources in `EXTRA_SRC`, or first when only project sources are selected. [GCC project hooks][gcc-hooks]

InfoSchema illustrates a hook for an extension that already supplies a core initializer. The MSVC hook stages `infoschema.c` and adds `SQLITE_ENABLE_INFOSCHEMA`. The generated dispatcher calls `sqlite3InfoschemaInit(db)`, which registers the `isa()` activation function. With default settings, initialization also attaches a private in-memory database named `information_schema` and creates its public views. On that connection, `SELECT * FROM information_schema.functions` lists the registered SQL functions. [InfoSchema hook][infoschema-hook] · [InfoSchema implementation][infoschema-src]

Since version 0.6.0, InfoSchema also uses the generated list. Suppose I add InfoSchema to the CSV and Series example. Of the [eight supported SQLite built-ins][registry], I enable only FTS5. The dispatcher now supplies `"csv","infoschema","series",`. In `infoschema.c`, `IS_AUTOEXT_JSON` appends `"fts5",` and encloses the result in brackets. SQLite accepts the trailing comma in this JSON5 array. With default names the resulting view is equivalent to the following SQL.

```sql
CREATE VIEW information_schema.autoexts AS
SELECT DISTINCT value AS name
FROM json_each('["csv","infoschema","series","fts5",]')
ORDER BY name;
```

The rows are `csv`, `fts5`, `infoschema` and `series`. SQLite initializes FTS5 itself. The dispatcher makes no extra call for it. Loading another extension at runtime leaves the list unchanged. [Registry construction in InfoSchema][registry-example]

When upgrading, check the cached `out\cache\SQLiteInfoSchema\src\infoschema.c` and regenerate `misc_ext_init.c` with the matching patcher in a clean staging tree. An older generator that supplied a complete array can produce malformed JSON with the current consumer. [Build compatibility][registry-build]

SQLiteExtensionTemplate's Alphabet hook stages an extension whose initializer registers `alpha_string()` and the `letters` and `digits` virtual tables. Its CTD hook adds plain C routines for direct tests. The template's single `sqlite_msbuild_extra.bat` preset exposes both C test APIs with the stock stage disabled. Its full-suite build also enables the stock stage. Both configurations register Alphabet for [use from Python](#use-custom-sqlite-in-a-conda-environment) and support [direct C API tests](#test-the-c-api-with-cffi-and-pytest). [Alphabet hook][alphabet-hook] · [CTD hook][ctd-hook] · [Full-suite build instructions][template-build]

## Example MSVC build pipeline

The maintained `sqlite_msbuild.bat` demonstrates the complete integration in a Windows/MSVC build. Its paths are relative to the directory containing the script. [MSVC build script][build-script] · [Build guide][build-guide]

1. Select the build switches and verify the MSVC toolchain and Windows SDK. The helper can activate an installed x64 toolchain. For x86, start in an initialized x86 Native Tools prompt.
2. Download or reuse the SQLite source snapshot in `out\cache` and extract it into `out\sqlite`. When ZLIB is enabled, the harness builds or reuses it under `out\sqlite\compat\zlib`. The stock stage enables ZLIB for modules such as SQLAR. SQLite links `zlib.lib` statically by default. The collector also copies `zlib1.dll` if present.
3. When ICU is enabled, stage its headers, import libraries and runtime DLLs from an active Conda installation matching the target architecture. The MSVC harness uses that installation as its ICU provider.
4. Generate `tsrc`, select the stock modules and their compile definitions, and run the patcher and bundler. Run the project hooks after the stock stage. Both use SQLite's generated Jim Tcl interpreter.
5. Build the initial `sqlite3.def` and its prerequisite static library in `out\build`. The harness passes the output of `dumpbin /linkermember:2 libsqlite3.lib` to [`generate_exports.tcl`][export-tool]. If the generated list lacks `sqlite3_open`, the build stops. Otherwise the driver replaces `sqlite3.def`, runs NMake for the requested target and regenerates the DLL import library with `lib.exe` for the target architecture. [Exports and import library][exports]
6. Collect the shell, SQLite DLL and available runtime DLLs in `out\bin`, the generated headers in `out\include`, `sqlite3.def` and the import library `sqlite3.lib` in `out\lib\import`, and the static library `libsqlite3.lib` in `out\lib\static`. Collection is best effort. Check that the files your client uses are present and current. [Packaged artifacts][artifacts]

The two stages produce the following source order when at least one extension is selected.

| MSVC configuration | `SQLITE_EXTRA` | `USE_EXTRAS` | Order in `EXTRA_SRC` |
| --- | ---: | ---: | --- |
| Stock only | 1 | 0 | Stock sources, `misc_ext_init.c` |
| Project only | 0 | 1 | `misc_ext_init.c`, project sources |
| Combined | 1 | 1 | Stock sources, `misc_ext_init.c`, project sources |

The following four-module example shows how the build variables fit together inside the harness. It uses the harness's existing paths after `.target_source` has run. The production script specifies the full stock list, checks each helper's exit status and runs the project hooks before the final NMake build.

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

The full script also configures ordinary SQLite facilities independently of the registration mechanism, including `SESSION=1`, `RBU=1` and `API_ARMOR=1`. The build guide lists the stock modules and the precise guard for each. [SQLite build settings and stock extensions][stock]

### Build and verify on Windows

Run these commands from `SQLite-ICU-MinGW\Current\MSVC` in `cmd.exe` with an active Conda environment containing ICU for the target architecture. Use a separate build base for each architecture or configuration. Choose a path without spaces or `!` because the upstream NMake rules use unquoted paths and the batch driver uses delayed expansion. The full preset selects every bundled project hook. Use `sqlite_msbuild.bat` directly for a custom selection. [MSVC presets][presets]

> [!WARNING]
> The [full MSVC launcher][full-launcher] sets `SQLITE_ENABLE_ENVIRON=1`, overriding an inherited `0`. This enables SQLite binary path reporting and lets stored SQL read process variables, which may contain credentials, even with `trusted_schema=OFF`. To omit both features, set `SQLITE_ENABLE_ENVIRON=0` and call `sqlite_msbuild.bat` directly with the desired build switches. [Access implications][environment]

The checks assume default InfoSchema activation and naming. The first three commands clear startup overrides in the current test prompt.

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

The first row checks the exact dispatcher name. The next four rows verify that the compiled list includes every project extension in the full preset. If the first query returns `1` but the second reports `no such table: information_schema.autoexts`, check the source order and the cached InfoSchema version.

The remaining queries exercise the extensions on the open connection. InfoSchema reports the one-argument built-in `abs`. The final row exercises ICUex, PackedBlob and RegexpMatches. The `12` counts eight bytes for two binary32 elements and four bytes for the PackedBlob trailer. [MSVC registration checks][registration]

To check the full launcher's optional features without displaying environment values, open `out\bin\sqlite3.exe :memory:` and run the following query. Expect `1` and the path of the binary containing SQLite.

```sql
SELECT EXISTS (
    SELECT 1 FROM pragma_module_list WHERE name = 'infoschema_environ'
) AS has_environ,
infoschema_sqlite_path() AS sqlite_path;
```

The default shell embeds SQLite and registers some stock modules itself. Its path normally identifies `sqlite3.exe`. To verify the packaged DLL, run the queries through a client that loads it.

The [export generator][export-tool] normalizes both `_sqlite3_open` and `sqlite3_open` to `sqlite3_open`. It also accepts names matching `sqlite3[0-9A-Za-z]+Init`, including `sqlite3ExtraAutoExtInit`. Use the SQL checks above to verify registration separately from DLL exports. On x86 and x64, inspect `dumpbin /exports out\bin\sqlite3.dll` for the expected names, then link and run a matching client with `out\lib\import\sqlite3.lib` and the packaged DLL. [Exports and import library][exports]

To exercise the CSV and Series modules in the dispatcher example, run the following statements on the same connection. CSV supplies the columns `c0` and `c1`. Series supplies the two values used in the join.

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

### Using a registered virtual table in a view

`PRAGMA trusted_schema;` reports the effective setting on the connection that will run the query. SQLite's library default is `ON`. The compiler option `-DSQLITE_TRUSTED_SCHEMA=1` makes that default explicit. The upstream shell turns it `OFF` when opening a connection in normal mode, so a fresh shell and an application linked to the same build can report different values. An application can change its own setting with the pragma or `SQLITE_DBCONFIG_TRUSTED_SCHEMA`. [Compile-time option][trusted-build] · [PRAGMA trusted_schema][trusted-pragma] · [Shell connection setup][shell-open]

InfoSchema marks its helper modules with `SQLITE_VTAB_INNOCUOUS`. With `PRAGMA trusted_schema=OFF`, the public view `information_schema.functions` can still read its `infoschema_functions` helper, so the `abs` query above still returns `abs|1`. [InfoSchema implementation][infoschema-src]

The `autoexts` view reads a constant JSON5 array through SQLite's `json_each()`, which is usable with schema trust off. There is no `infoschema_autoexts` module. Check the view in `information_schema.sqlite_schema` or query it directly.

In the template build, Alphabet marks `digits` and `letters` with `SQLITE_VTAB_INNOCUOUS`. Run its view example on a fresh in-memory connection. The query returns `F` with trust off. [Alphabet view test][alphabet-view]

```sql
PRAGMA trusted_schema = OFF;
CREATE VIEW main.hex_digits AS SELECT digit FROM digits(16);
SELECT max(digit) FROM main.hex_digits;
```

## Use custom SQLite in a Conda environment

Conda Python's `sqlite3` normally loads the environment's SQLite shared library. To use the custom build with the existing interpreter, match its architecture and expected SQLite ABI and make its runtime dependencies available to the loader.

- On **Windows**, run `python tool\sqlite3_dll_path.py` from the MSVC harness directory with the target interpreter. If it reports `%CONDA_PREFIX%\Library\bin\sqlite3.dll` in your dedicated environment, close processes using that DLL, rename it as a backup, and copy `out\bin\sqlite3.dll` into its place. [Windows replacement procedure][conda-msvc]
- On **Linux**, run `./sqlite_build_conda.sh --preset full` from the GCC harness directory. The wrapper installs SQLite in its own prefix (`out/conda` by default), replacing the file behind `lib/libsqlite3.so.0`. It checks which library the prefix's Python loaded and compares it byte for byte with the build. Use `./out/conda/bin/python` to query it. [Conda wrapper][conda-wrapper] · [GCC setup and verification][conda-gcc]

In a fresh Python process, open `db = sqlite3.connect(":memory:")` and query a feature specific to your build. For the full harness, `db.execute("SELECT str_casefold('ABC')").fetchone()` should return `('abc',)`. For the [Alphabet template][template-sql], `SELECT alpha_string('en', 0, 3)` should return `ABC`.

For a build made with the full MSVC launcher, you can also ask SQLite which binary serves the Python connection.

```python
import sqlite3
from contextlib import closing

with closing(sqlite3.connect(":memory:")) as db:
    print(db.execute("SELECT infoschema_sqlite_path()").fetchone()[0])
```

Compare the result with the DLL path reported by `tool\sqlite3_dll_path.py`. The function identifies the host SQLite binary even when InfoSchema is loaded separately. The GCC hook leaves this feature off by default. [SQLite binary path][sqlite-path]

## Test the C API with CFFI and pytest

[SQLiteExtensionTemplate][template-cffi] uses `USE_TEST=1` to export selected Alphabet and CTD functions from `sqlite3.dll`. In CFFI's **out-of-line API mode**, the builder compiles a Python binding against the component headers and links it to the DLL via `sqlite3.lib`. In **ABI mode**, `ffi.dlopen()` opens the library at runtime without a compiler checking the supplied declarations against those headers.

Pytest fixtures supply the compiled binding's `ffi` and `lib` objects, so tests can call the exports directly. One test passes a Python callback and user data to `lib.ctd_apply_callback()`, then checks `status == lib.CTD_OK` and `result[0] == 32` for the output pointer. [CFFI_Pytest_C_Testing][ctd-cffi] runs this test against standalone `ctd.dll`; the template runs it against CTD inside `sqlite3.dll`, without exposing CTD through SQL.

## Project family

| Project | What it provides |
| --- | --- |
| [SQLite-ICU-MinGW / Current][current] | The [Windows/MSVC][msvc] and [Linux/GCC][gcc] harnesses build SQLite with stock `ext/misc` modules and discover project extensions through sibling hooks. |
| [SQLiteExtensionTemplate][template] | A worked extension and test project. Alphabet registers `alpha_string()` and the `letters` and `digits` virtual tables. Its pytest suites exercise SQL through Python's `sqlite3` and call Alphabet and CTD C routines through CFFI. |
| [ICUex][icuex] | Adds the `UTF_CI` and `UTF_CI_AI` collations, `str_casefold()` and `str_normalize()`. Uses public SQLite and ICU APIs and supports both built-in and loadable builds. |
| [InfoSchema][infoschema] | Exposes connection and database metadata through read-only views in `information_schema`. `functions` lists SQL functions, `tables` includes ordinary, virtual and shadow tables in `main`, and `stats` reports database and connection measurements. `autoexts` lists compiled extensions in dispatcher builds. Optional environment access adds `environ`, `infoschema_sqlite_path()` and the `sqlite_path` measurement in `stats`. |
| [PackedBlob][pblob] | `pblob_pack()` and `pblob_unpack()` convert between one-dimensional numeric JSON arrays and packed IEEE binary16 or binary32 BLOBs in either byte order. Uses SQLite's internal JSON routines and FP16 headers. |
| [RegexpMatches][regexpmatches] | `regexp_matches()` and `regexpi_matches()` return successive non-overlapping matches as a JSON array. The module uses SQLite's JSON internals and the stock `ext/misc/regexp.c` compiler in the same translation unit. |

## Scripts

- [`sqlite_msbuild.bat`][build-script]
- [`patch_sqlite_misc_autoext.tcl`][patcher]
- [`bundle_extra_src.tcl`][bundler]
- [`generate_exports.tcl`][export-tool]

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
[makefile]: https://github.com/sqlite/sqlite/blob/master/Makefile.msc
[amalgamator]: https://github.com/sqlite/sqlite/blob/master/tool/mksqlite3c.tcl
[main-c]: https://github.com/sqlite/sqlite/blob/master/src/main.c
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
[ext-header]: https://github.com/sqlite/sqlite/blob/master/src/sqlite3ext.h
[csv-source]: https://github.com/sqlite/sqlite/blob/master/ext/misc/csv.c
[pblob-hook]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/sqlite_ext_pblob.bat
[exports]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#exports-and-import-library
[stock]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#sqlite-build-settings-and-stock-extensions
[registration]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#post-build-registration-checks
[trusted-build]: https://sqlite.org/compile.html#trusted_schema
[trusted-pragma]: https://sqlite.org/pragma.html#pragma_trusted_schema
[shell-open]: https://github.com/sqlite/sqlite/blob/acfc08509d16b1c8cc6923e72add62ca889cdc24/src/shell.c.in#L5575-L5582
[conda-msvc]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/MSVC/README.md#use-sqlite-from-python-in-a-windows-conda-environment
[conda-wrapper]: https://github.com/pchemguy/SQLite-ICU-MinGW/blob/master/Current/GCC/sqlite_build_conda.sh
[template-sql]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/main/README.md#run-sql-tests-with-the-active-python
[template-cffi]: https://github.com/pchemguy/SQLiteExtensionTemplate/blob/main/README.md#compile-the-cffi-wrapper-and-run-pytest
[ctd-cffi]: https://github.com/pchemguy/CFFI_Pytest_C_Testing/blob/main/README.md#practical-pytest-and-cffi-patterns
