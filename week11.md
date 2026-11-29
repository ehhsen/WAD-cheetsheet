saira benazir mahnoorShakeel and mujeeb will push here
**BY Saira Shah (04072413030)**
# Part 1 of Lecture #19
# JavaScript: Prototypes, Classes, and Inheritance
## 1. Problem: Every Object Gets Its Own Copy of Every Method

Objects contain:
- **Attributes (data):** Store an object's individual values.
- **Methods (functions):** Perform operations on the object.
Each object should have its own attribute values. However, defining methods inside a constructor creates a separate function object for every instance, even when the method's code is identical.
### Example: Method Inside a Constructor
```
function Student(id, name) {
    this.id = id;
    this.name = name;
    this.print = function () {
        console.log(this.id, this.name);
    };
}
let s1 = new Student(1, "Ali");
let s2 = new Student(2, "Bia");
s1.print(); // 1 Ali
s2.print(); // 2 Bia
console.log(s1.print === s2.print); // false
```
- `s1` and `s2` each have their own `id` and `name`.
- Each object also gets a separate `print()` function.
- `s1.print === s2.print` is `false` because they are two different function objects.

### Why Is This Inefficient?

A function expression creates a function object containing the function's definition. When methods are placed inside a constructor, that function object is created again for every instance. With hundreds or thousands of objects, this wastes memory and may affect browser responsiveness and execution performance.

## 2. Solution 1: Prototypes

A **prototype** is a shared object through which instances can access common properties and methods.

A constructor function has a `prototype` property. When objects are created using `new`, they can access properties and methods defined on that constructor's prototype.

Instead of defining a method inside the constructor, define it once on `ConstructorName.prototype`.

### Example: Method on a Prototype

```
function Student(id, name) {
    this.id = id;
    this.name = name;
}
// Define the method once on the prototype
Student.prototype.print = function () {
    console.log(this.id, this.name);
};
let s1 = new Student(1, "Ali");
let s2 = new Student(2, "Bia");
s1.print(); // 1 Ali
s2.print(); // 2 Bia
console.log(s1.print === s2.print); // true
```
- Each object has its own attributes (`id` and `name`).
- Both objects share the same `print()` method through `Student.prototype`.
- `s1.print === s2.print` is `true` because both access the same function.
The prototype approach defines a method only once, regardless of how many instances are created. The textbook illustrates this with 100 `Card` objects: storing methods separately for every object uses much more memory than sharing them through one prototype.
### Example: Shared Method in Card Objects
```
function Card(title) {
    this.title = title;
}
// Shared method
Card.prototype.show = function () {
    console.log(this.title);
};
let c1 = new Card("Van Gogh");
let c2 = new Card("Monet");
c1.show(); // Van Gogh
c2.show(); // Monet
```
- `show()` is defined only once on `Card.prototype`.
- All Card objects share the same method.
- Each object has its own `title`.
**Important:** Class methods are automatically stored on the class's prototype, not separately inside every object.
## 3. Extending Built-in Types with Prototypes
Prototypes can also add new methods to existing JavaScript types, such as String.
### Example: Count Character Occurrences
```
String.prototype.count = function(c) {
    let count = 0;
    for (let i = 0; i < this.length; i++) {
        if (this.charAt(i) === c) count++;
    }
    return count;
};
console.log("ABCDFF".count("F")); // 2
```
- `String.prototype.count` adds a new method to strings.
- `this` refers to the string calling the method.
- `charAt(i)` gets the character at position `i`.
- The method returns the number of occurrences of the given character.
## 4. Solution 2: Classes
ES6 introduced **class syntax** as a cleaner way to create objects and define shared methods.
- **constructor():** Initializes object attributes.
- **Class methods:** Are automatically stored on the class prototype.
- **All instances share the same methods**, saving memory.
### Example: Class
```
class Card {
    constructor(title) {
        this.title = title;
    }
    show() {
        console.log(this.title);
    }
}
let c1 = new Card("JavaScript");
c1.show(); // JavaScript
```
### Advantages of Classes

- Methods are shared through the prototype.
- Saves memory by avoiding duplicate methods.
- Provides cleaner and more organized syntax.
  
- JavaScript classes were introduced in ES6.
- They are **syntactical sugar** over the existing prototype-based approach.
- Internally, they use constructor functions and prototypes.
- They provide a cleaner syntax for object-oriented programming.
### Class Expression
A class can also be assigned to a variable. This is called a **class expression**.
const Student = class {
    constructor(name) {
        this.name = name;
    }
};
```
## 5. Inheritance with extends and super
**Inheritance** allows a child class to reuse the attributes and methods of a parent class.

- **extends:** Creates a child class from a parent class.
- **super():** Calls the parent class's constructor.
- **super.methodName():** Calls a parent class method.

### Example: Inheritance
```
class Card {
    constructor(title) {
        this.title = title;
    }
    show() {
        console.log(this.title);
    }
}
class VideoCard extends Card {
    constructor(title, duration) {
        super(title);
        this.duration = duration;
    }
}
let v = new VideoCard("Introduction", "10 min");
v.show(); // Introduction
- `**Card`** is the parent class.
- `VideoCard` is the child class.
- `extends` allows `VideoCard` to inherit from `Card`.
- `super(title)` calls the parent constructor.
- `duration` is an additional attribute of the child class.
- The child object can use the parent's `show()` method.

### Method Overriding
When a child class defines a method with the same name as its parent, it is called **method overriding**.
The child can also call the parent's method using `super`.

class VideoCard extends Card {
    show() {
        super.show();
        console.log("Video Card");
    }
}
```
Here, **`super.show()`** calls the parent's method before executing the child's additional code.
Add a concise lecture summaryAdd a prototype-versus-class comparison

#Benazir and Saira Part(Nov 19)

##Benazir


## 1. JavaScript Modules

Modules are separate JavaScript files used to organize code. Variables and functions inside a module are private unless they are exported. Modules help prevent name conflicts.

```javascript
<script src="art.js" type="module"></script>
```

- `type="module"` tells the browser to treat the file as a module.
- Modules follow the same-origin policy and should be run through a web server, such as Live Server.

## 2. Export and Import

**Export:** Allows functions, variables or classes to be used in other JavaScript files.

```javascript
export const MAX_GPA = 4;

export function formatArtist(first, last) {
  return first + " " + last;
}
```

**Import:** Allows us to use exported items from another module.

```javascript
import { MAX_GPA, formatArtist } from "./artist.js";

console.log(MAX_GPA);
console.log(formatArtist("Ali", "Khan"));
```

- Named exports are imported using `{ }`.
- The file path should start with `./` or `/`, or be an absolute path.

## 3. Default Export

A module can have one default export. It is imported without curly braces and can be given any name.

```javascript
export default function Student(id, name) {
  this.id = id;
  this.name = name;
}
```

**Importing:**

```javascript
import Student from "./student.js";
```

- A module can have only one default export.
- Named exports use `{ }`, while default exports do not.

## 4. JavaScript Modules vs CommonJS

Node.js uses two module systems.

| JavaScript Modules (ES Modules) | CommonJS |
|---|---|
| `.mjs` | `.cjs` |
| `export` | `module.exports` |
| `import` | `require()` |


# Mahnoor and Mujeeb Part (Nov 23)

## Mujeeb Part

## 1. Asynchronous JavaScript

Asynchronous programming allows JavaScript to perform time-consuming tasks without blocking the execution of other statements.

```javascript
console.log("Before");
fetch("/api/data");
console.log("After");
```

The fetch request runs asynchronously, so JavaScript continues executing the next statement.

## 2. JavaScript Promises

A **Promise** represents the eventual success or failure of an asynchronous operation.
**Promise States:**

- Pending – Operation is in progress.
- Fulfilled – Operation completed successfully.
- Rejected – Operation failed.

**Promise Constructor:** Takes two callback functions:

- `resolve()` – Marks the Promise as fulfilled.
- `reject()` – Marks the Promise as rejected.

```javascript
function isOdd(n) {
  return new Promise((resolve, reject) => {
    if (n % 2 === 1) resolve("Odd");
    else reject("Even");
  });
}

isOdd(5)
  .then((msg) => console.log(msg))
  .catch((err) => console.log(err));
```

- `.then()` handles successful results.
- `.catch()` handles errors or rejected Promises.

## 3. Fetch API

The Fetch API sends HTTP requests and retrieves data from servers. It returns a Promise.

**GET Request:**

```javascript
fetch("/api/users")
  .then((res) => res.json())
  .then((data) => console.log(data))
  .catch((err) => console.log(err));
```

- `fetch()` sends a request.
- `res.json()` converts the response body into a JavaScript object.
- `.catch()` handles errors.

**POST Request:** Used to send data to a server.

```javascript
fetch("/api/users", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ name: "Ali" }),
});
```

- `method` specifies the HTTP method.
- `headers` specify request information.
- `JSON.stringify()` converts an object into a JSON string.

## Mahnoor Part

## 4. Cross-Origin Resource Sharing (CORS)

CORS is a browser security mechanism that controls whether a website can access resources from a different origin (protocol, domain, or port).

**Access-Control-Allow-Origin:** A server response header that specifies allowed origins.

```http
Access-Control-Allow-Origin: *
```

Allows all origins.

```http
Access-Control-Allow-Origin: https://example.com
```

Allows a specific origin.

**Same-Origin Policy:** Restricts browser access to resources from different origins unless permission is provided.

**Important:**

- CORS is enforced by browsers.
- It is configured through server response headers.
- Node.js and Python requests are not restricted by browser CORS enforcement.

**Checking CORS:** Developer Tools → Network → Select Request → Headers → Response Headers.

## 5. Multiple Promises in Parallel

When data is required from multiple APIs, Promise methods can manage multiple requests together.

**Promise.all():** Fulfills when all Promises fulfill. Rejects if any Promise rejects.

```javascript
Promise.all([p1, p2, p3])
  .then((results) => console.log(results))
  .catch((err) => console.log(err));
```

**Promise.any():** Returns the first fulfilled Promise. Rejects if all Promises reject.

```javascript
Promise.any([p1, p2, p3]).then((result) => console.log(result));
```

**Promise.race():** Settles as soon as the first Promise fulfills or rejects.

```javascript
Promise.race([p1, p2, p3]).then((result) => console.log(result));
```

| Method         | Behavior                 |
| -------------- | ------------------------ |
| Promise.all()  | All must fulfill         |
| Promise.any()  | First successful Promise |
| Promise.race() | First settled Promise    |

## 6. Async and Await

Async/Await provides a cleaner way to write asynchronous code instead of chaining multiple `.then()` methods.

- `async` – Declares an asynchronous function that returns a Promise.
- `await` – Waits for a Promise to settle before continuing inside the async function.

```javascript
async function getData() {
  try {
    const res = await fetch("/api/users");
    const data = await res.json();
    console.log(data);
  } catch (err) {
    console.log(err);
  }
}
```

- `try` contains the asynchronous operations.
- `catch` handles errors.

## 7. Await vs Promise.all()

**Sequential Execution – Await in Loop**

```javascript
for (const city of cities) {
  const res = await fetch(`/weather/${city}`);
  const data = await res.json();
}
```

Each request waits for the previous request to finish.

**Parallel Execution – Promise.all()**

```javascript
const promises = cities.map((city) =>
  fetch(`/weather/${city}`).then((res) => res.json()),
);

const results = await Promise.all(promises);
```

All requests start together, and execution waits for all successful results.

**Remember:**

- Use sequential `await` when operations depend on each other.
- Use `Promise.all()` when independent requests need to run in parallel.
