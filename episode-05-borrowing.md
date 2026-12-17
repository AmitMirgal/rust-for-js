# Episode 05. Borrowing and references

> **Series:** Rust for JS Devs &nbsp;|&nbsp; **Prerequisite:** [Episode 04. Ownership](./episode-04-ownership.md)

*A reference uses a value while the owner stays put. Many shared borrows can exist at once. One mutable borrow is exclusive.*

This episode follows [The Rust Book, chapter 4.2, References and Borrowing](https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html) and [chapter 4.3, The Slice Type](https://doc.rust-lang.org/book/ch04-03-slices.html), and [Rust By Example, Borrowing](https://doc.rust-lang.org/rust-by-example/scope/borrow.html). Names match the Book, so you can read those chapters beside this file. `calculate_length`, `change`, `dangle`, `no_dangle`, and `first_word` are the Book's examples. Rust By Example states the borrow on a `Box`. This series has not introduced `Box`, so the samples stay with `String`.

Episode 04 stopped at the tuple `calculate_length` returns. The Book reuses that name here. The parameter is `&String`, and the return is the length. The owner never leaves the caller.

The two rules at the end of chapter 4.2 are what people call the borrow checker. One mutable reference, or any number of shared references. A reference has to stay valid.

---

## 01 · `&` borrows, and the owner stays

[References and Borrowing](https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html) starts from Listing 4-5. That function took a `String` and had to give it back. A reference is an address of a value someone else owns. The reference does not own it, so the end of the reference does not drop the value.

**JavaScript.** A string argument stays with the caller.

```js
function calculateLength(s) {
  return s.length;
}

const s1 = "hello";
console.log(calculateLength(s1));
console.log(s1);
```

**Rust.** `&s1` creates the reference. `s` in the function is `&String`.

```rust
fn calculate_length(s: &String) -> usize {
    s.len()
}

fn main() {
    let s1 = String::from("hello");
    let len = calculate_length(&s1);
    assert_eq!(len, 5);
    assert_eq!(s1, "hello");
}
```

`s1` still owns the buffer. The parameter points at `s1`. When `s` goes out of scope, the buffer stays.

![s1's header still points at the hello buffer. calculate_length's parameter is a borrow of s1, not a second owner, so the call does not free the buffer.](./diagrams/05-borrow.png)

Creating a reference is called borrowing. The Book's picture for it is Figure 4-6.

**False friend.** A JavaScript function can write the fields of an object argument. The caller and the function share the object. A shared Rust reference cannot write. Section 02 is that error. Section 03 is the reference that can write.

---

## 02 · A shared borrow cannot write

[Listing 4-6](https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html#mutable-references) calls `push_str` through `&String`. The next block does not compile. `rustc` reports `E0596`, "cannot borrow `*some_string` as mutable, as it is behind a `&` reference". The help text is to write `&mut String`.

```rust
fn change(some_string: &String) {
    some_string.push_str(", world");
}

fn main() {
    let s = String::from("hello");
    change(&s);
}
```

The binding has to be `mut` as well. `&mut` of an immutable binding is also `E0596`, "cannot borrow `s` as mutable, as it is not declared as mutable". The help text adds `mut` on the `let`.

```rust
fn main() {
    let s = String::from("hello");
    let _r = &mut s;
}
```

Episode 02's `mut` and this `&mut` are both required. `mut` allows the binding to be borrowed mutably. `&mut` is that borrow.

This one compiles. `change` is the Book's function.

```rust
fn change(some_string: &mut String) {
    some_string.push_str(", world");
}

fn main() {
    let mut s = String::from("hello");
    change(&mut s);
    assert_eq!(s, "hello, world");
}
```

The opposite of `&` is `*`, dereference. The Book points at that operator and leaves it for later chapters. You do not need `*` to call `push_str` or `len` on `&String`. Method calls follow the reference.

---

## 03 · `&mut` is exclusive

A mutable reference is exclusive. The next block does not compile. `E0499`, "cannot borrow `s` as mutable more than once at a time". `r1` is the first mutable borrow. `r2` is the second. The `println!` still uses `r1`.

```rust
fn main() {
    let mut s = String::from("hello");
    let r1 = &mut s;
    let r2 = &mut s;
    println!("{r1}, {r2}");
}
```

Shared references can share. A mutable reference cannot join them. The next block does not compile. `E0502`, "cannot borrow `s` as mutable because it is also borrowed as immutable". The `println!` is the later use of `r1`.

```rust
fn main() {
    let mut s = String::from("hello");
    let r1 = &s;
    let r2 = &s;
    let r3 = &mut s;
    println!("{r1}, {r2}, and {r3}");
}
```

Two shared borrows, with no mutable borrow, compile. Readers do not change the value under each other.

The Book's reason is data races. A data race is three things at once: two or more pointers reach the same data, at least one of them writes, and nothing synchronizes them. Rust refuses that program at compile time.

A new block ends the first mutable borrow, so a later one is allowed. The borrows are not simultaneous.

```rust
fn main() {
    let mut s = String::from("hello");
    {
        let r1 = &mut s;
        r1.push_str("!");
    }
    let r2 = &mut s;
    r2.push_str("?");
    assert_eq!(s, "hello!?");
}
```

Which borrow you want:

![A String parameter takes the owner and will drop it. A shared reference only reads, and push_str through it is E0596. A mutable reference is the one writer: a second &mut is E0499, and an overlapping & is E0502.](./diagrams/05-choice.png)

**False friend.** Two JavaScript names for one object can both write. After a Rust `&mut`, there is no second live name for that value until the mutable borrow ends.

---

## 04 · The borrow ends at its last use

A borrow starts where the reference is created. It lasts through the last use of that reference. It does not have to last until the closing brace of the block.

This compiles. The `assert_eq!` is the last use of `r1` and `r2`. The mutable borrow comes after that.

```rust
fn main() {
    let mut s = String::from("hello");
    let r1 = &s;
    let r2 = &s;
    assert_eq!(r1, r2);
    let r3 = &mut s;
    r3.push_str("!");
    assert_eq!(s, "hello!");
}
```

![r1 and r2 are shared borrows. Their last use is the assert. After that, r3 as &mut s is allowed.](./diagrams/05-timeline.png)

[Rust By Example, Freeze](https://doc.rust-lang.org/rust-by-example/scope/borrow/freeze.html) is the same rule on an assignment. A `mut` binding cannot be assigned while a shared borrow is still used. The next block does not compile. `E0506`, "cannot assign to `value` because it is borrowed".

```rust
fn main() {
    let mut value = 7;
    let borrowed = &value;
    value = 3;
    println!("{borrowed}");
}
```

End the borrow first, and the assignment compiles.

```rust
fn main() {
    let mut value = 7;
    {
        let borrowed = &value;
        assert_eq!(*borrowed, 7);
    }
    value = 3;
    assert_eq!(value, 3);
}
```

The `*` reads through the reference. `i32` is `Copy`, so `assert_eq!(borrowed, &7)` is the other way to write that check. The block is what ends the borrow before the assignment.

---

## 05 · A reference must not outlive its owner

A dangling reference would point at a value that has already been dropped. Rust rejects that at compile time. `dangle` is the Book's example. The next block does not compile. `E0106`, "missing lifetime specifier". The help line that matters here is "this function's return type contains a borrowed value, but there is no value for it to be borrowed from". The other help text says you are more likely to want an owned value.

```rust
fn dangle() -> &String {
    let s = String::from("hello");
    &s
}

fn main() {
    let _reference_to_nothing = dangle();
}
```

`s` is created inside `dangle`. The function's end drops `s`. The returned `&String` would point at that dropped buffer. The error names lifetimes. [The Book's chapter 10](https://doc.rust-lang.org/book/ch10-00-generics.html) teaches that syntax. This episode's repair is `no_dangle`. Return the `String`. Ownership moves out, and nothing is dropped on the way out.

```rust
fn no_dangle() -> String {
    let s = String::from("hello");
    s
}

fn main() {
    let owned = no_dangle();
    assert_eq!(owned, "hello");
}
```

**False friend.** A JavaScript function can return an object it created, and the caller keeps it alive. That part matches `no_dangle`. Returning a reference to a local does not match it. The reference would not keep the `String` alive.

![dangle would return a reference to s after s is dropped and the hello buffer is freed. rustc rejects it with E0106. no_dangle moves the String header out to the caller, and the buffer stays alive.](./diagrams/05-dangle.png)

---

## 06 · A slice is a borrow of a range

[The Slice Type](https://doc.rust-lang.org/book/ch04-03-slices.html) is a reference to a contiguous sequence. It does not own the elements. The Book's problem is `first_word`: the first word of a string of words, or the whole string when there is no space. The section assumes ASCII. A byte index has to land on a character boundary. `&s[0..1]` on `"héllo"` panics when the program runs, because `é` is more than one byte. Episode 04 already counted those bytes with `len`.

An index is the first attempt. `first_word` returns the byte position of the space.

```rust
fn first_word(s: &String) -> usize {
    let bytes = s.as_bytes();
    for (i, &item) in bytes.iter().enumerate() {
        if item == b' ' {
            return i;
        }
    }
    s.len()
}

fn main() {
    let mut s = String::from("hello world");
    let word = first_word(&s);
    s.clear();
    assert_eq!(word, 5);
    assert_eq!(s, "");
}
```

This compiles. `word` is `5` after `clear` has emptied `s`. The number is no longer a position in that string. `usize` is `Copy`. It does not borrow `s`, so `clear` is allowed, and the bug is real.

A string slice ties the range to the buffer. `&s[0..5]` is the first five bytes. The end index is one past the last byte. `&s[6..11]` starts at byte 6 and has length 5.

![&s[0..5] is a pointer at byte 0 and a length of 5, the word hello. &s[6..11] starts at byte 6, the word world. Both borrow the same buffer. The indexes are bytes.](./diagrams/05-slice.png)

Drop the start when it is 0. Drop the end when it is the length. Drop both for the whole string. `&s[..5]`, `&s[6..]`, and `&s[..]` are those three forms.

```rust
fn main() {
    let s = String::from("hello world");
    assert_eq!(&s[0..5], "hello");
    assert_eq!(&s[6..11], "world");
    assert_eq!(&s[..5], "hello");
    assert_eq!(&s[6..], "world");
    assert_eq!(&s[..], "hello world");
}
```

The slice return type is `&str`. This is the Book's `first_word` after the rewrite.

```rust
fn first_word(s: &String) -> &str {
    let bytes = s.as_bytes();
    for (i, &item) in bytes.iter().enumerate() {
        if item == b' ' {
            return &s[0..i];
        }
    }
    &s[..]
}

fn main() {
    let s = String::from("hello world");
    assert_eq!(first_word(&s), "hello");
}
```

`clear` while that slice is still used does not compile. `E0502` again. `word` is an immutable borrow of `s`. `clear` needs a mutable borrow. The `println!` is the later use of `word`.

```rust
fn first_word(s: &String) -> &str {
    let bytes = s.as_bytes();
    for (i, &item) in bytes.iter().enumerate() {
        if item == b' ' {
            return &s[0..i];
        }
    }
    &s[..]
}

fn main() {
    let mut s = String::from("hello world");
    let word = first_word(&s);
    s.clear();
    println!("{word}");
}
```

A string literal is already a slice. `"hello world"` has type `&str`. It points at bytes in the binary. That is why a literal is immutable, and why episode 04 could copy it.

The parameter the Book settles on is `&str`, not `&String`. Listing 4-9 is that signature. The same function accepts a literal and a `String`. Passing `&my_string` where `&str` is asked for is deref coercion. The Book teaches the mechanism in chapter 15. The calls below are the part this episode needs.

```rust
fn first_word(s: &str) -> &str {
    let bytes = s.as_bytes();
    for (i, &item) in bytes.iter().enumerate() {
        if item == b' ' {
            return &s[0..i];
        }
    }
    &s[..]
}

fn main() {
    assert_eq!(first_word("hello world"), "hello");
    assert_eq!(first_word("hello"), "hello");
    let my_string = String::from("hello world");
    assert_eq!(first_word(&my_string), "hello");
    assert_eq!(first_word(&my_string[..]), "hello");
}
```

An array slice is the same shape for other elements. `&a[1..3]` has type `&[i32]`. It stores a pointer to the first element and a length.

```rust
fn main() {
    let a = [1, 2, 3, 4, 5];
    let slice = &a[1..3];
    assert_eq!(slice, &[2, 3]);
}
```

**False friend.** JavaScript `s.slice(0, 5)` and `a.slice(1, 3)` allocate a new string or a new array. The original can change and the copy keeps its elements. A Rust slice borrows. The original cannot be mutated while the slice is still used.

---

## 07 · JavaScript beside Rust

| Idea | JavaScript | Rust |
| --- | --- | --- |
| Pass a string in, and keep it | the caller still has the string | `&String` or `&str`, the caller stays owner |
| Write the caller's string | write a field of a shared object | `&mut String`, and the binding is `mut` |
| Two writers of one value | both names can write | one `&mut` at a time, `E0499` |
| A reader and a writer together | allowed | `E0502` while both borrows are used |
| Assign the binding during a borrow | the name is rebound, the old value can remain reachable | `E0506` until the borrow's last use |
| When the borrow ends | there is no borrow | the last use of the reference |
| Return a pointer to a local | the value stays alive while something holds it | `E0106`, return the owned `String` |
| Part of a string | `slice` copies characters | `&str` borrows that range |
| Part of an array | `slice` copies elements | `&[T]` borrows that range |
| `"héllo"` sliced at byte 1 | `slice` counts characters | the range panics, it is inside `é` |

---

## 08 · Quick reference

`calculate_length` reads through `&String`. `change` writes through `&mut String`. `first_word` takes `&str`.

```rust
fn calculate_length(s: &String) -> usize {
    s.len()
}

fn change(some_string: &mut String) {
    some_string.push_str(", world");
}

fn no_dangle() -> String {
    let s = String::from("hello");
    s
}

fn first_word(s: &str) -> &str {
    let bytes = s.as_bytes();
    for (i, &item) in bytes.iter().enumerate() {
        if item == b' ' {
            return &s[0..i];
        }
    }
    &s[..]
}

fn main() {
    let s1 = String::from("hello");
    let len = calculate_length(&s1);
    assert_eq!(len, 5);
    assert_eq!(s1, "hello");

    let mut s = String::from("hello");
    change(&mut s);
    assert_eq!(s, "hello, world");

    let mut s = String::from("hello");
    {
        let r1 = &mut s;
        r1.push_str("!");
    }
    let r2 = &mut s;
    r2.push_str("?");
    assert_eq!(s, "hello!?");

    let mut s = String::from("hello");
    let r1 = &s;
    let r2 = &s;
    assert_eq!(r1, r2);
    let r3 = &mut s;
    r3.push_str("!");
    assert_eq!(s, "hello!");

    let owned = no_dangle();
    assert_eq!(owned, "hello");

    let s = String::from("hello world");
    let hello = &s[0..5];
    let world = &s[6..11];
    assert_eq!(hello, "hello");
    assert_eq!(world, "world");
    assert_eq!(&s[..5], "hello");
    assert_eq!(&s[6..], "world");
    assert_eq!(&s[..], "hello world");

    assert_eq!(first_word("hello world"), "hello");
    assert_eq!(first_word("hello"), "hello");
    let my_string = String::from("hello world");
    assert_eq!(first_word(&my_string), "hello");
    assert_eq!(first_word(&my_string[..]), "hello");

    let a = [1, 2, 3, 4, 5];
    let slice = &a[1..3];
    assert_eq!(slice, &[2, 3]);
}
```

---

## Summary

- `&` borrows. The caller stays the owner. The end of the reference does not drop the value.
- A shared reference cannot write. `&mut` can. The binding has to be `mut` too.
- One `&mut`, or any number of `&`. A second `&mut` is `E0499`. Mixing them while both are used is `E0502`.
- A borrow ends at its last use. An assignment during that use is `E0506`.
- A reference to a local that is about to be dropped is `E0106`. Return the owned value.
- `&str` and `&[T]` borrow a range. They are not copies. The range of a `String` is in bytes.

---

## Up next. Episode 06

**[Structs](./episode-06-structs.md).**

A `User` groups named fields in one value. The fields this episode can store are owned, for the same reason `dangle` could not return a reference to a local.
