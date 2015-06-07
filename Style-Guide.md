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