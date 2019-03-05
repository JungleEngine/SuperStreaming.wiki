
### Language

We are using C++11 throughout the code base.

### Naming Conventions

* Namespaces: a single (preferably short) word in lower case
  - excepted for namespaces hiding implementation details in header files: in this case, add a `_impl` suffix: `namespace thread_impl`.
* Types, enums, unions, structs, classes, public constants: CamelCaps.
* Functions, variables, class methods and members:
  - lower case, words separated with underscores
  - global variables: `g_` prefix
  - class members: `m_` prefix

### Coding Style

#### `#include` statements

Group `#include` statements by category (in this order):

1. In `.cpp` files, start by including the matching header file.
2. Then header files from third party libraries, if any.
3. Then standard header files.

Within each category, keep all `#include` statements ordered alphabetically.

#### Usage of `struct` and `class`

Use `struct` only for trivial classes, otherwise stick to `class`, even if all members are public. The goal is to simplify forward declarations, where it is mandatory to use the same keyword (`struct` or `class`) as in the definition.

#### `inline` keyword

In general, don't *declare* functions/methods inline, but *define* them as inline.

#### `const` keyword

Use `const` copiously. Everything that can be `const` should be `const`, including integral parameters of functions and methods.

#### `override` keyword

When overriding a virtual methods, always tag the method with [`override`](http://en.wikipedia.org/wiki/C%2B%2B11#Explicit_overrides_and_final). Don't repeat `virtual` for overriden methods.

#### Comments

* Comments on their own lines start with a capital letter and end with a period.
* Comments on the same line as code start with a lower case letter and don't end with a period.

### Formatting

#### Source Files

* Header files must have a `.h` extension and source files must have a `.cpp` extension.
* All header and source files must begin and end with an empty line.

#### Indentation

* Tab size 4, indent 4, tabs as spaces.
* Curly braces on their own line.
* Keywords `public`, `protected` and `private` indented with two spaces.
* Preprocessor directives such as `#ifdef`, `#endif`, `#pragma`, etc. must be left-aligned (no indentation).
* Namespaces: the contents of all namespaces (including anonymous namespaces) must be indented, _except_ for top-level namespaces where that would result in the entire file being indented, wasting a level of indentation without any benefit.

#### Spacing

* Operators `+` `-` `*` `/` `%` `=` `==` `!=` `<` `>` `<=` `>=`
  - surrounded by spaces
  - excepted after 'operator' keyword.
* References and pointers: `int& x`, `int* p`.
* No spaces around brackets.
* No spaces around parentheses, excepted after control flow keywords (`if` `for` `while` `do`).
* No space before commas, one space after commas: `int x, y;`
* No space between `delete` and `[]`: `delete[] array;`
* During definition, `template <...>` statements go on their one line.

### Header Files and Forward Declarations

Whenever possible, forward declarations are preferred.

We follow the IWYU ("Include What You Use") rule. This rule states that every C++ source file (`.h` and `.cpp`) _must_ include all header files it relies on, _even_ if those already included indirectly via other header files.

The only exception is that `.cpp` files must not repeat includes already present in their "interface" header file, i.e. `foo.cpp` must not repeat includes from `foo.h`.

The IWYU rule, or at least the term, was popularized by Google via their iwyu tool: https://include-what-you-use.org/

### User Interfaces