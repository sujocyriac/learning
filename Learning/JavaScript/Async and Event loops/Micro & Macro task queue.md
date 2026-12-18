While event loop runs and it pushes items for task queue (macro task queue) or micro task queue into call stack when it is empty.

See this code below

```js
Promise.resolve("hello")=>then(e=>console.log(e)); 
```

When Js run time execute this code  first an execution context is created, then Promise.resolve is added to the `call stack`  This attches the then fn to the promise execuster. then promise executor is a web api it checks for whjere the promise is resolved if yes then it place the callback fn to the microtask queue and event loop check for call stack being empty once empty it executes the call backl in sybc way, that m,ean both task q and micro task q has call backl fn ready all you have to do is just executes
Q? What is execution context?