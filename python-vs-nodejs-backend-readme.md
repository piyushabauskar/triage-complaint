# Python Backend Concepts --- A Node.js Developer's Reference

A practical guide to understanding Python backend development by
comparing it with a familiar Node.js + Express stack.

------------------------------------------------------------------------

## 1. Big picture: Python vs JavaScript

Python and JavaScript are programming languages. To execute programs,
each needs an execution environment.

  -----------------------------------------------------------------------
  Concept                 JavaScript ecosystem    Python ecosystem
  ----------------------- ----------------------- -----------------------
  Language                JavaScript              Python

  Common runtime /        Node.js                 CPython
  implementation                                  

  Execution engine        V8 (used by Node.js)    CPython interpreter /
                                                  bytecode evaluation

  Web framework           Express.js              FastAPI

  Typical web server      Node.js built-in HTTP   Uvicorn (ASGI server)
                          server                  

  Async coordination      Node.js event loop      `asyncio` event loop

  HTTP client             `fetch`, Axios          `requests`, HTTPX
  -----------------------------------------------------------------------

**Core equivalence:** Node.js is a JavaScript runtime; CPython is the
standard and most widely used Python implementation/runtime.

### Why does Node.js feel more separate?

JavaScript became popular first in browsers. Node.js made it possible to
execute JavaScript outside the browser and supplied server-side APIs
such as filesystem and networking APIs.

Python was already a general-purpose language with a commonly used
interpreter/runtime. Installing Python normally gives you the `python`
command, so developers do not usually install a separate product called
"Python.js" or similar.

CPython is not the only Python implementation. PyPy is another example.

------------------------------------------------------------------------

## 2. Runtime, framework, and web server are different things

These components have different responsibilities:

-   **Runtime / interpreter:** Executes your program.
-   **Web framework:** Helps you define routes, request handling,
    validation, and application behavior.
-   **Web server:** Listens for network connections, receives HTTP
    requests, and communicates with the application.

### Python web application

``` text
Python runtime (commonly CPython)
          |
       FastAPI
          |
       Uvicorn
```

More precisely, Uvicorn is an ASGI server that hosts the FastAPI
application. The ASGI interface connects the server and application.

### Node.js web application

``` text
Node.js runtime (includes V8 and Node APIs)
          |
       Express
          |
Node.js built-in HTTP server
```

In a typical Express application, `app.listen()` uses Node's HTTP server
capabilities. Node.js itself provides both the JavaScript runtime
environment and the APIs used to create the HTTP server.

### Important comparison

  Python               Node.js
  -------------------- ----------------------------------------
  CPython              Node.js
  FastAPI              Express.js
  Uvicorn              Closest comparison: Node's HTTP server
  `uvicorn main:app`   `node server.js`

Uvicorn is **not** the Python equivalent of Node.js. It is a web server,
not a language runtime.

------------------------------------------------------------------------

## 3. What is Uvicorn?

Uvicorn is an **ASGI (Asynchronous Server Gateway Interface) server**.
It can serve ASGI applications such as FastAPI.

Example FastAPI application:

``` python
# main.py
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
async def home():
    return {"message": "Hello World"}
```

Start it with:

``` bash
uvicorn main:app --reload
```

Meaning:

-   `uvicorn`: Run the Uvicorn server.
-   `main`: Import the Python module `main.py`.
-   `app`: Find the FastAPI object named `app` inside that module.
-   `--reload`: Restart the development server when code changes.

Uvicorn listens for HTTP connections, translates incoming requests into
the ASGI interface, and passes them to FastAPI. FastAPI produces a
response, which Uvicorn sends back to the client.

### Node.js comparison

``` javascript
const express = require("express");

const app = express();

app.get("/", (req, res) => {
  res.json({ message: "Hello World" });
});

app.listen(8000);
```

Here, `app.listen(8000)` starts listening for HTTP requests using Node's
HTTP server functionality.

------------------------------------------------------------------------

## 4. Event loops: Node.js and Python

Both ecosystems support event-driven asynchronous programming.

-   Node.js has an event loop integrated into its runtime.
-   Python commonly uses the `asyncio` library, which provides an event
    loop for running and coordinating coroutines.
-   Frameworks and servers such as Uvicorn manage asynchronous execution
    for web applications. You normally do not start a separate event
    loop manually inside a FastAPI endpoint.

  Concept                Node.js              Python
  ---------------------- -------------------- ----------------------
  Event loop             Node.js event loop   `asyncio` event loop
  Async function         `async function`     `async def`
  Await                  `await`              `await`
  Run concurrent tasks   `Promise.all()`      `asyncio.gather()`
  Non-blocking sleep     Timer / Promise      `asyncio.sleep()`

### Python example

``` python
import asyncio

async def task_a():
    print("A started")
    await asyncio.sleep(3)
    print("A completed")

async def task_b():
    print("B started")
    await asyncio.sleep(1)
    print("B completed")

async def main():
    await asyncio.gather(task_a(), task_b())

asyncio.run(main())
```

Possible output:

``` text
A started
B started
B completed
A completed
```

Both tasks are scheduled concurrently. Their waits overlap, so the total
duration is approximately three seconds, not four, assuming normal
scheduling and no other delays.

### Node.js equivalent

``` javascript
async function taskA() {
  console.log("A started");
  await new Promise(resolve => setTimeout(resolve, 3000));
  console.log("A completed");
}

async function taskB() {
  console.log("B started");
  await new Promise(resolve => setTimeout(resolve, 1000));
  console.log("B completed");
}

async function main() {
  await Promise.all([taskA(), taskB()]);
}

main();
```

The high-level idea is similar: while one operation is waiting
asynchronously, the runtime can make progress on other work.

------------------------------------------------------------------------

## 5. What does `async def` actually mean?

In Python:

``` python
async def fetch_data():
    return "Hello"
```

This defines a **coroutine function**.

Calling it does not immediately run its body to completion:

``` python
result = fetch_data()
print(result)  # A coroutine object, not "Hello"
```

To execute and obtain its result from another coroutine, use `await`:

``` python
result = await fetch_data()
```

At the top level of a standalone script, a common entry point is:

``` python
import asyncio

async def main():
    result = await fetch_data()
    print(result)

asyncio.run(main())
```

In a FastAPI endpoint, the framework/server manages the asynchronous
execution, so you do not call `asyncio.run()` inside the endpoint.

### Key point

`async def` does **not** automatically make every operation inside the
function non-blocking. It makes the function a coroutine function. The
operations it performs still matter.

------------------------------------------------------------------------

## 6. What does "yield control" mean?

**Yielding control means a coroutine suspends so the event loop can run
other ready work.**

For example:

``` python
import asyncio

async def task_a():
    print("Task A started")
    await asyncio.sleep(3)
    print("Task A completed")

async def task_b():
    print("Task B started")
    await asyncio.sleep(1)
    print("Task B completed")

async def main():
    await asyncio.gather(task_a(), task_b())

asyncio.run(main())
```

What happens:

1.  Task A starts.
2.  Task A reaches `await asyncio.sleep(3)` and suspends while its timer
    is pending.
3.  The event loop can run Task B.
4.  Task B also suspends while its timer is pending.
5.  Task B's one-second wait completes, so it resumes and finishes.
6.  Task A resumes after its three-second wait and finishes.

Task A is not destroyed or restarted. Its coroutine state is retained,
and it resumes after the awaited operation is ready.

### A nuance about `await`

`await` is a potential suspension point, not a guarantee that the event
loop switches tasks every time. If the awaited operation is already
complete, execution may continue without a meaningful pause.

------------------------------------------------------------------------

## 7. Blocking vs non-blocking operations

Compare these two examples.

### Blocking sleep

``` python
import time

async def fetch_data():
    time.sleep(5)  # Blocks the thread
    return "Data fetched"
```

Even though the function uses `async def`, `time.sleep(5)` blocks the
thread running the event loop. During that time, other coroutines on
that same event loop cannot run.

### Non-blocking asynchronous sleep

``` python
import asyncio

async def fetch_data():
    await asyncio.sleep(5)  # Suspends this coroutine
    return "Data fetched"
```

`asyncio.sleep()` suspends the current coroutine while the timer is
pending. The event loop can run other ready tasks.

### Remember

-   `async def`: Defines a coroutine function.
-   `await`: Waits for an awaitable and may suspend the current
    coroutine.
-   `time.sleep()`: Blocking sleep.
-   `await asyncio.sleep()`: Non-blocking asynchronous sleep.

The same principle applies to network and database operations: use
async-compatible libraries and await their operations if you want them
to cooperate with the event loop.

------------------------------------------------------------------------

## 8. `requests` vs `httpx.AsyncClient`

Both libraries make HTTP requests, but their execution models differ.

### `requests`: synchronous HTTP client

``` python
import requests

def fetch_data():
    response = requests.get("https://api.example.com/users")
    return response.json()
```

The function waits for the HTTP response before continuing. In a normal
synchronous call, the thread is blocked while waiting.

### HTTPX: asynchronous HTTP client

``` python
import asyncio
import httpx

async def fetch_data(client):
    response = await client.get("https://api.example.com/users")
    response.raise_for_status()
    return response.json()

async def main():
    async with httpx.AsyncClient() as client:
        results = await asyncio.gather(
            fetch_data(client),
            fetch_data(client),
            fetch_data(client),
        )
        print(results)

asyncio.run(main())
```

When an HTTPX async request is waiting for network I/O, its coroutine
can suspend, allowing the event loop to run other tasks.

### Comparison

  -----------------------------------------------------------------------
  Feature                 `requests`              `httpx.AsyncClient`
  ----------------------- ----------------------- -----------------------
  API style               Synchronous             Asynchronous

  Use with `await`        No                      Yes

  Waiting behavior        Blocks the calling      Can suspend the
                          thread                  coroutine during
                                                  network I/O

  Connection reuse        `requests.Session`      Reuse an `AsyncClient`

  Concurrent async        Not directly            Works with
  requests                                        `asyncio.gather()`

  HTTP/2                  Not natively supported  Supported when
                                                  configured and
                                                  dependencies are
                                                  installed
  -----------------------------------------------------------------------

### A note about performance

If five independent requests each take about two seconds, running them
sequentially may take around ten seconds. Running them concurrently may
take around two seconds, plus overhead, if the remote services and
network allow it.

Async does not make an individual server response arrive faster. It
helps your application use waiting time productively.

------------------------------------------------------------------------

## 9. Using HTTP clients in FastAPI

This endpoint is declared with `async def`, but it uses the synchronous
`requests` library:

``` python
import requests
from fastapi import FastAPI

app = FastAPI()

@app.get("/data")
async def get_data():
    response = requests.get("https://api.example.com/data")
    return response.json()
```

The synchronous HTTP call blocks the event-loop thread while waiting.
That can prevent the event loop from processing other work during the
wait.

An asynchronous version:

``` python
import httpx
from fastapi import FastAPI

app = FastAPI()

@app.get("/data")
async def get_data():
    async with httpx.AsyncClient() as client:
        response = await client.get("https://api.example.com/data")
        response.raise_for_status()
        return response.json()
```

For production applications, consider creating and reusing an
`AsyncClient` in FastAPI's lifespan rather than creating a new client
for every request. Reuse enables connection pooling and avoids repeated
connection setup.

If you must call a blocking library from an async endpoint, move that
blocking work off the event-loop thread (for example, with an
appropriate thread-pool helper) or use a synchronous endpoint where
appropriate.

------------------------------------------------------------------------

## 10. Common misconceptions to avoid

1.  **"Uvicorn is the Python runtime."**\
    Incorrect. CPython is the common Python implementation/runtime.
    Uvicorn is an ASGI web server.

2.  **"FastAPI is the equivalent of Uvicorn."**\
    Incorrect. FastAPI is a web framework; Uvicorn is the server that
    hosts it.

3.  **"`async def` makes all code asynchronous."**\
    Incorrect. Blocking calls inside an async function can still block
    the event-loop thread.

4.  **"Every `await` always switches to another task."**\
    Not necessarily. An awaited operation may already be complete.

5.  **"Async makes one HTTP request faster."**\
    Not inherently. Async helps an application handle other work while
    that request is waiting.

6.  **"`asyncio.gather()` creates multiple CPU cores or threads."**\
    No. It schedules awaitable tasks concurrently on the event loop.
    CPU-bound work generally needs a process pool, thread pool
    (depending on the workload), or another suitable execution strategy.

------------------------------------------------------------------------

## 11. Quick revision sheet

  -----------------------------------------------------------------------
  Term                                Remember it as
  ----------------------------------- -----------------------------------
  CPython                             Common Python
                                      implementation/runtime

  Node.js                             JavaScript runtime

  FastAPI                             Python web framework, comparable to
                                      Express

  Express                             Node.js web framework

  Uvicorn                             ASGI server for FastAPI

  `asyncio`                           Python library for asynchronous
                                      programming and event-loop
                                      coordination

  Event loop                          Coordinates ready asynchronous
                                      tasks

  Coroutine                           An awaitable unit of asynchronous
                                      execution

  `async def`                         Defines a coroutine function

  `await`                             Waits for an awaitable; may suspend
                                      the current coroutine

  Yield control                       Suspend one coroutine so other work
                                      can run

  Blocking I/O                        Holds up the calling thread while
                                      waiting

  `requests`                          Synchronous HTTP client

  `httpx.AsyncClient`                 Asynchronous HTTP client

  `asyncio.gather()`                  Runs multiple awaitables
                                      concurrently
  -----------------------------------------------------------------------

### The mental model

``` text
PYTHON
CPython → FastAPI → Uvicorn
             |
         asyncio event loop
             |
     async/await + HTTPX

NODE.JS
Node.js runtime → Express
       |
   Node event loop
       |
 async/await + fetch/Axios
```

This is a conceptual comparison, not a claim that every component has
exactly the same internal architecture.

------------------------------------------------------------------------

## 12. Practice questions

Try answering these without looking at the sections above:

1.  What is the difference between CPython and Uvicorn?
2.  Why does a typical Express application not need a separate server
    package like Uvicorn?
3.  What does `async def` return when you call it?
4.  What does it mean for a coroutine to yield control?
5.  Why can `time.sleep()` block other coroutines even inside an
    `async def` function?
6.  Why is `await asyncio.sleep()` different from `time.sleep()`?
7.  Why is `httpx.AsyncClient` a better fit than `requests` in an async
    FastAPI endpoint?
8.  Does async make an individual HTTP request faster?
9.  What does `asyncio.gather()` do?
10. Why is reusing an HTTPX `AsyncClient` useful in a production
    service?

------------------------------------------------------------------------

**One-sentence takeaway:** CPython executes Python code, FastAPI defines
the web application, Uvicorn serves it over HTTP, and `asyncio`
coordinates asynchronous coroutines so the application can make progress
while operations such as network requests are waiting.
