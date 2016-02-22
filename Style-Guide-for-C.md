# Naming convention

Identifier type | Rules for naming                        | Examples
----------------|:---------------------------------------:|---------
Namespaces      | **lower_case**                          | `namespace std;`
Classes         | **CamelCase**                           | `Class MyClass;`
Methods         | **camelCase**                           | `void myMethod();`
Class variables | **lower_case** with trailing underscore | `int class_field_;`
Local variables | **lower_case**                          | `int foo_bar;`
Constants       | **UPPER_CASE**                          | `#define MAX_LIGHTS 8`
Header files    | **lower_case.hpp**                      | `my_class.hpp`
Source files    | **lower_case.cpp**                      | `my_class.cpp`


# Coding convention

### Use:
* **const** where it is appropriate
* **final** in classes that are not designed to be inherited
* **override** in methods that override a inherited method
* **constexpr** where code can be computed at compile time

### Don't:
* indent namespaces
* use non-standard C++

### Don't use:
Don't use                                     | instead use
----------------------------------------------|------------
macros                                        | **constexpr**
using-directives (ex. `using namespace std;`) | using-declarations (ex. `using std::vector`)
using-declarations in header files            | using-declarations in source files
cast functions like atoa, atoi etc.           | **boost::lexical_cast**
`#pragma once` guards                         | `#ifndef` guards
C format functions (printf, sscanf etc.)      | the appropriate **STL** or **boost** function
`#ifdef` (ex. `#ifdef DEBUG`)                 | `#if` (ex. `#if DEBUG`)

### Avoid using:
avoid using                                      | instead use
-------------------------------------------------|------------
C-style pointers (ex. `int* ptr`)                | **shared_ptr** and **unique_ptr**