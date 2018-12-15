(Howard Hinnant, CppCon 2016)

A ´chrono´ _duration_ type consists of:
1. The type of the underlying representation. E.g. ´std::int64_t´, ´float´. This is used to store the underlying value ('count') of the duration.
2. A _ratio_ type. E.g. ´std::ratio<1, 1000>´ or ´std::milli´. This is only used at compile time, when converting between durations of different ratios.

The following default types are defined in ´chrono´:
´´´cpp
´´´cpp