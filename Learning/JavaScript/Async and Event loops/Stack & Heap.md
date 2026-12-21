---
tags:
  - javascript
  - interview
  - memory-management
source: https://www.youtube.com/watch?v=5OJRqkYbK-4
---

### Stack (Call Stack)
- **Definition:** A small, fast, **LIFO** (Last-In, First-Out) memory region that tracks function execution order.
- **How it works:** When a function is called, a **stack frame** (execution context, local variables, and reference pointers) is pushed onto the top. When the function returns, that frame is popped off immediately.
- **Analogy:** A small **work desk**—you only work on the top sheet, and when it's done, you clear it right away.
- **Limit & Error:** Small, fixed size (~1 MB in Node.js by default; ~10,000–15,000 simple recursive calls in V8). Overflow throws `RangeError: Maximum call stack size exceeded`.

### Heap (Memory Heap)
- **Definition:** A large, unstructured memory region used to store dynamic, long-lived values—**objects, arrays, functions, and closures**.
- **How it works:** Data can be placed anywhere space is free and is accessed through **reference pointers** kept on the Stack. Memory is cleaned up automatically by V8's **Garbage Collector** once nothing points to it (reachability / Mark-Sweep-Compact).
- **Analogy:** A big **warehouse**—the actual boxes live inside, and variables on the desk only hold **sticky notes** with the shelf number.
- **Limit & Error:** Typically ~2–4 GB (Node.js default, adjustable via `--max-old-space-size`) or ~4 GB per desktop Chrome tab. Running out throws `JavaScript heap out of memory`.

### Key Takeaways for Interviews
- **Shared mutations:** `const b = a` copies the **reference pointer**, not the object—both point to the same box in the Heap, so mutating `b` also mutates `a`.
- **`const` doesn't freeze objects:** It only locks the pointer (variable reassignment), not the contents inside the Heap object (use `Object.freeze()` for that).
- **Pass-by-value (call-by-sharing):** Passing an object to a function copies its pointer—mutating properties affects the caller's object, but reassigning the parameter (`obj = {}`) creates a new Heap object that only the local variable points to.
- **React re-renders:** React compares **references (`Object.is`)**, not deep object contents—always return a new object/array reference when updating state.
- **Garbage Collection & Leaks:** Anything still reachable from a GC root (globals, uncleaned timers, event listeners, detached DOM refs) stays pinned in the Heap forever.
