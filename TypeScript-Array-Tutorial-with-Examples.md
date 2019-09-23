
An array is a special type of data type which can store multiple values of different data types sequentially using a special syntax.


TypeScript supports arrays, similar to JavaScript. There are two ways to declare an array:

1. Using square brackets. This method is similar to how you would declare arrays in JavaScript.
```typescript
//  Using square brackets
let programmingLangs : string[] = ['C', 'C++', 'Java', 'JavaScript'];
console.log(programmingLangs); // [ 'C', 'C++', 'Java', 'JavaScript' ]
```

2. Using a generic array type, Array<elementType>.
```typescript
// Using a generic array type, Array<elementType>.
let programmingLangs: Array<string> = ['C', 'C++', 'Java', 'JavaScript'];
console.log(programmingLangs); // [ 'C', 'C++', 'Java', 'JavaScript' ]
```

Both methods produce the same output.

# Table of contents
1. Create Array
1. Add elements to array
1. Multi Type Array
1. Access Array Elements
1. Iterate Through Array
1. Clone Array
1. Merge Arrays

Note: In order to run or execute source code examples of this tutorial, follow this post at https://www.javaguides.net/2019/09/install-typescript-compiler-and-run-code.html

# 1. Creating an Array
## Example: Array inline declaration and initialization
```typescript
// array inline declaration and initialization
//  Using square brackets
let programmingLangs : string[] = ['C', 'C++', 'Java', 'JavaScript'];
console.log(programmingLangs);
// Using a generic array type, Array<elementType>.
let programmingLangs1: Array<string> = ['C', 'C++', 'Java', 'JavaScript'];
console.log(programmingLangs1);
```
## Example: Array declaration and initialization in separate lines
```typescript
let programmingLangs : string[];
programmingLangs = ['C', 'C++', 'Java', 'JavaScript'];

let programmingLangs: Array<string>;
programmingLangs = ['C', 'C++', 'Java', 'JavaScript'];
```
# 2. Adding elements to an Array
To add more elements to array, use push() method.
## Example: Add element to array
```typescript
// Add elements to array example
let programmingLangs : string[] = ['C', 'C++', 'Java', 'JavaScript'];
programmingLangs.push('Python');
programmingLangs.push('Kotlin');
```
# 3. Multi Type Array
An array in TypeScript can contain elements of different data types using a generic array type syntax.
## Example: Multi Type Array

```typescript
let values: (string | number)[] = ['Apple', 2, 'Orange', 3, 4, 'Banana']; 
// or 
let values: Array<string | number> = ['Apple', 2, 'Orange', 3, 4, 'Banana'];
```

# 4. Access Array Elements
The array elements can be accessed using the index of an element e.g. ArrayName[index]. The array index starts from zero, so the index of the first element is zero, the index of the second element is one and so on.
## Example: Access Array Elements
```typescript
// Access Array Elements
let programmingLangs : string[] = ['C', 'C++', 'Java', 'JavaScript'];
console.log(programmingLangs[0]); // C
console.log(programmingLangs[1]); // C++
console.log(programmingLangs[2]); // Java
console.log(programmingLangs[3]); // JavaScript
console.log(programmingLangs[4]); // undefined

// Access Array Elements using Loop
let programmingLangs : string[] = ['C', 'C++', 'Java', 'JavaScript'];
programmingLangs.forEach(element => {
    console.log(element);
});

// Access Array Elements using Loop
for(let element of programmingLangs){
    console.log(element);
}

```
# Iterate Through Array

## Example: Using forEach() method
```typescript
// Iterate Through Array
let programmingLangs : string[] = ['C', 'C++', 'Java', 'JavaScript'];

// using forEach() method
programmingLangs.forEach(element => {
    console.log(element);
});
```
## Example: Using “for…of” loop
```typescript
// Using “for…of” loop
let programmingLangs : string[] = ['C', 'C++', 'Java', 'JavaScript'];
for(let element of programmingLangs){
    console.log(element);
}
```

## Example: Using traditional for loop  
```typescript
// Using traditional for loop 
let programmingLangs : string[] = ['C', 'C++', 'Java', 'JavaScript'];
for (var i = 0; i < programmingLangs.length; i++) {
    console.log(programmingLangs[i]);    
}
```
# Clone Array
Use spread operator to clone array. It’s easiest and recommended way.
## Example: Clone Array Example
```typescript
let numbers :number[] = [10, 20, 30, 40,50];   
 
let clonedNumbers = [...numbers];
 
console.log(clonedNumbers);     // [ 10, 20, 30, 40, 50 ]
 
numbers.push( 60 );
numbers.push( 70 );
 
console.log(numbers);       // [ 10, 20, 30, 40, 50, 60, 70 ]
console.log(clonedNumbers);     // [ 10, 20, 30, 40, 50 ]
```
# Merge Arrays
Use spread operator for merging arrays as well. It’s simplest and recommended way.
## Example: Merge two array
```typescript
// Merge Arrays
let numbers1 :number[] = [10, 20, 30, 40,50];   
let numbers2 :number[] = [60, 70, 80, 90];  
let mergedNumbers = [...numbers1, ...numbers2];
console.log(mergedNumbers); // [ 10, 20, 30, 40, 50, 60, 70, 80, 90 ]
```
