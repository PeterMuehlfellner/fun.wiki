(Howard Hinnant, CppCon 2016)

# Duration

A `chrono` _duration_ type consists of:
1. The type of the underlying representation. E.g. `int64_t`, `float`. This is used to store the underlying value ('count') of the duration.
2. A _ratio_ type. E.g. `ratio<1, 1000>` or `milli`. This is only used at compile time, when converting between durations of different ratios.

Think of a duration as a type with a unit, that allows type-safe conversions between different units. Part of the conversion calculations (finding the smallest common multiplier) is done at compile time.

The library defines a few common duration types, such as (`int_leastX` means an integer type with a minimum width, these are lower for seconds etc.):
```cpp
nanoseconds = durtion<int_least64, ratio<1, 1000000000>>
seconds = duration<int_least?> // ratio is 1 implicitly
hours = duration<int_least?, ratio<3600, 1>>
```

You can also specify your own duration type, with whatever ratio makes sense for you:
```cpp
sensor_cycles = duration<int32_t, 16>
```

To initialize a duration:
```cpp
// C++14
auto my_seconds = 6s;
auto my_nanoseconds = 500ns;
// C++11
seconds my_seconds{6};
nanoseconds my_nanoseconds{500};
```

Conversions happen implicitly (preferred), or via `duration_cast`. Duration cast should only be used when a lossy conversion needs to be forced (e.g. from 3400 milliseconds to 3 seconds). It will truncate the input duration, to fit the output duration's ratio.

Foating point type can also be used for duration representation. For them, no duration cast is needed. There are no truncation errors, only rounding errors.

For streaming durations to a file (or if you have to absolutely do it), you can use the `.count()` member function to access the value of the underlying representation.

# Time Points

# Clocks