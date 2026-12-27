The primary difference between JavaScript **arrow functions and normal functions** lies in their syntax, how they bind the `this` keyword, and their ability to act as constructors. [[1](https://www.freecodecamp.org/news/the-difference-between-arrow-functions-and-normal-functions/), [2](https://www.geeksforgeeks.org/javascript/difference-between-regular-functions-and-arrow-functions

Key Differences

| Feature                  | Normal Function (`function`)                                               | Arrow Function (`=>`)                                                            |
| ------------------------ | -------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| **Syntax**               | Uses the `function` keyword and requires explicit `return` statements.     | Shorter syntax; allows implicit return for single-expression one-liners.         |
| **`this` Binding**       | Dynamic; `this` depends on how the function is called.                     | Lexical; inherits `this` from the surrounding scope where it was defined.        |
| **Constructors (`new`)** | Can be used as a constructor function with the `new` keyword.              | Cannot be used as a constructor (throws a `TypeError`).                          |
| **`arguments` Object**   | Has its own built-in `arguments` object.                                   | Does not have an `arguments` object (use rest parameters `...args` instead).     |
| **Hoisting**             | Function declarations are hoisted and can be called before initialization. | Not hoisted; behaves like a variable (`const`/`let`) and cannot be called early. |
| **Generators**           | Can be used as generator functions (`function*`) with `yield`.             | Cannot use `yield` or act as generators.                                         |