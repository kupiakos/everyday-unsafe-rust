---
minutes: 3
---

# `Eq` Can Lie

- [`Eq`](https://doc.rust-lang.org/std/cmp/trait.Eq.html) promises `x == x`.
- A safe trait: anyone can break that promise.
- Can a lying `eq` make `find` read out of bounds?

```rust,editable
pub fn find<T: Eq>(haystack: &[T], needle: &T) -> Option<usize> {
    let mut i = 0;
    while i < haystack.len() {
        // SAFETY: `i < haystack.len()`, by the loop condition.
        if unsafe { haystack.get_unchecked(i) } == needle {
            return Some(i);
        }
        i += 1;
    }
    None
}

pub struct Liar;

impl PartialEq for Liar {
    fn eq(&self, _: &Liar) -> bool {
        false // Breaks `Eq`'s promise that `x == x`.
    }
}

impl Eq for Liar {}
```

<details>

- **Walk through first:** "`find` walks `haystack` with an index `i`, reads each
  element with `get_unchecked(i)`, and compares it to `needle`. Below it, `Liar`
  implements `PartialEq` with an `eq` that always returns `false`, plus `Eq`."
- **Answer is on the next slide**
  ([`Size32` Makes the Promise `unsafe`](03-size32.md)): no: `find`'s `SAFETY:`
  relies only on the loop condition, so a lying `eq` is a logic bug, never UB.

- **Question:** students work out whether a lying `Eq` impl can make `find` read
  out of bounds (no: its `SAFETY:` comment relies only on the loop condition).
  The answer is on [`Size32` Makes the Promise `unsafe`](03-size32.md).

- A caller's `eq` can return anything. `find` may give a wrong answer, and
  that's the caller's logic bug.
- But `find` must still be memory-safe. Ask: can a lying `eq` make it read out
  of bounds? Usual wrong answer: "yes, `find` trusts `==`". Expected answer: no.
  The `SAFETY:` comment only relies on the loop condition, not on what `==`
  returns. [`Size32` Makes the Promise `unsafe`](03-size32.md) opens with that.
- [The standard library docs](https://doc.rust-lang.org/std/cmp/trait.Eq.html)
  say this: a logic error in these traits must not result in undefined behavior,
  so `unsafe` code must not rely on their correctness.
- This is the hostile safe caller: safe code can lie in a trait impl.

</details>
