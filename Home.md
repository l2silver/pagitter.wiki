# Pagitter

The lightweight file generator designed to facilitate application development.

### Examples

*home/yourProject/pagitter.js*
````
/*_ example.js _*/
()=>{
console.log('hello')
}
````
````
$ pgt
````
--->
*home/yourProject/example.js*
````
()=>{
console.log('hello')
}
````
````
$ pgt -w
````
*home/yourProject/pagitter.js*
````
/*_ example.js _*/
()=>{
console.log('You suck')
}
````
--->
*home/yourProject/example.js*
````
()=>{
console.log('You suck')
}
````

