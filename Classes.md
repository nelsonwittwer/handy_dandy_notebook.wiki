Like other OO languages, JS now offers class support.

You can define attributes on a class like so:

```javascript
class Rectangle {
  height = 0;
  width;
  constructor(height, width) {    
    this.height = height;
    this.width = width;
  }
}

r = Rectangle.new(height: 20, width: 10);
```

