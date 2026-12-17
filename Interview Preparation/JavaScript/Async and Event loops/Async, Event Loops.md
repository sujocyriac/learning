---
icon-image: Interview Preparation/skull.png
content-start: 126
icon-x: 4
icon-size: 115
banner: https://miro.medium.com/v2/0*stiMYvS0WSLuAxpt.jpg
---

#### JS Runtime & Memory

Event Loop in JS
https://www.geeksforgeeks.org/javascript/what-is-an-event-loop-in-javascript/
https://www.geeksforgeeks.org/javascript/what-is-an-event-loop-in-javascript/


##### Asynchronous vs Synchronous code
![](sync-vs-async.png)
Synchronous code runs sequentially and blocks the main thread, meaning each operation must finish before the next one starts. Asynchronous code is non-blocking — you can start as many tasks as you want, and they run without freezing the main thread.

<font color="#0070c0">**Q. Does JavaScript's async execution have a time limit — will it stop after some time?**</font>

JavaScript itself (**ECMAScript, `Promise`, and `async`/`await`**) has **no built-in maximum timeout**. An `await` will wait **indefinitely** until the Promise either resolves or rejects—unless something in the surrounding runtime or your own code cuts it off.

```js  

// async code
const resolve = () => { console.log(1); };
const promise = new Promise(resolve);
Promise.resolve(promise);

// sync code on 
(()=>{ console.log(2) })();


```


**<font color="#ff0000">Where Timeouts Actually Come From</font>** 

- @ **Browser `fetch` / Network:** `fetch()` has no JS-level timeout by default; it waits until the server responds, the user closes the tab, or the browser/OS/proxy drops an idle TCP/HTTP connection (typically 60–300 seconds depending on the browser and network).
    
- ~ **Node.js Event Loop Nuance:** Node keeps the process alive as long as there is an active handle on the event loop (an open HTTP socket, `setTimeout`, file I/O). However, if you `await new Promise(() => {})` with **no active handles** inside it, Node exits immediately because the event loop is empty.
    
- **Servers, Proxies & Serverless:** Node's HTTP server (`server.requestTimeout`, 5 minutes by default in modern Node), reverse proxies/CDNs (often 60–100 seconds), and serverless platforms enforce their own hard limits.
    
- **Test Runners:** Tools like **Jest** (default 5s) and **Playwright** (default 30s) fail an `async` test if it does not settle within their configured timeout.

```ad-attention
Promise reject only change the status of promise it will not kill the process you spawned or api call you made, that you need to kill it using Abortcontroller
```
#### Call Stack and Message Queue

The Javascript engine is composed on call stack, message queue and event loop

<font color="#0070c0">**Q. Are the call stack and task queue data structures?**</font>

Yes — both are data structures, but they serve different roles in the runtime:

- **Call stack** — a **stack** (LIFO) data structure. Every time a function is invoked, a frame (its arguments, local variables, return address) is pushed onto it; when the function returns, the frame is popped. Because it's LIFO, the most recently called function is the first to finish. It's the mechanism that tracks *what the engine is currently executing*.
- **Task queue (macrotask queue)** — a **queue** (FIFO) data structure. When an async operation completes (a `setTimeout` fires, a DOM event occurs, a script loads), its callback is enqueued. The event loop dequeues callbacks in order — first in, first out — once the call stack is empty.

**<font color="#ff0000">Interview-Relevant Nuance</font>**

- JavaScript also has a **microtask queue** (FIFO) for promise callbacks and `queueMicrotask`. After each macrotask, the event loop drains *all* microtasks before taking the next macrotask.
- These aren't data structures you manipulate in JS code — they're internal to the JS engine (the call stack is part of the execution context, and the task queue is managed by the host environment, e.g. the browser or Node). But conceptually, yes, they are stacks and queues.
- One interview gotcha: **call stack is LIFO** while **task queue is FIFO** — that's often the exact point the question is testing.
When a new function is execusting a new excecusion context is created and placed on to call stack once the execusion is completed it will be removed from the call stack

