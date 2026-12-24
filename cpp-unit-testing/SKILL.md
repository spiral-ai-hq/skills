---
name: cpp-unit-testing
description: Writes and fixes C++ unit tests with GoogleTest or Catch2 in the project's existing style - detects the one framework already used, copies naming and fixture style, wires tests into CMake with test discovery, builds with ASan and UBSan and runs ctest. Use when the user asks to "add unit tests to this C++ code", "write a gtest", "write Catch2 tests", "fix our failing C++ tests" or "set up ctest".
---

# C++ unit testing

Use this to add or fix unit tests in a C++ project built with CMake.

## 1. Detect the framework (never add a second one)

```sh
rg -n "gtest|gmock|GTest::|Catch2|catch2|Catch::" -g 'CMakeLists.txt' -g '*.cmake' -g 'conanfile.*' -g 'vcpkg.json' -g '*.cpp' -g '*.h' -g '*.hpp' | head -40
```

- GoogleTest: `find_package(GTest)`, `FetchContent_Declare(googletest ...)`, `GTest::gtest_main`, `#include <gtest/gtest.h>`.
- Catch2 v3: `find_package(Catch2 3)`, `Catch2::Catch2WithMain`, `#include <catch2/catch_test_macros.hpp>`. Catch2 v2: single header `#include <catch2/catch.hpp>` or `catch.hpp`.
- Neither: ask the user which to use (default suggestion: whichever their other projects use; otherwise GoogleTest via `FetchContent` pinned to a release tag).

Read two existing test files and copy their style: file names (`foo_test.cpp` vs `test_foo.cpp`), fixture use, namespaces, helper headers, assertion style.

## 2. Write the tests

**GoogleTest**
```cpp
#include <gmock/gmock.h>
#include <gtest/gtest.h>
#include "parser/tokenizer.h"

using ::testing::ElementsAre;
using ::testing::HasSubstr;

TEST(TokenizerTest, SplitsOnWhitespace) {
  const auto tokens = Tokenize("a  b\tc");
  EXPECT_THAT(tokens, ElementsAre("a", "b", "c"));
}

TEST(TokenizerTest, RejectsUnterminatedQuote) {
  const auto result = TryTokenize("\"abc");
  ASSERT_FALSE(result.ok());              // ASSERT: next line needs the error
  EXPECT_THAT(result.error(), HasSubstr("unterminated"));
}
```
Use `TEST_F` with a fixture when tests share setup; `TEST_P` + `INSTANTIATE_TEST_SUITE_P` for tables of inputs.

**Catch2 v3**
```cpp
#include <catch2/catch_test_macros.hpp>
#include <catch2/matchers/catch_matchers_string.hpp>
TEST_CASE("Tokenize splits on whitespace", "[tokenizer]") {
  REQUIRE(Tokenize("a b").size() == 2);
  SECTION("tabs") { CHECK(Tokenize("a\tb").size() == 2); }
}
```
`CHECK` continues, `REQUIRE` stops (same split as `EXPECT`/`ASSERT`). Use `GENERATE` for input tables.

Rules:
- Prefer `EXPECT_*` / `CHECK` over `ASSERT_*` / `REQUIRE` unless later lines depend on the check (null pointer, empty container, failed result).
- Use matchers (`ElementsAre`, `UnorderedElementsAre`, `HasSubstr`, `Contains`, `Catch::Matchers::ContainsSubstring`) instead of hand-rolled loops.
- Floating point: `EXPECT_DOUBLE_EQ` / `EXPECT_NEAR`, Catch2 `Catch::Approx` or `WithinRel`; never `==`.
- One behavior per test; the name states it. Cover edge cases: empty, boundary, invalid input, error paths.
- Mock only at interfaces (`MOCK_METHOD`), not concrete classes; no sleeping or real network/time in unit tests.
- Never delete a failing test or prefix it with `DISABLED_` (or tag `[!mayfail]`/`[.]`) to get green. Report it with its output instead.

## 3. Wire into CMake

```cmake
enable_testing()                      # top-level CMakeLists.txt (or include(CTest))
add_executable(tokenizer_test tokenizer_test.cpp)
target_link_libraries(tokenizer_test PRIVATE parser GTest::gtest_main GTest::gmock)
include(GoogleTest)
gtest_discover_tests(tokenizer_test)
```
Catch2 v3:
```cmake
target_link_libraries(tokenizer_test PRIVATE parser Catch2::Catch2WithMain)
include(Catch)
catch_discover_tests(tokenizer_test)
```
Use discovery, never a hand-written `add_test` per case. Add the file to the existing test target if the project uses one test binary per module.

## 4. Build with sanitizers and run

```sh
cmake -S . -B build-asan -DCMAKE_BUILD_TYPE=Debug \
  -DCMAKE_CXX_FLAGS="-fsanitize=address,undefined -fno-omit-frame-pointer -fno-sanitize-recover=undefined" \
  -DCMAKE_EXE_LINKER_FLAGS="-fsanitize=address,undefined"
cmake --build build-asan --target tokenizer_test -j
ctest --test-dir build-asan --output-on-failure -R Tokenizer
```

(`--test-dir` needs CMake 3.20+; otherwise `cd build-asan && ctest --output-on-failure`.) If the project has a sanitizer preset (`CMakePresets.json`) or option (`-DENABLE_SANITIZERS=ON`), use it. MSVC: `/fsanitize=address` only (no UBSan); say UBSan was skipped. A sanitizer report counts as a failure.

Then run the full suite once: `ctest --test-dir build-asan --output-on-failure -j`.

## Ask the user when

- No framework exists yet.
- The code under test has hard dependencies (singletons, file system, clock) that need a seam in production code; propose the seam, do not add it silently.

## Output

```
Framework: GoogleTest <version> / Catch2 <version>
New/changed files: <test file(s)>
CMake diff:
<diff>
ctest summary: <N tests, N passed, N failed> (ASan+UBSan: on)
Failing tests reported (not disabled): <name — output excerpt>
```
