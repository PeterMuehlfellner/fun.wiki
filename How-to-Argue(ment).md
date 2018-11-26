(CppCon 2018, Richard Powell)

What are various ways of passing an argument good for?
What do they communicate?

| Argument               | Textual Name        |  Purpose                                                               |
|------------------------|---------------------|------------------------------------------------------------------------|
| T                      | by-value            | Create a _snapshot_ of the state (help optimizaton).
| const T&               | by-const-lref       | Create a _view_ of a potentially mutable (global) state.
| T&                     | by-lref             | Hold a mutable _handle_, for modifying some state.
| T const*               | by-ptr-to-const     | Create an _optional view_ of a potentially changing state.
| T*                     | by-ptr              | Create an _optional mutable handle_, for modification.
| T&&                    | by-rref             | Act as a _sink_, for an object that is not be used anymore afterwards.
| unique_ptr<(const) T>  | by-unique-ptr       | _Transfer ownership_ of an object. Callee controls the lifetime.
| shared_ptr<T>          | by-shared-ptr       | _Share ownership_ of an object. Callee expands the lifetime.
| const shared_ptr<T>&   | by-const-shptr-ref  | _Optionally share ownership_ of an object. Callee maybe expands lifetime.
| unique_ptr<(const) T>& | by-unique-ptr-ref   | _Reseat_ an object whose ownership is otherwise not shared.
| shared_ptr<(const) T>& | by-shared-shptr-ref | _Reseat_ an object with shared ownership.