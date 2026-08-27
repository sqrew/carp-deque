# carp-deque

A robust, generic double-ended queue (deque) for the [Carp language](https://github.com/carp-lang/Carp).

Implemented as a **Dynamic Ring Buffer**, this module provides $O(1)$ amortized performance for both front and back operations.

## Features

- **Generic Type Support:** Works with any Carp type.
- **Double-Ended:** Efficient `push-front!`, `pop-front!`, `push-back!`, and `pop-back!`.
- **Dynamic Growth:** Automatically resizes and unrolls when the capacity is reached.
- **Random Access:** $O(1)$ `nth` and `unsafe-nth` access.
- **Tiered API:** Safe (`Maybe`), Enforced (`panic!`), and Fast-Path (`unsafe-`) variants.
- **Functional Utilities:** Built-in support for `map`, `filter`, `reduce`, `any?`, `all?`, and `doall`.
- **Standard Interfaces:** Implements `str`, `=`, `zero`, and `count`.

## Design Philosophy & Safety

The Deque module is designed for performance-critical systems:

1. **Amortized Efficiency:** Both FIFO (queue) and LIFO (stack) patterns run in amortized $O(1)$ time.
2. **Safety Layering:** Query functions use `Maybe` to avoid crashes. Mutation primitives enforce invariants via `panic!`.
3. **The Unsafe Path:** `unsafe-` variants are provided for maximum performance in trusted loops.
4. **Memory Management:** Minimizes reallocations and uses an efficient "unrolling" strategy during growth.

## Installation

Add this to your project by loading `deque.carp`.

```clojure
(load "path/to/carp-deque/deque.carp")
(use Deque)
```

## Usage

### Basic Queue (FIFO)

```clojure
(use Deque)

(let [q (Deque.new)]
  (do
    (push-back! &q 1)
    (push-back! &q 2)
    (IO.println &(peek-front &q)) ; Just 1
    (pop-front! &q)               ; Just 1
    (IO.println &(length &q))))    ; 1
```

### Random Access

```clojure
(let [dq (Deque.from-array [10 20 30])]
  (do
    (IO.println &(nth &dq 1)) ; Just 20
    (push-front! &dq 5)
    (IO.println &(nth &dq 1)))) ; Just 10
```

## Running Tests

```bash
carp -x test/deque_test.carp
```

## Examples

See [examples.md](examples.md) for usage examples.

## License

MIT
