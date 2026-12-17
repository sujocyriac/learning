---
tags:
  - learning
  - interview-prep
  - javascript
source: https://github.com/sujocyriac/learning/blob/main/interview-prep/javascript/deepEquals.md
---

# Deep Equals

## JS Deep equavlity check


```js


const objectMatcher = (obj1, obj2) => {
 let isMatched = true;
  for(key in obj1) {
    
    if(typeof(obj1[key]) !== 'object') {
      
      const ownProperty = obj1.hasOwnProperty(key);
      const obj1Prototype = Object.getPrototypeOf(obj1);
      const obj2Prototype = Object.getPrototypeOf(obj2);
      if(ownProperty && obj1[key] !== obj2[key] || obj1Prototype.hasOwnProperty(key) && (obj1Prototype[key] !== obj2Prototype[key])) {
        return false;
      }
    } else {
      isMatched = objectMatcher(obj1[key], obj2[key])
    }
  }
  return isMatched
}


const deepEqual = (value1, value2) => {
  
  
  const restricted = [0, -0]
  
  if(restricted.includes(value1) || restricted.includes(value2)) {
     return 1/value1 === 1/value2 
  }
  
  
  if(Number.isNaN(value1) && Number.isNaN(value2)) {
    return true
  }
  
  
  if(value1 === value2) {
    return true;
  }
  
  if(typeof(value1) === 'object' && typeof(value2) === 'object') {
    return objectMatcher(value1, value2)
  }
  
  
  if(new Date(value1).valueOf() === new Date(value2).valueOf()) {
    return true;
  }
  
  
  return false;
  
  
}

console.log(deepEqual(1, 1)) // true
console.log(deepEqual(NaN, NaN)) // true
console.log(deepEqual(0, -0)) // false


console.log(deepEqual(
  { a: 1, b: { c: 2 } },
  { b: { c: 2 }, a: 1 }
)) // true

console.log(deepEqual(
  [1, 2, { a: 3 }],
  [1, 2, { a: 3 }]
)) // true

const obj = {};
obj.self = obj;

const obj2 = {};
obj2.self = obj2;

//deepEqual(obj, obj2)

```
