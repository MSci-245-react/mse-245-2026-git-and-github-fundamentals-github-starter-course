# What Nancy Learned About JavaScript

Since I had no previous experience in JavaScript, I learned a lot in lecture 1. One of my biggest takeaways was that as I progress, it's important to use let or const when setting variables instead of var, as var is function scoped instead of block scoped which tends to create bugs. 

```javascript
let x = 5
var y = 4
const z = 3
x*x+y/z
x == true
y == true
z == true
typeof x
typeof y
typeof z
```

```
undefined
undefined
undefined
26.333333333333332
false
false
false
'number'
'number'
'number'
```

Some other things that were new to me in Lecture 1:
- `console.log` is the new way to print variables
- JSON files are formatted to specifially work with JavaScript
- in JavaScript there exists `null` and `undefined`
