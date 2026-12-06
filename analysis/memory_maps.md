# Memory Maps and Lifetime Analysis (`Task 0`)

This document presents concrete stack/heap memory maps, variable lifetimes, pointer aliasing analysis, and a documented critique/correction of an inaccurate memory assumption across `stack_example.c`, `aliasing_example.c`, and `heap_example.c`.

---

## 1. `stack_example.c` — Recursion, Stack Frames, and Lifetimes

### Memory Regions and Lifetimes
- **Stack frames:** Each call to `walk_stack(depth, max_depth)` creates a new stack frame containing `marker` (`depth * 10`) and arguments `depth` and `max_depth`. Each call to `dump_frame(label, depth)` creates a temporary stack frame with `local_int` (`100 + depth`), `local_buf` (`16` bytes on stack), and `p_local` (`&local_int`).
- **Lifetime rule:** Automatic variables (`marker`, `local_int`, `local_buf`, `p_local`) live only while their enclosing stack frame is active. Once `dump_frame` or `walk_stack` returns, its stack frame is popped and those addresses are no longer valid to dereference.
- **Observed address progression (x86_64 stack growing downward):**
  - `depth=0`: `&local_int=0x7ffcd6b1d754`, `local_buf=0x7ffcd6b1d760`, `&marker=0x7ffcd6b1d7a4`, `marker=0`
  - `depth=1`: `&local_int=0x7ffcd6b1d724`, `local_buf=0x7ffcd6b1d730`, `&marker=0x7ffcd6b1d774`, `marker=10`
  - `depth=2`: `&local_int=0x7ffcd6b1d6f4`, `local_buf=0x7ffcd6b1d700`, `&marker=0x7ffcd6b1d744`, `marker=20`
  - `depth=3`: `&local_int=0x7ffcd6b1d6c4`, `local_buf=0x7ffcd6b1d6d0`, `&marker=0x7ffcd6b1d714`, `marker=30`

### Step-by-Step Memory Map
1. **`main()` enters:** Stack frame for `main` is active; calls `walk_stack(0, 3)`.
2. **`walk_stack(0, 3)` enters (`marker = 0` at `0x7ffcd6b1d7a4`):**
   - Calls `dump_frame("enter", 0)` -> allocates `local_int=100` (`0x7ffcd6b1d754`), `local_buf="A"` (`0x7ffcd6b1d760`), `p_local=0x7ffcd6b1d754` -> prints and pops `dump_frame`.
3. **Recursive descent (`depth = 1 -> 2 -> 3`):**
   - Each call pushes a new frame with lower stack addresses (`0x30` bytes apart per level) and sets `marker` to `10`, `20`, and `30`.
   - At `depth=3`, `depth < max_depth` (`3 < 3`) is false, so recursion stops unwinding into `dump_frame("exit", 3)`.
4. **Unwinding (`depth = 3 -> 2 -> 1 -> 0`):**
   - At each level, `dump_frame("exit", depth)` prints the frame's local values and exits, then `walk_stack` prints `&marker` and `marker` and pops its frame back to the caller.

---

## 2. `aliasing_example.c` — Pointer Aliasing and Use-After-Free

### Memory Map and Ownership
- **Stack (`main` frame):** Two local pointer variables `a` and `b` (each holding a heap address) and local `int n = 5`.
- **Heap (`make_numbers(5)`):** Allocates `5 * sizeof(int)` = `20` bytes at `0x5601d40866b0`, initialized to `{0, 11, 22, 33, 44}`.
- **Aliasing:** `b = a;` copies the address `0x5601d40866b0` into `b`. Both `a` and `b` alias the exact same heap block; `a` is the single intended owner responsible for `free(a)`.

### Step-by-Step Memory Map
1. **`a = make_numbers(5)`:** Heap block of 20 bytes allocated at `0x5601d40866b0`; `a[2] == 22`.
2. **`b = a;`:** `main` stack holds `a = 0x5601d40866b0` and `b = 0x5601d40866b0`. Both `a[2]` and `b[2]` read `22` from the same heap allocation.
3. **`free(a);`:** Releases the 20-byte heap block at `0x5601d40866b0` back to the allocator. `b` is **not** modified by `free(a)`, so `b` still holds `0x5601d40866b0` and becomes a **dangling pointer**.
4. **`b[2]` read and `b[3] = 1234` write:** Dereferencing `b` after `free(a)` is **use-after-free** (undefined behavior). In the observed run, `b[2]` returned freed/reused bytes (`-1142803235`) and writing `b[3] = 1234` mutated memory in a freed heap block without crashing immediately.

---

## 3. `heap_example.c` — Struct + Buffer Allocations and Partial Deallocation Leak

### Memory Map and Ownership
- **`person_new(name, age)`** performs **two** separate heap allocations:
  1. A `Person` struct allocation (`sizeof(Person)`), returned as `p`.
  2. A `char *` buffer allocation (`len + 1` bytes) for `p->name`, storing the NUL-terminated copy of `name`.
- **Ownership rule:** Destroying a `Person` requires freeing `p->name` first (or alongside `p`) and then freeing `p` itself.

### Step-by-Step Memory Map and Leaks
1. **`alice = person_new("Alice", 30)`:** Allocates `Person` struct at `0x55d5829f76b0` and `"Alice\0"` buffer (`6` bytes) at `0x55d5829f76d0`.
2. **`bob = person_new("Bob", 41)`:** Allocates `Person` struct at `0x55d5829f76f0` and `"Bob\0"` buffer (`4` bytes) at `0x55d5829f7710`.
3. **`free(bob->name); free(bob);`:** Frees Bob's name buffer (`0x55d5829f7710`) and Bob's `Person` struct (`0x55d5829f76f0`) cleanly.
4. **`person_free_partial(alice);`:** Calls `free(p)` (`0x55d5829f76b0`) **without** freeing `alice->name` (`0x55d5829f76d0`). Once `alice` is freed, the pointer to `0x55d5829f76d0` stored inside `alice->name` is gone, leaking Alice's `name` heap block on program exit.

---

## 4. Documented Critique and Correction of an Inaccurate Assumption

### Inaccurate Assumption
> *"Calling `free(a)` invalidates or clears alias pointer `b` automatically, so any later access through `b` will immediately fail or read zeros."*

### Why It Is Wrong
1. In C, `free(a)` takes `a` by value; it **cannot** modify variables in the caller's stack frame (`a` or `b`). Both `a` and `b` remain dangling pointers holding the raw address `0x5601d40866b0`.
2. Freeing a heap block does not guarantee immediate zeroing or an immediate segmentation fault. The allocator may keep the page mapped and reuse or overwrite chunk metadata/payload, producing arbitrary values (`-1142803235` when reading `b[2]`) and silent heap corruption (`b[3] = 1234`).

### How It Was Corrected
- Treat `b` as an unvalidated dangling alias after `free(a)` rather than assuming `b` becomes null or safe.
- Either avoid dangling aliases by nulling or retiring aliased pointers consistently when lifetime ends, or never dereference `b` after `free(a)` (and verify with dynamic analysis tools such as AddressSanitizer/LeakSanitizer or Valgrind).
