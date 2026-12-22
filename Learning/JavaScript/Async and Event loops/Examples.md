
What if a promise take too much time, how to kill a async code after certain time

```js
const myPromise = new Promise((resolve, reject)=>{
	setTimeout(()=>{
		resolve("resolved")
	}, 5000)
})

const promiseWithTimeout = (promise, delay) => {
	 let timerId;
	 
	 const timoutPromise = new Promise((_, reject)=> {
	 	timerId = setTimeout(()=> { 
	 		reject( `timout execeeded, ${delay}`);
	 	}, delay)	
	 });
	 
	 Promise.race([promise, timoutPromise]).finally(()=> { clearTimeout(timerId)
	 }).catch(e=> console.log(e, "in 1")); 
 
}

promiseWithTimeout(myPromise, 1000)

myPromise.then(e=> console.log(e)).catch(e=> console.log(e))
```

Execution Order how??- In this below example

```js
Promise.resolve().then(e=>console.log(1));

setTimeout(()=>console.log(2), 10)

queueMicrotask(()=>{
 	console.log(3);
 	queueMicrotask(()=>console.log(4))
})

console.log(5)
```

Outputs: ``51342`` 

```js
function recurisve() {
	
		recurisve();
}

recurisve()
```


**An example on microtask queue is blocking the macro task queue**
```js

setTimeout(() => {
  console.log("I will NEVER run");
}, 0);

function starve() {
  queueMicrotask(starve); // or: Promise.resolve().then(starve)
}

starve();
```
```
