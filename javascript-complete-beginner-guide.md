# JavaScript for Beginners — A Complete Guide


## 1. Variables

Variables store data so you can use and reuse it later.

```javascript
let age = 25;          // can be reassigned
const name = "Alex";   // cannot be reassigned
var oldStyle = "avoid"; // outdated, don't use this
```

| Keyword | Reassignable? | Scope        | Recommendation        |
|---------|---------------|--------------|------------------------|
| `const` | No            | Block        | Use by default         |
| `let`   | Yes           | Block        | Use when value changes |
| `var`   | Yes           | Function     | Avoid                  |

**Example — why `const` is preferred:**

```javascript
const pi = 3.14159;
pi = 3.14; // ❌ Error: Assignment to constant variable.

let score = 0;
score = 10; // ✅ Fine, `let` allows reassignment
```

---

## 2. Data Types

JavaScript has a few core data types:

```javascript
const str = "Hello";        // string
const num = 42;             // number
const isActive = true;      // boolean
const nothing = null;       // intentional "no value"
let notSet;                 // undefined (declared, not assigned)
const list = [1, 2, 3];     // array
const person = { name: "Alex", age: 25 }; // object
```

**Checking a type:**

```javascript
console.log(typeof "Hello");   // "string"
console.log(typeof 42);        // "number"
console.log(typeof true);      // "boolean"
console.log(typeof undefined); // "undefined"
console.log(typeof {});        // "object"
console.log(typeof []);        // "object" (arrays are a type of object)
```

---

## 3. Operators

```javascript
// Arithmetic
10 + 5;   // 15
10 - 5;   // 5
10 * 5;   // 50
10 / 5;   // 2
10 % 3;   // 1  (remainder / modulo)
10 ** 2;  // 100 (exponent)

// Comparison
5 == "5";   // true  (loose equality — checks value only, avoid this)
5 === "5";  // false (strict equality — checks value AND type, use this)
5 !== "5";  // true
10 > 5;     // true
10 <= 10;   // true

// Logical
true && false; // false (AND — both must be true)
true || false; // true  (OR — at least one must be true)
!true;         // false (NOT — flips the value)
```

**Important rule:** always use `===` and `!==` instead of `==` and `!=`. Loose equality can produce confusing results:

```javascript
0 == "";        // true  ❗ (unexpected)
0 === "";       // false ✅ (correct, clear behavior)
null == undefined;  // true  ❗
null === undefined; // false ✅
```

---

## 4. Strings and Template Literals

```javascript
const firstName = "Alex";
const lastName = "Smith";

// Old way — string concatenation
const fullName1 = firstName + " " + lastName;

// Modern way — template literals (use backticks ` `, not quotes)
const fullName2 = `${firstName} ${lastName}`;

// Multi-line strings are easy with template literals
const message = `Hello ${firstName},
Welcome to the course!`;
```

**Common string methods:**

```javascript
const text = "  Hello World  ";

text.trim();            // "Hello World" (removes whitespace)
text.toUpperCase();      // "  HELLO WORLD  "
text.toLowerCase();      // "  hello world  "
text.length;             // 15
text.includes("World");  // true
text.replace("World", "There"); // "  Hello There  "
text.split(" ");         // ["", "", "Hello", "World", "", ""]
```

---

## 5. Arrays

An array stores an ordered list of values.

```javascript
const fruits = ["apple", "banana", "cherry"];

fruits[0];          // "apple" (arrays are zero-indexed)
fruits.length;       // 3
fruits.push("date"); // adds to the end → ["apple", "banana", "cherry", "date"]
fruits.pop();        // removes the last item
```

### Key array methods (used constantly in real code)

```javascript
const numbers = [1, 2, 3, 4, 5];

// map — transform every item, returns a NEW array
const doubled = numbers.map(n => n * 2);
console.log(doubled); // [2, 4, 6, 8, 10]

// filter — keep only items that pass a test
const evens = numbers.filter(n => n % 2 === 0);
console.log(evens); // [2, 4]

// find — return the FIRST item that matches
const firstOver3 = numbers.find(n => n > 3);
console.log(firstOver3); // 4

// reduce — combine all items into a single value
const total = numbers.reduce((sum, n) => sum + n, 0);
console.log(total); // 15

// forEach — run code for each item (no new array returned)
numbers.forEach(n => console.log(n));

// sort — reorder items (mutates the original array)
const sorted = [3, 1, 4, 1, 5].sort((a, b) => a - b);
console.log(sorted); // [1, 1, 3, 4, 5]
```

**Full worked example — processing a list of orders:**

```javascript
const orders = [
  { id: 1, product: "Book", price: 12, paid: true },
  { id: 2, product: "Pen", price: 2, paid: false },
  { id: 3, product: "Laptop", price: 900, paid: true },
];

// Get only paid orders
const paidOrders = orders.filter(order => order.paid);

// Get just the product names
const productNames = orders.map(order => order.product);

// Calculate total revenue from paid orders
const revenue = paidOrders.reduce((sum, order) => sum + order.price, 0);

console.log(productNames); // ["Book", "Pen", "Laptop"]
console.log(revenue);      // 912
```

---

## 6. Objects

An object stores related data as key-value pairs.

```javascript
const user = {
  name: "Alex",
  age: 25,
  isAdmin: false,
};

// Accessing values
user.name;       // "Alex" (dot notation)
user["age"];     // 25 (bracket notation — useful for dynamic keys)

// Adding or updating a property
user.email = "alex@example.com";
user.age = 26;

// Removing a property
delete user.isAdmin;
```

**Objects with methods (functions inside objects):**

```javascript
const calculator = {
  value: 0,
  add(n) {
    this.value += n;
    return this.value;
  },
  reset() {
    this.value = 0;
  },
};

calculator.add(5);  // 5
calculator.add(10); // 15
calculator.reset(); // value is now 0
```

---

## 7. Functions

```javascript
// Function declaration
function greet(name) {
  return `Hello, ${name}!`;
}

// Function expression
const greet2 = function (name) {
  return `Hello, ${name}!`;
};

// Arrow function (modern, shorter syntax)
const greet3 = (name) => {
  return `Hello, ${name}!`;
};

// Arrow function shorthand (implicit return — no braces, no "return")
const greet4 = (name) => `Hello, ${name}!`;

console.log(greet("Alex")); // "Hello, Alex!"
```

**Default parameters:**

```javascript
function greet(name = "friend") {
  return `Hello, ${name}!`;
}

greet();       // "Hello, friend!"
greet("Alex"); // "Hello, Alex!"
```

**Functions that take other functions as arguments (callbacks):**

```javascript
function processUser(name, callback) {
  const message = `Processing ${name}...`;
  callback(message);
}

processUser("Alex", (msg) => console.log(msg));
// "Processing Alex..."
```

---

## 8. Conditionals

```javascript
const age = 20;

// if / else if / else
if (age < 13) {
  console.log("Child");
} else if (age < 18) {
  console.log("Teenager");
} else {
  console.log("Adult");
}

// Ternary operator — compact if/else for a single value
const status = age >= 18 ? "Adult" : "Minor";

// Switch statement — good for many exact matches
const day = "Monday";
switch (day) {
  case "Saturday":
  case "Sunday":
    console.log("Weekend");
    break;
  default:
    console.log("Weekday");
}
```

**Truthy and falsy values** — matters when writing conditions:

```javascript
// These are all "falsy" (treated as false in a condition)
false, 0, "", null, undefined, NaN

// Everything else is "truthy"
if (0) {
  console.log("Won't run");
}
if ("hello") {
  console.log("Will run");
}
```

---

## 9. Loops

```javascript
// for loop — when you know how many times to repeat
for (let i = 0; i < 5; i++) {
  console.log(i); // 0, 1, 2, 3, 4
}

// while loop — repeats while a condition is true
let count = 0;
while (count < 3) {
  console.log(count);
  count++;
}

// for...of — loop over array items directly
const fruits = ["apple", "banana", "cherry"];
for (const fruit of fruits) {
  console.log(fruit);
}

// for...in — loop over object keys
const user = { name: "Alex", age: 25 };
for (const key in user) {
  console.log(key, user[key]);
}
```

---

## 10. Destructuring

A shortcut for pulling values out of objects or arrays.

```javascript
// Object destructuring
const user = { name: "Alex", age: 25, city: "Delhi" };
const { name, age } = user;
console.log(name, age); // "Alex" 25

// Renaming while destructuring
const { name: userName } = user;
console.log(userName); // "Alex"

// Default values
const { country = "Unknown" } = user;
console.log(country); // "Unknown" (not in the object, so default is used)

// Array destructuring
const colors = ["red", "green", "blue"];
const [first, second] = colors;
console.log(first, second); // "red" "green"

// Skipping items
const [, , third] = colors;
console.log(third); // "blue"
```

**Destructuring inside function parameters (very common):**

```javascript
function displayUser({ name, age }) {
  console.log(`${name} is ${age} years old`);
}

displayUser({ name: "Alex", age: 25 }); // "Alex is 25 years old"
```

---

## 11. Spread and Rest Operators (`...`)

Same three dots, two different jobs depending on where they're used.

```javascript
// SPREAD — expands an array or object
const arr1 = [1, 2, 3];
const arr2 = [...arr1, 4, 5];
console.log(arr2); // [1, 2, 3, 4, 5]

const obj1 = { a: 1, b: 2 };
const obj2 = { ...obj1, c: 3 };
console.log(obj2); // { a: 1, b: 2, c: 3 }

// Copying without changing the original (avoids mutation)
const original = { name: "Alex" };
const updated = { ...original, age: 25 };
console.log(original); // { name: "Alex" } — unchanged
console.log(updated);  // { name: "Alex", age: 25 }

// REST — collects remaining items into a single array
function sum(...numbers) {
  return numbers.reduce((total, n) => total + n, 0);
}
console.log(sum(1, 2, 3, 4)); // 10

// Rest in destructuring
const [first, ...rest] = [1, 2, 3, 4];
console.log(first); // 1
console.log(rest);  // [2, 3, 4]
```

---

## 12. Modules — `import` and `export`

Splitting code across multiple files.

```javascript
// mathUtils.js
export const add = (a, b) => a + b;
export const subtract = (a, b) => a - b;

export default function multiply(a, b) {
  return a * b;
}
```

```javascript
// app.js
import multiply, { add, subtract } from "./mathUtils.js";

console.log(add(2, 3));      // 5
console.log(subtract(5, 2)); // 3
console.log(multiply(4, 3)); // 12
```

- **Named exports** (`export const ...`) — import with curly braces `{ }`. You can have many per file.
- **Default export** (`export default ...`) — import without curly braces. Only one per file.

---

## 13. Promises and Async/Await

Used for tasks that take time, like fetching data over the internet.

**The old way — Promises with `.then()`:**

```javascript
fetch("https://api.example.com/users")
  .then((response) => response.json())
  .then((data) => console.log(data))
  .catch((error) => console.error("Error:", error));
```

**The modern way — `async`/`await` (easier to read):**

```javascript
async function getUsers() {
  try {
    const response = await fetch("https://api.example.com/users");
    const data = await response.json();
    console.log(data);
  } catch (error) {
    console.error("Error:", error);
  }
}

getUsers();
```

**Simple custom Promise example (to understand what's happening underneath):**

```javascript
function wait(seconds) {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve(`Waited ${seconds} seconds`);
    }, seconds * 1000);
  });
}

async function run() {
  console.log("Starting...");
  const result = await wait(2);
  console.log(result); // "Waited 2 seconds" — logged after a 2 second pause
}

run();
```

---

## 14. Error Handling

```javascript
function divide(a, b) {
  if (b === 0) {
    throw new Error("Cannot divide by zero");
  }
  return a / b;
}

try {
  const result = divide(10, 0);
  console.log(result);
} catch (error) {
  console.log("Something went wrong:", error.message);
} finally {
  console.log("This always runs, error or not");
}
```

---

## Putting It All Together — A Small Practice Example

```javascript
const students = [
  { name: "Riya", marks: 85 },
  { name: "Aman", marks: 45 },
  { name: "Priya", marks: 92 },
  { name: "Karan", marks: 60 },
];

// 1. Find students who passed (marks >= 50)
const passed = students.filter(student => student.marks >= 50);

// 2. Get just their names
const passedNames = passed.map(student => student.name);

// 3. Calculate the average marks of everyone
const average = students.reduce((sum, s) => sum + s.marks, 0) / students.length;

// 4. Find the topper
const topper = students.reduce((best, s) => (s.marks > best.marks ? s : best));

console.log("Passed:", passedNames);        // ["Riya", "Priya", "Karan"]
console.log("Average:", average.toFixed(2)); // "70.50"
console.log("Topper:", topper.name);         // "Priya"
```

---

## Suggested Learning Order

1. Variables and data types
2. Operators and conditionals
3. Functions (regular, then arrow)
4. Loops
5. Arrays and array methods (`map`, `filter`, `reduce`, `find`)
6. Objects
7. Destructuring
8. Spread/rest operators
9. Modules (`import`/`export`)
10. Promises and `async`/`await`
11. Error handling (`try`/`catch`)

## Self-Check — You're Ready to Move On If You Can:

- Explain the difference between `let`, `const`, and why `var` is avoided.
- Write a function using both regular and arrow syntax.
- Use `.map()` and `.filter()` together on an array of objects.
- Destructure values out of both an object and an array.
- Use spread syntax to create a new object with an updated property.
- Write an `async` function that fetches data and handles errors with `try`/`catch`.
