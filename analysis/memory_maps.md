# AI Memory Visualizer — Memory Maps Analysis

## 1. Stack Memory and Recursion

The `stack_example.c` program demonstrates how local variables are created and destroyed during recursive function calls.

Each time the recursive function is called, a new stack frame is created. Each frame contains its own local variables, such as `local_int`, `local_buf`, and `marker`.

### Memory behavior

- Each recursive call creates a separate stack frame.
- Local variables belong to their specific function call.
- The pointer `p_local` points to `local_int` within the same function invocation.
- When a function returns, its stack frame and local variables cease to exist.
- The program does not use dynamic memory allocation.

### Recursive execution

| Event | Active function calls |
|---|---|
| Initial call | Depth 0 |
| First recursive call | Depth 0, 1 |
| Second recursive call | Depth 0, 1, 2 |
| Third recursive call | Depth 0, 1, 2, 3 |
| Return from depth 3 | Depth 0, 1, 2 |
| Return from depth 2 | Depth 0, 1 |
| Return from depth 1 | Depth 0 |
| Return from depth 0 | No active calls |

The addresses observed during execution may show a pattern, but the C language does not guarantee the physical direction in which the stack grows.

## 2. Heap Memory and Dynamic Allocation

The `heap_example.c` program demonstrates dynamic memory allocation using `malloc()` and memory release using `free()`.

The program creates two Person objects: Alice and Bob.

Each Person object is allocated on the heap. Their names are also allocated separately on the heap.

### Memory behavior

- Alice's Person structure is allocated dynamically.
- Alice's name receives a separate heap allocation.
- Bob's Person structure is allocated dynamically.
- Bob's name receives a separate heap allocation.
- Bob's name and Person structure are both released.
- Alice's Person structure is released, but her separately allocated name is not freed.

### Memory leak

Alice's name allocation remains allocated after her Person structure is freed.

This creates a memory leak because the program loses access to that allocated memory without releasing it.

**Important:** Freeing a structure does not automatically free memory separately allocated for pointers stored inside that structure.

## 3. Pointer Aliasing and Use-After-Free

The `aliasing_example.c` program demonstrates pointer aliasing and an invalid memory access after deallocation.

### Before free()

- Pointer `a` points to a dynamically allocated memory block.
- Pointer `b` is assigned the value of `a`.
- Both pointers refer to the same allocation.

This is called pointer aliasing.

### After free()

When `free(a)` is called, the allocated memory block is released.

Both pointers must no longer be used to access that allocation.

Using `b` after the memory has been freed is a use-after-free error and results in undefined behavior.

The fact that the program may still print the old value or appear to work does not mean the operation is safe.

## 4. NULL Pointer Dereference

The `crash_example.c` program demonstrates an invalid access through a NULL pointer.

### Execution

1. The program calls `allocate_numbers(0)`.
2. The function returns `NULL` because the requested allocation size is zero.
3. The returned pointer is stored in `nums`.
4. The program attempts to access `nums[0]`.
5. This dereferences a NULL pointer and results in undefined behavior.

The observed execution ends with a segmentation fault.

A program should always check whether a memory allocation succeeded before accessing the returned pointer.

## 5. Critical Review of AI-Generated Explanations

AI-generated explanations can be incomplete or misleading. The following examples required correction.

### Example 1: Stack memory

**Incomplete explanation:**

The stack grows in a specific direction, and the addresses of recursive calls prove that direction.

**Correction:**

The observed addresses may show a pattern in one execution, but the C language does not guarantee stack growth direction. The important concept is that each recursive call has its own function activation and local variables.

### Example 2: Pointer aliasing

**Incomplete explanation:**

After freeing pointer `a`, pointer `b` still contains the same address and can be used.

**Correction:**

Although `b` may appear to contain the same address, the allocation has already been released. Accessing the memory through `b` is invalid and results in undefined behavior.

### Example 3: Heap memory

**Incomplete explanation:**

Freeing a Person structure automatically releases all memory associated with it.

**Correction:**

The `free()` function only releases the allocation passed to it. Separately allocated memory, such as Alice's name, must be freed separately.

## 6. General Conclusions

This project demonstrates important C memory management concepts:

- Stack memory stores function activation data and local variables.
- Heap memory is used for dynamic allocations.
- Recursive calls create separate function activation frames.
- Pointer aliasing occurs when multiple pointers refer to the same allocation.
- Accessing memory after it has been freed is invalid.
- Dynamically allocated memory must be released properly.
- NULL pointers must be checked before dereferencing them.
- AI-generated explanations should be reviewed and verified against actual program behavior and C language rules.

The experiments show why understanding memory allocation, pointer ownership, object lifetime, and deallocation is essential when programming in C.
