# Pure functions

## What is a pure function
A pure function is a function that always returns the same output with the same input. 

```javascript
function multiply(a,b) {
   return a*b;
}
```
Another characteristic of a pure function is, that it doesn't produce side-effects. A side-effect could be logging or writing to a file.

## A practical example

```javascript
const numbers = [12,20,10,2,5,6];

function quadraticArray(array) {
   return number.map((number) => {
      return number*number;
   });
};

```

## Sources
- [What Is a Pure Function in JavaScript?](https://www.freecodecamp.org/news/what-is-a-pure-function-in-javascript-acb887375dfe/)
- [Pure Functions And Side Effects](https://www.youtube.com/watch?v=KSJVDqk5X0Q&ab_channel=MaksimIvanov)
- [Learn Pure Functions In 10 Minutes](https://www.youtube.com/watch?v=fYbhD_KMCOg&t=440s&ab_channel=WebDevSimplified)