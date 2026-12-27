
Here is a real **Tesco-style JavaScript TDD problem** (directly knocking out **Item #1** on your checklist). Take **20 minutes**, write it in vanilla JS, and paste your solution back—I'll review it like a Tesco SDE-3 interviewer.

## Problem: Implement `myStringify(value)`

Write a function `myStringify(value)` that serializes a JavaScript value into a JSON string **without** calling `JSON.stringify`.

### Requirements

1. **Primitives:**
    
    - `string` → wrapped in double quotes (escape internal `"` and `\` if you have time)
        
    - `number` → stringified (`NaN`, `Infinity`, `-Infinity` → `"null"`)
        
    - `boolean` → `"true"` / `"false"`
        
    - `null` → `"null"`
        
    - Top-level `undefined`, `function`, or `symbol` → return `undefined` (not the string `"undefined"`)
        
2. **Arrays:**
    
    - Serialize elements in order, separated by commas, inside `[...]`
        
    - Inside an array, `undefined`, `function`, and `symbol` become `"null"`
        
3. **Plain Objects:**
    
    - Serialize enumerable own keys as `"key":value` inside `{...}`
        
    - **Omit** properties whose value is `undefined`, `function`, or `symbol`
        
4. **Circular References:**
    
    - Throw a `TypeError("Converting circular structure to JSON")` instead of hitting a stack overflow _(hint: remember how `WeakSet` works with Heap references!)_
        

### Starter Test Cases (TDD)

```js 

console.assert(myStringify(42) === "42");
console.assert(myStringify("tesco") === '"tesco"');
console.assert(myStringify(null) === "null");
console.assert(myStringify(undefined) === undefined);
console.assert(myStringify(NaN) === "null");
console.assert(myStringify([1, "a", undefined, true]) === '[1,"a",null,true]');
console.assert(
  myStringify({ name: "Milk", price: 2, skip: undefined, fn: () => {} }) ===
  '{"name":"Milk","price":2}'
);
console.assert(
  myStringify({ a: { b: [1, { c: 3 }] } }) === '{"a":{"b":[1,{"c":3}]}}'
);

// Circular reference check
const circular = { name: "Loop" };
circular.self = circular;
// Should throw TypeError instead of RangeError!
```