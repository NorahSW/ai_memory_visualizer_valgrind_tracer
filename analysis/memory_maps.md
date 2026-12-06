# Memory Maps and Lifetime Analysis (`Task 0`)

This document covers stack/heap memory maps, variable lifetimes, pointer aliasing, and a documented correction of an inaccurate memory assumption across `stack_example.c`, `aliasing_example.c`, and `heap_example.c`.

## 1. `stack_example.c` — Stack Frames and Lifetimes
- Each `walk_stack(depth, max_depth)` call creates a stack frame with `marker` (`depth * 10`).
- Each `dump_frame(label, depth)` call creates a temporary stack frame with `local_int` (`100 + depth`), `local_buf` (`16` bytes on stack), and `p_local` (`&local_int`), then pops before the next call or return.
- Observed addresses (`depth=0` to `depth=3`) step downward by `0x30` bytes per frame (`&local_int`: `0x7ffcd6b1d754` -> `0x7ffcd6b1d724` -> `0x7ffcd6b1d6f4` -> `0x7ffcd6b1d6c4`). Local variables are valid only while their frame is active.

## 2. `aliasing_example.c` — Pointer Aliasing and Use-After-Free
- `a = make_numbers(5)` allocates `20` bytes (`5 * sizeof(int)`) on the heap at `0x5601d40866b0`.
- `b = a` copies `0x5601d40866b0` into `b`; both `a` and `b` alias the same heap block (`a[2] == 22`, `b[2] == 22`).
- After `free(a)`, the heap block is released while `b` still holds `0x5601d40866b0` (dangling pointer). Reading `b[2]` (`-1142803235`) and writing `b[3] = 1234` are use-after-free (undefined behavior).

## 3. `heap_example.c` — Allocations and Partial Deallocation Leak
- `person_new` performs two heap allocations: `Person` struct (`p`) and `char *` buffer (`p->name`).
- `bob->name` and `bob` are freed, while `person_free_partial(alice)` frees `alice` (`0x55d5829f76b0`) without freeing `alice->name` (`0x55d5829f76d0`), leaking Alice's name buffer.

## 4. Documented Critique and Correction
- **Inaccurate assumption:** Calling `free(a)` clears or invalidates alias `b` automatically or guarantees an immediate crash/zero value on later access.
- **Why it is wrong:** `free(a)` receives `a` by value and cannot modify caller stack variables `a` or `b`, nor does freeing heap memory guarantee zeroing or immediate fault; reusing or reading freed memory causes undefined behavior (`-1142803235` read, `1234` written to freed block).
- **Correction:** Treat `b` as an unvalidated dangling pointer after `free(a)`, never dereference aliased pointers past object lifetime, and verify with AddressSanitizer/LeakSanitizer or Valgrind.
