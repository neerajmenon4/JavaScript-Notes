# Table of Contents
- [1. For Loops in JavaScript](#1-for-loops-in-javascript)
  - [1.1 Traditional `for` Loop](#11-traditional-for-loop)
    - [1.1.1 Syntax](#111-syntax)
    - [1.1.2 Example](#112-example)
  - [1.2 `for...of` Loop (The Modern Iterator)](#12-forof-loop-the-modern-iterator)
    - [1.2.1 Syntax](#121-syntax)
    - [1.2.2 Example (Iterating over an Array's Values)](#122-example-iterating-over-an-arrays-values)
    - [1.2.3 Example (Iterating over a String)](#123-example-iterating-over-a-string)
  - [1.3 `for...in` Loop (Property Enumeration)](#13-forin-loop-property-enumeration)
    - [1.3.1 Syntax](#131-syntax)
    - [1.3.2 Example (Iterating over Object Keys)](#132-example-iterating-over-object-keys)
  - [1.4 Array `forEach()` Method](#14-array-foreach-method)
    - [1.4.1 Syntax](#141-syntax)
    - [1.4.2 Example](#142-example)
    - [1.4.3 Key Differences with `forEach()`](#143-key-differences-with-foreach)
  - [1.5 Other Iteration Methods](#15-other-iteration-methods)
- [2. Find() method and Spread Operator](#2-find-method-and-spread-operator)
  - [2.1 Explanation](#21-explanation)
    - [2.1.1 Determining Array `b`](#211-determining-array-b)
    - [2.1.2 Executing the `find()` Method](#212-executing-the-find-method)
- [3. Getters and Setters](#3-getters-and-setters)
  - [3.1 Setter Execution](#31-setter-execution)

---

# 1. For Loops in JavaScript

There are four primary valid ways to create a `for` loop in JavaScript, each designed for a specific use case:

1. **The traditional C-style `for` loop**
2. **The `for...of` loop** (for iterating over values)
3. **The `for...in` loop** (for iterating over property keys/indices)
4. **The `Array.prototype.forEach()` method**

## 1.1 Traditional `for` Loop

This is the most flexible loop, primarily used when you need precise control over the starting point, stopping point, and increment step. It's often used with arrays when you need the index or want to iterate backward.

### Syntax

**JavaScript**

```
for (initialization; condition; final-expression) {
  // code block to be executed
}
```

### Example

**JavaScript**

```
const numbers = [10, 20, 30];
for (let i = 0; i < numbers.length; i++) {
  console.log(`Index ${i}: ${numbers[i]}`);
}
// Output:
// Index 0: 10
// Index 1: 20
// Index 2: 30
```

## 1.2 `for...of` Loop (The Modern Iterator)

Introduced in ECMAScript 2015 (ES6), this loop iterates over the **values** of iterable objects. It is the cleanest way to loop through arrays, strings, Maps, Sets, and other iterable objects.

### Syntax

**JavaScript**

```
for (const element of iterable) {
  // code block to be executed
}
```

### Example (Iterating over an Array's Values)

**JavaScript**

```
const colors = ['red', 'green', 'blue'];
for (const color of colors) {
  console.log(color);
}
// Output:
// red
// green
// blue
```

### Example (Iterating over a String)

**JavaScript**

```
const word = "hello";
for (const char of word) {
  console.log(char);
}
// Output: h, e, l, l, o
```

## 1.3 `for...in` Loop (Property Enumeration)

This loop iterates over the **enumerable property names (keys or indices)** of an object. While it can be used on arrays, it is **not recommended** for arrays as it can include inherited properties and iterate in an unexpected order. It's best reserved for plain JavaScript objects.

### Syntax

**JavaScript**

```
for (const key in object) {
  // code block to be executed
}
```

### Example (Iterating over Object Keys)

**JavaScript**

```
const user = { name: 'Alice', age: 30, city: 'NY' };
for (const key in user) {
  console.log(`${key}: ${user[key]}`);
}
// Output:
// name: Alice
// age: 30
// city: NY
```

## 1.4 Array `forEach()` Method

This is a **higher-order function** that is part of the `Array.prototype`. It executes a provided callback function once for each array element.

### Syntax

**JavaScript**

```
array.forEach((element, index, array) => {
  // code block to be executed
});
```

### Example

**JavaScript**

```
const pets = ['dog', 'cat', 'fish'];
pets.forEach((pet, index) => {
  console.log(`Pet #${index + 1}: ${pet}`);
});
// Output:
// Pet #1: dog
// Pet #2: cat
// Pet #3: fish
```

### Key Differences with `forEach()`:

* It is  **not a true loop statement** ; it's a method on the array object.
* You **cannot use `break` or `continue`** to stop or skip iterations; you must use the `every()` or `some()` array methods for that purpose.
* It is generally **synchronous** and simpler than the traditional `for` loop for basic array iteration.

## 1.5 Other Iteration Methods

While the four methods above are the primary "for loops," JavaScript provides several other array iteration methods that often replace the need for an explicit loop:

* **`map()`** : Creates a **new array** by calling a provided function on every element.
* **`filter()`** : Creates a **new array** containing all elements that pass a test implemented by the provided function.
* **`reduce()`** : Executes a reducer function on each element of the array, resulting in a single output value (e.g., summing all numbers).

-----

# 2. Find() method and Spread Operator

The output of the code will be **3**.

## 2.1 Explanation

The result is determined by two main steps: the formation of array `b` using the spread operator, and the subsequent use of the `find()` method on array `b`.

### 2.1.1 Determining Array `b`

The array `a` is defined as:

```javascript
let a = [2, 3, 4];
```

The array `b` is constructed using a combination of literal values and the **spread operator** (`...a`):

```javascript
let b = [2, 2, ...a, 5];
```

The spread operator takes the elements from array `a` and inserts them into array `b`.

$$
b = [2, 2, \underbrace{2, 3, 4}_{\text{from } \dots a}, 5]
$$

Therefore, array **`b`** is:

$$
[2, 2, 2, 3, 4, 5]
$$

### 2.1.2 Executing the `find()` Method

The code then executes the `find()` method on array `b`:

```javascript
let c = b.find(x => x % 2);
```

* The `Array.prototype.find()` method iterates over the array and executes the provided callback function for each element.
* It returns the **first element** for which the callback function returns a **truthy** value.
* The callback function is `x => x % 2`. This calculates the remainder when the element (`x`) is divided by 2.

In JavaScript, when a non-boolean value is used in a boolean context (like a condition in `find`):

* `0` (zero) is **falsy**.
* Any non-zero number (like $1$, $2$, $3$, etc.) is **truthy**.

The `find()` method iterates through `b`:

| Element (`x`) | Calculation (`x % 2`) | Result | Is Truthy? | Action                      |
| :-------------- | :---------------------- | :----- | :--------- | :-------------------------- |
| **2**     | $2 \% 2 = 0$          | $0$  | Falsy      | **Continue**          |
| **2**     | $2 \% 2 = 0$          | $0$  | Falsy      | **Continue**          |
| **2**     | $2 \% 2 = 0$          | $0$  | Falsy      | **Continue**          |
| **3**     | $3 \% 2 = 1$          | $1$  | Truthy     | **Stop and return 3** |
| **4**     | (Not reached)           | -      | -          | -                           |
| **5**     | (Not reached)           | -      | -          | -                           |

The first element for which `x % 2` is a truthy value (i.e., not zero, meaning it's an **odd number**) is **3**.

This value is assigned to `c`, and thus `console.log(c)` outputs **3**.

The output will be a **ReferenceError**.

-----   

# 3. Object Destructuring and Renaming

The code uses **Object Destructuring** with **Renaming** on the second line, which causes the subsequent `console.log` to fail.

### 3.1 Object Definition

The variable `a` is defined as an object:

```javascript
let a = {
    'first_name': 'abhi',
    'age': 22,
    'place': 'delhi'
};
```

### 3.2 Destructuring and Renaming

The second line attempts to extract the value of the `first_name` property from object `a`:

```javascript
let { first_name : alt } = a;
```

This syntax performs two actions simultaneously:

1. It looks for a property named **`first_name`** in the object `a`.
2. It extracts the value (`'abhi'`).
3. It then creates a **new variable** named **`alt`** and assigns the extracted value (`'abhi'`) to it.

Crucially, after this line executes:

* A variable named **`alt`** exists and holds the value `'abhi'`.
* A variable named **`first_name`** is **not** created in the scope. The name `first_name` was used only as the source key for the destructuring operation.

### 3.3 Output Attempt

The final line tries to log the variable `first_name`:

```javascript
console.log(first_name);
```

Since the variable `first_name` was never declared or created in the scope (only `alt` was created), the JavaScript engine throws a **ReferenceError: first\_name is not defined**.

#### If the Code Had Logged `alt`

If the final line were `console.log(alt);`, the output would be:

```
abhi
```

-----


# 4. Operations (bind(), call(), apply())

Thanks for providing the actual output\! That confirms the interpretation that the function's arguments are passed **positionally** as declared in the function signature: `operation(x, y, n)`.

The output is indeed:
$$\mathbf{[17, 20, 29]}$$


## Detailed Calculation (Based on Output `[17, 20, 29]`)

The function is:
$$\text{operation}(x, y, n) \implies x^n + y + \text{this.a}$$

Since `this.a` is successfully bound to `obj` in all three calls, **`this.a = 10`** for every calculation.

### 4.1 `bind` Calculation (Result: 17)

```javascript
arr.push(p.bind(obj, 2)(3, 2))
```

  * **`p.bind(obj, 2)`:** Sets `this = obj` and permanently sets the first parameter, **$x = 2$**.
  * **`(3, 2)`:** The remaining arguments are passed: **$y = 3$** and **$n = 2$**.
  * **Calculation:** $2^2 + 3 + 10 = 4 + 3 + 10 = \mathbf{17}$

### 4.2 `apply` Calculation (Result: 20)

```javascript
arr.push(p.apply(obj, [2, 2, 3, 4, 5]))
```

  * **`p.apply(obj, [ ... ])`:** Sets `this = obj`. The arguments are passed as an array. The function takes only three parameters, so it uses the first three values: **$x = 2$**, **$y = 2$**, and **$n = 3$**.
  * **Calculation:** $2^3 + 2 + 10 = 8 + 2 + 10 = \mathbf{20}$

### 4.3 `call` Calculation (Result: 29)

```javascript
arr.push(p.call(obj, 2, 3, 4))
```

  * **`p.call(obj, ...)`:** Sets `this = obj`. The remaining arguments are passed individually: **$x = 2$**, **$y = 3$**, and **$n = 4$**.
  * **Calculation:** $2^4 + 3 + 10 = 16 + 3 + 10 = \mathbf{29}$

The final result logged to the console is the array containing these three results: `[17, 20, 29]`.

-----


Your guess of **Mourya** is correct.

The output of `console.log(obj.lName)` will be:

```
Mourya
```

-----

## 5. Getters and Setters

This code uses JavaScript's **getters** and **setters**, which are special methods defined within an object that allow you to treat property access like a normal variable while executing custom logic behind the scenes.

### 5.1 Object Definition

The object `obj` is defined with two data properties and three accessors:

| Property | Type | Action |
| :--- | :--- | :--- |
| `firstName` | Data | Holds `'Narendra'` |
| `lastName` | Data | Holds `'Mishra'` |
| `get fName()` | Getter | Returns `this.firstName` |
| **`get lName()`** | Getter | Returns **`this.lastName`** |
| **`set lName(name)`** | Setter | Sets **`this.lastName`** to the value passed in `name`. |

### 5.2 Setter Execution

```javascript
obj.lName = 'Mourya'
```

  * When you use the assignment operator (`=`) on the property `lName`, the **setter** method (`set lName(name)`) is automatically called.
  * The value `'Mourya'` is passed as the `name` argument to the setter.
  * Inside the setter, the data property is updated: `this.lastName = 'Mourya'`.
  * The object state changes: `obj.lastName` is now `'Mourya'`.

### 3\. Getter Execution

```javascript
obj.lName = console.log(obj.lName)
```

  * The expression inside `console.log()` is evaluated first: `obj.lName`.
  * Accessing `obj.lName` calls the **getter** method (`get lName()`).
  * The getter executes `return this.lastName`, which currently holds the value **`'Mourya'`**.
  * This value is passed to `console.log()`, resulting in the output `Mourya`.

#### Important Note on the Assignment

After the logging, the entire expression `console.log(obj.lName)` returns `undefined` (which is the return value of `console.log`). This `undefined` is then assigned back to `obj.lName`.

  * `obj.lName = (undefined)`
  * This calls the setter again: `set lName(name)` with `name = undefined`.
  * The property `obj.lastName` is updated to `undefined`.

However, this assignment happens *after* the value `'Mourya'` has already been logged.

-----


# 6. Sorting

The output of `console.log(a.sort())` will be:

```
[22, 5, 55, 75]
```

## Explanation: Default Sorting Behavior ⚠️

The JavaScript `Array.prototype.sort()` method, when called without a comparison function, sorts the elements **lexicographically** (as strings) by default, not numerically.

1.  **Conversion to Strings:** The numbers in the array `[75, 55, 22, 5]` are temporarily converted to strings for comparison:

      * `'75'`, `'55'`, `'22'`, `'5'`

2.  **Lexicographical Comparison:** The comparison is based on the Unicode values of the characters, comparing the characters from left to right:

      * It compares the first digit of each number:
          * `'2'` (from $22$) comes before `'5'` (from $5$ or $55$).
          * `'5'` (from $5$) comes before `'7'` (from $75$).
      * The array is sorted based on these initial characters:

| String | First Character | Sort Order |
| :--- | :--- | :--- |
| `'22'` | $\mathbf{2}$ | 1st |
| `'5'` | $\mathbf{5}$ | 2nd |
| `'55'` | $\mathbf{5}$ | 3rd |
| `'75'` | $\mathbf{7}$ | 4th |

```
* (Note: When comparing `'5'` and `'55'`, since the first characters are the same, it moves to the next character. `'5'` has no second character, so it comes before `'55'`.)
```

3.  **Final Array:** The final sorted array (with elements as numbers) is **`[22, 5, 55, 75]`**.

### Correct Numerical Sort

To correctly sort the array numerically, you must provide a **comparison function** to the `.sort()` method:

```javascript
let a = [75, 55, 22, 5];
a.sort((x, y) => x - y); // This would correctly output: [5, 22, 55, 75]
```

-----


This code snippet demonstrates a crucial concept in JavaScript: how objects are stored and manipulated using **references** (or pointers).

The output of `console.log(b[0].name)` will be:

```
Akshay
```

-----

## 7. Shallow Copying and Object References

The core of this behavior is that when you push an object into an array, you are storing a **reference** (a pointer to the object's location in memory), not a new copy of the object itself.

### 1\. Object Initialization

```javascript
a = {
    name: 'Abhi',
    age: 22
};
b = [];
```

  * `a` is created as an object in memory (let's say at **Memory Address X**).
  * `b` is initialized as an empty array.

### 2\. The Loop (Shallow Copying References)

```javascript
for (let i = 0; i < 3; i++){
    b.push(a)
}
```

  * The loop runs three times.
  * In each iteration, the array `b` stores the value of `a`. Since `a` is an object, `b.push(a)` stores the **reference to Memory Address X**.

After the loop, the array `b` contains three identical references to the *same* object in memory:
$$b = [\underbrace{\text{Ref to X}}_{\text{b[0]}}, \underbrace{\text{Ref to X}}_{\text{b[1]}}, \underbrace{\text{Ref to X}}_{\text{b[2]}}]$$

### 3\. Modification

```javascript
b[1].name = 'Akshay';
```

  * This line accesses the element at index 1 of array `b` (which is **Ref to X**).
  * It then modifies the `name` property of the object *at that shared memory location*.
  * The value of the object at **Memory Address X** changes from `{ name: 'Abhi', age: 22 }` to `{ name: 'Akshay', age: 22 }`.

### 4\. Output

```javascript
console.log(b[0].name);
```

  * This line accesses the element at index 0 of array `b` (which is **also Ref to X**).
  * It looks up the `name` property of the object at that location.
  * Since the object in memory was changed in Step 3, the `name` property is now **'Akshay'**.

**If the intent was to have three distinct copies of the object, the code would need to be changed to create a new object inside the loop (e.g., using `b.push({...a})`).**

-----

# 8. Filter(), Map(), Reduce()

**Filter**, **Map**, and **Reduce** are the three core, non-mutating array methods in JavaScript that enable **functional programming** paradigms. They transform and process arrays without changing the original array, returning a new array or a single value.


## 1\. `Array.prototype.filter()`: Selection

The `filter()` method creates a **new array** containing all elements from the original array that pass a specific test (implemented by the provided callback function).

  * **Goal:** To select a subset of elements.
  * **Callback Return Value:** Must return a **boolean** (`true` to keep the element, `false` to discard it).
  * **Output:** A new array containing only the elements that returned `true`.

### Example

```javascript
const numbers = [10, 15, 20, 25];

const evens = numbers.filter(num => num % 2 === 0);
// The function checks if the number is even.

console.log(evens); // Output: [10, 20]
```

## 2\. `Array.prototype.map()`: Transformation

The `map()` method creates a **new array** by calling a provided function on every element in the array. The result of the callback function replaces the original value in the new array.

  * **Goal:** To transform every element in the array.
  * **Callback Return Value:** The transformed value that will be inserted into the new array.
  * **Output:** A new array of the same length as the original, with all elements changed.

### Example

```javascript
const names = ['alice', 'bob', 'charlie'];

const capitalized = names.map(name => name.toUpperCase());
// The function transforms the string to uppercase.

console.log(capitalized); // Output: ['ALICE', 'BOB', 'CHARLIE']
```

## 3\. `Array.prototype.reduce()`: Accumulation

The `reduce()` method executes a **reducer function** on each element of the array, resulting in a single output value. This single value can be anything: a number, a string, an object, or even an array.

  * **Goal:** To condense the array into a single result (e.g., a sum, a total count, or a merged object).
  * **Callback Arguments:** Takes an **accumulator** (`a`) and the **current value** (`i`). The accumulator holds the running result of the operations.
  * **Initial Value:** An optional second argument sets the starting value for the accumulator.

### Example

```javascript
const scores = [5, 10, 15];

const sum = scores.reduce((total, score) => total + score, 0);
// 0 is the initial value for the accumulator (total).

console.log(sum); // Output: 30
// Process: (0 + 5) -> 5. (5 + 10) -> 15. (15 + 15) -> 30.
```

----- 

# 9. Prototypal Inheritance

[NO CONTENT FOUND]This code snippet demonstrates \*\*prototypal inheritance
The output of the code snippet will be:

```
Modern Application Development 2
```

This code demonstrates **prototypal inheritance** in JavaScript and how **object destructuring** works across the prototype chain.

## Explanation

### 1\. Prototypal Inheritance

  * The `course` object serves as the **prototype** (base object).
  * The `student` object is created with a special property: `__proto__: course`.
      * This line **establishes an inheritance link**. It tells JavaScript that if a property is requested on `student` but isn't found, the search should continue in the `course` object.

In effect, the `student` object **inherits** the `courseName` and `courseCode` properties from the `course` object.

### 2\. Destructuring and Lookup

```javascript
const { courseName } = student
console.log(courseName)
```

  * The line `const { courseName } = student` uses **object destructuring** to try and extract a property named `courseName` from the `student` object.
  * The JavaScript engine follows these steps to find the property:
    1.  **Check `student` directly:** It looks for a direct property called `courseName` on the `student` object. It's not there.
    2.  **Follow Prototype Chain:** It follows the `__proto__` link to the `course` object.
    3.  **Property Found:** It finds the property `courseName` with the value **'Modern Application Development 2'** on the `course` object.
  * This value is then assigned to the new local variable `courseName`, and when logged, it prints: **`Modern Application Development 2`**.

Destructuring successfully accessed the inherited property, treating it just like a property defined directly on the `student` object.

-----