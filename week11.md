saira benazir mahnoorShakeel and mujeeb will push here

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
