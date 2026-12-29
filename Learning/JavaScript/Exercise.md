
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

```js

  
const escapeString = (str) =>
str
.replace(/\\/g, "\\\\")
.replace(/"/g, '\\"')
.replace(/\n/g, "\\n")
.replace(/\r/g, "\\r")
.replace(/\t/g, "\\t");
  
  
const myStringify = (value, seen = new WeakSet()) => {
  
if (["undefined", "function", "symbol"].includes(typeof value)) {
return
}
  
if (value === null) {
return String(null);
}
  
  
if (typeof value === "boolean" || value instanceof Boolean) {
return String(value);
}
  
if (typeof value === "string" || value instanceof String) {
return `"${escapeString(value)}"`
}
  
if (typeof value === "number" || value instanceof Number) {
return Number.isFinite(value.valueOf()) ? String(value) : "null";
}
  
if (typeof value === "object") {
  
if (seen.has(value)) {
throw new TypeError("Converting circular structure to JSON");
}
  
seen.add(value);
  
try {
if (Array.isArray(value)) {
const results = value.map((e) => {
let serialized = myStringify(e, seen);
return serialized === undefined ? "null" : serialized;
});
return `[${results.join(",")}]`
}
  
const objData = Object.entries(value).map(([key, value]) => {
let serialized = myStringify(value, seen);
return serialized !== undefined ? `"${key}":${serialized}` : false
}).filter(Boolean)
return `{${objData.join(",")}}`
  
  
} finally {
seen.delete(value);
}
  
  
}
  
  
return;
}
  
console.assert(myStringify(42) === "42");
console.assert(myStringify("tesco") === '"tesco"');
console.assert(myStringify(null) === "null");
console.assert(myStringify(undefined) === undefined);
console.assert(myStringify(NaN) === "null");
console.assert(myStringify([1, "a", undefined, true]) === '[1,"a",null,true]');
console.assert(
myStringify({ name: "Milk", price: 2, skip: undefined, fn: () => { } }) ===
'{"name":"Milk","price":2}'
);
console.assert(
myStringify({ a: { b: [1, { c: 3 }] } }) === '{"a":{"b":[1,{"c":3}]}}'
);
  
//console.log(myStringify({ name: "Milk", price: 2, skip: undefined, fn: () => { } }))
  
// Circular reference check
const circular = { name: "Loop" };
circular.self = circular;
// Should throw TypeError instead of RangeError!

```


React Excercise
https://onecompiler.com/react/45dg2m4fe

https://onecompiler.com/react/45djbqhca