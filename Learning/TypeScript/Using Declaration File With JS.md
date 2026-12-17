---
tags:
  - learning
  - typescript
source: https://github.com/sujocyriac/learning/blob/main/typescript/using-decleration-file-with-js/
---

# Using Declaration File With JS

In this example, the .d.ts file is recognized and utilized by TypeScript through its module resolution and type declaration mechanisms. Here's how the process works:

#### 🔍 How TypeScript Recognizes .d.ts Files
---
When you import a module in TypeScript, the compiler searches for type information in the following order:

1. TypeScript Source Files (.ts or .tsx): If a TypeScript file is available, TypeScript uses its type annotations directly.

2. Declaration Files (.d.ts): If only a JavaScript implementation (.js) is present, TypeScript looks for a corresponding .d.ts file to obtain type information.

For example, if you have a math.js file and a corresponding math.d.ts file, importing math in a TypeScript file will prompt the compiler to use math.d.ts for type checking.

####  🛠️ How Type Checking Occurs
---

The .d.ts file provides type declarations without implementations. When you import a module, TypeScript uses these declarations to:

- Validate Function Usage: Ensure that functions are called with the correct number and types of arguments.

- Enable IntelliSense: Provide autocompletion and documentation in supported editors.

- Catch Type Errors: Identify mismatches between expected and actual types during compilation.

## index.ts

```ts
import { add } from './math';

// correct usage of the add function
const result = add(5, 3);
console.log(`The result is: ${result}`);


// incorrect usage of the add function
const result2 = add('52', 3);
```

## math.d.ts

```ts
export declare function add(a: number, b: number): number;
```

## math.js

```js
// math.js
function add(a, b) {
    return a + b;
  }
  
export default { add };
```

