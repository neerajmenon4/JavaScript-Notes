Here’s a compact **exam‑style table** of key array methods.

### Legend

- **Mutates?**: changes the original array.
- **Return**: what the method call itself returns.

---

### 1. Adding / Removing elements

| Method                                   | Mutates? | Return value              | Short example                                                                      |
| ---------------------------------------- | -------- | ------------------------- | ---------------------------------------------------------------------------------- |
| `push(...items)`                       | Yes      | New length                | `[1,2].push(3)` → array `[1,2,3]`, returns `3`                              |
| `pop()`                                | Yes      | Removed element           | `[1,2,3].pop()` → array `[1,2]`, returns `3`                                |
| `unshift(...items)`                    | Yes      | New length                | `[2,3].unshift(1)` → `[1,2,3]`, returns `3`                                 |
| `shift()`                              | Yes      | Removed element           | `[1,2,3].shift()` → `[2,3]`, returns `1`                                    |
| `splice(start, deleteCount, ...items)` | Yes      | Array of removed elements | `arr = [1,2,3,4]; arr.splice(1,2,'a')` → `arr = [1,'a',4]`, returns `[2,3]` |
| `slice(start, end)`                    | No       | New array (copy)          | `[1,2,3,4].slice(1,3)` → `[2,3]`                                              |
| `concat(...arrays)`                    | No       | New array                 | `[1,2].concat([3,4])` → `[1,2,3,4]`                                           |

---

### 2. Reordering / filling

| Method                              | Mutates? | Return value | Short example                                  |
| ----------------------------------- | -------- | ------------ | ---------------------------------------------- |
| `sort(compareFn?)`                | Yes      | Same array   | `[3,1,2].sort()` → `[1,2,3]`              |
| `reverse()`                       | Yes      | Same array   | `[1,2,3].reverse()` → `[3,2,1]`           |
| `fill(value, start?, end?)`       | Yes      | Same array   | `[1,2,3].fill(0,1,3)` → `[1,0,0]`         |
| `copyWithin(target, start, end?)` | Yes      | Same array   | `[1,2,3,4].copyWithin(1,2)` → `[1,3,4,4]` |

---

### 3. Transformation / selection (non‑mutating)

| Method                     | Mutates? | Return value            | Short example                                 |
| -------------------------- | -------- | ----------------------- | --------------------------------------------- |
| `map(fn)`                | No       | New array (same length) | `[1,2,3].map(x=>x*2)` → `[2,4,6]`        |
| `filter(fn)`             | No       | New array (subset)      | `[1,2,3,4].filter(x=>x%2===0)` → `[2,4]` |
| `reduce(fn, init?)`      | No       | Single value            | `[1,2,3].reduce((a,x)=>a+x,0)` → `6`     |
| `reduceRight(fn, init?)` | No       | Single value            | Same as `reduce` but from right             |
| `flat(depth=1)`          | No       | New flattened array     | `[1,[2,[3]]].flat(2)` → `[1,2,3]`        |
| `flatMap(fn)`            | No       | New array               | `[1,2].flatMap(x=>[x,x])` → `[1,1,2,2]`  |

---

### 4. Searching / checking

| Method                 | Mutates? | Return value                            | Short example                           |
| ---------------------- | -------- | --------------------------------------- | --------------------------------------- |
| `find(fn)`           | No       | First matching element or `undefined` | `[1,5,10].find(x=>x>4)` → `5`      |
| `findIndex(fn)`      | No       | Index or `-1`                         | `[1,5,10].findIndex(x=>x>8)` → `2` |
| `some(fn)`           | No       | `true` if any match                   | `[1,2,3].some(x=>x>2)` → `true`    |
| `every(fn)`          | No       | `true` if all match                   | `[1,2,3].every(x=>x>0)` → `true`   |
| `includes(value)`    | No       | `true` / `false`                    | `[1,2,3].includes(2)` → `true`     |
| `indexOf(value)`     | No       | First index or `-1`                   | `['a','b'].indexOf('b')` → `1`     |
| `lastIndexOf(value)` | No       | Last index or `-1`                    | `[1,2,1].lastIndexOf(1)` → `2`     |

---

### 5. Iteration & conversion

| Method            | Mutates? | Return value  | Short example                        |
| ----------------- | -------- | ------------- | ------------------------------------ |
| `forEach(fn)`   | No       | `undefined` | `[1,2].forEach(x=>console.log(x))` |
| `join(sep=',')` | No       | String        | `[1,2,3].join('-')` → `"1-2-3"` |
| `toString()`    | No       | String        | `[1,2].toString()` → `"1,2"`    |

---

### 6. Special: `delete arr[i]`

| Operation         | Mutates? | Effect                                                             | Example                                                                        |
| ----------------- | -------- | ------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `delete arr[i]` | Sort of  | Removes value at index, leaves**hole**, `length` unchanged | `let a=[1,2,3]; delete a[1];` → `a = [1, <empty>, 3]`, `a.length === 3` |

If you want, I can now turn this into markdown you can paste into your notes file, or create 5–6 exam questions that specifically test these methods.
