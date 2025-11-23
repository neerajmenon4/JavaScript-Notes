
# 1. Computed Properties in VueJS

**It is a function which is triggered when the data it refers to changes.**

This is the core concept of **caching and dependency tracking** that makes computed properties powerful.

## What are Computed Properties in Vue.js?

**Computed properties** are functions used within a Vue instance to declaratively define properties that depend on other reactive data. They are ideal for complex logic that needs to be derived from existing data properties.

### Key Characteristics

1. **Dependency Tracking and Caching (The most important feature):**
   * A computed property is only re-evaluated (re-calculated) when one of its **reactive dependencies** changes.
   * If the dependencies haven't changed, the previously calculated result is returned immediately from the cache, making them very efficient.
2. **Usage:** They are treated and accessed like regular data properties, not like functions (i.e., you use `app.fullName`, not `app.fullName()`).
3. **Contrast with Methods:**
   * **Computed Properties** are cached based on dependencies.
   * **Methods** are executed every time the component re-renders, regardless of whether the dependencies have changed.

### Why the Other Options are Incorrect

* **It is calculated each time it is used:** This is  **false** . If its dependencies haven't changed, it returns the cached value. This statement describes a regular  **method** , not a computed property.
* **It is generally used when some property is used at multiple places in an application:** While true that they can be used in multiple places, this is a benefit of using *any* data property or derived value, not the unique, defining characteristic of a computed property. The defining characteristic is its dependency-based  **caching** .

## Example of Computed Properties

Here's an example of a common scenario where a computed property is used to create a `fullName` from `firstName` and `lastName`.

### Vue.js Code

**JavaScript**

```
const app = new Vue({
  el: '#app',
  data: {
    firstName: 'Elon',
    lastName: 'Musk'
  },
  computed: {
    // This is the computed property
    fullName: function () {
      console.log('Calculating fullName...');
      // Dependencies: this.firstName and this.lastName
      return this.firstName + ' ' + this.lastName;
    },
  
    // Example 2: Calculating something based on state
    isElon: function() {
        return this.firstName === 'Elon';
    }
  }
});

// To demonstrate caching:
// If you access app.fullName multiple times without changing 
// firstName or lastName, 'Calculating fullName...' is only printed once.
console.log(app.fullName); // Prints: Calculating fullName... Elon Musk
console.log(app.fullName); // Prints: Elon Musk (cached value is returned)

// Change a dependency
app.firstName = 'Jeff';

// The computed property is now invalidated and re-calculated on access.
console.log(app.fullName); // Prints: Calculating fullName... Jeff Musk 
```

### HTML Template Usage

You access the computed property in the template like a normal data property:

**HTML**

```
<div id="app">
  <p>Full Name: {{ fullName }}</p>
  <p v-if="isElon">He is the owner!</p>
</div>
```

---

# 2. Watchers in VueJS

Watchers in Vue.js are a more generic way to react to data changes. They allow you to perform arbitrary, potentially asynchronous operations in response to a specific, piece of **reactive data** changing.

## Key Characteristics of Watchers

Watchers are defined within the `watch` option of a Vue component. They are most useful when you need to perform side effects (like API calls, logging, or complex state updates) based on a change in a reactive property.

1.  **Directly Observe a Property:** A watcher directly observes one specific property on the component's data (or computed property).
2.  **Side Effects:** They are designed for performing side effects and asynchronous operations.
3.  **Explicit Definition:** Unlike computed properties (which are implicitly run when dependencies change), you must explicitly define which property to "watch" and provide a callback function to execute.
4.  **Arguments:** The callback function receives two arguments: the **new value** and the **old value** of the watched property.

## When to Use Watchers

| Scenario | Recommendation | Rationale |
| :--- | :--- | :--- |
| **Deriving a new value** that will be used in the template. | Use a **Computed Property**. | Computed properties are cached and only recalculate when dependencies change, making them efficient for simple derived values. |
| **Performing asynchronous or expensive operations** in response to a data change. | Use a **Watcher**. | Watchers allow you to execute side effects (like API calls, debouncing, or complex DOM manipulation) specifically when a value changes. |

## Example of a Watcher

Imagine you have a search input, and you want to fetch new results from a server every time the user types, but only after they've paused typing (to save resources).

```javascript
const app = new Vue({
  el: '#app',
  data: {
    searchText: '',
    searchResults: null,
  },
  watch: {
    // 1. The key is the name of the data property to watch.
    searchText: function (newQuery, oldQuery) {
      // 2. We can perform an asynchronous operation here.
      if (newQuery.length > 0) {
        this.debouncedFetchResults(newQuery);
      } else {
        this.searchResults = null; // Clear results if query is empty
      }
    }
  },
  methods: {
    // This method would be a debounced function (e.g., using Lodash or a timer)
    // to delay the API call, preventing too many requests while typing.
    debouncedFetchResults(query) {
      console.log(`Fetching results for: ${query}...`);
      // Simulating an API call delay
      setTimeout(() => {
        this.searchResults = `Results for "${query}" from server.`;
      }, 500);
    }
  }
});
```

In this example, the watcher on `searchText` allows you to execute the `debouncedFetchResults` method, which is an ideal scenario for a watcher because it involves a timed, side-effect-driven action (fetching data).

### Additional Options

Watchers can also accept an object with configuration options:

  * **`immediate: true`**: The watcher callback is executed immediately upon component creation with the initial value of the property.
  * **`deep: true`**: If you are watching an object or array, this forces the watcher to recursively traverse all nested properties, triggering the callback even if only a property deep inside the object changes (this can be performance-intensive).

---

# 3. Component Registration

This Vue application is attempting to use a **component** named `<comp1>` but is missing a crucial step: **component registration**. Due to this missing step, the browser won't be able to recognize or render the component.

The application will render the content of the `div` but with the unknown element tags intact.

## What Will Be Rendered by the Browser?

The browser will render the following plain text, as it cannot interpret `<comp1>` as a valid HTML or registered Vue element:

**`<comp1></comp1>`**

(This will be visible in the DOM, but typically hidden from view in the rendered page because the browser doesn't know how to display an unknown element, unless its styles are defined.)

The part that the user would visibly see (the content within `<comp1>`) will **not** be rendered.

-----

## Detailed Explanation

### 1\. The Vue Component Definition (`app.js`)

The `comp1` object successfully defines a Vue component:

```javascript
const comp1 = {
  template: '<h4> This is {{name}}</h4>',
  data: {
    name: 'component 1',
  },
};
```

  * It has a **template** that should render an `<h4>` tag with the message "This is component 1".
  * It has a local **data** property `name`.

### 2\. The Vue Instance (`app.js`)

The main Vue instance is created:

```javascript
const app = new Vue({
  el: '#app',
});
```

  * It correctly mounts to the element with `id="app"`.

### 3\. The Template Markup (`index.html`)

The HTML attempts to use the component:

```html
<div id="app">
    <comp1></comp1>
</div>
```

### 4\. The Critical Error: Missing Registration

For the Vue instance (`app`) to know what to do with the custom tag `<comp1>`, the component **must be registered** with Vue, either **globally** or **locally** to the instance.

Since the registration step is missing, when Vue compiles the template for `#app`, it encounters an unknown tag (`<comp1>`). Vue treats this as an **unrecognized HTML tag** and ignores it, leaving the literal tags in the rendered output (the DOM).

**Corrective Action (What should have been done):**

To make the application work, the component should have been registered locally when creating the instance:

```javascript
// app.js (Corrected)
const comp1 = { /* ... definition as above ... */ };

const app = new Vue({
  el: '#app',
  components: { // <--- MISSING REGISTRATION
    comp1: comp1
  }
});

// If the registration was correct, the browser would render:
// <h4> This is component 1</h4>
```

---

# 4. Key Lifecycle Hooks

Yes, **$\text{beforeCreate()}$ is a reserved method** in Vue.js.

It is one of the **Vue Instance Lifecycle Hooks**.

These hooks are methods that you can define in the Vue options object (like the one you defined in $\text{app.js}$) to run code at specific stages of a Vue component's lifecycle, from its creation to its destruction.

### Key Lifecycle Hooks

The main stages and their corresponding reserved methods are:

| Hook Name | When It Runs | What It Can Access |
| :--- | :--- | :--- |
| $\mathbf{\text{beforeCreate()}}$ | Immediately after the instance is initialized, **before** data observation and event setup. | $\text{this}$ has no access to $\text{data}$ or $\text{methods}$. |
| $\mathbf{\text{created()}}$ | After $\text{data}$ observation, $\text{methods}$, and event initialization are complete. | $\text{this}$ **has full access** to $\text{data}$ and $\text{methods}$. |
| $\mathbf{\text{beforeMount()}}$ | Before the template is rendered into the DOM. | |
| $\mathbf{\text{mounted()}}$ | After the template has been rendered and inserted into the DOM. | |
| $\mathbf{\text{beforeUnmount()}}$ | Before the component is torn down and destroyed. | |
| $\mathbf{\text{unmounted()}}$ | After the component has been destroyed. | |


