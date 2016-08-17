Welcome to the es6-course wiki!

## let keyword

- Allow you use block scopping.
- Avoid hoisting mistakes.

```javascript
 let name = 'peter';
```

**ES5**
```javascript
var message = 'hi';
for(var i = 0; i < 3, i++){
    var message = 'bye';
}
console.log(message);
// bye
```

-----------------------

**ES6**
```javascript
let message = 'hi';
for(var i = 0; i < 3, i++){
    let message = 'bye';
}
console.log(message);
// hi
```

## Default Values for Function Parameters

Syntax

```javascript
function test([param1[ = defaultValue1 ]) {
   // statements
}
```

**ES6**

```javascript
function greet(greeting, name = 'Peter'){
 console.log(greeting + ': ' + name);
}

greet('Hello');
// hello, Peter

greet('Hello', 'Hugo');
// hello: Hugo
```

## const Declarations in es6

Read only variables.

Syntax

```javascript
const PATH = 'home/dariel'
```

**ES5**

```javascript
var PATH = 'home/dariel';
PATH = 'usr/local';

console.log(PATH);
// 'usr/local'
```

**ES6**

```javascript
const PATH = 'home/dariel';
PATH = 'usr/local';

// Uncaught TypeError: Assignment to constant variable.(…)
```