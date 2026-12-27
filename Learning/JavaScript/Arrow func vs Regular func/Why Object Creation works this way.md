```js
function originalFn(name, age) {
this.name = "sujo";
this.age = "woo"
  
const sjo = () => {
console.log(this.name)
}
return "fsf"
}
  
const x = new originalFn();
  
console.log(x)
```

**When you call a function with `new`, JavaScript ignores primitive return values (like `"fsf"`) and returns the newly created `this` object instead—but if you return any object (including a plain object, an array, or a function like `sjo`), JavaScript throws away `this` and returns that value.** Also, **yes, functions—including arrow functions—are objects in JavaScript, so they are mutable.**
1. What `new` Actually Does Under the Hood
When you run `const x = new originalFn()`, JavaScript runs four steps (specified in the [MDN `new` operator docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/new)):

2. Creates a brand-new empty object linked to `originalFn.prototype`.
3. Binds `this` inside `originalFn` to that new object (so `this.name = "sujo"` and `this.age = "woo"` attach to it).
4. Runs the body of `originalFn`.

5. Checks the return value:
    - If the function returns a **non-object** (a primitive like `"fsf"`, `42`, `true`, `null`, `undefined`, `Symbol`, or `BigInt`), JavaScript ignores it and returns `this`. That is why `console.log(x)` prints `originalFn { name: 'sujo', age: 'woo' }`.
    - If the function returns an **object**, JavaScript discards the `this` object it just built and returns your returned value instead.

6. Why `sjo`, Arrays, and Objects All Replace `this`
In JavaScript, plain objects (`{}`), arrays (`[]`), and **functions** (both regular and arrow functions) are all objects under the hood (`typeof sjo === "function"`, which is a callable object). Because they count as objects in step 4, returning any of them overrides `new`: