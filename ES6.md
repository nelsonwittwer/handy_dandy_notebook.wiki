# Module System
If a module defines a default export:

```javascript
module "foo" {
    export default function() { console.log("hello!") }
}
```

then you can import that default export by omitting the curly braces:

```javascript
import foo from "foo";
foo(); // hello!
```