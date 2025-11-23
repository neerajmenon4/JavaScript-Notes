# 1. State Management in Vue

## 1.1 Core Idea

- **Declarative UI principle:**
  - `UI = f(State)`
  - The **view** (what user sees) is a deterministic function of the **state**.
- Changing state → framework automatically updates the DOM.

## 1.2 Basic State Pattern

- **State**
  - Single **source of truth** for relevant UI data.
- **View**
  - Purely a **declarative mapping** from state → DOM (template).
- **Actions**
  - Events from user (click, input, etc.).
  - Cause **state transitions**.

**Exam note:** Use keywords: *one‑way data flow*, *source of truth*, *declarative mapping*.

---

# 2. Components, Hierarchy, and State Problems

## 2.1 Component Hierarchy

- **Parent → Child**
  - Data flows down via **props**.
- **Child → Parent**
  - Communication via **events** (e.g. `$emit`) or callbacks.

## 2.2 Problems with Many Components

- Shared state across many components:
  - Multiple components depend on the **same piece of data**.
  - “Sibling” components (same level) need to communicate.
- Without a central pattern:
  - Need to bubble events up many levels and pass props down again.
  - Code becomes **hard to reason about and debug**.

## 2.3 Global Variables – Why They Fail

- **Naive solution:** Put shared data in a global object/variable.
- **Problems (important exam points):**
  - Any component can **mutate** the global data directly.
  - No clear record of **who changed what and when**.
  - No structure for logging or undoing state changes.
  - Difficult to **test, debug, and maintain**.

**Conclusion:** Need a **centralized and controlled** way to manage shared state → **Vuex**.

---

# 3. Vuex – Centralized State Management for Vue

## 3.1 Relationship to Flux and Redux

- **Flux (Facebook):**
  - Unidirectional data flow: **Action → Dispatcher → Store → View**.
- **Redux:**
  - Three core principles:
    - **Single source of truth** (one store for the whole app state).
    - **State is read‑only** (cannot be changed directly, only via actions).
    - **Changes via pure reducers** `(state, action) → newState`.
- **Vuex:**
  - Adapts similar ideas to Vue:
    - Central **store**.
    - **State**, **getters**, **mutations**, **actions**.

**Exam tip:** A common question: *"Why do we need Vuex instead of props/events or global variables?"* → Answer with **centralization, predictability, debuggability**.

## 3.2 Vuex Store – Key Elements

- **State**
  - Holds app data (e.g. `count`, `cart`, `user`).
  - Access inside components: `this.$store.state.foo`.

- **Getters**
  - **Computed/derived** values based on state.
  - Similar to component **computed properties**, but at store level.
  - Access: `this.$store.getters.someGetter`.

**Advantages of centralized store:**
- Single place to inspect and update key application state.
- Behaviour is more **predictable and testable**.

---

# 4. Mutations in Vuex

## 4.1 Definition

- **Mutations** are the **only allowed way** to actually change the Vuex state.
- Must be **synchronous** (no async code inside mutations).
- Each mutation:
  - Has a **type** (string name).
  - Receives `state` and an optional **payload**.

```js
mutations: {
  increment (state, n) {
    state.count += n
  }
}
```

**Usage:**

```js
store.commit('increment')        // no payload
store.commit('increment', 10)    // simple payload
store.commit({                   // object style payload
  type: 'increment',
  amount: 10
})
```

## 4.2 Why Force Mutations? (Typical exam question)

- Prevents components from doing `this.$store.state.count++` directly.
- All state changes must go through `commit()` →
  - Every change is **explicit and traceable**.
  - Mutations can be **logged and time‑travelled** using devtools.
  - Easier to reproduce and debug bugs.

**Key phrase:** *"Mutations provide a single, synchronous, and trackable way to update the store state."*

---

# 5. Actions in Vuex

## 5.1 Definition

- **Actions**:
  - Can contain **asynchronous** operations (fetch, setTimeout, etc.).
  - **Cannot** directly modify state.
  - Must call **mutations** via `commit()`.

```js
actions: {
  increment ({ commit }) {
    commit('increment')
  }
}

store.dispatch('increment')
```

## 5.2 Async / Realistic Example

```js
actions: {
  checkout ({ commit, state }, products) {
    const savedCartItems = [...state.cart.added]

    // optimistic UI update
    commit('CHECKOUT_REQUEST')

    shop.buyProducts(
      products,
      () => commit('CHECKOUT_SUCCESS'),
      () => commit('CHECKOUT_FAILURE', savedCartItems)
    )
  }
}
```

## 5.3 Composing Actions with async/await

```js
actions: {
  async actionA ({ commit }) {
    commit('gotData', await getData())
  },
  async actionB ({ dispatch, commit }) {
    await dispatch('actionA')
    commit('gotOtherData', await getOtherData())
  }
}
```

## 5.4 Why Both Mutations and Actions?

- **Mutations**:
  - Synchronous; directly update state.
  - Easy to log and replay.
- **Actions**:
  - Handle asynchronous flows.
  - Can dispatch **multiple mutations**.

**Exam answer idea:**
- *"We separate mutations and actions so that mutations remain simple and synchronous for predictability and debugging, while actions handle asynchronous logic and orchestration."*

---

# 6. Vue Router and Routing Concepts

## 6.1 From Multi‑Page Navigation to Component‑Based Routing

- Traditional web:
  - Each link/form → **new HTML page** from server.
- With Vue Router:
  - Routes map to **components** instead of full pages.
  - Only part of the page changes (the `<router-view>` area).

## 6.2 Basic Vue Router Example

```html
<div id="app">
  <h1>Hello App!</h1>
  <p>
    <router-link to="/foo">Go to Foo</router-link>
    <router-link to="/bar">Go to Bar</router-link>
  </p>

  <!-- Route outlet -->
  <router-view></router-view>
</div>
```

```js
const Foo = { template: '<div>foo</div>' }
const Bar = { template: '<div>bar</div>' }

const routes = [
  { path: '/foo', component: Foo },
  { path: '/bar', component: Bar }
]

const router = new VueRouter({ routes })

const app = new Vue({ router }).$mount('#app')
```

**Key points:**
- `<router-link>`:
  - Renders as `<a>`, but navigation handled on **client side**.
- `<router-view>`:
  - Placeholder where the **matched component** is rendered.

## 6.3 Dynamic Routes

```js
const User = {
  template: '<div>User {{ $route.params.id }}</div>'
}

const router = new VueRouter({
  routes: [
    { path: '/user/:id', component: User }
  ]
})
```

- URL `/user/1`, `/user/abc` etc. use same `User` component.
- When navigating `/user/one` → `/user/two`:
  - The same component instance may be **reused**.
  - To react, you can **watch** `$route`:

```js
watch: {
  $route (to, from) {
    // react to route changes here
  }
}
```

## 6.4 Extra Router Features (for short questions)

- **Nested routes** (router-view inside components).
- **Named routes** (more readable, maintainable).
- **Named views** (multiple router-views with different names).
- **HTML5 history mode** (clean URLs without `#`, better UX).

---

# 7. Single Page Applications (SPAs)

## 7.1 Definition and Motivation

- **SPA:**
  - Web app that loads a **single HTML page** initially.
  - Subsequent navigation updates the **current page dynamically** using JS.
- Examples:
  - Gmail, Facebook, Google Maps.

**Why SPAs?**
- **Better user experience:**
  - Faster navigation, fewer full page reloads.
  - Feels closer to a native app.
- **Efficient network usage:**
  - Only fetch necessary data, not the entire page HTML.

## 7.2 Implementation Techniques

- Initial load:
  - Load **HTML + JS + CSS** once.
- Dynamic updates:
  - Use **AJAX / fetch** to retrieve data.
  - Update parts of DOM via JS.
- More advanced:
  - **WebSockets / Server‑Sent Events** for real‑time updates.

## 7.3 Impact on Server Architectures

- **Thin server:**
  - Mostly stateless **API server**.
  - Client (SPA) handles UI, routing, and most state.

- **Thick stateful server:**
  - Server keeps detailed state and may render partial views.
  - Client updates only sections but server is still “heavy”.

- **Thick stateless server:**
  - Client sends enough information so server can reconstruct state each time.
  - Easier to scale because servers do not share session state.

## 7.4 Challenges of SPAs

- **SEO:**
  - Content often generated on the client; harder for crawlers.
- **Browser history:**
  - Must correctly use History API for Back/Forward.
- **Analytics:**
  - Page views may not equal full server requests.

---

# 8. SPAs with Vue + Vuex + Vue Router

- **Vue:**
  - Component framework, reactive rendering.
- **Vuex:**
  - Centralized state management.
- **Vue Router:**
  - Client‑side navigation and routing.

Together they support:
- **Large, complex SPAs**.
- Clear patterns for:
  - **State management**,
  - **Navigation**, and
  - **Data loading**.

**Exam style answer idea:**
- *"A Vue SPA typically uses Vue Router for client‑side navigation and Vuex for managing shared application state."*

---

# 9. Progressive Web Apps (PWAs)

## 9.1 Relation to SPAs

- Many PWAs are also SPAs, but:
  - Not every SPA is a PWA.
  - Not every PWA must be a SPA.

## 9.2 Key PWA Features

- **Offline support** using **service workers** and caching.
- **Installability** (add to home screen, app‑like behaviour).
- **Web App Manifest** (name, icons, start URL, etc.).
- **Storage** using Web Storage, IndexedDB, etc.
- **Performance:**
  - Can use **WebAssembly** for CPU‑heavy parts.

## 9.3 Web Workers and Service Workers

- **Web Worker:**
  - Background JS thread.
  - Used for heavy computation or background network requests.

- **Service Worker:**
  - Special kind of worker for **network interception and caching**.
  - Enables offline pages and faster reloads.

**Example PWA:** `https://app.diagrams.net/`

---

# 10. Web Apps vs Native Apps (Comparison)

## 10.1 Native Apps

- Built with platform SDKs (e.g. Swift/Kotlin/Flutter).
- **Pros:**
  - Best access to device hardware and OS features.
  - Very smooth, platform‑integrated UX.
- **Cons:**
  - Multiple codebases (Android, iOS, Web, etc.).
  - App store restrictions and deployment overhead.

## 10.2 Web Apps

- Run in browser using **HTML, CSS, JavaScript** (and frameworks like Vue).
- **Pros:**
  - "Write once, run anywhere" (any modern browser).
  - Easy deployment: update on server, users auto‑get new version.
- **Cons:**
  - Limited by browser capabilities (though this gap is shrinking).
  - Some OS features and performance optimizations may not be fully available.

---

**Quick overall summary for revision:**
- **Vuex** solves state sharing problems via a **single store**, **mutations** (sync state changes), and **actions** (async logic).
- **Vue Router** maps URLs to components and enables SPAs with client‑side navigation.
- **SPAs** improve UX by dynamically updating one page; PWAs extend this with offline, caching, and installability.
- **Web vs Native apps** involves trade‑offs between reach, performance, and OS integration.


---

# 11. Long‑Answer Style Expansions

## 11.1 Explain the need for Vuex in a Vue application. Why are props/events or global variables not sufficient?

As a Vue application grows, multiple components often need access to the same pieces of state. Using only props and events works well for small trees, but becomes complicated when:

- Many **sibling components** need to share or coordinate state.
- Some components that depend on the same state are far apart in the component tree.

You can pass data down via props and send events back up, but this quickly leads to **deeply nested prop chains** and **event bubbling** through many levels of components, making the code hard to maintain and reason about.

A naive alternative is to use **global variables** or a shared global object. While this makes the state easily accessible to all components, it introduces new problems:

- Any component can **change global state at any time**, often in ways that are not obvious from reading the code.
- There is no **single, trackable path** for state changes, so you cannot easily answer “who changed this value and why?”.
- Debugging and testing become difficult because side effects are spread across the application.

Vuex solves these issues by providing a **centralized store** that:

1. Holds the **single source of truth** for the application state.
2. Requires all changes to go through **mutations**, which are synchronous and explicit.
3. Uses **actions** for asynchronous operations, which then commit mutations.
4. Offers **getters** for computed/derived state, shared across components.

This design gives you:

- Predictable state changes (always via `commit`).
- Easier debugging and tooling (devtools can log every mutation and even support time‑travel debugging).
- More maintainable code as the application grows, because state flow is standardized and centralized.

In an exam answer, focus on the keywords: **centralized store, single source of truth, predictable mutations, better debuggability**.

---

## 11.2 Describe the architecture of Vuex. Explain the roles of state, getters, mutations, and actions.

Vuex organizes application state management into four main concepts:

1. **State**
   - Represents the **raw data** of the application, for example the current user, items in a cart, or the current count value.
   - Stored in a single object inside the Vuex store.
   - Components read state using `this.$store.state.propertyName`.

2. **Getters**
   - Provide **derived or computed values** based on the state.
   - Function similarly to Vue **computed properties**, but at the store level and reusable across many components.
   - Often used to filter lists, calculate totals, or format state.
   - Accessed as `this.$store.getters.someGetter`.

3. **Mutations**
   - The **only** mechanism allowed to **change the state**.
   - Always **synchronous** to ensure that changes are predictable and easily tracked.
   - Each mutation is a function that receives `state` and an optional payload, and performs a simple update such as incrementing a counter or setting a property.
   - Called by components or actions using `store.commit('mutationName', payload)`.

4. **Actions**
   - Handle **asynchronous operations** (e.g. API calls, timers) and complex logic.
   - Cannot directly modify state; instead, they **commit mutations**.
   - Often used to coordinate multiple mutations or perform optimistic updates.
   - Called using `store.dispatch('actionName', payload)`.

This separation brings structure:

- Components never manipulate state directly; they request changes via **mutations** and **actions**.
- Asynchronous concerns are kept inside **actions**, while **mutations** stay simple and synchronous.
- Tooling can log every mutation, making debugging and replay of state transitions possible.

In a long‑answer, emphasize: **clear responsibilities**, **unidirectional data flow**, and how this supports **debugging and maintainability**.

---

## 11.3 Compare traditional multi‑page web applications with Single Page Applications (SPAs).

A **traditional multi‑page application (MPA)** works as follows:

- The browser requests an HTML page from the server for each navigation (links, form submissions).
- The server processes the request, often interacting with a database, and returns a **full HTML page**.
- The browser discards the old page and renders the new one.

**Characteristics of MPAs:**

- Simple mental model: each URL corresponds to a full HTML document.
- Server does most of the rendering work.
- Page transitions often feel slower due to full reloads and network round‑trips.
- SEO is generally straightforward because content is delivered as server‑rendered HTML.

A **Single Page Application (SPA)** works differently:

- The browser loads a **single main HTML file** along with JavaScript and CSS.
- After that, navigation is handled mostly on the **client side** using JavaScript.
- When the user navigates or performs actions, the SPA uses **AJAX/fetch** to request data from the server and **updates parts of the existing page** instead of loading an entirely new page.

**Characteristics of SPAs:**

- Much smoother user experience:
  - Faster page transitions.
  - No full page reload; only parts of the DOM are updated.
- Enables more **app‑like interactions** (e.g. modals, dynamic content, offline behaviour).
- Often accompanied by **client‑side routing** (e.g. Vue Router) that maps URLs to components, not full HTML pages.
- Server can be a **thin stateless API**, returning JSON data instead of entire HTML documents.

**Comparison summary for exams:**

- MPAs: multiple HTML pages, server‑rendered, full reloads on navigation, easier SEO.
- SPAs: single HTML shell, client‑side rendering and routing, partial updates, better UX but additional complexity (SEO, history, initial load cost).

---

## 11.4 Write short notes on Progressive Web Apps (PWAs) and how they extend SPAs.

A **Progressive Web App (PWA)** is a web application that uses modern web capabilities to deliver an experience similar to a native app. While many PWAs are built as SPAs, the key idea is not "single page" but **capabilities** such as offline operation and installability.

Key features of PWAs:

1. **Offline support**
   - Implemented using **service workers** that intercept network requests and serve responses from caches when the network is unavailable.
   - Allows the app to continue working (at least partially) even without a network connection.

2. **Installability**
   - PWAs use a **Web App Manifest** that describes the app’s name, icons, theme colours, and start URL.
   - Browsers can offer an **"Add to Home Screen"** or **install** prompt, making the web app feel similar to a native app.

3. **Performance and responsiveness**
   - Assets can be cached locally, reducing load times on repeat visits.
   - Heavy computations may use **Web Workers** or even **WebAssembly**.

4. **Progressive enhancement**
   - PWAs are still normal web sites at their core. On browsers that do not support PWA features, they still work as regular sites.
   - On modern browsers, they progressively gain offline, install, and push notification features.

Relationship to SPAs:

- Many PWAs are implemented as SPAs because SPAs already handle client‑side routing and dynamic updates well.
- PWAs extend SPAs by adding **offline caching, installability, and background capabilities** (via service workers and manifests).
- However, it is possible to have a multi‑page PWA or a non‑PWA SPA; the concepts are related but not identical.

In an exam answer, emphasise: **offline capability, service workers, web manifest, installability, and native‑like experience**.

---

## 11.5 Discuss the trade‑offs between native apps and web apps.

**Native apps** are built with platform‑specific technologies (e.g. Swift for iOS, Kotlin for Android, or cross‑platform SDKs like Flutter). They are installed through app stores and run directly on the operating system.

**Advantages of native apps:**

- **Deep integration with OS and hardware**: direct access to sensors, camera, notifications, and other system APIs.
- **High performance**: compiled code and close integration can offer smoother animations and faster execution, especially for graphics‑heavy or CPU‑intensive tasks.
- **Consistent platform experience**: can follow each platform’s design guidelines very closely.

**Disadvantages of native apps:**

- **Multiple codebases**: usually need separate versions for each platform (iOS, Android, web), increasing development and maintenance effort.
- **App store dependency**: distribution controlled by platform owners; updates may require review and approval.

**Web apps**, including SPAs and PWAs, run in the browser using web technologies (HTML, CSS, JavaScript).

**Advantages of web apps:**

- **"Write once, run anywhere"**: a single codebase can reach many devices via the browser.
- **Easy deployment and updates**: updating the server instantly updates the app for all users; no store approval needed.
- **Lower barrier to entry**: users can access the app through a URL without installing anything.

**Disadvantages of web apps:**

- Historically **limited access to device features** (though this is improving with modern web APIs).
- Performance may be lower for certain use cases compared to native apps.
- Some users still expect app‑store presence and deep OS integration, which pure web apps may not fully match.

In an exam, a good answer clearly contrasts **reach vs performance**, **deployment vs integration**, and mentions that **PWAs** help bridge the gap by giving web apps more native‑like capabilities.

