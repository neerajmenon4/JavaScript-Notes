# 1. Fetch

`fetch` is a built‑in JavaScript API for making HTTP requests (e.g., GET, POST) from the browser (and in many runtimes like Node).

## Basic idea

- It lets you request resources from a URL (APIs, JSON, text, files).
- It returns a **Promise** that resolves to a `Response` object.
- You then read the body (often as JSON).

## Simple example (GET)

```js
fetch('https://api.example.com/data')
  .then(response => {
    if (!response.ok) {
      throw new Error('Network response was not ok ' + response.status);
    }
    return response.json(); // parse JSON body
  })
  .then(data => {
    console.log(data); // use the data
  })
  .catch(error => {
    console.error('Fetch error:', error);
  });
```

## With `async/await`

```js
async function loadData() {
  try {
    const response = await fetch('https://api.example.com/data');
    if (!response.ok) throw new Error(response.status);
    const data = await response.json();
    console.log(data);
  } catch (err) {
    console.error('Fetch error:', err);
  }
}
```

## POST request example

```js
fetch('https://api.example.com/users', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ name: 'Alice', age: 25 })
});
```

## Key points

- **Returns a Promise** → asynchronous, non-blocking.
- **`response.ok` and `response.status`** tell you if the HTTP status is 2xx.
- **Body reading is another async step** (`response.json()`, `response.text()`, etc.).
- Replaces older APIs like `XMLHttpRequest` with a cleaner, Promise-based interface.

---

# 2. Vue Lifecycle Hooks

Every Vue component goes through a **lifecycle**:
creation → mounting to the DOM → updating → unmounting (destroy).

Lifecycle **hooks** are functions you define in the component so Vue calls them at specific points in this process.

> In Vue 3 there are two styles:
>
> - **Options API** hooks: `created()`, `mounted()`, etc.
> - **Composition API** hooks: `onMounted()`, `onUnmounted()`, etc.

## Main phases

### 1. Creation phase (before DOM)

Happens **before the component is in the DOM**.

- **`beforeCreate` (Vue 2 / Options API)**

  - Data & events are **not yet** set up.
  - Rarely used.
- **`created`**

  - Reactive data, computed, watchers are ready.
  - Template is **not in the DOM yet**.
  - Good for:
    - **Initial data fetching**
    - Setting timers, subscriptions (to clean up later)

```js
export default {
  data() {
    return { items: [] };
  },
  created() {
    // API call, no DOM access yet
    fetch('/api/items')
      .then(res => res.json())
      .then(data => { this.items = data; });
  }
};
```

### 2. Mounting phase (attach to DOM)

Component’s template is rendered and inserted into the page.

- **`beforeMount`**

  - Runs right before the initial render to DOM.
  - Rarely used.
- **`mounted`**

  - Component is in the **real DOM**.
  - `this.$el` is available.
  - Good for:
    - Accessing/manipulating DOM elements
    - Using DOM‑dependent libraries (e.g., charts)

```js
export default {
  mounted() {
    console.log('Root element:', this.$el);
    // e.g. initialize a chart on a canvas
  }
};
```

### 3. Update phase (reactive changes)

Triggered when reactive data changes and the DOM re-renders.

- **`beforeUpdate`**

  - Called **after data change**, **before DOM update**.
  - Old DOM is still there.
- **`updated`**

  - Called **after DOM has been patched**.
  - Good for:
    - Reacting to layout changes
    - Measuring DOM sizes after updates
  - Avoid heavy changes that cause infinite re-renders.

```js
export default {
  data() {
    return { count: 0 };
  },
  updated() {
    console.log('DOM updated, new count:', this.count);
  }
};
```

### 4. Unmounting / Destruction phase

Component is being removed from the DOM.

- **`beforeUnmount` / `beforeDestroy` (Vue 2)**

  - Runs right before teardown.
- **`unmounted` / `destroyed` (Vue 2)**

  - Component is fully unbound, events removed.

Use these to **clean up**:

- Event listeners
- Timers (`setInterval`, `setTimeout`)
- Subscriptions (WebSocket, etc.)

```js
export default {
  mounted() {
    this.intervalId = setInterval(() => {
      console.log('tick');
    }, 1000);
  },
  unmounted() { // or destroyed in Vue 2
    clearInterval(this.intervalId);
  }
};
```

## Composition API equivalents (Vue 3)

Inside `setup()`:

```js
import { onMounted, onUnmounted, onUpdated } from 'vue';

export default {
  setup() {
    onMounted(() => {
      console.log('mounted');
    });

    onUpdated(() => {
      console.log('updated');
    });

    onUnmounted(() => {
      console.log('clean up');
    });
  }
};
```

## Typical real‑world usage

- **`created` / `setup`**
  - Fetch initial data.
- **`mounted` / `onMounted`**
  - Work with the DOM, 3rd‑party libraries.
- **`updated` / `onUpdated`**
  - React after DOM changes (measure, re-position).
- **`unmounted` / `onUnmounted`**
  - Clear intervals, listeners, subscriptions.

---

# 3. JavaScript Promise

A **Promise** in JavaScript is an object that represents the *eventual result* (or failure) of an asynchronous operation.

Think of it as a placeholder for a value that you don’t have yet (e.g., result of an API call), but will have in the future.

## 1. States of a Promise

A Promise has 3 possible states:

- **pending** – operation is still running, result not ready.
- **fulfilled (resolved)** – operation succeeded, you have a value.
- **rejected** – operation failed, you have an error.

Once it becomes fulfilled or rejected, it is **settled** and won’t change again.

## 2. Creating a Promise

```js
const myPromise = new Promise((resolve, reject) => {
  // async operation
  setTimeout(() => {
    const success = true;
    if (success) {
      resolve('Done!');     // success value
    } else {
      reject('Error!');     // error reason
    }
  }, 1000);
});
```

- Call `resolve(value)` when the async work is successful.
- Call `reject(error)` when it fails.

## 3. Using a Promise

### With `.then()` / `.catch()`

```js
myPromise
  .then(result => {
    console.log('Success:', result);
  })
  .catch(error => {
    console.error('Failed:', error);
  });
```

- **`.then()`** runs if the Promise is fulfilled.
- **`.catch()`** runs if it’s rejected.

### With `async/await`

```js
async function run() {
  try {
    const result = await myPromise; // wait for it
    console.log('Success:', result);
  } catch (error) {
    console.error('Failed:', error);
  }
}
```

`await` pauses inside the `async` function until the Promise settles.

## 4. Why Promises are useful

- Handle **asynchronous** work (API calls, timers, file reads, etc.).
- Avoid deeply nested callbacks (“callback hell”).
- Chain operations:

```js
fetch('/api/user')
  .then(res => res.json())
  .then(user => fetch(`/api/orders?user=${user.id}`))
  .then(res => res.json())
  .then(orders => console.log(orders))
  .catch(err => console.error(err));
```

A Promise **rejects** when the asynchronous operation **fails** or you explicitly mark it as failed.

## 1. Explicit rejection

Inside the Promise executor:

```js
const p = new Promise((resolve, reject) => {
  if (somethingWentWrong) {
    reject(new Error('Something failed'));  // <-- reject here
  } else {
    resolve('OK');
  }
});
```

Any time you call `reject(...)`, the Promise goes from `pending` → `rejected`.

## 2. Throwing an error inside the Promise

If you `throw` inside the executor, it is treated as a rejection:

```js
const p = new Promise((resolve, reject) => {
  throw new Error('Boom');  // same as reject(new Error('Boom'))
});
```

## 3. Errors in `.then()` callbacks

If a `.then()` callback throws or returns a rejected Promise, the next Promise in the chain is rejected:

```js
fetch('/api')
  .then(res => {
    if (!res.ok) {
      throw new Error('HTTP error'); // causes rejection
    }
    return res.json();
  })
  .then(data => {
    // ...
  })
  .catch(err => {
    // handles any rejection above
  });
```

So, **a Promise rejects when**:

- **`reject(error)` is called**, or
- **an error is thrown** inside the executor or a `.then()` / `async` function that returns that Promise.

> **The callback function passed as argument in the catch is used to handle the rejection.**

### Quick explanation

- `promise.catch(onRejected)`
  - `onRejected` is called **only if** the Promise is **rejected** or an error is thrown earlier in the chain.
- Resolution (success) is handled by `.then(onFulfilled)` or `await`, **not** by `.catch()`.
- `.catch()` takes **one** callback, not two.

So the right answer: **The callback function passed as argument in the catch is used to handle the rejection.**

---
