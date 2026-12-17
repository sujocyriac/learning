---
tags:
  - learning
  - javascript
  - async
source: https://github.com/sujocyriac/learning/blob/main/javascript/async-task-queue/
---

# Async Task Queue

## queue.ts

```ts

import { isPromise } from './utils';

export class Queue {
    private tasks: Promise<void>[] = [];

    constructor() {
        this.tasks = [];
    }
    
    add(task: any)  {
        this.tasks.push(isPromise(task) ? task : Promise.resolve(task));
    }

    readTask(firstInFirstOut: boolean = true): Promise<void> | null {
        if (this.tasks.length === 0) {
            return null;
        }

        return (firstInFirstOut ? this.tasks.shift() : this.tasks.pop()) || null;
    }
    
    get tasksCount(): number {
        return this.tasks.length;
    }
    
}
```

## runner.ts

```ts
import { Queue } from './queue';

export class Runner { 
     async run(queue: any, callBack: any = null) {
        while (true) {
            const task = await queue.readTask(false);

            const isDone = await task;
            isDone!==null && callBack && callBack(isDone);
            if (task === null) {
                break;
            }
        }
     }   
}

const queue = new Queue();
 
const task1 = new Promise((resolve) => {
    setTimeout(() => {
        resolve('Task 1');
    }, 1000);
});

const task2 =  new Promise((resolve) => {
    setTimeout(() => {
        resolve('Task 2');
    }, 2000);
});

const task3 = new Promise((resolve) => {
    setTimeout(() => {
        resolve('Task 3');
    }, 3000);
});

const task4 = Math.PI

queue.add(task4);
queue.add(task1);
queue.add(task2);
queue.add(task3);


 
 new Runner().run(queue, (resolve: any) => {
    console.log(resolve);
 });
```

## utils.ts

```ts

export function isPromise(value: any): boolean {

  if (value instanceof Promise) {
    return true;
  }

  return (
    value !== null &&
    typeof value === 'object' &&
    typeof value.then === 'function' &&
    typeof value.catch === 'function'
  );
}
```

## package.json

```json
{
  "devDependencies": {
    "ts-node": "^10.9.2",
    "tsx": "^4.19.4"
  }
}
```

## tsconfig.json

```json
{
    "compilerOptions": {
      "target": "ES6",
      "module": "esnext",
      "allowJs": true,
      "checkJs": false,
      "noEmit": true, 
      "strict": true
    },
    "include": ["**/*.ts"] // Fix: Include all .ts files in subdirectories
}
```

