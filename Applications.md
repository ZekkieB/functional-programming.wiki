# Applications

## Cleaning data

To clean date I have used [pure functions](https://github.com/ZekkieB/functional-programming/wiki/Pure-functions). The reason why I've cleaned the date is because it was formatted in a way that was hard to compare. the date looked like this.
```
"20140212"
``` 

I wanted the data to look something like this.
```
"Wed Feb 12 2014 00:00:00 GMT+0100 (Central European Standard Time)"
```

To achieve this, I have written this function.
```javascript
function setTrueDate(string) {
	
	const year = string.slice(0,4);
	const month = string.slice(4,6);
	
	const yearMonth = `${year}  ${month} 01 00:00`
	
	return new Date(yearMonth);
};
```
