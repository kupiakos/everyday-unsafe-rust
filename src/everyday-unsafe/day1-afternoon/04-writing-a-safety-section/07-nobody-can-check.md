---
minutes: 2
---

# A Precondition Nobody Can Check

- `decompress_unchecked` needs `dst` valid for writes of as many bytes as `src`
  decompresses to.
- The caller can't check it from `src`.
- That's a design problem, not a docs problem.
- Move the precondition into the types.

```rust,editable
/// The same job, with the precondition moved into the types.
pub fn decompress(src: &[u8], dst: &mut [u8]) -> Result<usize, DecompressError> {
    todo!()
}

pub struct DecompressError;
```

<details>

- **Answer:** no checkable `SAFETY:` comment exists, because the caller can't
  know the decompressed size, then the takeaway: a precondition the caller can't
  check is a design problem; move it into the types.

- Answer to the question on [Calling the LZO Function](06-nobody-can-check.md):
  no `SAFETY:` comment in `load` (which passes a fixed 4096-byte `dst`) can be
  checked. It can only cite something outside the function, like a stored size.
  Teams stored it next to the compressed data.
- The `# Safety` section is precise: who, what, and until when (the call). It's
  still a bad contract.
- The fix is `decompress`, like the `fill` wrapper in
  [Move It into a Type](05-move-it-into-a-type.md): a slice and a `Result`. Day
  2's
  [Designing Sound Interfaces](../../day2-afternoon/02-designing-sound-interfaces.md)
  returns to designing interfaces like this.

</details>
