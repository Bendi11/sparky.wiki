## Basic Control Flow: If and Else
If and else statements should be very familiar to nearly any other programming language, but for the new programmer: 
`if` statements evaluate a condition, and if it is true, then statements are executed. An `else` block can follow the 
if block, and executes a set of statements if the condition is false.
```rust
if 2 > 1 {
    //Will be executed because 2 is greater than 1
} else {
    //Will not be executed
}
```

## Looping with `while` statements
A `while` statement is very similar to an if statement, but instead of continuing to the later code if the expression is true,
a while statement loops and starts executing statements again.
```rust
while true {
    //Executes forever...
}
```
While statements can be "broken from" with the `break` keyword. It stops the execution of the while body, moving to the statements
after it.
```rust
while true {
    break; //Break from the infinite loop
}
```

## Fast case matching with `switch` statements
The `switch` statement is treated the exact same as in C. It only matches with integer values, and is usually faster than a simple if else chain.
Default cases can be given with the `else` keyword instead of a case value.
```c
switch a {
    1 -> {
        ret 101;
    },
    //Default case
    else -> {

    }
}
```