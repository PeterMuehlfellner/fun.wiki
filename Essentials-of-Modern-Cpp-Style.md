(Herb Sutter, CppCon 2014)

Use range-based for loops.

# Raw pointers and references

Use raw pointers and references if ownership doesn't play a role. 

Only use smart pointers to express ownership. Use `std::unique_ptr` by default, if you don't know what a caller will do. Use `std::shared_ptr` if you expect shared ownership.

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

# Arguments & Move Semantics

Make decisions about argument types according to the following scheme. First level is the semantics of the argument (input vs. output), second level is whether the object is expensive to move or copy.

```
1. Output:
  1. Cheap to copy, Cheap/Moderate cost to move: _return by value_
  2. Expensive to move: _return by reference_
2. Output / Input:
  1. All cases: _pass and return by reference_
3. Input:
  1. All cases: _pass by const reference_
4. Input & retain copy:
  1. Cheap to copy: _pass by value_
  2. Cheap/Moderate cost to move: _pass by const reference_ 
                                  + (advanced) _rvalue reference overload_ (to allow move)
  3. Expensive to move: _pass by const reference_
5. Input & steal (move from):
  1. All cases: _pass by rvalue reference_
```

4.2 (advanced) has the downside that a combinatorial number of overloads have to be created, for functions with multiple arguments.

Use _pass by value followed by move_ only, possibly, in constructors. Otherwise it might have surprisingly bad performance, especially for objects with a capacity behind them.

Perfect forwarding essentially auto-generates 4.2 (advanced). However, perfect forwarding is _hard_. Also, everything needs to be done as a template (in headers).