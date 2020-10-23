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

In the example above a recursive function with a basecase is shown. \

## Recursion vs Loops

Why would you use recursion over loops you might ask? Because recursion is able to do what loops can't. 
Imagine you would want to write a program that searches for a file in in one of your many folders and its subfolders. 

![folders](https://i.gyazo.com/05f784712c1fe01368755c2c7fb52593.png)

You would have to write logic for every folder to see if the folder has what you are looking for and to see if it has any subfolders.
It could look like something like this:

```javascript
const findFile = function(file) {
   const folderMain = fs.open("C:/");
   if(folderMain.files.includes(file){
      return file;
   }else {
      for(let i = 0; i < folderMain.folders.length; i++) {
          const subFoldersOne = fs.open(folderMain.folders[i]);
          for(let filesSubFoldersOne = 0; subFoldersOne.length < subFoldersOne; filesSubfoldersOne++) {
               if(subFoldersOne[filesSubFoldersOne].files.includes(file){
                   return files;
               }else {
                   for(let j = 0; j < subFoldersOne.length; j++) {
                      //repeat for each subfolder;
                   };
               };
          };
      };
   };
   
};
```

The problem with the above code is that you are going to repeat the code for all the subfolders untill you found the file. This type of programming is going to become unreadable very fast and is not re-usable. Because it solves the problem for a certain folder structure. 

Let's try this with recursion.

```javascript
const searchFile(file, folder) {
   const {files, subfolders} = fs.open(folder);
   if(files.includes(file)) {
       return file;
   }else {
      for(let i = 0; i < subFolders.length;i++) {
          searchFile(file, subFolders[i]);
      };
   };
};
```

As you can see in the example above, the code is more readable and you're able to re-use the code. 
Just because you choose to use recursion doesn't mean you're not allowed to use loops. Recursion and loops work very well together. 

## Conclusion

Recursion is a good method if you want to write smaller code that otherwise require nesting of loops. However recursion unlike loops is a pretty heavy task for the computer. So you should consider if your case really needs recursion or not.

## Sources

```
[What on Earth is Recursion? - Computerphile](https://www.youtube.com/watch?v=Mv9NEXX1VHc&ab_channel=Computerphile)
[Algorithms: Recursion](https://www.youtube.com/watch?v=KEEKn7Me-ms&t=265s&ab_channel=HackerRank)
```