To make asycronous callbacks a little easier to understand and work with, there is this a new hawt tool on the block: **Async/Await**

## Async

When a javascript function starts with `async` that means that the return type is a forced promise. Even if the return value is something like a string or an integer, it is wrapped into a resolved promise so there is a consistent interface.

```javascript
async function helloWorld(){
  return "Hello, World!";
}

helloWorld();
```
```
=> Promise {<resolved>: "Hello, World!"}
```

Even though this function returns a non-promise 