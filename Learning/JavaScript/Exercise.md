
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
const escapeString = (str) => {
	return str
		.replace(/\\/g, "\\\\")
		.replace(/"/g, "\"")
		.replace(/\n/g, "\\n")
		.replace(/\r/g, "\\r")
		.replace(/\t/g, "\\t")	
}

const myStringify = (value, seen = new WeakSet()) => {

	if(["undefined", "function", "symbol"].includes(typeof value)) {
		return `"null"`
	}
	
	if(typeof value === "string" || value instanceof String) {
		return `"${escapeString(value)}"`
	}
	
	if(typeof value === "number" || value instanceof Number) {
	 	return Number.isFinite(value.valueOf()) ? String(value) : "null";
	}
	
	if(typeof value === "booelan" || value instanceof Boolean) {
		return String(value);
	}
	
	if(typeof value === "object") {
	
		if(seen.has(value)) {
			throw new TypeError("Converting circular structure to JSON");
		}
	
			seen.add(value);
			
			try {
					if
			} 
		
		
	}
	
	return
}

console.log(myStringify(new Number(-400.00002)))

```
