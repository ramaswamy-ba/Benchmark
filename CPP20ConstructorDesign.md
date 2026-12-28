# C++20 Constructor Design: `requires` Constraints vs. Pass-by-Value

A reference guide on simplifying C++20 forwarding-reference constructor constraints and understanding the copy/move mechanics of `T&&` forwarding versus pass-by-value `std::string`.

---

## 1. Simplifying the C++20 `requires` Clause

When constraining a forwarding-reference constructor that initializes a `std::string`, you can replace multi-line `requires` blocks with a single trailing `std::constructible_from` constraint.

```cpp
#include <concepts>
#include <string>
#include <utility>

class Message {
public:
    template<typename T>
    explicit Message(T&& text)
        requires std::constructible_from<std::string, T>
        : text_(std::forward<T>(text)) {}

    Message(const Message&) = default;
    Message(Message&&) noexcept = default;

private:
    std::string text_;
};
```

* **Drop `!std::same_as<std::remove_cvref_t<T>, Message>`.** Because `Message` cannot be converted to `std::string`, `std::constructible_from<std::string, Message&>` already evaluates to `false`. This guard is only necessary when `T` is otherwise unconstrained or when the class itself is implicitly convertible to its member type.
* **Omit `&&` inside the concept.** Reference collapsing rules preserve the caller's value category inside `T` (`U&` for lvalues, `U` for rvalues), making `T` and `T&&` identical inside `std::constructible_from`.
* **Use a trailing `requires` clause.** Placing `requires` after the parameter list removes extra parentheses and keeps the function signature readable.

---

## 2. Forwarding Reference (`T&&`) vs. Pass-by-Value (`std::string`)

The core architectural difference between the two patterns is **how many objects are constructed** during initialization:

* **Forwarding reference (`T&&`) performs a 1-step handoff.** The parameter `text` is a reference alias bound directly to the caller's argument, constructing `text_` in place without an intermediate object.
* **Pass-by-value (`std::string`) performs a 2-step handoff.** The caller first initializes the function parameter `text` (1st copy or move), and the member initializer list then moves `text` into `text_` (2nd move).

| Argument Category | Forwarding `T&&` + `requires` | Pass-by-Value `std::string` | Notes |
| :--- | :--- | :--- | :--- |
| **Lvalue** (`s`) | 1 copy | 1 copy + 1 move | Pass-by-value adds one extra move from parameter to member |
| **Xvalue** (`std::move(s)`) | 1 move | 2 moves | Pass-by-value moves into parameter, then into member |
| **Prvalue** (`std::string("hi")`) | 1 move | 1 move | C++17 guaranteed copy elision constructs directly into parameter |
| **Literal / View** (`"hi"`, `sv`) | 1 allocation | 1 allocation + 1 move | Forwarding constructs `text_` directly from the pointer/length |
| **Binary Size** | Instantiates per type `T` | Single non-template symbol | Forwarding generates separate machine code for each `T` |

---

## 3. Runnable Trace Example

You can verify exact copy and move counts by wrapping `std::string` in an instrumented type that logs every special member call.

```cpp
#include <concepts>
#include <iostream>
#include <string>
#include <utility>

struct TrackedString {
    std::string data;

    TrackedString(const char* s) : data(s) {
        std::cout << "  [Alloc from const char*]\n";
    }
    TrackedString(const TrackedString& other) : data(other.data) {
        std::cout << "  [Copy Constructor]\n";
    }
    TrackedString(TrackedString&& other) noexcept : data(std::move(other.data)) {
        std::cout << "  [Move Constructor]\n";
    }
};

// Pattern A: Pass by value (2-step handoff)
class ValueMessage {
public:
    explicit ValueMessage(TrackedString text) noexcept
        : text_(std::move(text)) {}
private:
    TrackedString text_;
};

// Pattern B: Perfect forwarding (1-step handoff)
class ForwardMessage {
public:
    template<typename T>
    explicit ForwardMessage(T&& text)
        requires std::constructible_from<TrackedString, T>
        : text_(std::forward<T>(text)) {}
private:
    TrackedString text_;
};

int main() {
    TrackedString lval("hello");

    std::cout << "1. Lvalue:\n";
    std::cout << " Pass-by-value:\n";
    ValueMessage v1(lval);                   // 1 Copy + 1 Move
    std::cout << " Forwarding:\n";
    ForwardMessage f1(lval);                 // 1 Copy

    std::cout << "\n2. Xvalue (std::move):\n";
    std::cout << " Pass-by-value:\n";
    ValueMessage v2(std::move(lval));        // 2 Moves
    TrackedString lval2("world");
    std::cout << " Forwarding:\n";
    ForwardMessage f2(std::move(lval2));     // 1 Move

    std::cout << "\n3. Prvalue temporary:\n";
    std::cout << " Pass-by-value:\n";
    ValueMessage v3(TrackedString("tmp"));   // 1 Alloc + 1 Move (copy elided)
    std::cout << " Forwarding:\n";
    ForwardMessage f3(TrackedString("tmp")); // 1 Alloc + 1 Move

    std::cout << "\n4. String literal:\n";
    std::cout << " Pass-by-value:\n";
    ValueMessage v4("literal");              // 1 Alloc + 1 Move
    std::cout << " Forwarding:\n";
    ForwardMessage f4("literal");            // 1 Alloc
}
```

---

## 4. Performance Nuances & Decision Guide

* **Small String Optimization (SSO) cost.** Heap-allocated `std::string` moves only copy 3 machine words (pointer, size, capacity). However, short strings stored inline on the stack (up to 15 bytes on libstdc++ or 22 bytes on libc++) must copy their inline character buffer on every move, meaning 2 moves copy those bytes twice.
* **Template code bloat.** Every distinct type passed to `Message(T&&)`—such as `char[6]`, `char[12]`, `const char*`, `std::string&`, and `std::string`—instantiates a separate constructor symbol in the binary.
* **When to choose Pass-by-Value.** Default to `explicit Message(std::string text)` for standard application logic, cold paths, or headers compiled across many translation units where binary size and compile speed matter more than saving one register move.
* **When to choose `T&&` Forwarding.** Use `template<typename T> explicit Message(T&& text) requires std::constructible_from<std::string, T>` on latency-critical hot paths, or when callers frequently pass `std::string_view` or string literals and you want to eliminate the extra move after heap allocation.
