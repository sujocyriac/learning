While event loop runs and it pushes items for task queue (macro task queue) or micro task queue into call stack when it is empty.

See this code below

```js
Promise.resolve("hello")=>then(e=>console.log(e)); 
```

When Js run time execute this code  fier