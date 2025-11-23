# 1. Programming Paradigms

## 1.1 Overview

The following statement(s) is/are true:

1. **In Imperative programming, all steps involved in solving the problem needs to be implemented.**
2. **In Declarative programming, only what to do needs to be declared.**

## 1.2 Explanation of Programming Paradigms

These two statements capture the fundamental difference between **Imperative** and **Declarative** programming paradigms:

### 1.2.1 Imperative Programming (How to do it)

* **Focus:** **How** to achieve the result.
* **Method:** The programmer explicitly writes a sequence of steps, commands, or statements that **change the program's state** (e.g., modifying variables).
* **Example:** A `for` loop that iterates through an array, increments an index, and manually pushes a transformed element to a new array. The code controls the flow *step-by-step*.

### 1.2.2 Declarative Programming (What to do)

* **Focus:** **What** the result should be.
* **Method:** The programmer describes the desired outcome or logic without explicitly detailing the control flow or state changes. The system's underlying engine (e.g., a database query engine, or array methods like `map`) handles the "how."
* **Example:** Using JavaScript's `Array.prototype.map()` to transform an array. You declare the transformation logic (`x => x * 2`), and the `map` function handles the iteration, indexing, and array creation internally.

---

# 2. Vue Directives

## 2.1 Overview

Vue directives are special attributes prefixed with **`v-`** that apply reactive behavior to the rendered HTML.

## 2.2 Core Directives (Data & Rendering)

| Directive             | Shorthand | Purpose                                                                                                                                                                             | Example                          | Explanation                                                                     |
| :-------------------- | :-------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------- | :------------------------------------------------------------------------------ |
| **`v-bind`**  | `:`     | **One-way binding** of an HTML attribute to a piece of Vue data. This is used for standard attributes like `src`, `href`, `class`, and `style`.                       | `<img :src="imageUrl">`        | Sets the `src` attribute dynamically based on the `imageUrl` data property. |
| **`v-model`** | N/A       | **Two-way binding** for form inputs (input, textarea, select). It links input value to data, so changing the input updates the data, and changing the data updates the input. | `<input v-model="username">`   | Data property `username` stays synchronized with the text box's value.        |
| **`v-text`**  | N/A       | Updates the element's **textContent** with a data property. It works similarly to `{{ }}` interpolation but overwrites any existing content inside the tag.                | `<p v-text="message"></p>`     | Sets the paragraph content to the value of `message`.                         |
| **`v-html`**  | N/A       | Updates the element's**innerHTML** with a data property. **⚠️ Use with caution** as it can open up XSS vulnerabilities if the content is not trusted.                 | `<div v-html="rawHtml"></div>` | Renders HTML content stored in the `rawHtml` data property.                   |

## 2.3 Conditional Rendering Directives

These directives control whether an element is displayed based on a boolean value.

| Directive                           | Purpose                                                                                                                                                                     | Example                                   | Explanation                                                                            |
| :---------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------- | :------------------------------------------------------------------------------------- |
| **`v-if`**                  | Renders the element**conditionally**. The element is completely **removed** from the DOM when the condition is false.                                           | `<p v-if="isLoggedIn">Welcome!</p>`     | If `isLoggedIn` is `false`, Vue does not render the `<p>` element at all.        |
| **`v-else`**                | Renders the element if the previous `v-if` (or `v-else-if`) evaluates to **false**. Must immediately follow a `v-if` or `v-else-if`.                          | `<p v-else>Please log in.</p>`          | Renders if the element bound to `v-if` fails the condition.                          |
| **`v-else-if`**             | Provides an "else if" block for conditional rendering.                                                                                                                      | `<p v-else-if="isAdmin">Admin View</p>` | Renders only if the first `v-if` is `false` and `isAdmin` is `true`.           |
| **`v-show`**                | Renders the element conditionally, but the element is **always kept in the DOM**. Its visibility is toggled using the CSS `display` property (`display: none;`). | `<p v-show="isLoading">Loading...</p>`  | The element is present in the HTML but hidden via CSS when `isLoading` is `false`. |
| **✨ `v-if` vs `v-show`** | Use**`v-if`** when toggling element presence infrequently (higher initial render cost). Use **`v-show`** when toggling frequently (lower switching cost).         |                                           |                                                                                        |

## 2.4 List Rendering Directive

| Directive                      | Purpose                                                                        | Example                                                                 | Explanation                                                    |
| :----------------------------- | :----------------------------------------------------------------------------- | :---------------------------------------------------------------------- | :------------------------------------------------------------- |
| **`v-for`**            | Renders a list of elements based on an iterable data source (array or object). | `<li v-for="item in items">{{ item }}</li>`                           | Renders a `<li>` for every element in the `items` array.   |
| **`v-for` with Index** | Provides the current index in the loop.                                        | `<li v-for="(item, index) in items">{{ index + 1 }}. {{ item }}</li>` | Also provides the current index in the loop.                   |
| **`v-for` with Key**   | **Crucial for performance** and stability when lists change.             | `<li v-for="user in users" :key="user.id"></li>`                      | Always use a unique, stable property (like an ID) for the key. |

## 2.5 Event Handling Directive

| Directive                 | Shorthand | Purpose                                                                                                                                               | Example                                          | Explanation                                                                                                   |
| :------------------------ | :-------- | :---------------------------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------- | :------------------------------------------------------------------------------------------------------------ |
| **`v-on`**        | `@`     | Attaches an**event listener** (e.g., `click`, `submit`, `keyup`) that executes a method or inline expression when the event is triggered. | `<button @click="incrementCount">Add</button>` | Executes the `incrementCount` method in the Vue instance when the button is clicked.                        |
| **Event Modifiers** | N/A       | Special suffixes to simplify common event handling tasks (e.g.,`.stop`, `.prevent`, `.enter`).                                                  | `<a @click.prevent="doSomething">Link</a>`     | Executes `doSomething` and automatically calls `event.preventDefault()` (stops the link from navigating). |

## 2.6 Other Utility Directives

| Directive            | Purpose                                                                                                                                                                                              | Example                                      | Explanation                                                              |
| :------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------- | :----------------------------------------------------------------------- |
| **`v-once`** | Renders the element and component once. On subsequent re-renders, the element and all its children will be treated as static content and**skipped**, improving performance for static content. | `<div v-once>{{ staticMessage }}</div>`    | If `staticMessage` changes later, the div content will *not* update. |
| **`v-pre`**  | Skips compilation for this element and its children. It displays the raw Vue code as is, often used for displaying code snippets.                                                                    | `<p v-pre>{{ this will be raw text }}</p>` | The browser literally displays `{{ this will be raw text }}`.          |
| **`v-cloak`** | Prevents the brief flash of uncompiled templates (e.g., `{{ }}`) before Vue is ready. Typically paired with a CSS rule that hides cloaked elements until Vue removes the attribute. | `<div v-cloak>{{ message }}</div>` | Use CSS: `[v-cloak]{ display:none }`. Vue removes `v-cloak` when the instance is mounted. |
| **`v-memo`**  | Memoizes a subtree and only re-renders it when the bound dependencies change (optimizes expensive subtrees).                                                                                       | `<div v-memo="[user.id, count]">{{ expensive }}</div>` | Re-renders only when `user.id` or `count` changes. Vue 3+ feature. |

## 2.7 Slot and Template Directives

| Directive            | Shorthand | Purpose                                                                                         | Example                                                           | Explanation |
| :------------------- | :-------- | :---------------------------------------------------------------------------------------------- | :---------------------------------------------------------------- | :---------- |
| **`v-slot`**         | `#`       | Declares a slot outlet on a child component or `<template>` with optional slot props.           | `<MyCard>\n  <template #title>Hi</template>\n  <template #default="{ item }">{{ item.name }}</template>\n</MyCard>` | `#name` targets a named slot; `#default` is the default slot. |
