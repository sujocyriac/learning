```js
function originalFn(name, age) {
this.name = "sujo";
this.age = "woo"
  
const sjo = () => {
console.log(this.name)
}
return "fsf"
}
  
const x = new originalFn();
  
console.log(x)
```