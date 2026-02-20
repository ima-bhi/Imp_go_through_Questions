# 🚀 15-Day JavaScript + Node.js Backend Interview Master Plan

## 🔰 What this plan covers

✔ Core JavaScript (deep concepts)
✔ Node.js internals
✔ Express + API building
✔ Database integration
✔ Authentication
✔ System design basics
✔ Real interview coding questions
✔ Mini + major projects
✔ How to explain projects in interviews

---

# 🧠 WEEK 1 — JavaScript Core Mastery (Most Important)

Backend interviews **heavily test JS fundamentals**.

---

## ✅ Day 1 — JS Basics (Strong Foundation)

Learn:

* var vs let vs const
* Data types (primitive vs reference)
* Type coercion
* == vs ===
* Truthy / falsy
* Functions (normal vs arrow)

Practice questions:

* Output prediction questions
* What happens when you do `"5" + 3` vs `"5" - 3`?
* Difference between undefined and null?

Coding practice:

* Reverse string
* Check palindrome
* Find max number in array

---

## ✅ Day 2 — Scope & Closures (INTERVIEW FAVORITE)

Learn:

* Global scope
* Function scope
* Block scope
* Lexical scope
* Closures (VERY IMPORTANT)

Interview questions:

* What is closure?
* Real use of closure?
* Predict output closure examples

Coding:

* Counter using closure
* Private variable using closure

Must understand example:

```js
function outer(){
  let count = 0;
  return function(){
    count++;
    return count;
  }
}
```

---

## ✅ Day 3 — Hoisting & Execution Context

Learn:

* Execution context
* Call stack
* Hoisting of variables and functions
* Temporal dead zone

Interview questions:

* Why does `console.log(a)` work before declaration?
* Why let/const not hoisted like var?

Practice:
Predict output programs (very common interview task)

---

## ✅ Day 4 — this keyword & Binding

Learn:

* this in global, function, object, arrow
* call()
* apply()
* bind()

Interview questions:

* Difference between call, apply, bind
* this in arrow vs normal function

Coding:
Implement your own bind()

---

## ✅ Day 5 — Async JavaScript (MOST IMPORTANT)

Learn deeply:

* Callbacks
* Callback hell
* Promises
* async/await
* Event loop
* Microtask queue vs macrotask queue

Interview questions:

* How event loop works?
* Promise chaining
* setTimeout vs Promise priority

Practice:
Convert callback code → promise → async/await

---

## ✅ Day 6 — Arrays & Objects (DSA basics)

Learn:

* map
* filter
* reduce
* find
* sort
* Object.keys, values, entries
* Destructuring
* Spread operator

Coding practice:

* Group objects by key
* Flatten array
* Remove duplicates
* Deep clone object

---

## ✅ Day 7 — Prototypes & OOP in JS

Learn:

* Prototypal inheritance
* Constructor functions
* Classes
* Inheritance
* Static methods

Interview questions:

* Difference class vs function constructor
* How inheritance works in JS

---

# ⚙️ WEEK 2 — Node.js Backend Core

---

## ✅ Day 8 — Node.js Fundamentals

Learn:

* What is Node.js?
* Single thread but non-blocking
* Event driven architecture
* Node vs browser JS
* npm & package.json

Modules:

* require vs import
* Built-in modules (fs, path, http)

Practice:
Create simple HTTP server using Node

---

## ✅ Day 9 — Express.js (API Building)

Learn:

* Express setup
* Routing
* Middleware
* Request & response objects
* Error handling middleware

Practice project:
Build REST API for:

* Users CRUD

Interview questions:

* What is middleware?
* Order of middleware execution?

---

## ✅ Day 10 — REST API Design + HTTP

Learn:

* REST principles
* HTTP methods
* Status codes
* Idempotency

Practice:
Improve user API with:

* validation
* proper status codes

---

## ✅ Day 11 — Database Integration (MongoDB)

Learn:

* MongoDB basics
* Mongoose
* Schema
* Model
* CRUD operations

Practice:
Connect MongoDB to Express API

Interview questions:

* SQL vs NoSQL
* Schema vs document

---

## ✅ Day 12 — Authentication & Security

Learn:

* JWT authentication
* Password hashing (bcrypt)
* Authorization
* CORS
* Environment variables
* Rate limiting

Practice:
Add login & signup to API

---

# 🧩 WEEK 3 — Real Backend Skills + Interview Prep

---

## ✅ Day 13 — Error Handling + Performance

Learn:

* Try catch in async
* Global error handler
* Logging
* Caching basics
* Streams

Interview questions:

* How to handle errors in Express?
* How to improve API performance?

---

## ✅ Day 14 — System Design Basics (Backend Interview)

Learn:

* Monolith vs microservices
* Load balancer
* Database indexing
* Pagination
* Rate limiting

Explain:
“How would you design URL shortener?”

---

## ✅ Day 15 — Mock Interview + Revision

Do:
✔ JS rapid revision
✔ Node architecture revision
✔ Solve 10 coding questions
✔ Explain project out loud

---

# 💻 MUST PRACTICE PROJECTS (INTERVIEW READY)

---

## ⭐ Project 1 — User Authentication API

Features:

* Signup
* Login
* JWT auth
* Password hashing
* Protected routes

How to explain in interview:
👉 “I implemented authentication using JWT where tokens are issued after login and verified using middleware for protected routes.”

---

## ⭐ Project 2 — Blog REST API

Features:

* CRUD posts
* Comments
* Pagination
* MongoDB relations

Explain:
👉 “Designed RESTful endpoints with pagination and structured data using MongoDB schemas.”

---

## ⭐ Project 3 — URL Shortener (Advanced)

Features:

* Generate short URL
* Redirect logic
* Click tracking

Explain:
👉 “Used hashing algorithm and database indexing to optimize lookup speed.”

---

## ⭐ Project 4 — Task Manager with Roles

Features:

* Admin & user roles
* Authorization middleware
* Status tracking

Explain:
👉 “Implemented role-based access control using middleware to restrict routes.”

---

# 🧑‍💻 TOP INTERVIEW CODING QUESTIONS

Solve all:

Arrays:

* Two sum
* Flatten nested array
* Remove duplicates
* Find second largest

Strings:

* Reverse string
* Longest substring without repeating
* Anagram check

Promises:

* Implement Promise.all
* Retry failed API call

Objects:

* Deep clone
* Merge objects

Async:

* Sequential vs parallel execution

---

# 🎯 TOP THEORY QUESTIONS (VERY COMMON)

JavaScript:

* Closure with example
* Event loop
* Hoisting
* this keyword
* Prototype chain

Node:

* Why Node is single threaded?
* How non-blocking works?
* What is middleware?
* Streams in Node

Backend:

* Stateless authentication
* REST principles
* Scaling Node app

---

# 🎤 HOW TO DESCRIBE PROJECT IN INTERVIEW (SCRIPT)

Use this structure:

1️⃣ Problem statement
2️⃣ Tech stack
3️⃣ Architecture
4️⃣ Challenges
5️⃣ Optimization

Example answer:

👉 “I built a REST API using Node.js, Express and MongoDB. It supports user authentication using JWT. I structured routes with middleware for validation and authorization. To improve performance I implemented pagination and indexing.”

---

# 📚 BEST PRACTICE WEBSITES

* LeetCode (easy + medium)
* HackerRank JS
* Node.js docs
* MDN JavaScript

---

# ⭐ DAILY ROUTINE (IMPORTANT)

Morning → Learn concept
Afternoon → Code examples
Evening → Solve interview questions
Night → Explain aloud what you learned

---


