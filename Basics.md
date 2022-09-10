# Welcome to the Gullian wiki!

## Basic types
```go
bool int float ptr str array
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