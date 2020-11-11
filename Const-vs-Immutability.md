# Const vs Immutabilty

## What is immutability 

Immutability in programming means, once a value exists it should never change. So it is encouraged to use const instead of let and var, because these are variable declarations, where as const is a constant declaration. These terms come from math. Where a variable is for example the speed of a car, and a constant is the number of Pi. 

## Const

Const in Javascript work really well for numbers and strings. Like in the example below.

```javascript
const myNumber = 10;
const myString = "I shall not be changed";

myNumber = 20;
myString = "I have changed"
```

Both of the re-assignments will result in an error. However this is not the case for arrays and objects. Whenever you declare an array or an object with a const, you are able to change the contents and properties of the array and object. Const would not allow the change of a datatype however. You can't go from an array to an object and vice versa.

## How to achieve immutability

There are many ways to achieve immutability. Javascript has some built-in functions like map and filter that would create a new array based on a condition. You could also duplicate the array and change the values in the duplicated array.

```javascript
const numberArray = [123,23,24,99,10];//original array
const duplicateArray = [...numberArray];//duplicated array

duplicateArray.push(12);

console.log(numberArray);
console.log(duplicateArray();
``` 
output:

```javascript
output 1: [123,23,24,99,10]
output 2: [123,23,24,99,10,12]
```
As you can see, in the above example the original did never change.

## Conclusion

Const makes it possible for numbers and strings to never be modified. It also enables arrays and objects to never change its datatype. But const arrays and objects are still able to have its contents modified. To achieve immutability, you should duplicate arrays and use Javascript's built-in map and filter functions. 

## Sources
- [JavaScript const: Declaring Constants in ES6](https://www.javascripttutorial.net/es6/javascript-const/)
- [Learning Functional Programming with JavaScript - Anjana Vakil - JSUnconf](https://www.youtube.com/watch?v=e-5obm1G_FY&ab_channel=JSConf)