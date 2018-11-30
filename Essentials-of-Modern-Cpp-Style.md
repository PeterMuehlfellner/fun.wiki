(Herb Sutter, CppCon 2014)

Use range-based for loops.

# Raw pointers and references

Use raw pointers and references if ownership doesn't play a role. 

Only use smart pointers to express ownership. Use `std::unique_ptr` by default, if you don't know what a caller will do. Use `std::shared_ptr` if you expect shared ownership.

See also How to Argue(ment), which essentially repeats the contents of this section of the talk.

Avoid this nasty bug:

```cpp
std::shared_ptr<X> global_ptr = ...;

void modify_global_ptr() {
  global_ptr = ...;
}

void innocent_function(X& x) {
  modify_global_ptr();
  use(x);
}

void cause_nasty_bug() {
  innocent_function(*global_ptr);
}
```

This is a reentrancy problem. `innocent_function` might try to dereference an invalid pointer, if it was released in `modify_global_ptr`.

# Use `auto` for all the things

`auto` tracks the type that something already has. To pin the type, cast/initialize on the right hand side.

Advantages are:
* Maintainability: type changes automatically propagate through the code base.
* Thinking in concepts, almost duck typing.
* Fewer unintentional implicit conversions.

Use literal suffixes (C++14). Some examples:

```cpp
auto a_string = "asdf"s
auto a_chrono_nanoseconds = 437ns;
```

Even do stuff like:

```cpp
auto i = 42;
```

Disadvantages:

The following is a copy/move that _can_ be elided (but it might not be:

```cpp
auto x = x{...};
```

This doesn't work well for types that cannot be moved and/or are expensive to copy (mutex, atomic, ...).