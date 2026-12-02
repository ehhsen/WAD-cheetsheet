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


