# Contributing to rt-ut

Thanks for choosing to contribute to rt-ut.

## Reporting Bugs

Open an issue and include:

- A minimal repro of the problem.
- Compiler and version, operating system, and target CPU architecture.
- Intended/expected behavior and what the actual behavior was.

## Proposing Changes

In order to contribute to rt-ut:

1. Please ensure that your changes do not introduce any failures across any of our unit tests, on any of our intended platforms.
2. Please ensure that the code matches our surrounding code style.

| OS      | Compilers |
|---------|-----------|
| Ubuntu  | Clang, GCC |
| macOS   | Clang, GCC |
| Windows | MSVC |

## Building the Tests

```bash
cmake -S . -B build -DRT_UT_UNIT_TESTS=ON
cmake --build build
./build/unit-tests/rt-ut-unit-tests        # .\build\unit-tests\Release\rt-ut-unit-tests.exe on Windows
```

## Code Style

- Run `run-clang-format.ps1` before committing; formatting follows the repository `.clang-format`.
- Do not add explanatory comments to code. Write self-documenting code instead. Comments that attribute algorithms, techniques, or implementations to their original authors or sources are explicitly permitted. If current-us cannot write self-documenting code, then future-us does not deserve to understand it.
- Please only include what the file actually uses.

### Declarations

- Namespace scoped constants are always marked `inline constexpr`.
- Class-scope constants are always marked `static constexpr`.
- Function-local constants are marked plain `constexpr` while the project targets C++20, since C++20 does not allow `static` variables in `constexpr` functions.
- Every member function that does not modify its object is always marked `const`.
- Every function that cannot throw is always marked `noexcept`. Functions that allocate, write to streams, or throw by design are the exception to this rule.
- Every function that only ever runs at compile time is always marked `consteval`.
- Every function that is not `consteval` is always marked `inline` or `RT_UT_INLINE`.
- Every `enum` is derived from the smallest unsigned integer type that holds all of its values. An enum that needs a negative value is derived from the smallest signed type instead.

### Member Ordering

Please order the members of every struct and class as follows:

1. Please list type aliases (`using ... =`), in the order that the standard library uses for the same names.
2. List constructors and assignment operators in the following order: default constructor, parameterized constructors, move assignment, move constructor, copy assignment, copy constructor.
3. List all other functions, in descending order of the character count of each function's longest line.
4. Destructor.
5. Data members, ordered first to minimize padding (descending alignment), then in descending order of the character count of each member's line.

Please order namespace-scope functions following the same longest-line rule, except that dependencies come first and overloads of the same name keep their relative order.

## Scope

We plan to keep rt-ut as a lightweight header-only library, so that means keeping only assertions and pass/fail reporting, nothing more. Changes attempting to add stuff such as "runtime test registration" or other similar features will likely be rejected.

## Licensing

By contributing, you agree that your contributions are licensed under the project's MIT license (see `License.md`).