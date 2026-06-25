# ✅ Input and Validation Library

A minimal, header-only C++ library that provides safe, validated user input reading and range-checking utilities for numbers, strings, and dates.  
Built as part of a structured C++ learning curriculum, `clsInputValidate` eliminates the repetitive boilerplate of input validation so you can focus on application logic.

---

## 📖 Overview

One of the most common sources of bugs in beginner C++ programs is unvalidated user input. When a user types a letter instead of a number, or enters a value outside an expected range, programs can crash or behave unpredictably.

`clsInputValidate` solves this by providing a small, focused set of functions that:

- Read numbers from the console **safely**, recovering automatically when the user types invalid input
- Enforce **range constraints** on numeric values, re-prompting until a valid value is entered
- Read **full-line strings** correctly, handling leading whitespace that normally trips up `getline`
- Validate **dates** against calendar rules and optionally against a date range

Because every method is `static` and the library is a single header file, there is no setup required — include it and start calling:

```cpp
int age = clsInputValidate::ReadNumberBetween<int>(1, 120, "Enter a valid age: ");
```

> **Audience:** Beginner and intermediate C++ students learning about input streams, templates, and defensive programming.

---

## ✨ Features

- 🔢 Type-safe numeric input reading using C++ templates — works with `int`, `float`, `double`, `short`, and more
- 🔁 Automatic re-prompting loop when the user types non-numeric input (no crash, no silent failure)
- 📏 Range validation for any numeric type — checks `From ≤ Number ≤ To`
- 📅 Date validity checking delegated cleanly to `clsDate`
- 📅 Date range checking that works in **both directions** (From–To or To–From)
- 📝 Safe full-line string reading that correctly handles whitespace
- 🧩 All methods are `static` — no object instantiation required
- 📦 Template-based design — one set of functions handles all numeric types

---

## 📂 Project Structure

```
InputValidationLibrary/
├── clsInputValidate.h   # All validation and input functions — single header
├── clsDate.h            # Required: provides date validation and comparison logic
└── clsString.h          # Required: included as a dependency (used indirectly)
```

> **Note:** This is a header-only library. No `.cpp` file or build system is needed. Just `#include "clsInputValidate.h"` in your project.

---

## 🔧 Dependencies

| Dependency | Role |
|---|---|
| `clsDate.h` | Provides `IsValidDate`, `IsDate1AfterDate2`, `IsDate1BeforeDate2`, and `IsDate1EqualDate2` — all used directly by `clsInputValidate` |
| `clsString.h` | Included transitively; pulled in via `clsDate.h` |
| `<iostream>` | `cin`, `cout` for console I/O |
| `<string>` | `std::string` for string reading and error messages |
| `<limits>` | `numeric_limits<streamsize>::max()` used to flush the input buffer after bad input |

### Relationship with `clsDate`

`clsInputValidate` does not implement any date logic of its own. Instead, it delegates entirely to `clsDate`:

```
clsInputValidate::IsValidDate(Date)
    └── calls → clsDate::IsValidDate(Date)

clsInputValidate::IsDateBetween(Date, From, To)
    └── calls → clsDate::IsDate1AfterDate2
              → clsDate::IsDate1BeforeDate2
              → clsDate::IsDate1EqualDate2
```

This keeps the library focused on its own responsibility — input validation — while relying on `clsDate` for calendar correctness.

---

## 🔧 Implemented Validation and Input Operations

### 1. Safe Numeric Input

```cpp
template <typename T>
static T ReadNumber(string ErrorMessage = "Invalid Number, Enter again\n");
```

Reads a value of **any numeric type** from `cin`. If the user types something that cannot be parsed as that type (e.g., typing `"abc"` when an `int` is expected), the function:

1. Clears the error state on `cin` with `cin.clear()`
2. Discards the bad input from the buffer with `cin.ignore(...)`
3. Prints the error message
4. Loops and tries again

This continues until valid input is received.

```cpp
int   n = clsInputValidate::ReadNumber<int>();
float f = clsInputValidate::ReadNumber<float>("Please enter a decimal number: ");
short s = clsInputValidate::ReadNumber<short>();
```

The default error message is `"Invalid Number, Enter again\n"`, but you can supply your own.

---

### 2. Range-Constrained Numeric Input

```cpp
template <typename T>
static T ReadNumberBetween(T From, T To, string ErrorMessage = "Number is not within range, Enter again:\n");
```

Combines `ReadNumber` with `IsNumberBetween` in a loop. The user is prompted repeatedly until they enter a value that satisfies `From ≤ value ≤ To`.

```cpp
int  age    = clsInputValidate::ReadNumberBetween<int>(1, 120);
int  month  = clsInputValidate::ReadNumberBetween<int>(1, 12, "Month must be 1–12: ");
float score = clsInputValidate::ReadNumberBetween<float>(0.0f, 100.0f, "Score must be 0–100: ");
```

- The range is **inclusive** on both ends
- The type `T` is deduced from the `From` and `To` arguments when possible
- The internal call to `ReadNumber<T>()` handles non-numeric input before the range check runs

---

### 3. Numeric Range Validation (Check Only)

```cpp
template <typename T>
static bool IsNumberBetween(T Number, T From, T To);
```

A pure check — does not read from the console. Returns `true` if `Number >= From && Number <= To`.

```cpp
bool ok1 = clsInputValidate::IsNumberBetween<int>(5, 1, 10);     // true
bool ok2 = clsInputValidate::IsNumberBetween<double>(3.5, 4.0, 9.0); // false
```

Useful when you already have a value and just want to verify it programmatically, without prompting the user.

---

### 4. Safe String Input

```cpp
static string ReadString();
```

Reads an entire line of text from the console, including spaces.

```cpp
string name = clsInputValidate::ReadString();   // handles "John Doe" correctly
```

Internally uses `getline(cin >> ws, S1)`. The `>> ws` part discards any leading whitespace (including leftover newline characters from a previous `cin >>` call) before reading the line. Without this, `getline` often reads an empty string immediately after a numeric input.

This is a common gotcha in C++ console programs that this function solves transparently.

---

### 5. Date Validation

```cpp
static bool IsValidDate(clsDate Date);
```

Checks whether a given `clsDate` object represents a real calendar date — correct day for its month, leap-year awareness for February, and a valid month number.

```cpp
clsDate d1(29, 2, 2024);   // 2024 is a leap year
clsDate d2(29, 2, 2023);   // 2023 is not

bool ok1 = clsInputValidate::IsValidDate(d1);  // true
bool ok2 = clsInputValidate::IsValidDate(d2);  // false
```

All calendar correctness logic lives in `clsDate::IsValidDate`; this method is a clean pass-through that keeps the validation API consistent in one place.

---

### 6. Date Range Validation

```cpp
static bool IsDateBetween(clsDate Date, clsDate From, clsDate To);
```

Checks whether `Date` falls within the range defined by `From` and `To`. Crucially, the range check works **in both directions** — you do not need to know which of `From` or `To` is earlier:

```cpp
clsDate start(1, 1, 2026);
clsDate end(31, 12, 2026);
clsDate check(15, 6, 2026);

bool inside = clsInputValidate::IsDateBetween(check, start, end);  // true
bool also   = clsInputValidate::IsDateBetween(check, end, start);  // also true
```

The function checks both `From ≤ Date ≤ To` and `To ≤ Date ≤ From`, returning `true` if either is satisfied. Boundary dates are included (the check uses `>=` and `<=` via separate After-or-Equal and Before-or-Equal conditions).

---

## 🏗️ OOP Concepts Applied

| Concept | Where It Appears |
|---|---|
| **Static-only class** | All methods are `static` — `clsInputValidate` acts as a scoped utility namespace. No instantiation is needed |
| **Function templates** | `ReadNumber<T>`, `ReadNumberBetween<T>`, and `IsNumberBetween<T>` are all templated, working with any numeric type without code duplication |
| **Default parameters** | Error messages in `ReadNumber`, `ReadNumberBetween` have sensible defaults, making simple calls concise while allowing customization |
| **Delegation** | `IsValidDate` and `IsDateBetween` delegate to `clsDate` methods rather than reimplementing calendar logic |
| **Encapsulation of input complexity** | The stream error/clear/ignore cycle in `ReadNumber` is hidden inside the function — callers see a clean, simple interface |

---

## 💻 Example Usage

### Reading a validated integer

```cpp
#include "clsInputValidate.h"

int main()
{
    cout << "Enter your age: ";
    int age = clsInputValidate::ReadNumberBetween<int>(1, 120, "Age must be between 1 and 120: ");
    cout << "Your age is: " << age << endl;
    return 0;
}
```

Sample session:
```
Enter your age: abc
Invalid Number, Enter again
Enter your age: -5
Age must be between 1 and 120:
Enter your age: 25
Your age is: 25
```

---

### Reading a float in range

```cpp
cout << "Enter a score (0.0 – 100.0): ";
float score = clsInputValidate::ReadNumberBetween<float>(0.0f, 100.0f);
cout << "Score accepted: " << score << endl;
```

---

### Reading a full name (with spaces)

```cpp
cout << "Enter your full name: ";
string name = clsInputValidate::ReadString();
cout << "Hello, " << name << "!" << endl;
```

---

### Checking whether a number is in range

```cpp
int x = 7;
if (clsInputValidate::IsNumberBetween<int>(x, 1, 10))
    cout << x << " is valid." << endl;
else
    cout << x << " is out of range." << endl;
```

---

### Validating a date

```cpp
clsDate birthday(29, 2, 2024);
if (clsInputValidate::IsValidDate(birthday))
    cout << "Valid date." << endl;
else
    cout << "Invalid date." << endl;
```

---

### Checking a date range

```cpp
clsDate start(1, 1, 2026), end(31, 12, 2026);
clsDate userDate(10, 6, 2026);

if (clsInputValidate::IsDateBetween(userDate, start, end))
    cout << "Date is within the year 2026." << endl;
```

---

## 🎨 Design Notes

**Templates for numeric types — one implementation for all**  
`ReadNumber<T>`, `ReadNumberBetween<T>`, and `IsNumberBetween<T>` are all function templates. This means the same logic handles `int`, `float`, `double`, `short`, `long`, and any other numeric type. Without templates, you would need a separate function for each type — a maintenance burden that templates cleanly eliminate.

**`cin.clear()` + `cin.ignore()` pattern**  
When `cin >> Number` fails (because the input isn't a valid number), `cin` enters an error state and stops reading until that state is cleared. `ReadNumber` uses the standard two-step recovery:

```cpp
cin.clear();                                          // reset the error flag
cin.ignore(numeric_limits<streamsize>::max(), '\n');  // flush the bad input from the buffer
```

This is a pattern every C++ student should learn. By hiding it inside `ReadNumber`, the library means you never have to write it yourself.

**`getline(cin >> ws, ...)` for safe string reading**  
After reading a number with `cin >>`, a leftover `\n` sits in the input buffer. A plain `getline` call immediately after reads that empty line instead of waiting for user input. The `>> ws` manipulator consumes all leading whitespace (including that newline) before `getline` runs, fixing the problem transparently.

**Bidirectional date range**  
`IsDateBetween` checks both `From ≤ Date ≤ To` and `To ≤ Date ≤ From`. This means the caller does not need to guarantee which boundary comes first — a small convenience that prevents a subtle class of bugs when the From/To values come from user input or runtime data.

**No date input reading**  
The library validates dates but does not provide a `ReadDate()` function that reads a date from the console. Combining `ReadString()` with `clsDate::StringToDate()` and `IsValidDate()` covers this use case with existing tools. This is consistent with the library's focused scope.
