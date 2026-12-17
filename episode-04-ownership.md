# Episode 04. Ownership

> **Series:** Rust for JS Devs &nbsp;|&nbsp; **Prerequisite:** [Episode 03. Functions, return values, and expressions](./episode-03-functions-expressions.md)

*A value has one owner. Assigning a `String` moves that owner. Assigning an `i32` copies the value and leaves the original in place.*

This episode follows [The Rust Book, chapter 4.1, What Is Ownership?](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html) and [Rust By Example, Ownership and moves](https://doc.rust-lang.org/rust-by-example/scope/move.html). Names match the Book, so you can read that chapter beside this file. `takes_ownership`, `makes_copy`, `gives_ownership`, `takes_and_gives_back`, and `calculate_length` are the Book's examples. Rust By Example states the same move rule on a heap value that is not a `String`.

References are the next episode. This file stops where chapter 4.1 stops: at the tuple you return when a function has taken a `String` and the caller still needs it.

---

## 01 · One owner, and a scope that ends

[Ownership](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html) is how Rust decides which binding frees a value. The Book's rules are:

- Each value has an owner.
- There is one owner at a time.
- When the owner goes out of scope, Rust drops the value.

A [scope](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html#variable-scope) is the region where a name is valid. A block `{ ... }` is a scope. The name starts at `let` and ends at the closing brace. [Rust By Example, Scoping rules](https://doc.rust-lang.org/rust-by-example/scope.html) is the short page for that idea.

**JavaScript.** `let` and `const` are block scoped. After the brace, the name is gone. The value is eligible for collection later, on the engine's schedule, and only if no other name still points at it.

```js
{
  const label = "hello";
  console.log(label);
}
```

**Rust.** A string literal is valid for the same span of source. This is the Book's Listing 4-1, with an assertion so the binding is read.

```rust
fn main() {
    {
        let s = "hello";
        assert_eq!(s, "hello");
    }
}
```

The type of `s` is `&str`. Episode 02 inferred that type for `"hello"`. The text is stored in the binary. The binding records where that text is and how long it is.

[`String`](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html#the-string-type) owns a buffer allocated at run time. `String::from` copies the literal's bytes into that buffer. At the closing brace, `s` is still the owner, so Rust calls `drop` and frees the buffer.

```rust
fn main() {
    {
        let s = String::from("hello");
        assert_eq!(s, "hello");
    }
}
```

Leaving the block does different work for the two hellos above.

```text
{ let s = "hello"; }                 name ends, bytes stay in the binary
{ let s = String::from("hello"); }   name ends, drop frees the heap buffer
```

**False friend.** Ending a JavaScript block removes a name. It does not free the value as part of leaving the block. Ending the block that owns a Rust `String` does. `drop` runs at that brace.

After a move, the first binding is no longer the owner. The third rule follows the owner. Sections 03 and 07 are that case. The first name going out of scope then has nothing left to free.

`drop` follows the owner. The closing brace frees the buffer when the binding still owns it.

```mermaid
flowchart TB
  create["let s = String from hello"] --> owns["s is the only owner"]
  owns --> leave{"At the closing brace, is s still the owner?"}
  leave -->|yes| dropNow["drop frees the buffer"]
  leave -->|"it was moved earlier"| noFree["this binding frees nothing"]
```

---

## 02 · `String` owns a buffer you can grow

A literal is fixed text. A `String` is the owned buffer you can append to. The binding has to be `mut` before the append. That `mut` is the episode 02 switch on the name. Ownership is a separate fact: this binding is the one that frees the buffer.

**JavaScript.** Strings are immutable. Concatenation builds a new string and leaves the old binding holding the old text.

```js
const label = "hello";
const next = label + ", world!";
console.log(label);
console.log(next);
```

The logs are `hello` and `hello, world!`.

**Rust.** [`push_str`](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html#the-string-type) appends onto the `String` you already have.

```rust
fn main() {
    let mut s = String::from("hello");
    s.push_str(", world!");
    assert_eq!(s, "hello, world!");
}
```

`push_str` keeps the same owner and writes into the buffer it owns.

```text
before
  s  ptr  --------------->  hello
     len  5
     cap  5

s.push_str(", world!")

after
  s  ptr  --------------->  hello, world!
     len  13
     cap  at least 13         the old 5-byte buffer was too small,
                              so this call allocates a larger one
```

The name `s` is still the owner. `len` is the bytes in use. `cap` is the size of the allocation.

**False friend.** `label + ", world!"` allocates new text and leaves `label` alone. `push_str` writes into the owned buffer. Rebinding the JavaScript name is a third operation, and section 04 is the Rust version of a rebind.

---

## 03 · Assignment moves a `String`

[Move](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html#variables-and-data-interacting-with-move) is the part with no JavaScript equivalent.

Start with the assignment that still feels like JavaScript. The Book's Listing 4-2 copies an integer. Both names stay valid. Section 06 names the rule that makes this legal.

```rust
fn main() {
    let x = 5;
    let y = x;
    assert_eq!(x, 5);
    assert_eq!(y, 5);
}
```

Both names hold a `5`. The source stays valid.

```text
x holds 5          y holds 5

two names, each with its own 5
```

**JavaScript.** A number assignment leaves both names usable. Same outcome.

```js
const x = 5;
const y = x;
console.log(x, y);
```

A `String` binding is three fields: a pointer to the buffer, a length, and a capacity. The length is how many bytes of text are in use. For `"hello"` that length is 5. The capacity is the size of the allocation. The bytes themselves sit in the buffer, which the Book calls heap data. The three fields sit with the binding, which the Book calls stack data.

`let s2 = s1` copies those three fields. The bytes stay where they are. One buffer now has two records pointing at it. If both names stayed live, both would run `drop`, and the same buffer would be freed twice. Rust prevents that by ending `s1` at the assignment. `s2` is the owner. The Book's name for "copy the three fields, and invalidate the source" is a *move*.

Before the assignment, and after it. The bytes stay in one buffer.

```text
before
  s1  ptr  --------------->  h e l l o
      len  5
      cap  5

let s2 = s1
copies ptr, len, and cap
does not copy the bytes

after
  s1  moved                 a later use of s1 is E0382
  s2  ptr  --------------->  h e l l o
      len  5
      cap  5
                            one buffer, one drop, when s2 ends
```

This compiles. `s1` is used up by the move, and `s2` is the name you keep.

```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1;
    assert_eq!(s2, "hello");
}
```

The next block does not compile. `rustc` reports `E0382`, "borrow of moved value: `s1`". The diagnostic says the move happens because `s1` has type `String`, which does not implement the `Copy` trait. The help text is "consider cloning the value if the performance cost is acceptable", and it shows `s1.clone()`.

```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1;
    println!("{s1}, world!");
    println!("{s2}");
}
```

The next block does not compile. Using the moved name as a value, rather than printing it, is still `E0382`. The wording is "use of moved value: `s1`".

```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1;
    let s3 = s1;
    println!("{s2}");
    println!("{s3}");
}
```

`let` does not need `mut` for this. `mut` allows a second assignment to the same name. A move reads the value out of the name. The source can be immutable.

**False friend.** A JavaScript object assignment copies a reference and leaves both names live. Field writes through either name are writes to the one object.

```js
const user = { name: "ada" };
const alias = user;
alias.name = "grace";
console.log(user.name);
```

The log is `grace`. After a Rust move there is no `alias` that still shares the buffer with a live source. The source name is gone, which is why the type system can promise a single `drop`.

JavaScript keeps two names for one object. A move keeps one name for the buffer.

```text
JavaScript

  user  --+
          +-->  { name: "ada" }
  alias --+

  both names stay usable

Rust

  s1   moved
  s2   --------------->  hello

  one live name
```

**False friend.** People who know "shallow copy" will recognize "copy the pointer, not the bytes." A shallow copy in those languages leaves the source usable. A move does not. Rust will not copy the bytes unless you write the call in the next section.

Shadowing from episode 02 is another `let`, so it is another move when the value is a `String`. `let s1 = s1` moves the buffer into a new binding that reuses the name. The program still has one owner.

```rust
fn main() {
    let s1 = String::from("hello");
    let s1 = s1;
    assert_eq!(s1, "hello");
}
```

---

## 04 · Replacing a `String` drops the old one

[Scope and assignment](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html#scope-and-assignment) is the other way an owner ends early. Assigning a new `String` to a `mut` binding drops the previous value at that assignment. The old buffer does not wait for the closing brace. Nothing points at it after the new value is installed, so `drop` runs there.

The Book writes it like this.

```rust
fn main() {
    let mut s = String::from("hello");
    s = String::from("ahoy");
    println!("{s}, world!");
}
```

This compiles. The print is `ahoy, world!`. `rustc` also warns `unused_assignments`: "value assigned to `s` is never read", with the help "maybe it is overwritten before being read?" The warning is about the unread first value. The first `String` was still created, and it is dropped at the second assignment.

Read the first value before you replace it, and the warning goes away. The drop of `"hello"` still happens at the assignment.

```rust
fn main() {
    let mut s = String::from("hello");
    assert_eq!(s, "hello");
    s = String::from("ahoy");
    assert_eq!(s, "ahoy");
}
```

The first buffer does not wait for the closing brace.

```text
let mut s = String::from("hello");
  s  --------------->  hello

s = String::from("ahoy");
  hello is dropped at this assignment

  s  --------------->  ahoy
```

**False friend.** `let s = "hello"; s = "ahoy"` in JavaScript rebinds the name. The old string becomes collectible later if nothing else holds it. Rust drops the replaced `String` as part of that assignment.

The `mut` on `s` is episode 02 again. The name is assigned twice. The drop is the ownership rule.

---

## 05 · `clone` is how you keep both names

[`clone`](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html#variables-and-data-interacting-with-clone) copies the buffer. Each binding owns its own bytes. Each `drop` frees its own buffer.

```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1.clone();
    assert_eq!(s1, "hello");
    assert_eq!(s2, "hello");
}
```

A move copies three fields. `clone` is the call that also copies the bytes, and the call is visible. The Book's design point: Rust will not do that copy on its own. Automatic copies, the `Copy` ones in the next section, stay cheap. When the copy might be large, you wrote `clone` yourself.

`clone` is the picture with two buffers. A move, in section 03, is the picture with one.

```text
let s2 = s1.clone();

  s1  --------------->  hello
  s2  --------------->  hello     a second buffer

two owners, two drops
```

**False friend.** JavaScript object assignment shares. A separate object is the extra step, such as `structuredClone` when you really want a deep copy. Rust `String` assignment moves. Two live owners are the extra step, and the step is `clone`.

The `E0382` help text will offer `.clone()`. Use it when the rest of the function still needs the source. Skip it when the source is finished and a move is the handoff you wanted.

---

## 06 · `Copy` is why the integer stayed

[Stack-only data](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html#stack-only-data-copy) explains Listing 4-2. Types that implement `Copy` are copied on assignment, and the source stays valid. The whole value is those bits. There is no buffer that a second owner would free.

The Book's list:

- Integer types, such as `i32` and `u32`.
- `bool`.
- Floating-point types, such as `f64`.
- `char`.
- Tuples whose fields are all `Copy`. `(i32, i32)` is `Copy`. `(i32, String)` is not.

A type that needs a real `drop` of a resource cannot be `Copy`. `String` owns a buffer, so it is not `Copy`. The `E0382` text names that missing trait. Traits as a feature are a later episode. Here `Copy` means "assignment copies the value, and the old name is still good."

```rust
fn main() {
    let x: i32 = 5;
    let y = x;
    assert_eq!(x, 5);
    assert_eq!(y, 5);

    let pair = (1, 2);
    let again = pair;
    assert_eq!(pair, again);
}
```

The next block does not compile. The diagnostic is `E0382` again. `pair` has type `(i32, String)`, which does not implement `Copy`.

```rust
fn main() {
    let pair = (1, String::from("hi"));
    let pair2 = pair;
    println!("{}", pair.0);
    println!("{}", pair2.0);
}
```

One non-`Copy` field moves the whole tuple.

```text
(i32, i32) is Copy
  pair and again both stay valid

(i32, String) is not Copy
  let pair2 = pair moves the tuple
  a later use of pair is E0382
```

A string literal is `Copy` too. `"hello"` has type `&str`. Assignment copies the pointer and the length. The bytes stay in the binary. Both names stay valid. This is why episode 02's inferred text and this episode's `String::from` do different things under `let b = a`.

```rust
fn main() {
    let s = "hello";
    let t = s;
    assert_eq!(s, "hello");
    assert_eq!(t, "hello");
}
```

Episode 03's `inc` took an `i32`. The call copied `original`, so the caller's binding stayed `1`. That is the `Copy` rule. It is not the rule for `String`.

**False friend.** JavaScript has one string type and one number type. Rust's `"hello"` and `String::from("hello")` are different types. The literal is `Copy`. The `String` moves.

**False friend.** You do not call a method to get a `Copy`. `clone` is the method. `Copy` happens on assignment and on a function call.

Assignment and a function argument use the same split.

```mermaid
flowchart TB
  step["let b = a, or a function argument"] --> kind{"Does the type implement Copy?"}
  kind -->|yes| copied["source stays valid<br/>integer, bool, float, char<br/>a literal string slice<br/>a tuple of Copy fields"]
  kind -->|no| moved["source is moved<br/>String, or a tuple that contains one<br/>later use is E0382"]
  moved --> need{"What does the caller still need?"}
  need -->|"a second buffer"| cloning["clone"]
  need -->|"to read it, caller keeps ownership"| borrow["a reference, episode 05"]
  need -->|nothing| handoff["the move is the handoff"]
```

---

## 07 · A call moves or copies, same as assignment

[Ownership and functions](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html#ownership-and-functions) uses the same rule as `let`. Passing a value moves it or copies it, depending on the type. The Book's Listing 4-3 is `takes_ownership` and `makes_copy`.

```rust
fn takes_ownership(some_string: String) {
    println!("{some_string}");
}

fn makes_copy(some_integer: i32) {
    println!("{some_integer}");
}

fn main() {
    let s = String::from("hello");
    takes_ownership(s);

    let x = 5;
    makes_copy(x);
    assert_eq!(x, 5);
}
```

`takes_ownership` prints `hello`. `makes_copy` prints `5`. At the end of `takes_ownership`, `some_string` goes out of scope and `drop` frees the buffer. `x` is `Copy`, so `main` still has its own `5` after the call.

The `String` call moves. The `i32` call copies.

```mermaid
sequenceDiagram
  participant main
  participant takes_ownership
  main->>takes_ownership: move String hello
  Note over main: s is moved
  takes_ownership->>takes_ownership: drop the buffer when the function ends
```

```mermaid
sequenceDiagram
  participant main
  participant makes_copy
  main->>makes_copy: copy i32 5
  Note over main: x is still 5
```

The next block does not compile. `E0382`, "borrow of moved value: `s`". The note says the parameter takes ownership of the value, and suggests changing the parameter type "to borrow instead if owning the value isn't necessary." That change is episode 05. The other help text is `s.clone()`, which keeps a `String` in `main` and still gives the function its own.

```rust
fn main() {
    let s = String::from("hello");
    takes_ownership(s);
    println!("{s}");
}

fn takes_ownership(some_string: String) {
    println!("{some_string}");
}
```

**JavaScript.** A string argument stays with the caller. Strings are primitives.

```js
function shout(name) {
  return name.toUpperCase();
}

const name = "ada";
console.log(shout(name));
console.log(name);
```

An object argument stays with the caller too. The function and the caller share the object.

```js
function retitle(user) {
  user.name = user.name.toUpperCase();
}

const user = { name: "ada" };
retitle(user);
console.log(user.name);
```

The log is `ADA`.

**False friend.** After `retitle(user)`, `user` still names the object. After `takes_ownership(s)`, `s` has been moved. That includes a function that only wanted to read the text. The parameter type `String` is what takes the owner, not the question of whether the body writes.

**False friend.** `mut` on a parameter, from episode 03, lets the function reassign its own binding. It does not leave the caller with a second owner. An `i32` looked that way only because the `i32` was copied in.

---

## 08 · A return moves ownership back

[Return values and scope](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html#return-values-and-scope) transfer ownership the same way assignment does. The Book's Listing 4-4 is `gives_ownership` and `takes_and_gives_back`.

The tail of the function is the returned value. That is the episode 03 rule. For a `String`, the tail moves the owner out to the caller. A semicolon leaves no tail. The next block does not compile. `E0308`, expected `String`, found `()`. The help text says to remove the semicolon. Same error as `plus_one` in episode 03, now on an owned buffer.

```rust
fn gives_ownership() -> String {
    let some_string = String::from("yours");
    some_string;
}
```

Without the semicolon, the caller becomes the owner.

```rust
fn gives_ownership() -> String {
    let some_string = String::from("yours");
    some_string
}

fn takes_and_gives_back(a_string: String) -> String {
    a_string
}

fn main() {
    let s1 = gives_ownership();
    assert_eq!(s1, "yours");

    let s2 = String::from("hello");
    let s3 = takes_and_gives_back(s2);
    assert_eq!(s3, "hello");
}
```

`s2` is moved into the call. `s3` is the owner that came back. There is no use of `s2` after the call.

Ownership leaves with the tail. The buffer is the same one. The owner name changes.

```mermaid
flowchart LR
  s2["s2 in main owns hello"] -->|"move into the call"| fn["takes_and_gives_back"]
  fn -->|"tail moves it back"| s3["s3 in main owns that buffer"]
```

Appending and handing the same buffer back is that pattern plus `mut` on the parameter.

```rust
fn inc_owned(mut n: String) -> String {
    n.push_str("!");
    n
}

fn main() {
    let original = String::from("hello");
    let next = inc_owned(original);
    assert_eq!(next, "hello!");
}
```

`original` was moved at the call. `next` owns the buffer `inc_owned` appended to. Compare episode 03, where `inc` could leave `original` in place because the argument was `i32`.

Reading a length has the same shape. `len` walks the `String` and returns a `usize`. The `String` still has to come back if `main` wants it. The Book's Listing 4-5 packs both in a tuple.

```rust
fn calculate_length(s: String) -> (String, usize) {
    let length = s.len();
    (s, length)
}

fn main() {
    let s1 = String::from("hello");
    let (s2, len) = calculate_length(s1);
    assert_eq!(s2, "hello");
    assert_eq!(len, 5);
}
```

`usize` is `Copy`. The `String` in the tuple is a move back to the caller. `s1` is not usable after the call.

The next block does not compile. `length_owned` returns only the `usize`, so the `String` is dropped with the function's parameter. `E0382` on `s1`. The note again offers a borrow, which is the next episode, or `s1.clone()`.

```rust
fn main() {
    let s1 = String::from("hello");
    let len = length_owned(s1);
    println!("{s1} {len}");
}

fn length_owned(s: String) -> usize {
    s.len()
}
```

Returning the length without the `String` drops the buffer inside the function. The tuple returns the owner with the length.

```mermaid
flowchart TB
  subgraph kept ["calculate_length"]
    in1["s1 moves in"] --> both["returns the String and the length"]
    both --> out1["the caller owns the String again"]
  end
  subgraph lost ["length_owned"]
    in2["s1 moves in"] --> onlyLen["returns the length only"]
    onlyLen --> dropped["the String is dropped inside the function"]
    dropped --> err["a later use of s1 is E0382"]
  end
```

**False friend.** JavaScript `"hello".length` is 5, and `"héllo".length` is 5. `String::len` counts bytes. `String::from("hello").len()` is 5. `String::from("héllo").len()` is 6. The Book's listing uses `"hello"`, where the two numbers match.

The tuple works. It is a lot of ceremony for "read the length, and let me keep the string." A reference is a way to use a value without taking ownership. That is episode 05. This episode's tool for that situation is the tuple in `calculate_length`.

---

## 09 · JavaScript beside Rust

| Idea | JavaScript | Rust |
| --- | --- | --- |
| Who frees a value | the engine, later, once the value is unreachable | `drop`, on the owner, when that owner ends |
| End of a block | the name is gone | the owner is dropped at the brace, unless it was moved |
| Second name for an object | both names stay usable | a `String` moves, and the source is `E0382` |
| Second name for a number | both names stay usable | `i32` is `Copy`, so both names stay usable |
| Second name for `"hello"` | both names stay usable | `&str` is `Copy`; `String::from("hello")` moves |
| Extra live copy | sharing is the default | `clone` is the extra copy of the buffer |
| Pass a value into a function | the caller keeps strings and objects | `String` moves in; `Copy` types stay with the caller |
| Change the caller's text inside the function | mutate a shared object, or return a new string | take the `String`, change it, return it |
| Give an owned value back | the caller never lost the name | the tail expression moves the `String` out |
| `"héllo".length` | `5` | `String::len` is `6` bytes |

---

## 10 · Quick reference

`takes_ownership` prints `hello`. `makes_copy` prints `5`.

```rust
fn takes_ownership(some_string: String) {
    println!("{some_string}");
}

fn makes_copy(some_integer: i32) {
    println!("{some_integer}");
}

fn inc_owned(mut n: String) -> String {
    n.push_str("!");
    n
}

fn gives_ownership() -> String {
    let some_string = String::from("yours");
    some_string
}

fn takes_and_gives_back(a_string: String) -> String {
    a_string
}

fn calculate_length(s: String) -> (String, usize) {
    let length = s.len();
    (s, length)
}

fn main() {
    {
        let s = "hello";
        assert_eq!(s, "hello");
    }

    {
        let s = String::from("hello");
        assert_eq!(s, "hello");
    }

    let mut owned = String::from("hello");
    owned.push_str(", world!");
    assert_eq!(owned, "hello, world!");

    let moved_from = String::from("hello");
    let moved_to = moved_from;
    assert_eq!(moved_to, "hello");

    let shadowed = String::from("hello");
    let shadowed = shadowed;
    assert_eq!(shadowed, "hello");

    let cloned = String::from("hello");
    let clone = cloned.clone();
    assert_eq!(cloned, "hello");
    assert_eq!(clone, "hello");

    let literal = "hello";
    let literal_copy = literal;
    assert_eq!(literal, literal_copy);

    let x = 5;
    let y = x;
    assert_eq!(x, 5);
    assert_eq!(y, 5);

    let pair = (1, 2);
    let pair_again = pair;
    assert_eq!(pair, pair_again);

    let mut replaced = String::from("hello");
    assert_eq!(replaced, "hello");
    replaced = String::from("ahoy");
    assert_eq!(replaced, "ahoy");

    let title = String::from("hello");
    takes_ownership(title);

    let score = 5;
    makes_copy(score);
    assert_eq!(score, 5);

    let original = String::from("hello");
    let next = inc_owned(original);
    assert_eq!(next, "hello!");

    let given = gives_ownership();
    assert_eq!(given, "yours");

    let incoming = String::from("hello");
    let returned = takes_and_gives_back(incoming);
    assert_eq!(returned, "hello");

    let (text, len) = calculate_length(String::from("hello"));
    assert_eq!(text, "hello");
    assert_eq!(len, 5);

    assert_eq!(String::from("héllo").len(), 6);
}
```

---

## Summary

- Every value has one owner. Rust drops that value when the owner ends.
- A block ends a name at the closing brace. A `String` that still owns its buffer is freed there.
- `String::from` owns a growable buffer. A string literal is `&str`.
- `let s2 = s1` moves a `String`. A later use of `s1` is `E0382`.
- `clone` copies the buffer and leaves two owners. `Copy` types, including `i32`, `(i32, i32)`, and `&str`, copy on assignment and the source stays valid.
- Assigning a new `String` through a `mut` binding drops the previous `String` at that assignment.
- A function argument follows the same rule as assignment. Episode 03's `inc` left `original` in place because `i32` is `Copy`. A `String` parameter takes the owner.
- A returned `String` moves the owner to the caller. `calculate_length` returns the `String` and the length together so the caller can keep both.

---

## Up next. Episode 05

**[Borrowing and references](./episode-05-borrowing.md).**

`calculate_length` had to give the `String` back because the parameter took ownership. A reference lets a function use a value while the caller stays the owner.
