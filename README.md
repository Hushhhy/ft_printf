# ft_printf - Because ft_putnbr() and ft_putstr() aren't enough

![cover](assets/cover.png)

*This project has been created as part of the 42 curriculum by acarpent.*

<p align="center">
  <img src="assets/ft_printfe.png" alt="Badge">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Language-C-blue" alt="Language">
  <img src="https://img.shields.io/badge/Norm-42-green" alt="42 Norm">
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen" alt="Status">
</p>

---

## 📋 Description

**ft_printf** is a 42 curriculum project that involves recoding the standard `printf()` function from the C standard library. This project teaches you how to handle variadic functions, parse format strings, and implement a clean, extensible C library.

The goal is to create a function that mimics the behavior of the original `printf()` while learning fundamental concepts about variadic functions, format string parsing, and proper C programming practices.

### Project Goals

- **Discover variadic functions**: Master `va_start`, `va_arg`, `va_copy`, and `va_end` macros
- **Format string parsing**: Understand how format strings are parsed and processed
- **Clean architecture**: Write well-structured, extensible code
- **Code quality**: Follow 42 Norm standards and write robust C code
- **Library integration**: Create a reusable library for future projects

---

## 🛠️ Instructions

### Compilation

To compile the library and create the static archive file:

```bash
make
```

### Available Make Rules

```bash
make              # Compile the library (creates libftprintf.a)
make all          # Same as make
make clean        # Remove object files (.o)
make fclean       # Remove object files and the library
make re           # Recompile everything (fclean + all)
make bonus        # Compile with bonus features (if implemented)
```

### Using ft_printf

To use this library in your own projects:

1. Copy the compiled `libftprintf.a` and `ft_printf.h` to your project
2. Include the header in your code:
   ```c
   #include "ft_printf.h"
   ```
3. Compile your project with the library:
   ```bash
   gcc -Wall -Wextra -Werror -o myprogram myprogram.c -L. -lftprintf
   ```

### Example Usage

```c
#include "ft_printf.h"

int main(void)
{
    int count;
    
    count = ft_printf("Hello, %s!\n", "World");
    ft_printf("Number: %d, Hex: %x\n", 42, 42);
    ft_printf("Pointer: %p\n", (void *)&count);
    return (0);
}
```

---

## 📚 Supported Conversions

| Conversion | Description | Example |
|-----------|-------------|---------|
| `%c` | Single character | `ft_printf("%c\n", 'A');` → `A` |
| `%s` | String | `ft_printf("%s\n", "Hello");` → `Hello` |
| `%p` | Void pointer (hex) | `ft_printf("%p\n", ptr);` → `0x7fff...` |
| `%d` | Decimal integer | `ft_printf("%d\n", -42);` → `-42` |
| `%i` | Integer (base 10) | `ft_printf("%i\n", 42);` → `42` |
| `%u` | Unsigned decimal | `ft_printf("%u\n", 4294967295);` → `4294967295` |
| `%x` | Hex lowercase | `ft_printf("%x\n", 255);` → `ff` |
| `%X` | Hex uppercase | `ft_printf("%X\n", 255);` → `FF` |
| `%%` | Percent sign | `ft_printf("%%\n");` → `%` |

---

## 🎯 Technical Specifications

### Compilation Requirements

- **Compiler**: `cc` (C compiler)
- **Flags**: `-Wall -Wextra -Werror` (mandatory)
- **External functions**: `malloc`, `free`, `write`, `va_start`, `va_arg`, `va_copy`, `va_end`
- **Library creation**: Using `ar` command (NOT libtool)
- **Bonus rules**: Optional `make bonus` for additional flags

### Code Standards

- **No buffer management**: Output directly using `write()` system call
- **No memory leaks** tolerated
- **Proper memory management**: All allocated memory must be freed
- **No segmentation faults** or unexpected crashes
- **Adherence to 42 Norm**: Required for all source files

### Output

- **Main library**: `libftprintf.a` (static archive)
- **Header file**: `ft_printf.h` (function prototype)
- **Return value**: Total characters printed (same as standard printf)

---

## 🏗️ Architecture & Implementation

### Core Functions

The library is organized into modular components:

**Main dispatcher:**
- `ft_printf()` - Entry point, format string parser, argument handler

**Conversion handlers:**
- `ft_putcharlen()` - Character conversion and output
- `ft_putstrlen()` - String conversion and output
- `ft_putnbrlen()` - Signed integer conversion
- `ft_unsilen()` - Unsigned integer conversion
- `ft_hexalen()` - Hexadecimal conversion (lowercase)
- `ft_toupper()` - Hexadecimal conversion (uppercase)
- `ft_ptrlen()` - Pointer conversion (hexadecimal format)

### Algorithm Design

The parsing algorithm works as follows:

```
1. Read format string character by character
2. When '%' is found:
   a. Read the next character (conversion type)
   b. Use variadic functions to get the argument
   c. Call the appropriate conversion handler
   d. Add returned character count to total
3. For non-'%' characters:
   a. Write directly using write()
   b. Increment character count
4. Return total character count
```

### Why This Architecture?

- **Modularity**: Each conversion type is independent and maintainable
- **Extensibility**: Adding new format specifiers requires minimal changes
- **Efficiency**: Pre-calculated lengths prevent multiple output passes
- **Compliance**: Direct `write()` usage avoids buffer management complexity
- **Clean separation**: Format parsing is separate from output logic

---

## 📖 Resources

### C Programming Documentation
- [printf() Documentation](https://man7.org/linux/man-pages/man3/printf.3.html) - Official printf manual page
- [stdarg.h - Variadic Functions](https://en.cppreference.com/w/c/variadic) - Variable argument list handling
- [write() System Call](https://man7.org/linux/man-pages/man2/write.2.html) - Low-level output

### Variadic Functions & Format Strings
- [Variadic Functions Tutorial](https://www.tutorialspoint.com/cprogramming/c_variable_arguments.htm) - Complete variadic function guide
- [Format String Parsing](https://en.wikipedia.org/wiki/Printf_format_string) - Understanding format specifiers
- [Pointer Arithmetic](https://en.cppreference.com/w/c/language/operator_arithmetic) - Working with pointers

### 42 School Resources
- [42 Norm](https://github.com/42School/42cursus/blob/main/docs/en.norm.pdf) - Official 42 coding standard
- [42 Intranet](https://intra.42.fr) - Access to official project guidelines

### How AI Was Used

AI was utilized for **documentation and README creation purposes only**:
- Structuring the README following 42 standards and best practices
- Organizing function descriptions and technical specifications
- Providing clear compilation and usage instructions

**AI was NOT used for**:
- Implementing core ft_printf parsing logic
- Writing conversion handler functions
- Problem-solving for variadic function challenges

This aligns with 42's philosophy of building strong foundational knowledge through genuine intellectual effort and peer learning.

---

## 📝 Project Structure

```
ft_printf/
├── Makefile           # Build configuration
├── ft_printf.h        # Header with ft_printf prototype
├── ft_printf.c        # Main function and dispatcher
├── ft_*.c             # Conversion handler implementations
├── README.md          # This file
└── assets/            # Project assets (optional)
```

### Helper Files

- `ft_putcharlen.c` - Character output and length calculation
- `ft_putstrlen.c` - String output and length calculation
- `ft_putnbrlen.c` - Decimal number output
- `ft_unsilen.c` - Unsigned integer output
- `ft_hexalen.c` - Hexadecimal conversion (lowercase)
- `ft_ptrlen.c` - Pointer hexadecimal formatting
- `ft_toupper.c` - Hexadecimal uppercase conversion

---

## ✅ Verification

To verify that your implementation is working correctly:

1. Compile the library: `make`
2. Create a test program that uses ft_printf
3. Compare output with standard printf
4. Test edge cases and format combinations

Example test:
```bash
gcc -Wall -Wextra -Werror -o test test.c -L. -lftprintf
./test
```

### Test Cases to Consider

- Basic conversions: `%c`, `%s`, `%d`, `%x`
- Negative numbers with `%d` and `%i`
- Unsigned integer boundaries with `%u`
- Pointer addresses with `%p`
- Multiple specifiers in one format string
- Percent sign escaping: `%%`
- Empty strings and NULL pointers

---

## 📌 Important Notes

- The function prototype is: `int ft_printf(const char *, ...);`
- Return value is the total number of characters printed
- Output is done directly via `write()` (no buffering)
- Handles undefined behavior appropriately (no segfaults)
- All memory is properly managed (no leaks)
- Code strictly follows 42 Norm standards
- Helper functions should be marked `static` to limit scope

---

## 🎁 Bonus Features

If implemented, the bonus part includes:

- **Flags**: `-`, `0`, `.` (width and precision modifiers)
- **Additional flags**: `#`, `+`, and space (` `)
- **Field width**: Minimum field width for output
- **Precision**: Control over number of digits or string length

Bonus implementation requires careful planning to maintain code clarity and avoid excessive complexity.

---

*Last updated: May 2026*
