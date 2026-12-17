# Episode 06. Structs

> **Series:** Rust for JS Devs &nbsp;|&nbsp; **Prerequisite:** [Episode 05. Borrowing and references](./episode-05-borrowing.md)

*A struct is a named group of fields. The whole value is mutable, or none of it is. `..user` moves the fields you did not replace.*

This episode follows [The Rust Book, chapter 5.1, Defining and Instantiating Structs](https://doc.rust-lang.org/book/ch05-01-defining-structs.html), [chapter 5.2, An Example Program Using Structs](https://doc.rust-lang.org/book/ch05-02-example-structs.html), and [chapter 5.3, Method Syntax](https://doc.rust-lang.org/book/ch05-03-method-syntax.html), and [Rust By Example, Structures](https://doc.rust-lang.org/rust-by-example/custom_types/structs.html). Names match the Book. `User`, `build_user`, `Color`, `Point`, `AlwaysEqual`, `Rectangle`, `area`, `can_hold`, and `square` are the Book's examples. `set_width` and `into_width` are this file's names for the two receivers the Book describes and does not spell out as their own methods.

A struct owns its fields. Storing a reference in a field is the `dangle` problem from episode 05, written on a type. That syntax is lifetimes. The Book teaches it in chapter 10. This episode stores `String`.

---

## 01 · A struct names its fields

[Defining and Instantiating Structs](https://doc.rust-lang.org/book/ch05-01-defining-structs.html) compares a struct to a tuple. Both hold values of mixed types. A struct names each piece. Field order in the literal does not have to match the definition.

**JavaScript.** An object literal is a bag of properties. You can add a property later. You can change one property when the binding is `const`.

```js
const user = {
  active: true,
  username: "someusername123",
  email: "someone@example.com",
  signInCount: 1,
};

user.email = "anotheremail@example.com";
user.nickname = "ada";
```

**Rust.** Listing 5-1 is `User`. Listing 5-2 fills one in. Listing 5-3 changes `email`, and the binding is `mut`.

```rust
struct User {
    active: bool,
    username: String,
    email: String,
    sign_in_count: u64,
}

fn main() {
    let mut user1 = User {
        active: true,
        username: String::from("someusername123"),
        email: String::from("someone@example.com"),
        sign_in_count: 1,
    };
    user1.email = String::from("anotheremail@example.com");
    assert_eq!(user1.email, "anotheremail@example.com");
    assert_eq!(user1.username, "someusername123");
    assert!(user1.active);
    assert_eq!(user1.sign_in_count, 1);
}
```

The fields live with the value. The two `String` fields own their buffers, the same way a `String` binding did in episode 04.

```text
user1
  active          true
  username  ptr   --------------->  someusername123
  email     ptr   --------------->  someone@example.com
  sign_in_count   1
```

The whole binding is mutable, or none of it is. You cannot mark a single field `mut`. The next block does not compile. `E0594`, "cannot assign to `user1.email`, as `user1` is not declared as mutable".

```rust
struct User {
    active: bool,
    username: String,
    email: String,
    sign_in_count: u64,
}

fn main() {
    let user1 = User {
        active: true,
        username: String::from("someusername123"),
        email: String::from("someone@example.com"),
        sign_in_count: 1,
    };
    user1.email = String::from("anotheremail@example.com");
}
```

Every field has to be present. The next block does not compile. `E0063`, "missing fields `email`, `sign_in_count` and `username` in initializer of `User`".

```rust
struct User {
    active: bool,
    username: String,
    email: String,
    sign_in_count: u64,
}

fn main() {
    let _user = User { active: true };
}
```

A field that is not in the struct does not compile. `E0560`, "struct `User` has no field named `nickname`".

```rust
struct User {
    active: bool,
    username: String,
    email: String,
    sign_in_count: u64,
}

fn main() {
    let _user = User {
        active: true,
        username: String::from("someusername123"),
        email: String::from("someone@example.com"),
        sign_in_count: 1,
        nickname: String::from("ada"),
    };
}
```

**False friend.** JavaScript will store `nickname` on the object. TypeScript excess-property checks are a compile-time warning on object literals, and a widened variable can still grow. A Rust struct has the fields in its definition. There is no prototype to hang another property on.

Inside this one file the fields are visible. Privacy across modules is the Book's chapter 7. This episode does not split the program into modules.

---

## 02 · Field init shorthand and struct update

[Listing 5-4](https://doc.rust-lang.org/book/ch05-01-defining-structs.html#using-the-field-init-shorthand) is `build_user`. When the parameter and the field share a name, Listing 5-5 writes `email` once. That is field init shorthand. It is the same as `email: email`.

```rust
struct User {
    active: bool,
    username: String,
    email: String,
    sign_in_count: u64,
}

fn build_user(email: String, username: String) -> User {
    User {
        active: true,
        username,
        email,
        sign_in_count: 1,
    }
}

fn main() {
    let user1 = build_user(
        String::from("someone@example.com"),
        String::from("someusername123"),
    );
    assert_eq!(user1.email, "someone@example.com");
    assert_eq!(user1.username, "someusername123");
    assert!(user1.active);
    assert_eq!(user1.sign_in_count, 1);
}
```

[Struct update syntax](https://doc.rust-lang.org/book/ch05-01-defining-structs.html#creating-instances-with-struct-update-syntax) fills the fields you did not name from another instance. `..user1` comes last. Listing 5-7 sets a new `email` and takes the rest from `user1`.

`..` moves, the same way assignment moved in episode 04. `username` is a `String`, so it moves into `user2`. `active` and `sign_in_count` are `Copy`, so they are copied. `email` was replaced, so `user1.email` is still `user1`'s.

```text
let user2 = User { email: a new String, ..user1 }

user1.username   moved into user2
user1.email      still user1's, it was not taken
user2.email      the new String
user2.username   the String that used to be user1's
```

The copied fields and the leftover `email` still read.

```rust
struct User {
    active: bool,
    username: String,
    email: String,
    sign_in_count: u64,
}

fn main() {
    let user1 = User {
        email: String::from("someone@example.com"),
        username: String::from("someusername123"),
        active: true,
        sign_in_count: 1,
    };
    let user2 = User {
        email: String::from("another@example.com"),
        ..user1
    };
    assert_eq!(user1.email, "someone@example.com");
    assert!(user1.active);
    assert_eq!(user1.sign_in_count, 1);
    assert_eq!(user2.username, "someusername123");
}
```

The moved field does not. The next block does not compile. `E0382`, "borrow of moved value: `user1.username`". The note says the move happens because `username` is a `String`, which does not implement `Copy`.

```rust
struct User {
    active: bool,
    username: String,
    email: String,
    sign_in_count: u64,
}

fn main() {
    let user1 = User {
        email: String::from("someone@example.com"),
        username: String::from("someusername123"),
        active: true,
        sign_in_count: 1,
    };
    let _user2 = User {
        email: String::from("another@example.com"),
        ..user1
    };
    println!("{}", user1.username);
}
```

Give `user2` its own `username` as well, and only `Copy` fields come from `user1`. Then `user1` stays whole. The quick reference at the bottom does that.

**False friend.** JavaScript `{ ...user1, email: "another@example.com" }` leaves `user1` usable. A nested object would still be shared. Rust `..user1` moves each non-`Copy` field you did not replace. It is not a shallow copy of one shared object.

---

## 03 · Tuple structs and unit-like structs

A tuple struct has a name and numbered fields. `Color` and `Point` both hold three `i32` values. They are different types. Access is `.0`, `.1`, `.2`. Destructuring names the type: `let Point(x, y, z) = origin`.

```rust
struct Color(i32, i32, i32);
struct Point(i32, i32, i32);

fn main() {
    let black = Color(0, 0, 0);
    let origin = Point(0, 0, 0);
    let Point(x, y, z) = origin;
    assert_eq!((black.0, black.1, black.2, x, y, z), (0, 0, 0, 0, 0, 0));
}
```

The next block does not compile. `E0308`, "mismatched types", expected `Color`, found `Point`.

```rust
struct Color(i32, i32, i32);
struct Point(i32, i32, i32);

fn paint(_color: Color) {}

fn main() {
    let origin = Point(0, 0, 0);
    paint(origin);
}
```

**False friend.** TypeScript types are structural. Two object types with the same fields can often stand in for each other. Rust types are nominal. The name `Color` and the name `Point` are the types, even when the fields match. A plain tuple `(i32, i32, i32)` is a third type.

A unit-like struct has no fields. The definition ends in a semicolon. `AlwaysEqual` is the Book's example. The Book's reason to have one is a trait with no data, in chapter 10. Constructing it is the syntax.

```rust
struct AlwaysEqual;

fn main() {
    let _subject = AlwaysEqual;
}
```

---

## 04 · The struct owns its fields

`User` stores `String`, not `&str`, so the struct owns the bytes for as long as the struct lives. A reference field without a lifetime does not compile. `E0106`, "missing lifetime specifier", on the `&str`. The help text introduces a named lifetime. That is the same error family as `dangle` in episode 05.

```rust
struct User {
    username: &str,
}

fn main() {}
```

The repair in this episode is the owned `String` from section 01. Lifetimes are how you store a borrow in a struct. The Book's chapter 10 is that chapter. This file does not write `'a`.

---

## 05 · Methods and associated functions

[Chapter 5.2](https://doc.rust-lang.org/book/ch05-02-example-structs.html) builds a `Rectangle` and prints it. `{}` asks for `Display`. The next block does not compile. `E0277`, "`Rectangle` doesn't implement `std::fmt::Display`". The note says you may be able to use `{:?}`.

```rust
struct Rectangle {
    width: u32,
    height: u32,
}

fn main() {
    let rect = Rectangle {
        width: 30,
        height: 50,
    };
    println!("{rect}");
}
```

`{:?}` asks for `Debug`. Without the derive, that is also `E0277`. The help text is `#[derive(Debug)]`.

```rust
struct Rectangle {
    width: u32,
    height: u32,
}

fn main() {
    let rect = Rectangle {
        width: 30,
        height: 50,
    };
    println!("{rect:?}");
}
```

With the derive, `{:?}` prints the fields on one line and `{:#?}` prints them indented. `dbg!` prints to stderr and returns the value, so you can wrap an expression in it. The quick reference uses `format!` so the check does not depend on stderr.

[Method Syntax](https://doc.rust-lang.org/book/ch05-03-method-syntax.html) puts `area` in an `impl` block. The first parameter is `self`. `&self` is short for `self: &Self`, and `Self` means `Rectangle` inside this `impl`. The call is `rect1.area()`. The Book's Listing 5-13 is that method. The function it replaces took `rectangle: &Rectangle` and returned `width * height`. The method is that function, with the receiver written as `&self`.

```rust
#[derive(Debug)]
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    fn area(&self) -> u32 {
        self.width * self.height
    }
}

fn main() {
    let rect1 = Rectangle {
        width: 30,
        height: 50,
    };
    assert_eq!(rect1.area(), 1500);
}
```

The three receivers are the three borrows from episode 05:

```mermaid
flowchart TB
  call["a method call"] --> recv{"the first parameter"}
  recv -->|"shared self"| read["reads, the caller keeps the value"]
  recv -->|"mutable self"| write["may write, the caller keeps the value"]
  recv -->|"owned self"| consume["takes ownership, the caller loses the value"]
```

`area` is the shared receiver. The caller keeps `rect1`.

The Book also shows a method named `width` beside the field `width`. Parentheses mean the method. No parentheses means the field. Rust does not generate getters for you.

```rust
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    fn width(&self) -> bool {
        self.width > 0
    }
}

fn main() {
    let rect1 = Rectangle {
        width: 30,
        height: 50,
    };
    assert!(rect1.width());
    assert_eq!(rect1.width, 30);
    assert_eq!(rect1.height, 50);
}
```

A method that writes takes `&mut self`, and the binding is `mut`. `set_width` is this file's name for that receiver.

```rust
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    fn set_width(&mut self, width: u32) {
        self.width = width;
    }
}

fn main() {
    let mut rect1 = Rectangle {
        width: 30,
        height: 50,
    };
    rect1.set_width(10);
    assert_eq!(rect1.width, 10);
    assert_eq!(rect1.height, 50);
}
```

A method that takes `self` by value consumes the rectangle. The Book calls that rare. You use it when the method turns the value into something else and the caller should not keep the original. `into_width` is this file's name for that receiver. The next block does not compile. `E0382`, "borrow of moved value: `rect`". The note says `into_width` takes ownership of the receiver `self`, which moves `rect`.

```rust
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    fn into_width(self) -> u32 {
        self.width
    }
}

fn main() {
    let rect = Rectangle {
        width: 8,
        height: 2,
    };
    let _w = rect.into_width();
    println!("{}", rect.width);
}
```

Calling `rect1.area()` and `(&rect1).area()` is the same call. Rust adds `&`, `&mut`, or `*` so the receiver matches the method. The Book's name for that is automatic referencing and dereferencing. There is no `->` operator to learn. The `Point::distance` sample in that section is a different `Point` from the tuple struct above, which is why this file shows the two calls on `Rectangle`.

`can_hold` is Listing 5-15. It borrows a second rectangle. Both dimensions of the other rectangle have to be smaller. Equal sides do not count, because the comparison is `>`.

```rust
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    fn can_hold(&self, other: &Rectangle) -> bool {
        self.width > other.width && self.height > other.height
    }
}

fn main() {
    let rect1 = Rectangle {
        width: 30,
        height: 50,
    };
    let rect2 = Rectangle {
        width: 10,
        height: 40,
    };
    let rect3 = Rectangle {
        width: 60,
        height: 45,
    };
    assert!(rect1.can_hold(&rect2));
    assert!(!rect1.can_hold(&rect3));
}
```

An associated function lives in the `impl` and does not take `self`. `String::from` is one. `Rectangle::square` is the Book's constructor. `new` is a common name and is not a keyword. `Self` in the signature is `Rectangle`.

```rust
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    fn square(size: u32) -> Self {
        Self {
            width: size,
            height: size,
        }
    }
}

fn main() {
    let sq = Rectangle::square(3);
    assert_eq!((sq.width, sq.height), (3, 3));
}
```

The Book's Listing 5-16 splits `area` and `can_hold` into two `impl Rectangle` blocks. One block is the same program. Multiple blocks matter later, with generics.

**False friend.** A JavaScript method receives `this` from the call. Take the function off the object and `this` changes. Rust `self` is a parameter with a type. `area` is not sitting on a prototype, and it is not found by walking a chain. The `impl` is where the methods of `Rectangle` are.

**False friend.** `console.log({ width: 30, height: 50 })` prints the object. `println!("{rect}")` does not print a struct until you ask for a formatter the type implements. `Display` is `{}`. `Debug` is `{:?}`, and a struct gets `Debug` from `#[derive(Debug)]`.

---

## 06 · JavaScript beside Rust

| Idea | JavaScript or TypeScript | Rust |
| --- | --- | --- |
| Group named fields | an object literal | `struct User { ... }` |
| Skip a field | the property is `undefined` | `E0063`, every field is set |
| Add a property | `user.nickname = "ada"` | `E0560`, the field has to be in the struct |
| Change one field | `user.email = ...` even on a `const` object | the whole binding is `mut`, or the assignment is `E0594` |
| Copy most fields | `{ ...user1, email }` leaves `user1` usable | `..user1` moves each non-`Copy` field you did not replace |
| Same fields, different name | structural typing often accepts both | `Color` and `Point` are different types, `E0308` |
| Method receiver | `this`, decided by the call | `self`, `&self`, or `&mut self` |
| Read a field from a method | `this.width` | `&self`, the caller keeps the value |
| Write a field from a method | assign `this.width` | `&mut self`, and the binding is `mut` |
| Use the value up | uncommon | `self` by value, then `E0382` |
| Constructor | `new Rectangle()` or a factory | `Rectangle::square`, an associated function |
| Print the value | `console.log` | `{:?}` after `#[derive(Debug)]` |

---

## 07 · Quick reference

`build_user` uses field init shorthand. `user2` replaces both `String` fields, so `user1` stays whole. `set_width` and `into_width` are this file's methods. The rest of the names are the Book's.

```rust
struct User {
    active: bool,
    username: String,
    email: String,
    sign_in_count: u64,
}

fn build_user(email: String, username: String) -> User {
    User {
        active: true,
        username,
        email,
        sign_in_count: 1,
    }
}

struct Color(i32, i32, i32);
struct Point(i32, i32, i32);

struct AlwaysEqual;

#[derive(Debug)]
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    fn area(&self) -> u32 {
        self.width * self.height
    }

    fn width(&self) -> bool {
        self.width > 0
    }

    fn set_width(&mut self, width: u32) {
        self.width = width;
    }

    fn into_width(self) -> u32 {
        self.width
    }

    fn can_hold(&self, other: &Rectangle) -> bool {
        self.width > other.width && self.height > other.height
    }

    fn square(size: u32) -> Self {
        Self {
            width: size,
            height: size,
        }
    }
}

fn main() {
    let mut user1 = build_user(
        String::from("someone@example.com"),
        String::from("someusername123"),
    );
    user1.email = String::from("anotheremail@example.com");
    assert_eq!(user1.email, "anotheremail@example.com");
    assert!(user1.active);
    assert_eq!(user1.sign_in_count, 1);

    let user2 = User {
        email: String::from("another@example.com"),
        username: String::from("other"),
        ..user1
    };
    assert_eq!(user1.email, "anotheremail@example.com");
    assert_eq!(user1.username, "someusername123");
    assert!(user1.active);
    assert_eq!(user2.email, "another@example.com");
    assert_eq!(user2.username, "other");
    assert!(user2.active);
    assert_eq!(user2.sign_in_count, 1);

    let black = Color(0, 0, 0);
    let origin = Point(0, 0, 0);
    let Point(x, y, z) = origin;
    assert_eq!((black.0, black.1, black.2, x, y, z), (0, 0, 0, 0, 0, 0));
    let _subject = AlwaysEqual;

    let rect1 = Rectangle {
        width: 30,
        height: 50,
    };
    assert_eq!(rect1.area(), 1500);
    assert_eq!((&rect1).area(), 1500);
    assert!(rect1.width());
    assert_eq!(rect1.width, 30);

    let mut resized = Rectangle {
        width: 30,
        height: 50,
    };
    resized.set_width(10);
    assert_eq!(resized.width, 10);

    let rect2 = Rectangle {
        width: 10,
        height: 40,
    };
    let rect3 = Rectangle {
        width: 60,
        height: 45,
    };
    assert!(rect1.can_hold(&rect2));
    assert!(!rect1.can_hold(&rect3));

    let sq = Rectangle::square(3);
    assert_eq!(sq.area(), 9);
    assert!(format!("{sq:?}").contains('3'));

    let consumed = Rectangle {
        width: 8,
        height: 2,
    };
    assert_eq!(consumed.into_width(), 8);
}
```

---

## Summary

- A struct names its fields. Every field is set. The whole binding is `mut`, or an assignment to a field is `E0594`.
- Field init shorthand writes `email` once when the parameter has that name. `..user1` moves non-`Copy` fields you did not replace.
- `Color` and `Point` are different types even when the fields match. A unit-like struct has no fields.
- Store owned data. A reference field without a lifetime is `E0106`.
- `&self` reads, `&mut self` writes, and `self` consumes. `Rectangle::square` is an associated function. `{:?}` needs `Debug`.

---

## Up next. Episode 07

**Enums and pattern matching.**

A struct is one shape with all of its fields. An enum is one value that is one of several shapes, and `match` is how you take it apart.
