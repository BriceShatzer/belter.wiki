Welcome to the belter wiki!

## Strings

#### stringify([item](https://flow.org/en/docs/types/mixed/)) -> [string](https://flow.org/en/docs/types/primitives/#toc-strings)
Turns any inputed item into a string.



## Objects
#### isObject([item](https://flow.org/en/docs/types/mixed/))) -> [boolean](https://flow.org/en/docs/types/primitives/#toc-booleans)
Checks that an item is an object 

#### isObjectObject([item](https://flow.org/en/docs/types/mixed/)) -> [boolean](https://flow.org/en/docs/types/primitives/#toc-booleans)
Checks that an item is an "[object Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/Object)"


#### isPlainObject([item](https://flow.org/en/docs/types/mixed/)) -> [boolean](https://flow.org/en/docs/types/primitives/#toc-booleans)
Checks that the item is an "[object Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/Object)" and is not [built-in](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects)
```javascript
 isPlainObject({message:'hello'}) === true
 ( isPlainObject('hello world') || isPlainObject(window) || isPlainObject(/[A-Z]/g) ) === false
```


## Utilities 

#### strHashStr([string](https://flow.org/en/docs/types/primitives/#toc-strings)) -> [string](https://flow.org/en/docs/types/primitives/#toc-strings)
Generates a string-based hash. 
```javascript
 strHashStr("hello world") === "xxmaumvfeem"
```

#### hashStr([string](https://flow.org/en/docs/types/primitives/#toc-strings)) -> [number](https://flow.org/en/docs/types/primitives/#toc-numbers)
Generates a number-based hash. 
```javascript
 hashStr("hello world") === 2793925847970047000
```


