---
tags:
  - learning
  - typescript
source: https://github.com/sujocyriac/learning/blob/main/typescript/using-decleration-file-with-ts/
---

# Using Declaration File With TS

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

```

## math.d.ts

```ts
// filepath: /home/sujo/learning/typeScript/using-decleration-file-with-ts/math.d.ts
// declare type MathFn = (a: number, b: number) => number;

// declare type calculateFn = (a: number, b: number, op: Operation) => number;

// declare enum Operation {
//     ADD = "ADD",
//     SUBTRACT = "SUBTRACT",
//     MULTIPLY = "MULTIPLY",
//     DIVIDE = "DIVIDE"
// }

declare global {
    enum Operation {
        ADD = "ADD",
        SUBTRACT = "SUBTRACT",
        MULTIPLY = "MULTIPLY",
        DIVIDE = "DIVIDE"
    }
  
    interface MathFn {
      (a: number, b: number): number;
    }
  
    // Interface for calculate function
    interface CalculateFn {
      (a: number, b: number, op: Operation): number;
    }
  }
  
  // This is needed to ensure this file is treated as a module
  export {};
```

## math.ts

```ts

declare type MathFn = (a: number, b: number) => number;

declare type calculateFn = (a: number, b: number, op: Operation) => number;

declare enum Operation {
    ADD = "ADD",
    SUBTRACT = "SUBTRACT",
    MULTIPLY = "MULTIPLY",
    DIVIDE = "DIVIDE"
}


const add: MathFn = (a, b) => a + b;
const subtract: MathFn = (a, b) => a - b;
const multiply: MathFn = (a, b) => a * b;
const divide: MathFn = (a, b) => {
  if (b === 0) throw new Error("Divide by zero");
  return a / b;
};



export const calculate: calculateFn = (a, b, op) => {
  switch (op) {
    case Operation.ADD: return add(a, b);
    case Operation.SUBTRACT: return subtract(a, b);
    case Operation.MULTIPLY: return multiply(a, b);
    case Operation.DIVIDE: return divide(a, b);
    default: throw new Error('Unknown operation');
  }
}
```

