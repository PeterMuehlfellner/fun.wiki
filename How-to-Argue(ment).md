(CppCon 2018, Richard Powell)

| Argument               | Textual Name        |  Purpose                                                               |
|------------------------|---------------------|------------------------------------------------------------------------|
| T                      | by-value            | Create a _snapshot_ of the state (help optimizaton).
| const T&               | by-const-ref        | Create a _view_ of a potentially mutable (global) state.
| T&                     | by-ref              | Hold a mutable _handle_.
| T const*               | by-ptr-to-const     | Create an _optional_ view of a potentially changing state.