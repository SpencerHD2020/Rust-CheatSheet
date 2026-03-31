# C++ → Rust Syntax Cheat Sheet

---

## Variables & Mutability

| C++ | Rust | Note |
|-----|------|------|
| `int x = 5;` | `let x: i32 = 5;` | Immutable by default in Rust |
| `int x = 5; x = 10;` | `let mut x: i32 = 5; x = 10;` | `mut` required to reassign |
| `const int MAX = 100;` | `const MAX: i32 = 100;` | `const` must have explicit type |
| *(type inferred by compiler)* | `let x = 5;` | Rust infers `i32` from context |
| `int x = 5; // x goes out of scope` | `let x = 5; // x dropped here — no free()` | RAII: destructor called at scope end |

---

## Primitive Types

| C++ | Rust | Note |
|-----|------|------|
| `bool` | `bool` | Same |
| `char` (8-bit) | `char` (Unicode scalar, 4-byte) | Rust `char` is always valid Unicode |
| `int` / `long` / `long long` | `i32` / `i64` / `i128` | Explicit width, signed |
| `unsigned int` / `unsigned long` | `u32` / `u64` / `u128` | Explicit width, unsigned |
| `float` / `double` | `f32` / `f64` | |
| `std::string` | `String` | Heap-allocated, UTF-8 |
| `const char*` / `std::string_view` | `&str` | Borrowed string slice, UTF-8 |
| `void*` | `*mut c_void` / `*const c_void` | Raw pointers — unsafe to deref |
| `std::optional<T>` | `Option<T>` | `Some(val)` or `None` — no null |
| `std::variant<T, E>` *(informal)* | `Result<T, E>` | `Ok(val)` or `Err(e)` |
| `std::tuple<A, B>` | `(A, B)` | Tuple — destructure with `let (a, b) = t;` |
| `T[]` / `std::array<T, N>` | `[T; N]` | Fixed-size array, N is part of type |
| `std::vector<T>` | `Vec<T>` | Growable heap array |

---

## Functions

| C++ | Rust | Note |
|-----|------|------|
| `int add(int a, int b) { return a + b; }` | `fn add(a: i32, b: i32) -> i32 { a + b }` | Last expression without `;` is the return value |
| `void greet() { ... }` | `fn greet() { ... }` | No return type = returns `()` |
| *(no keyword)* | `fn apply(f: fn(i32) -> i32, x: i32) -> i32` | `fn` pointer type |
| `auto f = [](int x){ return x*2; };` | `let f = \|x: i32\| x * 2;` | Closure |
| `auto f = [cap](int x){ return cap+x; };` | `let f = move \|x\| cap + x;` | `move` closes over `cap` by value |
| `inline int sq(int x){ return x*x; }` | `#[inline] fn sq(x: i32) -> i32 { x*x }` | Hint; compiler decides |

---

## Structs & Classes

| C++ | Rust | Note |
|-----|------|------|
| `struct Point { float x, y; };` | `struct Point { x: f32, y: f32 }` | No semicolon after Rust struct body |
| `Point p = {1.0, 2.0};` | `let p = Point { x: 1.0, y: 2.0 };` | |
| `class Foo { int val; public: Foo(int v): val(v){} int get(){ return val; } };` | `struct Foo { val: i32 }` `impl Foo { fn new(v: i32) -> Self { Foo{val:v} } fn get(&self) -> i32 { self.val } }` | `impl` block replaces class body |
| `class Animal { virtual void speak()=0; };` | `trait Animal { fn speak(&self); }` | Trait = pure abstract class / interface |
| `class Dog : public Animal { ... };` | `struct Dog;` `impl Animal for Dog { fn speak(&self){...} }` | Implement trait for struct |
| `// private by default in class` | `// private by default in struct/impl` `pub fn foo()` | `pub` makes items public |
| `~Foo() { free(ptr); }` | `impl Drop for Foo { fn drop(&mut self) { ... } }` | Called automatically at end of scope |
| `Foo(const Foo& o) { ... }` | `impl Clone for Foo { fn clone(&self) -> Self {...} }` | Or `#[derive(Clone)]` |

---

## Memory & Ownership

| C++ | Rust | Note |
|-----|------|------|
| `int* p = new int(5); delete p;` | `let b = Box::new(5); // freed when b goes out of scope` | `Box<T>` = unique heap allocation |
| `std::unique_ptr<T>` | `Box<T>` | Single owner, moved not copied |
| `std::shared_ptr<T>` | `Rc<T>` (or `Arc<T>` for threads) | Reference-counted |
| `std::weak_ptr<T>` | `Weak<T>` | Non-owning, must upgrade to use |
| `void foo(T* p) { /* borrows */ }` | `fn foo(r: &T) { /* borrows */ }` | Immutable borrow — many allowed simultaneously |
| `void foo(T* p) { p->x = 1; }` | `fn foo(r: &mut T) { r.x = 1; }` | Mutable borrow — only one at a time |
| `T val = other; // copy` | `let val = other; // MOVES other` `let val = other.clone(); // explicit copy` | Types without `Copy` are moved, not copied |
| *(undefined behaviour)* | *(compile error: borrow checker)* | Use-after-free, double-free → caught at compile time |
| `int& ref = x;` | `let r: &i32 = &x;` | Reference — lifetime tracked by compiler |
| `unsafe { *ptr = 5; }` | `unsafe { *ptr = 5; }` | Raw pointer deref must be in `unsafe` block |

---

## Control Flow

| C++ | Rust | Note |
|-----|------|------|
| `if (x > 0) { } else { }` | `if x > 0 { } else { }` | No parens around condition |
| `int y = (x > 0) ? 1 : -1;` | `let y = if x > 0 { 1 } else { -1 };` | `if` is an expression |
| `for (int i=0; i<10; i++) { }` | `for i in 0..10 { }` | `0..10` exclusive; `0..=10` inclusive |
| `for (auto& v : vec) { }` | `for v in &vec { }` | Iterating by reference |
| `while (cond) { }` | `while cond { }` | |
| `while (true) { }` | `loop { }` | `loop {}` is idiomatic infinite loop |
| `break;` | `break;` or `break value;` | `loop {}` can return a value via `break` |
| `switch(x){ case 1: ... break; default: ... }` | `match x { 1 => ..., 2 \| 3 => ..., _ => ..., }` | `match` is exhaustive — compiler enforces all arms |
| *(no equivalent)* | `if let Some(v) = opt { use(v); }` | Pattern-match a single variant |
| *(no equivalent)* | `while let Some(v) = iter.next() { }` | Loop while pattern matches |

---

## Error Handling

| C++ | Rust | Note |
|-----|------|------|
| `throw std::runtime_error("oops");` | `return Err("oops".into());` | Errors are values, not exceptions |
| `try { foo(); } catch(std::exception& e){ }` | `match foo() { Ok(v) => use(v), Err(e) => handle(e), }` | |
| *(boilerplate)* | `foo()?;` | `?` operator: return `Err` early, unwrap `Ok` |
| `assert(x > 0);` | `assert!(x > 0);` | Panics on failure — for invariants only |
| *(crash / UB)* | `panic!("msg");` | Unrecoverable error — avoid in library code |
| `ptr->val  // may segfault` | `opt.unwrap()  // panics if None` | Only use `unwrap` when `None` is truly impossible |
| `ptr ? ptr->val : default` | `opt.unwrap_or(default)` | Safe fallback |

---

## Generics & Traits

| C++ | Rust | Note |
|-----|------|------|
| `template<typename T> void print(T val) { ... }` | `fn print<T: Display>(val: T) { ... }` | Trait bounds replace concepts / SFINAE |
| `template<typename T> struct Box { T val; };` | `struct MyBox<T> { val: T }` | |
| `template<typename T> requires Addable<T>` | `fn sum<T: Add<Output=T>>(a:T, b:T) -> T` | Trait bounds are compile-time constraints |
| *(SFINAE / enable_if)* | `fn foo<T: Clone + Debug>(x: T)` | Combine bounds with `+` |
| `// type alias` | `type Meters = f64;` | Newtype: `struct Meters(f64);` for type safety |
| *(no direct equivalent)* | `impl<T: Display> MyBox<T> { fn show(&self){...} }` | Conditional `impl` based on bounds |

---

## Collections & Iterators

| C++ | Rust | Note |
|-----|------|------|
| `std::vector<int> v = {1,2,3};` | `let v: Vec<i32> = vec![1,2,3];` | |
| `v.push_back(4);` | `v.push(4);` | |
| `v.size()` | `v.len()` | |
| `std::map<K,V>` | `HashMap<K,V>` | Requires `use std::collections::HashMap` |
| `map[key] = val;` | `map.insert(key, val);` | |
| `map.count(key)` | `map.contains_key(&key)` | |
| `std::set<T>` | `HashSet<T>` | |
| *(for loop)* | `v.iter().map(\|x\| x*2).collect::<Vec<_>>()` | Iterator chains — lazy, zero-cost |
| `auto it = std::find_if(v.begin(),v.end(),pred);` | `v.iter().find(\|&&x\| pred(x))` | Returns `Option<&T>` |
| `std::accumulate(v.begin(),v.end(),0)` | `v.iter().sum::<i32>()` | Or `.fold(0, \|acc,x\| acc+x)` |
| `v.erase(std::remove_if(...),v.end());` | `v.retain(\|x\| keep(x));` | In-place filter |

---

## Concurrency

| C++ | Rust | Note |
|-----|------|------|
| `std::thread t(fn); t.join();` | `let t = thread::spawn(\|\| fn()); t.join().unwrap();` | |
| `std::mutex m; m.lock();` | `let m = Mutex::new(val); let g = m.lock().unwrap();` | `MutexGuard` auto-unlocks on drop |
| `std::shared_ptr<std::mutex>` | `Arc<Mutex<T>>` | Thread-safe shared ownership + lock |
| `std::atomic<int>` | `AtomicI32` (`std::sync::atomic`) | |
| `std::condition_variable` | `Condvar` | Pair with `Mutex<T>` |
| *(data race: UB)* | *(data race: compile error)* | `Send`/`Sync` traits enforced at compile time |
| `std::async` / `std::future<T>` | `async fn foo() -> T { ... }` `foo().await` | Needs a runtime (tokio, async-std) |

---

## Key Mental Shifts for C++ Developers

**Ownership is the big mental shift.** There's no `delete`, no RAII you write manually — the borrow checker enforces it at compile time. When you see a move error, think "I used this value after handing it off; do I want `clone()` or should I pass a `&` reference instead?"

**`match` is exhaustive.** Unlike `switch`, the compiler rejects non-exhaustive matches. This catches the "forgot the error case" bugs that slip through C++ switches constantly.

**Errors are values, not exceptions.** The `?` operator is the equivalent of "if this returns an error, propagate it up immediately" — it replaces almost every `try/catch` you'd write in C++. Panics (`panic!`, `unwrap`) are for true invariant violations, not normal error paths.

**Traits vs virtual.** Rust has no inheritance. Instead of subclassing, you implement traits. `dyn Trait` gives runtime polymorphism; generics with trait bounds give zero-cost static dispatch.

**`Option<T>` instead of null.** You can never accidentally dereference a null in safe Rust — the compiler makes you handle both `Some` and `None`. `if let Some(v) = opt` and `opt.unwrap_or(default)` are your bread-and-butter replacements for null checks.