# Week 12: Browser APIs & External APIs (Chapter 10.4 – 10.5)

- **Student Name:** Ahsan Sharif
- **Roll No:** 036
- **Course:** CS324 - Web Application Development

---

## 10.4 Using Browser APIs (Device / Web APIs)

Browser APIs are built-in JavaScript objects provided directly by the browser to access device features, storage, speech, and location without needing external libraries.

### Common Browser APIs Overview
| API Name | Purpose |
| :--- | :--- |
| **Web Storage API** | Stores key/value string pairs in `localStorage` or `sessionStorage`. |
| **Web Speech API** | Converts text to speech (`SpeechSynthesis`) and speech to text (`SpeechRecognition`). |
| **Geolocation API** | Retrieves the user's geographic coordinates (`latitude`, `longitude`). |
| **Canvas API** | Draws 2D/3D graphics inside an HTML `<canvas>` element. |
| **IndexedDB API** | Client-side storage for large amounts of structured data and files. |
| **Web Workers API** | Runs heavy JavaScript tasks in a background thread separate from the main UI thread. |
| **Fullscreen / Vibration / Gamepad APIs** | Control fullscreen mode, mobile vibration, and gamepad hardware inputs. |

---

### 10.4.1 Web Storage API (`localStorage` & `sessionStorage`)
Provides a dictionary of strings to preserve non-essential state across requests and sessions:
- **`localStorage`:** Persists data indefinitely until explicitly removed by the user or code.
- **`sessionStorage`:** Persists data only for the duration of the current browsing session/tab.

#### Core Methods & Error Handling
```javascript
// Store string data
localStorage.setItem("aKey", "This is a sample string");
sessionStorage.setItem("aKey", "Session value");

// Retrieve data (always check if key exists)
let value = localStorage.getItem("aKey");
if (!value) {
  value = "defaultValue";
}

// Remove specific item
localStorage.removeItem("aKey");
```

#### Caching API Responses with JSON
Because Web Storage only stores strings, objects/arrays fetched from APIs must be serialized with `JSON.stringify()` and restored with `JSON.parse()`. Caching API data locally drastically improves performance (e.g., ~3ms from `localStorage` vs. ~1150ms from a network `fetch()`).

```javascript
// Save fetched array as JSON string
localStorage.setItem("movies", JSON.stringify(moviesArray));

// Retrieve and parse back into JavaScript object/array
const cachedMovies = JSON.parse(localStorage.getItem("movies"));
```

---

### 10.4.2 Web Speech API (`SpeechSynthesis`)
Enables text-to-speech directly inside the browser (works offline without internet connectivity) using `SpeechSynthesisUtterance` and `speechSynthesis`.

```javascript
let voices = speechSynthesis.getVoices();
let utterance = new SpeechSynthesisUtterance("Hello world");

utterance.voice = voices[3]; // Select specific voice
utterance.rate = 1.5;        // Speech speed
utterance.pitch = 1.3;       // Voice pitch

speechSynthesis.speak(utterance);
```

---

### 10.4.3 Geolocation API
Obtains the user's physical location (`latitude`, `longitude`, `altitude`, `accuracy`) via GPS (mobile) or Wi-Fi/IP approximation (desktop). Always requires user permission and fallback error handling.

```javascript
if (navigator.geolocation) {
  navigator.geolocation.getCurrentPosition(haveLocation, geoError);
} else {
  console.log("Geolocation not supported.");
}

function haveLocation(position) {
  const { latitude, longitude, accuracy } = position.coords;
  console.log(`Lat: ${latitude}, Lng: ${longitude} (Accuracy: ${accuracy}m)`);
}

function geoError(error) {
  console.error("Location access denied or unavailable:", error.message);
}
```

---

### Service Workers & Progressive Web Apps (PWAs)
- **Service Workers:** Run JavaScript in a separate background thread (without direct DOM access) to intercept network requests and cache assets.
- **Offline-First & PWAs:** Combining Service Workers with Web Storage / FileSystem APIs allows web apps to work offline and behave like native mobile apps.

---

## 10.5 Using External APIs

Unlike built-in Browser APIs, **External APIs** are third-party JavaScript libraries included via a `<script>` tag. They often require an **API Key** and depend on external documentation.

### Script Loading Attributes (`async` vs. `defer`)
- **Normal `<script>`:** Pauses HTML parsing while downloading and executing JS.
- **`async`:** Downloads JS in parallel with HTML parsing, then pauses HTML parsing to execute immediately.
- **`defer`:** Downloads JS in parallel and waits until HTML parsing is completely finished before executing.

---

### 10.5.1 Google Maps JavaScript API
Used to embed interactive maps, custom markers, info windows, geocoding, and directions. Requires an API key from **Google Cloud Platform (GCP)**.

```html
<style>
  #map { height: 500px; }
</style>

<div id="map"></div>

<script>
  function initMap() {
    const map = new google.maps.Map(document.querySelector("#map"), {
      center: { lat: 51.011179, lng: -114.132866 },
      zoom: 14
    });

    // Adding a custom marker & info window
    const marker = new google.maps.Marker({
      position: { lat: 51.011179, lng: -114.132866 },
      title: "Location Marker",
      map: map
    });
  }
</script>
<script src="[https://maps.googleapis.com/maps/api/js?key=YOUR-API-KEY&callback=initMap](https://maps.googleapis.com/maps/api/js?key=YOUR-API-KEY&callback=initMap)" async defer></script>
```

---

### 10.5.2 Charting with Plotly.js
**Plotly.js** (built on D3.js) is an open-source external library for rendering interactive charts inside a target `<div>`. External API data usually needs to be transformed into the `{ x: [], y: [], type: '...' }` trace format expected by Plotly.

```html
<div id="chartDiv"></div>
<script src="[https://cdn.plot.ly/plotly-latest.min.js](https://cdn.plot.ly/plotly-latest.min.js)"></script>
<script>
  window.addEventListener("load", () => {
    const data = [
      {
        x: [4, 5, 6, 7, 8],
        y: [23, 25, 13, 15, 10],
        type: "bar"
      }
    ];
    const layout = { title: "Sample Chart" };
    const options = { responsive: true };

    Plotly.newPlot("chartDiv", data, layout, options);
  });
</script>
```

---

### Modern Build Tools: TypeScript & Babel
- **TypeScript:** A typed superset of JavaScript by Microsoft that catches type errors at compile time using `interface` definitions, then compiles down to standard JavaScript.
- **Babel:** A JavaScript compiler that transpiles modern ES6+ JavaScript and React **JSX** syntax into backwards-compatible vanilla JavaScript understood by all browsers.

**Student Name**   Rayan Umar
**Roll no**        04072413037
**Course:**        CS324 - Web Application Development

**Week 12 Intro Node.js Part**

**Introduction to Node.js**

•	Node.js is an asynchronous, event-driven JavaScript runtime environment.
•	Uses Google's V8 JavaScript Engine to execute JavaScript as machine code.
•	Allows JavaScript to run outside the browser, especially on the server-side.
•	Can generate HTML in response to HTTP requests.

**2. Advantages of Node.js**

**a. Push vs Pull Architecture**
•	Pull: Client requests information from the server, and the server responds.
•	Push: Server sends information to clients automatically when new data is available.
•	Example: Real-time chat applications use push architecture.

**b. Blocking vs Nonblocking Architecture**

**Blocking                                                  	Nonblocking (Node.js)**

Waits for a task to finish.                                  	Continues other tasks.
Uses separate processes/threads.	                       Uses a single main event loop thread.
Requests may wait for available threads.	             Handles many concurrent requests efficiently.
Can cause delays during I/O.                            	Suitable for I/O-intensive tasks.


**Restaurant Example:**  

•	Blocking: Waiter waits for one order to finish before taking another.
•	Nonblocking: Waiter takes multiple orders while kitchen staff prepare them.

**c. Event Loop & Asynchronous Programming**

•	Node.js uses a single-threaded event loop to handle requests.
•	Time-consuming I/O operations are handled asynchronously.
•	The main thread does not wait for these operations to finish.
•	When an operation completes, its callback can be executed.
•	This allows Node.js to handle multiple concurrent requests efficiently.

**Callback Function**

A callback is a function passed as an argument to another function and executed later.
fetchFromDataBase(sql, function(results) {
    console.log(results);
});

doSomethingElse();
doSomethingElse() can execute without waiting for the database result.

**d. Disadvantages of Node.js**

1.	Not ideal for traditional websites using relational databases like MySQL, Oracle and PostgreSQL.
2.	Not suitable for CPU-intensive tasks like video processing and scientific computing.
3.	Nested callbacks can make code difficult to understand and maintain.
4.	A crash while servicing one request can affect other requests.

**e. npm (Node Package Manager)**

•	npm stands for Node Package Manager.
•	Used to install, manage and update packages in Node.js.
•	Installed automatically with Node.js.

**f.Important npm Commands**

node -v	    Checks Node.js version.
npm -v	    Checks npm version.
npm init	  Creates package.json interactively.
npm init -y	Creates package.json with default values.
npm install	Installs project dependencies.
npm install express	Installs Express package.
npm uninstall express	Removes Express package.
npm install nodemon --save-dev	Installs nodemon as a development dependency.


## KARAMDAD AND HARIS PART  
 ## LECTURE 25

## 1. What Is Node.js??

Node.js is a JavaScript runtime environment that allows JavaScript to
execute outside the browser, especially on the server side.

-   Browser JavaScript normally runs inside a browser such as Chrome.
-   Node.js runs JavaScript on a computer or server without requiring a
    browser.
-   Node.js was created by Ryan Dahl in 2009.
-   It was designed to handle many client/server connections
    efficiently.
-   Node.js is asynchronous and event-driven.
-   It is commonly used to build web servers, APIs, real-time
    applications, and backend services.

**Important:** Node.js is not a programming language or a framework. It
is a runtime environment for executing JavaScript.

## 2. JavaScript in the Browser vs Node.js

  -----------------------------------------------------------------------
  Browser JavaScript                  Node.js
  ----------------------------------- -----------------------------------
  Runs inside a web browser.          Runs outside the browser.

  Mainly handles client-side tasks.   Commonly handles server-side tasks.

  The browser provides objects such   Node provides APIs such as `http`,
  as `window` and `document`.         `fs`, and `path`.

  A web server already delivers the   We can create our own HTTP server.
  page to the browser.                

  Cannot directly use Node's built-in Can use Node's built-in modules and
  modules.                            npm packages.
  -----------------------------------------------------------------------

Both environments use JavaScript syntax, but they do not provide exactly
the same APIs.

## 3. V8 JavaScript Engine

Node.js uses Google's V8 JavaScript engine, which is also used by
Chrome.

V8 is written in C++ and performs important work:

1.  It parses JavaScript code.
2.  It compiles JavaScript into machine code that the computer can
    execute.
3.  It helps JavaScript run efficiently.
4.  It performs garbage collection to manage memory and remove objects
    that are no longer needed.

**Remember:** Node.js provides the runtime environment; V8 is the engine
that executes JavaScript.

## 4. Why Node.js Is Used

Node.js offers several advantages over traditional server-side
environments.

### 4.1 JavaScript Everywhere

The same programming language can be used on both the frontend and
backend.

Benefits:

-   Developers do not need to switch between different languages for
    frontend and backend work.
-   Code and knowledge can be reused more easily.
-   Teams can work with a common language.
-   JavaScript has a large developer community and ecosystem.

### 4.2 Push-Based Applications

In a pull-based application, the client requests information and the
server responds.

Example: - A browser requests a webpage. - The server receives the
request. - The server sends the requested page back.

In a push-based application, the server sends new information to
connected clients when it becomes available.

Example: A chat application.

1.  A user sends a chat message.
2.  The server receives and processes it.
3.  The server sends the new message to other interested users.
4.  Their screens can update without each user repeatedly asking for new
    messages.

This is useful for chat systems, live notifications, multiplayer games,
and other real-time applications.

### 4.3 Polling vs Push

**Polling** means the client repeatedly asks the server whether new
information is available.

-   It can create many unnecessary requests.
-   The server may repeatedly answer that there is no new information.

**Push** means the server can send information to connected clients when
an update occurs.

-   It is useful when updates need to reach clients quickly.
-   Node.js is well suited to real-time, event-driven applications.

## 5. Blocking and Nonblocking Architecture

### 5.1 Blocking Architecture

In a blocking operation, the current execution flow must wait for a task
to finish before continuing.

Example: - The application requests data from a database. - It waits for
the database result. - Only after receiving the result does it continue
to the next instruction.

Consequences:

-   The current thread remains occupied while waiting.
-   Other requests may have to wait for an available thread.
-   A server using many threads or processes also has context-switching
    overhead.

### 5.2 Nonblocking Architecture

In a nonblocking operation, the application starts a task and can
continue doing other work while that task completes.

When the task finishes, a callback or another asynchronous mechanism
handles its result.

Example: 1. Node receives a request. 2. It starts an asynchronous
database or file operation. 3. The event loop can continue handling
other available work. 4. When the operation completes, its callback is
scheduled to process the result.

**Main difference:** Blocking code waits; nonblocking code can continue
while an operation is in progress.

## 6. Understanding Node's Single-Threaded Event Loop

Node.js commonly executes JavaScript callbacks on a single main
event-loop thread.

-   The event loop coordinates incoming events and completed
    asynchronous operations.
-   It executes one JavaScript callback at a time on that thread.
-   Time-consuming I/O work can be handled asynchronously rather than
    making the main thread wait.
-   When the operation completes, its callback can be processed by the
    event loop.

**Restaurant analogy:**

Imagine one waiter serving many tables.

1.  The waiter takes an order from table 1.
2.  The waiter sends the order to the kitchen.
3.  Instead of standing in the kitchen and waiting, the waiter takes an
    order from table 2.
4.  When table 1's meal is ready, the kitchen signals the waiter.
5.  The waiter delivers the meal.

The waiter represents the event-loop thread; the kitchen represents work
being handled elsewhere.

**Important:** Single-threaded does not mean that Node can perform only
one task in total. It means JavaScript callbacks run one at a time on
the main event-loop thread, while asynchronous operations can be in
progress.

## 7. Callback Functions and Asynchronous Code

A callback is a function passed to another function so it can be called
later.

Example:

``` js
fetchFromDatabase(sql, function (results) {
    console.log(results);
});

doSomethingElse();
```

The database operation can complete later. `doSomethingElse()` does not
have to wait for the database result.

Compare this with a blocking-style sequence:

``` js
const results = fetchFromDatabase(sql);
console.log(results);

doSomethingElse();
```

In the blocking example, the next statement cannot use the result until
the operation returns.

Callbacks are an important part of traditional Node.js asynchronous
programming. Modern Node.js also supports Promises and `async`/`await`.

## 8. Advantages of Node.js

1.  **Efficient I/O handling:** Nonblocking I/O is useful when
    applications spend time waiting for files, databases, or network
    services.
2.  **Real-time support:** It is suitable for chat, notifications, and
    live updates.
3.  **One language:** JavaScript can be used on both client and server.
4.  **Large ecosystem:** npm provides a huge collection of reusable
    packages.
5.  **Broad adoption:** Node.js is used in many kinds of production
    applications.
6.  **API development:** It is commonly used to create backend APIs and
    services.

## 9. Disadvantages and Limitations of Node.js

-   **CPU-heavy work:** A long-running calculation on the main
    JavaScript thread can delay other callbacks.
-   **Asynchronous complexity:** Nested callbacks can make code
    difficult to read and maintain.
-   **Traditional websites:** Some conventional, database-driven
    websites may be easier to build with other server-side technologies.
-   **Relational database work:** Depending on the application and
    libraries, integrating traditional relational databases can require
    additional design and code.
-   **Error impact:** An uncaught failure in the main process can affect
    the application and its active requests.

**Best fit:** Node.js is particularly useful for I/O-heavy and real-time
applications. It is not automatically the best choice for every project.

## 10. Node.js and I/O-Heavy vs CPU-Heavy Tasks

**I/O-heavy tasks** spend much of their time waiting for input/output
operations.

Examples: - Reading files. - Receiving network requests. - Communicating
with APIs. - Retrieving data from a database.

Node's nonblocking approach is useful for these tasks.

**CPU-heavy tasks** require long periods of computation.

Examples: - Large scientific calculations. - Intensive video
processing. - Complex data processing.

A long synchronous CPU task can occupy the event-loop thread and delay
other work. Such tasks may need a different execution strategy, such as
worker threads or separate services.

## 11. Node.js Ecosystem and npm

npm stands for **Node Package Manager**.

It is a command-line tool and package registry ecosystem used to install
and manage JavaScript packages.

A package is reusable code that can be added to a project.

Examples of why developers use npm:

-   Install frameworks such as Express.
-   Install utility libraries.
-   Manage project dependencies.
-   Record package versions in `package.json`.

Useful commands:

``` bash
node -v
npm -v
npx -v
```

-   `node -v` displays the installed Node.js version.
-   `npm -v` displays the npm version.
-   `npx -v` displays the npx version, if available.

## 12. Installing Packages

To install a package in the current project:

``` bash
npm install express
```

This normally:

1.  Downloads Express from the npm registry.
2.  Places the installed package files in `node_modules`.
3.  Records the dependency in `package.json`.

The older command `npm install --save express` is also seen in
textbooks. In modern npm versions, saving the dependency is the default,
so `--save` is generally unnecessary.

### Local and Global Packages

**Local installation:** - Installs a package for one project. - Package
files are placed in that project's `node_modules` directory. - The
project records its dependencies in `package.json`.

**Global installation:** - Makes a command-line package available more
broadly on the machine. - It is used for certain command-line tools. -
For many package-execution tasks, `npx` is a convenient alternative.

## 13. package.json

`package.json` is a configuration file in the root directory of a
Node.js project.

It can contain:

-   Project name and version.
-   Project metadata.
-   Scripts used to run project commands.
-   Dependencies required by the application.
-   Other project configuration.

Create a basic `package.json` interactively with:

``` bash
npm init
```

A script can define a convenient command for starting the application:

``` json
{
  "scripts": {
    "start": "node index.js"
  }
}
```

Then run it with:

``` bash
npm start
```

Here, `start` is the script name and `node index.js` is the command
executed by npm.

## 14. node_modules and .gitignore

`node_modules` contains the installed packages and their dependencies.

It can become very large, so projects commonly exclude it from Git
repositories.

Add this line to `.gitignore`:

``` gitignore
node_modules/
```

When another developer clones the project, they can install the
dependencies using:

``` bash
npm install
```

npm reads `package.json` and installs the required packages.

## 15. Running a Node.js File

Node.js source files are executed using the Node command.

For example:

``` bash
node hello.js
```

Do not expect a server-side Node.js file to work by opening it directly
in a browser. The Node runtime must execute the file.

Typical workflow:

1.  Open a terminal.
2.  Navigate to the project folder.
3.  Run `node hello.js`.
4.  Keep the server process running.
5.  Open the appropriate localhost URL in a browser.
6.  Stop the server with `Ctrl + C`.

If you change the source code, restart the process unless you are using
a tool that automatically restarts it.

## 16. Node Modules: require and import

A module is reusable code that can be included in an application.

Node has built-in modules, such as:

-   `http` --- create and work with HTTP servers.
-   `fs` --- work with the file system.
-   `path` --- work with file and directory paths.
-   `url` --- parse and work with URLs.

The textbook's examples use CommonJS syntax:

``` js
const http = require("http");
const fs = require("fs");
```

Lecture notes may also show ES module syntax:

``` js
import http from "node:http";
import fs from "node:fs";
```

These are two module systems. The syntax used depends on the project's
Node configuration and module format.

## 17. Creating a Basic HTTP Server

Node's built-in `http` module allows us to create an HTTP server.

Example:

``` js
const http = require("http");

const server = http.createServer((request, response) => {
    response.writeHead(200, {
        "Content-Type": "text/plain"
    });

    response.write("Hello from Node.js");
    response.end();
});

server.listen(8080);

console.log("Server running at http://localhost:8080");
```

Explanation:

1.  `require("http")` loads Node's built-in HTTP module.
2.  `http.createServer()` creates an HTTP server.
3.  The callback receives a `request` object and a `response` object.
4.  `request` contains information about the incoming client request.
5.  `response` is used to send data back to the client.
6.  `response.writeHead()` sends the status code and response headers.
7.  `response.write()` writes response content.
8.  `response.end()` finishes the response.
9.  `server.listen(8080)` makes the server listen on port 8080.

## 18. Request and Response

The **request** represents what the client sends to the server.

It can provide information such as: - Requested URL. - HTTP method. -
Request headers.

The **response** represents what the server sends back.

It can contain: - HTTP status code. - Response headers. - Response body.

Example:

``` js
response.writeHead(200, {
    "Content-Type": "text/plain"
});

response.write("Request received");
response.end();
```

`200` means the request was handled successfully. The `Content-Type`
header tells the browser what kind of content is being returned.

## 19. HTTP Status Codes

Common status codes used in the examples:

  Status   Meaning
  -------- ------------------------------------------------------------
  `200`    OK --- request succeeded.
  `404`    Not Found --- requested resource does not exist.
  `500`    Internal Server Error --- the server encountered an error.

The status code is normally sent with `response.writeHead()`.

## 20. What Is a Port?

A port is a communication endpoint used by a server process to receive
network traffic.

For example:

``` js
server.listen(8080);
```

This tells the server to listen on port `8080`.

The browser can access the local server at:

``` text
http://localhost:8080
```

`localhost` refers to the local machine. The port identifies the server
endpoint on that machine.

## 21. server.listen()

`server.listen()` starts listening for incoming connections on the
specified port.

Example:

``` js
server.listen(8080);
```

A callback can also be supplied:

``` js
server.listen(8080, () => {
    console.log("Server is listening");
});
```

The server continues running and waiting for requests until it is
stopped.

The lecture notes show that the callback can be used to display a
message after the server starts listening.

## 22. Request Handling Workflow

The basic request/response workflow is:

1.  A client sends an HTTP request.
2.  The Node server listens on its configured port.
3.  The server receives the request.
4.  The `createServer()` callback is invoked with `request` and
    `response`.
5.  The callback processes the request.
6.  The server sends a response.
7.  `response.end()` completes the response.

The callback is executed when a request reaches the server; it is not
continuously executed just because `listen()` is running.

## 23. Static File Server

A static file server returns files such as HTML, CSS, JavaScript, and
images.

A static server does not execute the contents of a requested file as
application code. It reads the file and sends its contents to the
client.

Typical behavior:

-   If the requested file exists, return it.
-   If it does not exist, return a `404 Not Found` response.
-   If reading the file fails, return an appropriate server error.

## 24. Why Keep Source Code Outside the Public Folder?

The lecture notes emphasize separating server-side source code from
publicly accessible content.

A project may use a structure like:

``` text
project/
├── server.js
├── package.json
├── node_modules/
└── public/
    ├── index.html
    ├── style.css
    └── script.js
```

The `public` folder contains files intended to be served to the browser.

The server source file should not be exposed as an ordinary public
asset. This separation helps prevent accidental exposure of backend
source files and other private project files.

**Important:** A folder named `public` does not automatically provide
security. The server must be configured to serve only the intended
public directory and must validate requested paths.

## 25. Working with URLs and File Paths

A request URL is not automatically a safe file-system path.

The lecture notes show the following general steps:

1.  Parse the incoming request URL.
2.  Read the requested pathname.
3.  Join it with the intended public directory.
4.  Check that the resolved file remains inside that directory.
5.  Read and return the file.

The textbook example uses Node's `url` and `path` modules:

``` js
const url = require("url");
const path = require("path");

const requestedFile = url.parse(request.url).pathname;
const filename = path.join(process.cwd(), requestedFile);
```

This illustrates URL parsing and path construction. For a secure
real-world server, resolve the path against the `public` directory and
reject paths that escape that directory.

## 26. File System Module (fs)

Node's built-in `fs` module provides functions for working with files
and directories.

Example:

``` js
const fs = require("fs");
```

The textbook's static file server uses file-system operations to check
for and read requested files.

A file-reading operation can be asynchronous:

``` js
fs.readFile(filename, "binary", (err, data) => {
    if (err) {
        // Handle the file-reading error.
        return;
    }

    // Use the file data.
});
```

The callback receives: - `err`: an error if the operation failed. -
`data`: the file contents when the operation succeeds.

## 27. Error Handling in a Static Server

A static file server must handle missing files and file-reading errors.

**Missing file:**

``` js
response.writeHead(404, {
    "Content-Type": "text/html"
});
response.end("<h1>404 Error</h1>");
```

**File-reading error:**

``` js
response.writeHead(500, {
    "Content-Type": "text/html"
});
response.end("<h1>500 Error</h1>");
```

After sending an error response, return from the callback so that the
success response is not also sent.

## 28. response.end()

`response.end()` marks the end of the HTTP response.

It is important because the browser needs to know that the server has
finished sending the response.

Example:

``` js
response.write("Hello");
response.end();
```

You can also pass the final content directly:

``` js
response.end("Hello from Node.js");
```

If the server never completes a response, the browser may continue
waiting and can eventually time out.

## 29. Synchronous vs Asynchronous File Operations

A synchronous file operation blocks the JavaScript execution flow until
the operation finishes.

An asynchronous file operation allows the program to continue while the
file operation is in progress, then handles the result through a
callback.

For server request handling, asynchronous file operations are generally
preferred because they avoid unnecessarily blocking the event loop.

**Lecture 25 key point:** Avoid synchronous functions when handling
requests and responses, especially when they involve file operations.

## 30. nodemon / Node Monitor

`nodemon` is a development utility that monitors source files.

When it detects a change, it automatically restarts the Node
application.

Without nodemon: 1. Stop the server. 2. Make changes. 3. Run the Node
command again.

With nodemon: 1. Start the application with nodemon. 2. Edit the source
file. 3. nodemon detects the change and restarts the application.

Example:

``` bash
npx nodemon index.js
```

This is useful during development. It is not a replacement for the
Node.js runtime.

## 31. Important Commands --- Quick Revision

``` bash
node -v                 # Check Node.js version
npm -v                  # Check npm version
npx -v                  # Check npx version
npm init                # Create package.json interactively
npm install express     # Install Express locally
npm update              # Update dependencies within allowed version ranges
node index.js           # Run a Node.js file
npm start               # Run the start script
npx nodemon index.js    # Run with automatic restart during development
```

## 32. Important Differences for Exams

  -----------------------------------------------------------------------
  Concept A               Concept B               Difference
  ----------------------- ----------------------- -----------------------
  Node.js                 JavaScript              Node.js is a runtime;
                                                  JavaScript is the
                                                  language.

  V8                      Node.js                 V8 executes JavaScript;
                                                  Node provides the
                                                  runtime and APIs.

  Browser JS              Node.js                 Browser JS runs in the
                                                  browser; Node runs
                                                  outside it.

  Pull                    Push                    Pull starts with a
                                                  client request; push
                                                  sends updates to
                                                  clients.

  Blocking                Nonblocking             Blocking waits;
                                                  nonblocking allows
                                                  other work to continue.

  Synchronous             Asynchronous            Synchronous work
                                                  completes in sequence;
                                                  asynchronous work can
                                                  complete later.

  `request`               `response`              Request comes from the
                                                  client; response is
                                                  sent by the server.

  `write()`               `end()`                 `write()` sends
                                                  response data; `end()`
                                                  finishes the response.

  `404`                   `500`                   Resource not found;
                                                  server-side error.

  `npm`                   `npx`                   npm manages packages;
                                                  npx executes package
                                                  commands.

  `node`                  `nodemon`               node runs the file;
                                                  nodemon can restart it
                                                  when files change.
  -----------------------------------------------------------------------

## 33. Exam and Viva Questions

**Q1. What is Node.js?**\
Node.js is an asynchronous, event-driven JavaScript runtime environment
used to execute JavaScript outside the browser, commonly on the server.

**Q2. Who developed Node.js and when?**\
Ryan Dahl developed Node.js in 2009.

**Q3. Which JavaScript engine does Node.js use?**\
Google's V8 engine.

**Q4. What is npm?**\
npm is the Node Package Manager, used to install and manage JavaScript
packages.

**Q5. What is package.json?**\
It is the project's configuration file that records metadata, scripts,
and dependencies.

**Q6. What is node_modules?**\
It is the directory where locally installed project packages are stored.

**Q7. Why do developers add node_modules to .gitignore?**\
Because it can be large and can be recreated by running `npm install`
from the project's dependency information.

**Q8. What is the event loop?**\
It coordinates the execution of JavaScript callbacks and the handling of
events and completed asynchronous operations.

**Q9. Why is Node.js called nonblocking?**\
Because asynchronous I/O operations can be started without making the
main JavaScript thread wait for them to finish.

**Q10. What is a callback?**\
A function passed to another function to be executed later, often when
an asynchronous operation completes.

**Q11. What does createServer() do?**\
It creates an HTTP server and accepts a callback to handle incoming
requests.

**Q12. What are request and response?**\
Request contains information received from the client; response is used
to send information back.

**Q13. What does server.listen(8080) do?**\
It makes the server listen for incoming connections on port 8080.

**Q14. Why is response.end() important?**\
It signals that the HTTP response is complete.

**Q15. What is a static file server?**\
A server that reads requested files and sends their contents to clients
instead of executing those files as server-side application code.

**Q16. What does fs.readFile() do?**\
It reads a file asynchronously and provides the result or error to its
callback.

**Q17. What is nodemon?**\
A development tool that watches files and automatically restarts the
Node application when changes are detected.

**Q18. Why is Node.js suitable for chat applications?**\
Its event-driven, nonblocking architecture is useful for handling many
connected clients and real-time updates.

**Q19. Why can CPU-heavy work be a problem in Node.js?**\
A long-running synchronous computation can occupy the event-loop thread
and delay other callbacks.

**Q20. What is the difference between 404 and 500?**\
404 means the requested resource was not found; 500 indicates an
internal server error.

## 34. Final Revision Summary

-   Node.js runs JavaScript on the server side.
-   It uses Google's V8 JavaScript engine.
-   It is asynchronous and event-driven.
-   Its main JavaScript execution model uses a single event-loop thread.
-   Nonblocking I/O helps it handle many concurrent I/O operations.
-   Push-based applications include chat and live notifications.
-   npm installs and manages packages.
-   `package.json` records project dependencies and scripts.
-   `node_modules` stores installed packages.
-   `.gitignore` commonly excludes `node_modules/`.
-   `http` is used to create HTTP servers.
-   `createServer()` handles incoming requests through a callback.
-   `server.listen()` starts listening on a port.
-   `request` represents client input; `response` sends data to the
    client.
-   `writeHead()` sends status and headers.
-   `write()` sends response content.
-   `end()` completes the response.
-   `fs` handles file-system operations.
-   `path` helps construct and resolve file paths.
-   `url` helps parse request URLs.
-   Static servers return files and should restrict access to the
    intended public directory.
-   Prefer asynchronous file operations in request handlers.
-   `nodemon` restarts the app automatically when source files change.

