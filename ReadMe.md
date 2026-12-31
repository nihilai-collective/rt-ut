<p align="center"><img src="./Logo.png?raw=true" width="350"/></p>

![Lines of Code](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/nihilai-collective/rt-ut/badges/loc.json&style=plastic)
[![License](https://img.shields.io/badge/license-MIT-blue.svg?style=plastic)](License.md)
[![C++](https://img.shields.io/badge/C%2B%2B-20-blue.svg?style=plastic)](https://isocpp.org/)
[![Header-only](https://img.shields.io/badge/header--only-yes-brightgreen.svg?style=plastic)](include/)

---  

## Compiler Support
![MSVC](https://img.shields.io/github/actions/workflow/status/nihilai-collective/rt-ut/unit-tests.yml?style=plastic&logo=microsoft&logoColor=green&label=MSVC&labelColor=pewter&color=blue&branch=main)
![GCC](https://img.shields.io/github/actions/workflow/status/nihilai-collective/rt-ut/unit-tests.yml?style=plastic&logo=linux&logoColor=green&label=GCC&labelColor=pewter&color=blue&branch=main)
![CLANG](https://img.shields.io/github/actions/workflow/status/nihilai-collective/rt-ut/unit-tests.yml?style=plastic&logo=apple&logoColor=green&label=CLANG&labelColor=pewter&color=blue&branch=main)

## Operating System Support
![Windows](https://img.shields.io/github/actions/workflow/status/nihilai-collective/rt-ut/unit-tests.yml?style=plastic&logo=microsoft&logoColor=green&label=Windows&labelColor=pewter&color=blue&branch=main)
![Linux](https://img.shields.io/github/actions/workflow/status/nihilai-collective/rt-ut/unit-tests.yml?style=plastic&logo=linux&logoColor=green&label=Linux&labelColor=pewter&color=blue&branch=main)
![Mac](https://img.shields.io/github/actions/workflow/status/nihilai-collective/rt-ut/unit-tests.yml?style=plastic&logo=apple&logoColor=green&label=MacOS&labelColor=pewter&color=blue&branch=main)

---  

rt-ut is a lightweight, header-only, zero-dependency C++20 unit testing framework. The test names are defined as compile-time string literals. Assertions accept both runtime and compile-time expected values, and exceptions thrown by a test are caught and reported as opposed to aborting the run. Single include header.

---  

## Requirements

- A C++20 compiler.

---  

## Installation

### CMake FetchContent

```cmake
include(FetchContent)
FetchContent_Declare(
    rt-ut
    GIT_REPOSITORY https://github.com/nihilai-collective/rt-ut.git
    GIT_TAG main
    GIT_SHALLOW TRUE
)
FetchContent_MakeAvailable(rt-ut)

target_link_libraries(your_target PRIVATE rt-ut::rt-ut)
```

### Manual / install

```bash
git clone https://github.com/nihilai-collective/rt-ut.git
cd rt-ut
cmake -B build -DCMAKE_INSTALL_PREFIX=/path/to/install
cmake --build build --target install
```

```cmake
find_package(rt-ut CONFIG REQUIRED)
target_link_libraries(your_target PRIVATE rt-ut::rt-ut)
```

---  

## Usage

Use it as follows:

```cpp
#include <rt-ut>
#include <stdexcept>
#include <iostream>
#include <cstdint>
#include <cmath>

struct approx_equal {
    bool operator()(double a, double b) const noexcept {
        return std::abs(a - b) < 0.0001;
    }
};

inline double halve(double x) noexcept {
    return x / 2.0;
}

int main() {
    rt_ut::unit_test<"predicate">::run([] { return 2 + 2 == 4; });

    rt_ut::unit_test<"equal-runtime-value">::assert_eq(42, [](int a, int b) { return a + b; }, 40, 2);

    rt_ut::unit_test<"equal-compile-time-value">::assert_eq<42>([](int a, int b) { return a + b; }, 40, 2);

    rt_ut::unit_test<"not-equal-runtime-value">::assert_ne(0, [] { return 42; });

    rt_ut::unit_test<"not-equal-compile-time-value">::assert_ne<0>([] { return 42; });

    rt_ut::unit_test<"custom-comparator">::assert_eq<double, double (*)(double), approx_equal>(1.75, halve, 3.5);

    rt_ut::unit_test<"silent-when-passing", false>::run([] { return true; });

    bool passed = rt_ut::unit_test<"print-on-failure", true, false>::assert_eq(100, [] { return 42; });

    try {
        rt_ut::unit_test<"throw-on-failure">::assert_eq(100, [] { return 42; });
    } catch (const rt_ut::rt_ut_exception& error) {
        std::cerr << error.what();
    }

    rt_ut::unit_test<"exception-in-test">::run([]() -> bool { throw std::runtime_error{ "boom" }; });

    constexpr auto generated_name = rt_ut::create_string_literal("generated-name-") + rt_ut::to_string_literal<123>();
    rt_ut::unit_test<generated_name>::assert_eq<uint64_t(3)>([] { return rt_ut::count_digits(123); });

    return passed ? 1 : 0;
}
```

## Output

```
[PASSED] predicate
[PASSED] equal-runtime-value
[PASSED] equal-compile-time-value
[PASSED] not-equal-runtime-value
[PASSED] not-equal-compile-time-value
[PASSED] custom-comparator
[FAILED] print-on-failure | expected: 100 | Got: 42
[FAILED] throw-on-failure | expected: 100 | Got: 42
[ERROR] exception-in-test threw exception: boom
[PASSED] generated-name-123
```

---  

## Used In

[Nihilus](https://nihilai-collective.net/nihilus)  

[Jsonifier](https://github.com/nihilai-collective/jsonifier)  

[rtc-digit-count](https://github.com/nihilai-collective/rtc-digit-count)  

[void-numerics](https://github.com/nihilai-collective/void-numerics)  

[benchmarksuite](https://github.com/nihilai-collective/benchmarksuite)  

---  

[Contributions](.github/Contributing.md) are welcome! Please feel free to submit pull requests or open issues on GitHub.

---  

## License

This library is licensed under the MIT License. See the [LICENSE](License.md) file for details.

---  
