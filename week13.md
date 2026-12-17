fajar, M ali, Abdul Rehamn MAlik, and Qasim Ali (3049)

WAD Cheat Sheet 3rd December Week 13 Roll no : 3040,3047

# Chapter 13 – Node.js: Express and APIs

## 1. Adding Express

Express is a small, lightweight Node.js framework used to build web applications and web services. It makes routing, handling requests and sending responses easier.

```bash
npm install express
```

```js
const express = require("express");
const app = express();

app.get("/", (req, res) => {
  res.send("Hello from Express");
});

app.listen(8080, () => console.log("Server running"));
```

- `app.listen()` starts the server on the given port.
- `require()` imports a module.
- `express()` creates an application.

## 2. Routes and Route Parameters

A route is a URL path that tells Express how to respond to a request. `app.get()` handles GET requests. A parameter written with `:` in the path is available through `req.params`.

```js
app.get("/students/:id", (req, res) => {
  const studentId = req.params.id;
  res.send("Student ID: " + studentId);
});
// Example URL: http://localhost:8080/students/25
```

- `:id` is a route parameter. Its name can be changed, for example `:name` or `:symbol`.
- `req.params.id` reads the value supplied in the URL.

## 3. Query parameter (`req.query`)

Query parameters are key-value pairs that you pass in a URL to send additional information to the server.
They are commonly used when you want to filter, search, sort, paginate, or customize data without changing the URL endpoint.

**Example**
```text
GET /students?age=20&city=Islamabad
```
This sends two query parameters:
- age = 20
- city = Islamabad

**How to access query parameters in Express?**

Express provides a built-in property called `req.query`.
```javascript
const express = require('express');

const app = express();

app.get('/students', (req, res) => {

    const age = req.query.age;
    const city = req.query.city;

    res.send({
        age: age,
        city: city
    });

});

app.listen(3000, () => {
    console.log('Server running on port 3000');
});
```

At server, `req.query` will get
```json
{
    "age": "20",
    "city": "Islamabad"
}
```

## 4. Sending Files and Static Resources

`path` is a built-in Node module for working with file paths. `__dirname` gives the current folder path, `path.join()` joins folder names, and `res.sendFile()` sends a file to the client.

```js
const path = require("path");

app.get("/page", (req, res) => {
  res.sendFile("index.html", {
    root: path.join(__dirname, "public")
  });
});

// Serve files in the public folder:
app.use("/static", express.static(path.join(__dirname, "public")));
```

- For example, `public/index.html` can be requested at `/static/index.html`.
- Static resources include HTML, CSS, JavaScript and images.

## 5. Middleware

Middleware is a function that runs during request processing, before the final route handler or response. It normally receives `(req, res, next)`. `req` is the request, `res` is the response, and `next()` passes control to the next middleware.

```js
app.use((req, res, next) => {
  console.log("Request received");
  next();
});
```

- Useful for logging, checking cookies, authentication, parsing data and serving static files.
- If middleware neither sends a response nor calls `next()`, the request may remain pending.
- `app.use()` registers middleware.

## 6. Environment Variables

Environment variables configure an application without hardcoding settings. `process.env` contains the environment variables available to Node.

```bash
npm install dotenv
```

```
# .env file:
PORT=8080
BUILD=development
```

```js
// At the beginning of the Node file:
require("dotenv").config();
const port = process.env.PORT || 8080;
app.listen(port);
```

> Add `.env` to `.gitignore` so passwords, API keys and other secrets are not pushed to a public GitHub repository.

## 7. Creating a Simple JSON API

An API allows applications to communicate. A REST API commonly uses HTTP requests to access resources. JSON (JavaScript Object Notation) is a common format for exchanging data.

```js
const fs = require("fs");
const path = require("path");
const express = require("express");
const app = express();

const file = path.join(__dirname, "public", "companies.json");
let companies;

fs.readFile(file, "utf-8", (err, data) => {
  if (err) console.log("Unable to read JSON file");
  else companies = JSON.parse(data);
});

app.get("/", (req, res) => res.json(companies));
```

- `fs` reads files.
- `JSON.parse()` converts JSON text into JavaScript data.
- `res.json()` sends a JSON response.
- Callback functions often use the error-first pattern `(err, data)`.

## 8. Async/Await Alternative

Node also supports Promises and async/await. The promisified `fs` module can be used with `await`. `try/catch` handles errors.

```js
const fs = require("fs").promises;

async function getData(file) {
  try {
    const data = await fs.readFile(file, "utf-8");
    return JSON.parse(data);
  } catch (err) {
    console.log("Error reading file", err);
  }
}
```

- `async` marks a function as asynchronous.
- `await` waits for a Promise to settle.
- Callbacks and async/await are two ways to handle asynchronous work.

## 9. More API Routes and Useful Array Methods

```js
app.get("/companies/:symbol", (req, res) => {
  const symbol = req.params.symbol.toUpperCase();
  const found = companies.filter(c => c.symbol === symbol);
  res.json(found);
});

app.get("/companies/name/:text", (req, res) => {
  const text = req.params.text.toLowerCase();
  const found = companies.filter(c =>
    c.name.toLowerCase().includes(text));
  res.json(found);
});
```

- `filter()` returns all matching elements.
- `findIndex()` returns the index of the first match, or `-1` if no match exists.
- `toUpperCase()` and `toLowerCase()` help make searches case-insensitive.
- `includes()` checks whether text contains another string.

## 10. Modules in Node (CommonJS)

Modules keep code organized in separate files. `module.exports` makes selected functions or objects available to other files; `require()` imports them. Anything not exported stays private to that module.

```js
// company-provider.js
function getData() { return companies; }
module.exports = { getData };

// In another file:
const provider = require("./scripts/company-provider.js");
const data = provider.getData();
```

## 11. CRUD APIs and Request Data

CRUD means Create, Read, Update and Delete. The usual HTTP methods are:

| Operation | HTTP Method |
|-----------|-------------|
| Create    | POST        |
| Read      | GET         |
| Update    | PUT         |
| Delete    | DELETE      |

A real API commonly stores changes in a database; a simple example may change an in-memory array.

```js
app.use(express.json());
app.use(express.urlencoded({ extended: true }));

app.post("/companies", (req, res) => {
  // req.body contains submitted data
  res.json(req.body);
});

app.put("/companies/:symbol", (req, res) => {
  const i = companies.findIndex(c =>
    c.symbol === req.params.symbol.toUpperCase());
  if (i < 0) return res.status(404).json({ message: "Not found" });
  companies[i] = req.body;
  res.json({ message: "Updated" });
});

app.delete("/companies/:symbol", (req, res) => {
  // Find the item and remove it from the data array
});
```

- Express needs `express.json()` to parse JSON request bodies.
- Express needs `express.urlencoded({ extended: true })` to parse HTML form data.
- Put these middleware calls **before** routes that use `req.body`.

## 12. Quick Revision

| Item | Meaning |
|------|---------|
| `req.params` | Values in the URL path |
| `req.body` | Submitted request body |
| `res.send()` | Sends text |
| `res.json()` | Sends JSON |
| `res.status()` | Sets HTTP status |
| `app.use()` | Registers middleware |
| `express.static()` | Serves files |
| `dotenv` | Loads `.env` |
| `module.exports` | Exports from a module |
| `require()` | Imports a module |

`Content-Type` tells the server what kind of data is being sent. Common values: `application/json`, `application/x-www-form-urlencoded`, `text/plain` and `application/xml`.

A 404 response means the resource was not found; place custom 404 middleware **after** valid routes.
