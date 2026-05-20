
## 1. Variables and Types

* Use bool naturally: The book teaches you to include <stdbool.h> to use bool, true, and false. In modern C, these are built-in keywords. You no longer need to include that header.
* Safer null pointers: When the book introduces NULL for pointers, prefer using nullptr in your actual code. It prevents accidental bugs where NULL is treated as the integer 0.
* True empty parameters: When writing a function that takes no arguments, the book teaches you to write void func(void). Modern C allows you to just write void func(), exactly like in C++.

## 2. Syntax Cleanups

* Forget Trigraphs: The book mentions "trigraphs" (strange 3-character combinations like ??= for #). These have been completely removed from the language. Ignore them.
* Old Function Styles: You might see mentions of old K&R style function declarations in historical footnotes. Modern C has completely banned them; always use standard prototypes.

## 3. Compiler Errors to Expect

* Stricter Type Matching: Modern compilers are much stricter than they were in 2008. If a function returns an integer, you must return an integer. "Implied" types are no longer tolerated.
* Set your compiler flags: To practice what you read without errors, tell your compiler to accept modern standards. Use the flag -std=c23 (or -std=c2x) when compiling with GCC or Clang.


