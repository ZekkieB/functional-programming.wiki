# Recursion

## What is recursion

Recursion in it's basic form is a function that calls it'self. Like this:

```javascript
const myRecursiveFunction = function() {
   myRecursiveFunction();
};
```
This creates an infinite loop, but not really. Since recursion creates a new function call for every cycle this means that the function gets added onto the memory stack. And since we don't have infinite memory, your program would crash at some point. This is also known as a stack overflow. 

To stop this, a recursive function needs a basecase. This is a statement that would stop the recursion if a certain condition is met. 

```javascript
const factorial = function(n) {
  //basecase
  if(n === 0) {
    return 1
  }else {
    return(n * factorial(n-1));
  };
};
```

In the example above a recursive function with a basecase is shown. 