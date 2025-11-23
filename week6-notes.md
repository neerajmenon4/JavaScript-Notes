
# 1. SFC (Single File Component)

**SFC** in Vue stands for **Single File Component**.

- It’s a component defined in **one file** that typically contains three sections:
  - `<template>` – HTML markup
  - `<script>` – JS/TS logic
  - `<style>` – CSS for that component

**File extension:**

- SFC files use the **`.vue`** extension, e.g. `MyComponent.vue`.

**Example `.vue` file:**

```vue
<template>
  <div class="counter">
    <p>Count: {{ count }}</p>
    <button @click="count++">Increment</button>
  </div>
  
</template>

<script>
export default {
  name: 'Counter',
  data() {
    return {
      count: 0
    }
  }
}
</script>

<style scoped>
.counter {
  padding: 1rem;
}

button {
  cursor: pointer;
}
</style>
```

---

# 2. Persistent Storage in Vue Apps

- **Problem:** Vue component data is lost or reset to its **initial state** when the page reloads.
- **Goal:** Keep some state **locally in the browser** without always needing a server.

**Why use persistent storage?**

- **True persistence is on the server**, but local storage is useful for:
  - **Offline use:**
    - Let the app work without a constant server connection.
  - **Simple apps:**
    - Avoid server round-trips for small pieces of data.
  - **Configuration:**
    - Store local user preferences/settings that the server does not need.

**How can we persist data in the browser?**

- **Cookies**
  - Can be set/read from JS (`document.cookie` / helper functions like `setCookie()`).
  - Very limited storage and typically **session‑based** (often cleared on browser restart).

- **Web Storage: `localStorage` / `sessionStorage`**
  - Store **simple key → value** pairs as strings.
  - For complex objects, **stringify with JSON**: `localStorage.setItem('x', JSON.stringify(obj))`.

- **IndexedDB**
  - Transactional, client‑side **database**.
  - Object‑oriented, JS‑based API.
  - Can store and retrieve objects using a **key**.

---

# 3. Web Storage and `localStorage`

- **Web Storage API**
  - Spec/API docs: <https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API>

- **`sessionStorage`**
  - Data **lasts for the current tab/session only** (cleared when browser/tab restarts).
  - Allows more storage than cookies (typically around **5MB**).

- **`localStorage`**
  - Data **persists across browser restarts**.
  - Browsers enforce size limits to prevent abuse.

**Basic `localStorage` usage (plain JS):**

```javascript
// Save simple value
localStorage.setItem('username', 'alice')

// Read it later
const name = localStorage.getItem('username')

// Remove it
localStorage.removeItem('username')
```

**Storing objects (Vue component example):**

```javascript
export default {
  data() {
    return {
      settings: { theme: 'dark', notifications: true }
    }
  },
  mounted() {
    const saved = localStorage.getItem('settings')
    if (saved) {
      this.settings = JSON.parse(saved)
    }
  },
  watch: {
    settings: {
      deep: true,
      handler(newVal) {
        localStorage.setItem('settings', JSON.stringify(newVal))
      }
    }
  }
}
```

**Important details about the `localStorage` API:**

- **Main methods:**
  - `setItem(key, value)` – store a string value under `key`.
  - `getItem(key)` – read the value (or `null` if missing).
  - `removeItem(key)` – remove a single key–value pair.
  - `clear()` – remove **all** keys for that origin.
- **`length` is a property, not a method**:
  - `localStorage.length` → number of stored keys for this origin.
- **Origin / domain rules:**
  - Storage is scoped by **origin** (`scheme + host + port`).
  - Data saved on `https://example.com` is **not directly readable** from `https://sub.example.com` or another domain.

- Vue example (client‑side storage cookbook):
  - <https://vuejs.org/v2/cookbook/client-side-storage.html>

---

# 4. Form Validation

**What is validation?**

- Checking whether form input **meets certain rules** before accepting or sending it.

**Examples of browser‑side checks:**

- Text field has the right format (number, email etc.).
- Required fields are **not empty**.
- Select / checkbox / radio has at least one value.

**Server‑side checks:**

- Still **essential for security** and correctness.
- More expensive: increase **server load** but protect against tampering.

---

## Vue and Validation

- Vue’s **data binding and reactivity** make validation easier:
  - Automatically update parts of the DOM when data changes.
  - Show/hide error messages with `v-if` / `v-show` based on validation state.

- **`v-model`**
  - Two‑way binding between form fields and JS variables.
  - Makes it easy to inspect input values in methods/computed properties.

- **`preventDefault()`**
  - Used in a `submit` event handler to **stop the normal form submit**.
  - Only allow submit when validation passes.

**Simple Vue form validation example:**

```html
<form @submit.prevent="submitForm" novalidate>
  <input v-model="email" type="email" placeholder="Email" />
  <p v-if="emailError" class="error">{{ emailError }}</p>

  <button type="submit">Submit</button>
</form>
```

```javascript
export default {
  data() {
    return {
      email: '',
      emailError: ''
    }
  },
  methods: {
    submitForm() {
      if (!this.email.includes('@')) {
        this.emailError = 'Please enter a valid email.'
        return
      }
      this.emailError = ''
      // proceed with submit (e.g., API call)
    }
  }
}
```

---

## Custom Validation

- You can define **custom rules** beyond built‑in HTML validation.

- Examples:
  - Custom email rule (e.g., must use a specific domain, or length limits).
  - Cross‑field checks (e.g., numbers in multiple fields must add up to a target).

- To rely fully on custom rules, you may disable native browser validation:
  - Use `novalidate="true"` on the `<form>`.

- Vue cookbook reference:
  - <https://vuejs.org/v2/cookbook/form-validation.html>

---

# 5. Managing Components and SFCs

## Need for Single File Components (SFCs)

- **Global namespace issues**
  - With globally registered components, every component name must be **unique**.
  - Can be hard to manage when importing from many sources.

- **String templates**
  - Defining templates as strings inside JS is hard to **edit and maintain** with normal editors.

- **CSS problems in global scope**
  - Styles are global by default and **not scoped** to a component.
  - Hard to keep styles modular compared to HTML templates and JS components.

- **No build step (in simple setups)**
  - Harder to use modern JS (e.g., ESNext) and tools like **Babel** for backwards compatibility.

## SFC structure

- Official guide: <https://vuejs.org/v2/guide/single-file-components.html>

- Typical structure in a `.vue` file:
  - `<template>` – component HTML/markup.
  - `<script>` – component logic (options API or composition API).
  - `<style>` – component styles (can be scoped).

**Using an SFC in a root app (Vue 2 style):**

```javascript
// main.js
import Vue from 'vue'
import App from './App.vue'

new Vue({
  render: h => h(App)
}).$mount('#app')
```

```vue
<!-- App.vue -->
<template>
  <div>
    <Counter />
  </div>
</template>

<script>
import Counter from './Counter.vue'

export default {
  components: { Counter }
}
</script>
```

## Extra Tooling for SFCs

- Browsers cannot directly understand `.vue` files.
- A **build/compile step** converts SFCs into standard JS + CSS + HTML.

- Common tools:
  - **Webpack**, **esbuild**, **Vite**, etc. – bundle and transform code.

- **npm (Node Package Manager)**
  - Manages JS packages/modules.
  - Lets you install and import libraries into your Vue project.
  - Usually driven via a **command line interface (CLI)**.

---

# 6. Testing Vue Applications

## Types of testing

- **Unit testing**
  - Test individual units (e.g., **components**) in isolation.
  - Can mount components into a **test DOM** and check behaviour.

- **E2E (End‑to‑End) testing**
  - Test the **full application flow**, often including backend APIs.

- **Cross‑browser testing**
  - Check compatibility across different/older browsers.
  - At some point, supporting very old browsers has **diminishing returns**.

## Test mechanisms and tools

- **Fixtures**
  - Prepared sample data and DOM setup for repeatable tests.

- **Test suites**
  - Collections of tests, often grouped per component or feature.

- **Tools/frameworks**
  - `mocha`, `chai`, `jest`, etc. – provide assertions and helpers to
    check for presence/absence of elements and behaviours.

- Vue testing cookbook:
  - <https://vuejs.org/v2/cookbook/unit-testing-vue-components.html>

**Example unit test using Jest:**
```javascript
import { mount } from '@vue/test-utils'
import MyComponent from './MyComponent.vue'

describe('MyComponent', () => {
  it('renders a message', () => {
    const wrapper = mount(MyComponent)
    expect(wrapper.text()).toContain('Hello, World!')
  })
})
