# Micro & Macro task queue

The event loop continuously checks whether the **call stack** is empty. Once it is, it pulls pending callbacks from the **microtask queue** and the **task queue (macrotask queue)** and pushes them onto the call stack to run.

## Example

```js
Promise.resolve("hello").then(e => console.log(e));
```

### What happens step by step

1. The script starts running — an **execution context** (the global one here) is created and pushed onto the call stack.
2. `Promise.resolve("hello")` runs and returns a promise that is **already fulfilled** with the value `"hello"`.
3. `.then(callback)` registers a reaction on that promise. Because the promise is already fulfilled, the callback is **not** called right away — it is enqueued into the **microtask queue**.
4. The rest of the script finishes, so the call stack becomes empty.
5. The event loop sees the call stack is empty and **drains the entire microtask queue**, running `e => console.log(e)` — it logs `"hello"`.
6. Only after the microtask queue is completely empty does the event loop move on to the next **macrotask**.

> [!NOTE]
> The callback isn't executed "synchronously" as part of the `Promise.resolve` line — it's *scheduled* and runs later. It does, however, run **synchronously to completion** once the event loop picks it up: microtasks run one after another on the main thread, never in parallel.

## Microtask vs Macrotask

| | Microtask queue | Task (macrotask) queue |
|---|---|---|
| **What goes in** | `.then` / `.catch` / `.finally` callbacks, `await` continuations, `queueMicrotask()` | `setTimeout`, `setInterval`, DOM events, network/I/O callbacks |
| **Order** | FIFO | FIFO |
| **Priority** | **Higher** — drained fully after every macrotask | Runs only when the microtask queue is empty |
| **When drained** | After the current task finishes and the call stack is empty; new microtasks queued during draining are also run before the next macrotask | One at a time, with a full microtask drain in between |

### Ordering demo

```js
console.log("1");                                    // sync

setTimeout(() => console.log("2"), 0);               // macrotask

Promise.resolve().then(() => console.log("3"));      // microtask

console.log("4");                                    // sync

// Output: 1, 4, 3, 2
```

Sync code runs first, then **all** microtasks, then the next macrotask.

> [!WARNING]
> A long chain of microtasks (e.g. a recursive `Promise.resolve().then(...)`) can **starve** the macrotask queue and block rendering — the browser never gets a chance to paint or handle timers.

## Q. What is an execution context?

An execution context is the environment in which JavaScript code is evaluated. It holds the variables, the scope chain, and the value of `this` for that piece of code.

There are three kinds:

- **Global execution context** — created once when the script starts.
- **Function execution context** — created every time a function is called.
- **Eval execution context** — created for code run inside `eval()`.

Each function call pushes a new execution context onto the **call stack**; when the function returns, its context is popped off. That's why the call stack empties when the script and all its synchronous calls are done — and only then does the event loop start draining queues.
