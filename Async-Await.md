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

Even though this function returns a non-promise, neat-o!

## Await

Await is a way to make Javascript wait until the promise has resolved before it continues running. It reads like it is synchronous, but has the performance benefits of being asynchronous. 

```javascript
async function waitWorld(){
  let promise = new Promise((resolve, reject) => {
    setTimeout(() => resolve ("...hello, world!"), 1000)
  });

  let result = await promise; // wait till the promise resolves (*)

  alert(result);
}

waitWorld();
```

**Await Gotcha**

Await will only work with functions that are prepended with `async` on them. Plain Vanilla functions will not work.

```javascript
function syncWorld(){
  let promise = Promise.resolve("I'm sync, bro");
  let result = await promise; // Syntax error
}
```

**Bonus points: Thenables**

If you are working with a third party object that might not explicitly be a callback but has a `.then()` function, it is compatible with `await`

```javascript
class Thenable {
  constructor(num) {
    this.num = num;
  }
  then(resolve, reject) {
    alert(resolve); // function() { native code }
    // resolve with this.num*2 after 1000ms
    setTimeout(() => resolve(this.num * 2), 1000); // (*)
  }
};

async function f() {
  // waits for 1 second, then result becomes 2
  let result = await new Thenable(1);
  alert(result);
}

f();
```

## Error handling

Since `await` resolves once a promise have resolved, you'll need to try/catch to handle errors:

```javascript
async function f() {

  try {
    let response = await fetch('http://no-such-url');
  } catch(err) {
    alert(err); // TypeError: failed to fetch
  }
}

f();
``` 

## References
[Async/Await](https://javascript.info/async-await)