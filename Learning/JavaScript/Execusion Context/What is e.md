---
tags:
  - execusion-context
---


**Execution Context** Whenever we load a code or execute a fn (function), a new execution context is created and then it will be pushed to the call stack.

Execution context is the env (environment) in which the code is executed and it will provide all internal components code can access.

~~It has 3 states~~ ~~1) Code Evaluation state~~ Environment Record ~~Execution context~~ Environment Record keeps track of variable bindings

### Page 2

**Execution Context States — (2)**

**(1) Creation Phase** Global execution context is created in which memory space is created for variable declaration, fn declaration, etc.

— How fn definition work then?

**(2) Execution Phase** This is when execution context is moved to call stack and executed.

**Components of Global Execution Context** It has many components, but now we are going to focus:
