# Table of Contents

- [1. Event Loop and Call Stack in JavaScript](#1-event-loop-and-call-stack-in-javascript)
  - [1.1 Explanation of Execution Order](#11-explanation-of-execution-order)
- [2. Let and Const Scope](#2-let-and-const-scope)
  - [2.1 Explanation: Block Scoping with `const`](#21-explanation-block-scoping-with-const)
  - [2.2 var vs let vs const](#22-var-vs-let-vs-const)
- [3. AJAX](#3-ajax)
  - [3.1 Key Concept and Purpose](#31-key-concept-and-purpose)
  - [3.2 The Technology Stack (What AJAX Actually Is)](#32-the-technology-stack-what-ajax-actually-is)
  - [3.3 How It Works (Simplified)](#33-how-it-works-simplified)

---

# 1. Event Loop and Call Stack in JavaScript

Based on the provided JavaScript code snippet, the output would be:

```
hello for main one
hello from main two
hello from setTimeOut one
hello from setTimeOut two
```

## 1.1 Explanation of Execution Order

The output order is determined by how JavaScript handles **synchronous** and **asynchronous** operations, particularly the event loop mechanism.

### 1\. Synchronous Code Executes First

The main thread executes the synchronous code statements one after the other immediately:

* The first `console.log('hello for main one')` is executed immediately.
  * **Output:** `hello for main one`
* The second `console.log('hello from main two')` is executed immediately.
  * **Output:** `hello from main two`

### 2\. Asynchronous Operations are Deferred

The two `setTimeout` calls are **asynchronous** operations, even though they are called with a delay of `0` milliseconds.

* When `setTimeout(() => console.log('hello from setTimeOut one'), 0)` is encountered, its callback function is *not* run immediately. Instead, it's passed to the **Web APIs** (or Node.js Timer module).
* Even with a `0`ms delay, the callback is placed onto the **Callback Queue** (or Task Queue) once the timer expires (which is almost instantly for $0$ms).
* The same process happens for `setTimeout(() => console.log('hello from setTimeOut two'), 0)`.
  * The callback for `setTimeOut one` will be enqueued first, followed by the callback for `setTimeOut two`.

### 3\. The Event Loop

The **Event Loop** constantly checks if the **Call Stack** (where synchronous code executes) is empty.

* After all the synchronous `console.log` statements finish, the Call Stack is empty.
* The Event Loop then moves the queued tasks from the Callback Queue to the Call Stack, one by one, in the order they were enqueued (FIFO - First-In, First-Out).
* The callback for `setTimeOut one` is moved to the Call Stack and executes.
  * **Output:** `hello from setTimeOut one`
* The callback for `setTimeOut two` is then moved to the Call Stack and executes.
  * **Output:** `hello from setTimeOut two`

**In summary:** All synchronous code runs to completion before any asynchronous callbacks, even those with a $0$ms delay, are processed by the Event Loop. The asynchronous callbacks then run in the order they were scheduled.

---

# 2. Let and Const Scope

If the code were changed to use `const x = 5;`, the output would still be a **ReferenceError**.

The code would look like this:

```javascript
{
    const x = 5;
}
console.log(x)
```

## 2.1 Explanation: Block Scoping with `const`

The behavior is identical to using `let` because the `const` keyword also enforces **block scope**.

1. **Block Scope:** The variable `x` is declared using `const` inside the curly braces (`{ ... }`). Variables declared with `const` (like `let`) are confined to the block of code in which they are defined.

   ```javascript
   {
       const x = 5; // x exists only within this block
   }
   ```
2. **Access Attempt:** The `console.log(x)` statement is located **outside** this block.
3. **Result:** When the JavaScript engine tries to execute `console.log(x)`, it cannot find the variable `x` in the surrounding scope. Consequently, it throws a **ReferenceError: x is not defined**.

The main difference between `let` and `const` is that a `const` variable **cannot be reassigned** after its initial declaration, but in terms of **scoping**, they both make variables block-scoped.

## 2.2 var vs let vs const

Below is a quick comparison of `var`, `let`, and `const`, focusing on scope, hoisting, reassignment, and common pitfalls.

### Scope

- **`var`**: Function-scoped (or global if declared outside any function). Ignores block scope.
- **`let`**: Block-scoped. Available only within the nearest `{ ... }` block.
- **`const`**: Block-scoped. Same scope as `let`.

```javascript
// var ignores block scope
{
  var a = 1;
}
console.log(a); // 1 (accessible outside the block)

// let/const are block-scoped
{
  let b = 2;
  const c = 3;
}
console.log(typeof b); // "undefined"
console.log(typeof c); // "undefined"
```

### Hoisting and Temporal Dead Zone (TDZ)

- **`var`** is hoisted and initialized to `undefined`.
- **`let`/`const`** are hoisted but not initialized; accessing them before the declaration causes a ReferenceError (TDZ).

```javascript
console.log(x); // undefined (var is hoisted with default initialization)
var x = 10;

// TDZ for let/const
try {
  console.log(y); // ReferenceError
} catch (e) { console.log('TDZ for let:', e.name); }
let y = 20;

try {
  console.log(z); // ReferenceError
} catch (e) { console.log('TDZ for const:', e.name); }
const z = 30;
```

### Reassignment and Mutation

- **`var`**: Can be reassigned.
- **`let`**: Can be reassigned.
- **`const`**: Cannot be reassigned, but objects/arrays it refers to can be mutated.

```javascript
let count = 1;
count = 2; // OK

const PI = 3.14;
// PI = 3.14159; // TypeError: Assignment to constant variable.

const obj = { n: 1 };
obj.n = 2; // OK (mutating the object, not reassigning the binding)
// obj = { n: 3 }; // TypeError (reassignment not allowed)
```

### Block vs Function Scope Example

```javascript
function demo(flag) {
  if (flag) {
    var v = 'var-in-if';
    let l = 'let-in-if';
    const c = 'const-in-if';
  }
  console.log(v); // 'var-in-if' (function-scoped)
  // console.log(l); // ReferenceError (block-scoped)
  // console.log(c); // ReferenceError (block-scoped)
}
demo(true);
```

### Redeclaration

- **`var`**: Allows redeclaration in the same scope (can cause bugs).
- **`let`/`const`**: Disallow redeclaration in the same scope.

```javascript
var a1 = 1;
var a1 = 2; // OK (but risky)

let b1 = 1;
// let b1 = 2; // SyntaxError

const c1 = 1;
// const c1 = 2; // SyntaxError
```

The true statements regarding the JavaScript language are:

* **All the variables declared using the "var" keyword are automatically added as properties of the global object.** (In non-strict mode global scope)
* **The variables declared using the "let" keyword are never added as properties of the global object.**
* **The variables declared using the "var" keyword can be redeclared in the same scope without causing any error.**

## Explanation

| **Statement**                                                                                                       | **True/False** | **Reasoning**                                                                                                                                                                                                                                                                                            |
| ------------------------------------------------------------------------------------------------------------------------- | -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| All the variables declared using the**$\text{var}$**keyword are automatically added as properties of the global object. | **True**       | In a browser environment, the global object is**$\text{window}$**. When**$\text{var x = 10;}$**is declared outside any function, it creates a property on**$\text{window}$**(**$\text{window.x}$**is**$\text{10}$**).*Note: This applies to non-strict mode global scope.* |
| The variables declared using the**$\text{let}$**keyword are never added as properties of the global object.             | **True**       | **$\text{let}$**(and**$\text{const}$**) declarations are**scoped to the script or module**and are not attached to the global object. They are placed in a separate area of memory and are not accessible via**$\text{window.variableName}$**.                                          |
| The variables declared using the**$\text{var}$**keyword can be redeclared in the same scope without causing any error.  | **True**       | Redeclaring a**$\text{var}$**variable is allowed and simply ignores the second declaration, which is one of the main reasons**$\text{let}$**and**$\text{const}$**were introduced (to prevent accidental redeclarations).                                                                     |
| Example:**$\text{var a = 1; var a = 2;}$**is valid.                                                                     |                      |                                                                                                                                                                                                                                                                                                                |
| The variables declared using the**$\text{const}$**keyword need not be initialized at the time of declaration.           | **False**      | The**$\text{const}$**keyword requires an **initializer** . This is because**$\text{const}$**variables cannot be reassigned later, so they must be assigned their final value when they are declared.                                                                                           |
| Example:**$\text{const x;}$**throws a**$\text{SyntaxError}$**.                                            |                      |                                                                                                                                                                                                                                                                                                                |

---

# 3. AJAX

AJAX stands for **Asynchronous JavaScript and XML**. It is a set of web development techniques used on the client-side (in the browser) to create **asynchronous** web applications.

## 3.1 Key Concept and Purpose

The main goal of AJAX is to allow a webpage to update portions of its content **without reloading the entire page**.

Traditionally, when a user clicked a button or submitted a form, the browser would request a completely new HTML page from the server, causing a full screen refresh. AJAX eliminates this, leading to faster, more responsive user experiences often described as "rich" or "single-page applications."

### The "Asynchronous" Part

The most crucial aspect is **Asynchronous** behavior:

* When a request is sent to the server using AJAX, the browser **doesn't wait** for the server's response.
* The user can continue interacting with the page while the data transfer happens in the background.
* When the server responds, a piece of JavaScript code (a **callback function**) is executed to process the data and update the relevant part of the page.

## 3.2 The Technology Stack (What AJAX Actually Is)

Despite its name, modern AJAX rarely uses XML. It is an umbrella term for a combination of technologies working together:

| Technology                                | Role in AJAX                                                                                                                                                          |
| :---------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **HTML/CSS**                        | Presentation of the data and styling of the web page.                                                                                                                 |
| **DOM** (Document Object Model)     | Used by JavaScript to dynamically manipulate (add, remove, or change) content and styles on the page after data is received.                                          |
| **JavaScript**                      | The programming language that initiates the request, handles the server response, and updates the DOM.                                                                |
| **`XMLHttpRequest` (XHR) Object** | The primary API/object used by JavaScript to make the actual HTTP request to the server. (Modern APIs like `fetch` are now more common but serve the same purpose). |
| **Data Format**                     | Data is typically sent and received in**JSON** (JavaScript Object Notation), although plain text or, rarely, XML can be used.                                   |

---

## 3.3 How It Works (Simplified)

1. **Event Trigger:** The user performs an action (e.g., typing in a search bar, clicking a "Like" button).
2. **JavaScript Request:** JavaScript creates an `XMLHttpRequest` or uses the modern `fetch()` API to send an asynchronous HTTP request (e.g., a GET or POST) to the server.
3. **Server Processing:** The server receives the request, processes the data (e.g., fetches results from a database), and sends back a small amount of data, usually in **JSON** format.
4. **JavaScript Response Handler:** The browser receives the response. JavaScript's callback function processes the JSON data.
5. **DOM Update:** JavaScript uses the data to update only the specific section of the HTML page that needs changing (e.g., inserting new search results or changing the "Like" count).

**Example:** Loading new emails in an inbox without refreshing the entire page header and side navigation.

---
