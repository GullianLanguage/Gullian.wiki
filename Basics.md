# Welcome to the Gullian wiki!

## Basic types
```cpp
bool int float ptr str std.vec.Vector
```

## Type declarations
This is how you declare data structures in Gullian

```rust

enum Genre {
    Mistery,
    Action,
    Romance
}

struct Book {
    genre: Genre,
    title: str,
    author: str
}

struct Hq {
    genre: Genre,
    title: str,
    author: str
}

union BookAndHq {
    book: Book, 
    hq: Hq
}
```

## Function Declarations
```kotlin
fun add(a: int, b: int) : int {
    return a + b
}

# You can also override functions
fun add(a: float, b: float) : int {
    return a + b
}
```