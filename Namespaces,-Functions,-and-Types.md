# Namespaces
**Namespaces** are very similar to C++'s namespace language construct, and are less featured than, say, Rust's module
system. They serve to reduce the need for manual namespacing using underscores. Namespaces are declared with the 
`ns` keyword, like so: 
```rust
ns std::io::fs {

}
```

Writing fully qualified names using namespaces can be tiring, so a language construct exists to import a namespace into the current namespace.
This is the `use` keyword, and will treat the imported namespace as a nested namespace of the current one.
```rust
ns std::io::fs {
    fun print() void
}

use std::io::fs
fun main() i32 {
    fs::print();
    ret 0;
}
```


## Namespaces and name mangling
Namespaces are the only name mangling that happens in Spark. To avoid any name mangling, for example when writing an interface
to a C library, declarations should be placed in the root namespace.

# Functions
Functions are declared in a way more similar to Rust than C or C++, as they are not declared by writing the return type followed by
the name of the function. Instead, they are declared with the `fun` keyword, followed by any modifiers *(`const`, `ext`, etc.)*, then the 
function name. An example function declaration is as follows: 
```kotlin
fun main() i32
```
Note that no semicolon is required after a function prototype or body.

# Structs and Unions
Structs in spark function nearly the same as in C, but are defined differently. 
### Example struct definition
```rust
struct Data {
    i32 integer,
    u8 ptr data
}
```
Structs fields, like in C, are always represented in memory exactly as they are defined. For example, if the first member of a struct
is an `i32`, then the a pointer to that struct can be casted to an `i32 ptr` and dereferenced to get the first member.

## Unions
Unions in spark also function the exact same as C. For those not familiar with the concept of a union,
they are data structures that are only sized as large as the largest type they contain. They can be thought of as a struct that can only 
contain one member at a time.
## Example union definition
```rust
union Either {
    i32 this,
    u8 ptr that
}
```
The size of a union is only as large as the largest member.

[Next Page (Control Flow)](https://github.com/Bendi11/spark/wiki/Control-Flow)