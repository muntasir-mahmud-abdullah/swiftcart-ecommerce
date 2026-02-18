# JavaScript Conceptual Answers

#### 1) What is the difference between `null` and `undefined`?

**Answer:**
`null` is a value that represents the intentional absence of any object value. It is an assignment value. `undefined` is a value that indicates that a variable has been declared but has not been assigned a value.    

---

#### 2) What is the use of the `map()` function in JavaScript? How is it different from `forEach()`?

**Answer:**
    <!-- Write your answer here -->


---

#### 3) What is the difference between `==` and `===`?

**Answer:**
```markdown
`==` (loose equality) compares two values for equality after converting both values to a common type (type coercion). `===` (strict equality) compares both the value and the type, returning `true` only if they are identical without performing any conversion.
```



---

#### 4) What is the significance of `async`/`await` in fetching API data?

**Answer:**
`async`/`await` is used to handle asynchronous operations in a synchronous-looking manner. It makes asynchronous code easier to read and write by allowing you to write code that looks like synchronous code, but actually runs asynchronously. It is used to handle asynchronous operations in a synchronous-looking manner. It makes asynchronous code easier to read and write by allowing you to write code that looks like synchronous code, but actually runs asynchronously.    

---

#### 5) Explain the concept of Scope in JavaScript (Global, Function, Block).

**Answer:**
```markdown
**Global Scope:** Variables declared outside any function or block are accessible from anywhere in the script.
**Function Scope:** Variables declared within a function are only accessible inside that function.
**Block Scope:** Variables declared with `let` or `const` inside a block `{}` (like `if` or `for` loops) are only accessible within that specific block.
```
