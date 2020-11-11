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

## Transforming data

My desired goal with the data from RWD was to create an array with objects that have the total amount of parking meters per month for each year. A raw datum from the API looks like this.
```javascript
{
	"areamanagerid": "299",
	"location":{
		"latitude": "51.930899297",
		"longitude": "6.076162452"
	},
	"sellingpointdesc": "Parkeerterrein Haspelstraat",
	"sellingpointid": "8704",
	"startdatesellingpoint": "20180604"
}
```

The desired format looks something like this.
```javascript
{
      "date": "Wed Feb 12 2014 00:00:00 GMT+0100 (Central European Standard Time)",
      "amountIncrease": 10
      "amountDecrease": 4
      "total": 21
}
```
the code I have written to achieve this can be found [here](https://github.com/ZekkieB/functional-programming/blob/master/modules/dataTransform.js).

## Filtering

Because not all the entries had a startdate, I wanted to filter all the entries that had just a starting date. I have written a function that doesn't [mutate](https://github.com/ZekkieB/functional-programming/wiki/Const-vs-Immutability) the original array.

```javascript
function filterWithStartingDate(item) {
	return !!item.startdatesellingpoint;
}; 
``` 
I've used a shorthand that returns true whenever an item has a start date.
