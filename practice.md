# Practice Markdown File

For Javascript variables:
- `const` refers to variables whose identifiers cannot be reassigned to other values but allows for mutation
- `let` is used for variables that need reassignment
- `var` is an original variable keyword, but has several limitations, such as being function-scoped, allows for silent redeclaration, and has weird hosting, which occurs during the code compilation phase.

```javascript 

(function() {
  console.log(test);
  var test = 7;

  sayHello();
  function sayHello() { console.log("I like MSE 245"); }
})(); // wraps code in a local scope in one line so that it doesn't execute line by line and shows hoisting behavior

```

```
undefined
I like MSE 245
undefined
```

