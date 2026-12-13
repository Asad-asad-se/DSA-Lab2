# DSA Lab 2: Pointers and Dynamic Memory (C++)

Short C++ programs from Data Structures and Algorithms Lab 2. They cover pointers, stack vs heap memory, dynamic arrays and simple unit tests.

| File | What it shows |
| --- | --- |
| `hello.cpp` | Toolchain check |
| `analyze.cpp` | Address and value of a stack variable vs a heap variable made with `new` |
| `salary.cpp` | A dynamic array of 20 salaries, updated in place, then freed with `delete[]` |
| `string_reverse.cpp` | A `char` buffer sized at runtime, reversed in place with two pointers |
| `isSorted.cpp` | `isSorted()` with 9 `assert` tests: empty, single, duplicates, negatives, descending |

## Run

```bash
g++ -std=c++17 isSorted.cpp -o isSorted
./isSorted
```

Each file has its own `main`, so compile one at a time.
