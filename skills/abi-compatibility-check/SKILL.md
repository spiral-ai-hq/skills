---
name: abi-compatibility-check
description: Checks that a new release of a C or C++ shared library keeps ABI compatibility with the previous one using libabigail abidiff or abi-compliance-checker - removed or changed symbols, class layout and vtable changes, changed inline functions in public headers - and says whether a SONAME bump is required. Use when the user asks "did we break ABI", "check ABI compatibility before release", "compare these two .so files" or "do we need a SONAME bump".
---

# ABI compatibility check

Use this before releasing a new version of a shared library (`.so`, `.dylib`, `.dll`) that other binaries link against.

## 1. Build both versions the same way

- Check out the previous release tag and the new candidate.
- Build both with debug info and identical flags and compiler: `-g -Og` (or the release flags plus `-g`), same `-std=`, same defines.
  ```sh
  cmake -S . -B build-old -DCMAKE_BUILD_TYPE=RelWithDebInfo && cmake --build build-old -j
  cmake -S . -B build-new -DCMAKE_BUILD_TYPE=RelWithDebInfo && cmake --build build-new -j
  ```
- Identify the public headers (installed headers, e.g. `cmake --install build-new --prefix stage-new` then `stage-new/include`). Private headers must be excluded, or internal changes show as breaks.

## 2. Compare

**libabigail (Linux, ELF with DWARF)**:
```sh
abidiff --headers-dir1 stage-old/include --headers-dir2 stage-new/include \
        build-old/libfoo.so.1 build-new/libfoo.so.1
echo "exit=$?"
```
Exit status is a bit field: `0` no change; bit 1 (`1`) tool error; bit 2 (`2`) usage error; bit 3 (`4`) ABI change; bit 4 (`8`) incompatible ABI change. So `4` = compatible additions/changes to review, `12` = breaking change. Add a suppression file (`--suppressions abi.suppr`) only for documented intentional internals.

Optionally store a baseline: `abidw --headers-dir stage-old/include build-old/libfoo.so.1 > libfoo-1.0.abi`, then `abidiff libfoo-1.0.abi build-new/libfoo.so.1`.

**abi-compliance-checker (with abi-dumper)**:
```sh
abi-dumper build-old/libfoo.so -o old.dump -lver 1.0 -public-headers stage-old/include
abi-dumper build-new/libfoo.so -o new.dump -lver 1.1 -public-headers stage-new/include
abi-compliance-checker -l foo -old old.dump -new new.dump
```
It writes an HTML report under `compat_reports/foo/1.0_to_1.1/` with binary and source compatibility percentages.

Without either tool, a minimum check: `nm -D --defined-only` (or `readelf --dyn-syms`) on both, diff the exported symbol lists, and demangle with `c++filt`. Say this misses layout and vtable changes.

## 3. What to flag as breaking

- Exported symbol removed, or its signature changed (mangled name changes for C++; for C, same name with different parameters is a silent break).
- Class/struct size or member offset changed in a type exposed by value, embedded, or allocated by the caller (added/removed/reordered data members, changed member types).
- Virtual functions added, removed or reordered (vtable layout), base classes changed.
- Changed enum values used in the API; changed default template arguments in public templates.
- Inline functions, templates or `constexpr` in public headers whose bodies changed: old binaries keep the old inlined code, mixing behaviors.
- Changed exception specifications or calling conventions; changed symbol versions.

Compatible (usually): new exported functions, new non-virtual member functions, new classes, new enum values at the end when callers do not depend on the count.

## 4. SONAME and symbol versioning

```sh
readelf -d build-new/libfoo.so.1 | grep SONAME
```
- Breaking change → SONAME must change (`libfoo.so.1` → `libfoo.so.2`), e.g. `set_target_properties(foo PROPERTIES SOVERSION 2 VERSION 2.0.0)`.
- If a linker version script (`-Wl,--version-script=foo.map`) exists, check new symbols are added under a new version node and removed ones were not still listed.
- macOS: check `compatibility_version` / `current_version` with `otool -L`.

## 5. ABI-safe alternatives to suggest

- Pimpl (`std::unique_ptr<Impl>`) so private members can change without layout changes.
- New overloads or new function names instead of changing signatures; keep the old one forwarding.
- Reserved members or padding in structs for future fields (C); versioned structs with a `size` field.
- Do not add virtuals to existing classes; add a new interface class.
- Move implementation out of public inline functions into the `.cpp`.
- Hide internals with `-fvisibility=hidden` and explicit export macros.

## Output

```
Library: libfoo  old <version/tag>  new <version/commit>  tool: abidiff <ver> (exit <code>)
Verdict: PASS (compatible) | FAIL (breaking)

| Change | Kind | Header:line | Breaking | Fix suggestion |
|---|---|---|---|---|
| Widget::resize(int) removed | symbol removed | include/foo/widget.h:42 | yes | keep a forwarding overload |

SONAME: current <libfoo.so.1>; bump required: yes/no
Compatible additions: <list>
```
