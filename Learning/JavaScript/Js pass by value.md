**JavaScript is always pass by value: calling a function copies what is inside the caller's variable into the parameter, never linking the parameter back to the caller's variable itself.**
Core Notes: Pass by Value in JavaScript

- **Mental model:** Every variable holds a slip of paper. Calling a function photocopies that slip into a new parameter box.
- **Primitives (`25`, `"fsf"`, `true`):** The slip holds the value itself. Changing the parameter never affects the caller's variable.
- **Objects, arrays, and functions:** The slip holds a heap address (for example, `#101`). Copying that address into the parameter is also called **call by sharing**.
- **Mutating a property (`p.name = "woo"`):** Follows the copied address to `#101` and edits the shared object, so the caller sees `"woo"`.
- **Reassigning the parameter (`p = { name: "other" }`):** Replaces only the parameter's local slip with a new address (like `#202`), leaving the caller's variable pointing to `#101`.
- **Quick proof (`swap`):** A function `swap(a, b)` that swaps `a` and `b` only swaps local copies; the caller's variables stay unchanged.

javascript

```js
function demo(p) {
  p.name = "woo";          // Mutates shared object at #101 (visible outside)
  p = { name: "other" };   // Rebinds local copy only (not visible outside)
}

const person = { name: "sujo" };
demo(person);
console.log(person.name);  // "woo"
```

 