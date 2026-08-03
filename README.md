<!-- hide -->
<div align="center">

# Getting Data from APIs for Beginners

![4Geeks Academy certified tutorial](https://img.shields.io/badge/4Geeks%20Academy-Certified%20tutorial-2563eb)
![Auto-graded with LearnPack](https://img.shields.io/badge/LearnPack-Auto--graded-2563eb)
[![Open in GitHub Codespaces](https://img.shields.io/badge/Open%20in-Codespaces-fb5a1f?logo=github&logoColor=white)](https://codespaces.new/?repo=4GeeksAcademy/getting-data-from-apis-for-beginners)

</div>

![Cover image of the tutorial Getting Data from APIs for Beginners by 4Geeks Academy, showing a friendly purple robot with a green speech bubble next to the tutorial title on a light gray background](https://raw.githubusercontent.com/4GeeksAcademy/getting-data-from-apis-for-beginners/main/.learn/preview.png)

_These instructions are also [available in Spanish](https://github.com/4GeeksAcademy/getting-data-from-apis-for-beginners/blob/HEAD/README.es.md)._

<!-- endhide -->

Getting Data from APIs for Beginners is a LearnPack tutorial with 11 steps: one welcome guide plus 10 auto-graded JavaScript exercises. In each one you complete an `async solve(baseUrl)` function that sends a real `GET` request to a local practice API and returns a value dug out of the JSON response. The API exposes three exercise endpoints — `/overview`, `/items` and `/items/:id` — and needs no API key, account or internet connection.

<!-- hide -->

## 📋 About this tutorial

- **Difficulty:** easy (`"difficulty": "easy"` in `learn.json`)
- **Estimated duration:** 8 hours
- **Language:** JavaScript (CommonJS, Node.js)
- **Topics:** JSON, REST API, `fetch`, HTTP, `GET` requests
- **Steps:** 11 folders in `exercises/` — 1 welcome + 10 graded exercises
- **Grading:** automatic and isolated (`"graded": true`, `"grading": "isolated"`), one `test.js` per exercise, run with Jest 29.7.0
- **Available in:** English and Spanish (each exercise ships `README.md` and `README.es.md`)
- **Requires:** nothing external — the practice API is a single Node.js file inside the repo

<!-- endhide -->

## 🎯 What will you learn?

The whole tutorial revolves around one question that never stops mattering: *the API answered, now how do I get the value I need out of that JSON?*

- Sending a `GET` request with `fetch()` and parsing the body with `await response.json()`.
- Reading a top-level value from the response object.
- Walking nested objects with **dot notation**, one property at a time.
- Reaching keys that dot notation cannot touch with **bracket notation** — the practice API deliberately ships keys with a dash (`"api-version"`) and keys with a space (`"full name"`).
- Indexing arrays, and picking the right object out of an array of objects.
- Combining object properties, array indexes and bracket notation in a single path.
- Telling a **collection** endpoint (`/items`, returns a list plus a count) from a **detail** endpoint (`/items/2`, returns one resource) and choosing the right one for the question asked.
- Returning the correct **type**: the tests compare with strict equality, so a string `"30"` is not the number `30`, and `"true"` is not the boolean `true`.
- Building URLs from the `baseUrl` argument your function receives instead of hardcoding a host and a port.

## 👀 What will you build?

You never build a UI here. You fill in one small function per exercise and the grader checks both the request you sent and the value you returned. These are the 11 steps, in order:

- **`00-welcome`** — how the tutorial works, the recommended workflow, and why hardcoding `http://localhost:3001` breaks your solution. Reading only, no test.
- **`01-first-get`** — your first `GET /overview` and a flat, top-level string.
- **`02-basic-dot-notation`** — a value buried a few objects deep inside the same response.
- **`03-basic-bracket-notation`** — a key that dot notation simply cannot express.
- **`04-arrays`** — reaching a specific number inside an array nested in the payload.
- **`05-array-of-objects`** — choosing the right element of an array, then reading a field of it.
- **`06-mixed-json-paths`** — arrays, objects and bracket notation combined in one path.
- **`07-get-by-id`** — the detail endpoint `GET /items/2` and a nested name inside it.
- **`08-list-count`** — the collection endpoint `GET /items` and the field that reports how many resources exist.
- **`09-first-item-title`** — `GET /items/1` and the title of that single resource.
- **`10-item-status`** — a boolean field, returned as an actual boolean.

Every graded folder contains the statement in both languages, an `app.js` with the function stub, the `test.js` that grades you, and a hidden reference solution.

## 🎓 What do you need before starting?

- Basic JavaScript: variables, functions, objects and arrays. Loops are not required.
- A working idea of `async` / `await`. You do not have to write the `async` keyword yourself — the stub in `app.js` is already an async function.
- Node.js. The included dev container runs Node 20 and forwards ports 3000 and 3001.
- The LearnPack CLI and its Node plugin, installed for you in Codespaces or in the dev container.
- Nothing else. No API key, no signup, no database, no `npm install` of third-party packages: the practice API is a single file built on Node's standard `http` module, and `package.json` declares no dependencies.

## ✅ How does the automatic grading work?

Grading is declared as `isolated` in `learn.json`, which means each exercise is graded on its own by its own `test.js`. 10 of the 11 folders have one — `00-welcome` is a reading step and has no test. All of them run through the shared helpers in `tests/shared/api-test-utils.js`, and the mechanics are worth understanding because they explain most failed attempts:

1. The test starts **its own instance** of the practice API on a random free port, and passes that address to your function as `baseUrl`. This is exactly why a hardcoded host and port fails: the port changes on every run.

2. It swaps `global.fetch` for a wrapper that records the method and path of every request you make. If your runtime has no native `fetch`, it installs a polyfill built on Node's `http` module, so your code can call `fetch` either way.

3. It asserts that the specific request the exercise asks for actually happened, and the failure message says so out loud: *"This exercise requires a real GET request to /items/2."* Returning the right answer without calling the API does not pass.

4. It compares what you returned using strict equality (`!==`). Type and letter case both count: `"api is ready"` is not `"API is ready"`, and the number `2` is not the string `"2"`.

5. When the value is wrong, the message prints both what was expected and what you returned, so compare them character by character before rewriting your JSON path. The extra *negative checks* declared in each test run only after that comparison, so this is the message you will normally see.

The shared helper also asserts that `app.js` still exports a function, so the `module.exports = solve;` line at the bottom of the file must stay untouched.

## 💡 What mistakes should you avoid?

- **Printing instead of returning.** `console.log()` produces no grade. The test reads the value that `solve(baseUrl)` *returns*.
- **Hardcoding the host.** `http://localhost:3001` or `127.0.0.1:3001` will not match the random port the grader uses. Always build the URL from `baseUrl`.
- **Hardcoding the answer.** Returning `"API is ready"` as a literal fails, because the request log shows you never called the endpoint.
- **Returning the wrong type.** Exercise `04` expects the number `30`, `08` expects the number `2`, and `10` expects the boolean `true`. Quoting them turns them into different values.
- **Forgetting `await response.json()`.** Returning the `Response` object, or a Promise, is not the same as returning the value inside it.
- **Using dot notation on a key with a dash.** `meta.api-version` is parsed as a subtraction, not as a property. Keys with dashes or spaces need brackets.
- **Calling the wrong resource.** `/items` and `/items/1` and `/items/2` return different shapes and different data. Read the statement before choosing.
- **Editing below the line.** The comment in `app.js` marks where your code stops; removing the export breaks the test before it even runs.

## ❓ Frequently asked questions

### Do I need an API key or an internet connection to do these exercises?

No. The API lives inside the repository, in `api/server.js`. It requires no authentication, no token and no third-party service. It is also deterministic: it rebuilds the same two items every time the process starts, so the expected results never drift.

### Do I have to run `npm run api` for the tests to pass?

No. Each test boots its own copy of the API on a free port and hands you that address. `npm run api` starts a standalone server on `http://127.0.0.1:3001` so you can *explore* the endpoints in your browser, in Postman or in Thunder Client while you figure out the JSON path. In VS Code and Codespaces a task named "Start local API" launches it automatically when the folder opens.

### What is the difference between dot notation and bracket notation?

Dot notation (`response.user.profile`) only works when the key is a valid identifier: letters, digits, `_` and `$`, and it cannot start with a digit. Bracket notation (`response.meta["api-version"]`) takes any string, which makes it the only option for keys containing dashes, spaces or other symbols. It is also what you use when the key is stored in a variable.

### My value looks correct but the test still fails. Why?

Three usual suspects. First, the type: `!==` treats `"2"` and `2` as different. Second, letter case: `"api is ready"` is not `"API is ready"`. Third, the request itself: if you did not send the exact method and path the exercise expects, the assertion fails before your value is even compared, and the message spells out the method and the path it was waiting for.

### What data does the practice API return?

`GET /overview` returns a message, a nested user profile, a `meta` block with the dashed and spaced keys, and a `data` object holding a list of results and a list of orders. `GET /items` returns the collection plus its count. `GET /items/:id` returns a single item wrapped in `data`. There is also a `GET /health` endpoint that answers `{ "ok": true }`. Sending any other method to `/items` or `/items/:id` replies `405`; an unknown id replies `404` with an explanatory message, and anything the server does not recognise replies `404` too.

### Can I use axios or another HTTP client instead of `fetch`?

Stick with `fetch`. The grader tracks requests by wrapping the global `fetch` function, so a client that talks to Node's `http` module directly is invisible to it, and the assertion demanding a real `GET` request fails even when your returned value is correct.

<!-- hide -->

## 📝 Related tutorials

- [Javascript Beginner Tutorial (interactive)](https://4geeks.com/en/interactive-exercise/javascript-beginner-exercises) — the syntax foundation this tutorial assumes.
- [Practice Javascript Functions Tutorial](https://4geeks.com/en/interactive-exercise/javascript-functions-exercises-tutorial) — arguments and return values, which is what `solve(baseUrl)` is all about.
- [Learn Javascript Arrays and Loops Interactive](https://4geeks.com/en/interactive-exercise/javascript-array-loops-exercises) — deeper practice with the array access you use here.
- [Master Javascript Practicing](https://4geeks.com/en/interactive-exercise/master-javascript-exercises) — the next step once JSON navigation feels easy.

## 🚀 How to start

1. Open the repository in [GitHub Codespaces](https://codespaces.new/?repo=4GeeksAcademy/getting-data-from-apis-for-beginners) or in [Gitpod](https://gitpod.io#https://github.com/4GeeksAcademy/getting-data-from-apis-for-beginners.git).

2. Wait for the container to finish setting up. It installs Jest 29.7.0, LearnPack 5.0.13 and the `@learnpack/node` 1.1.15 plugin.

3. LearnPack usually opens on its own. If it does not, run this from the folder that contains `learn.json`:

    ```bash
    learnpack start
    ```

4. Optionally start the standalone API in a second terminal so you can inspect the responses by hand:

    ```bash
    npm run api
    ```

5. Open `exercises/01-first-get/app.js`, complete the `solve` function, and run the test from the LearnPack panel.

> 💡 If Codespaces answers `bash: learnpack: command not found`, rebuild the container so `.devcontainer` runs its setup, or install the tooling manually with `npm run setup:learnpack`.

## 💻 Local installation

1. Make sure you have Node.js 18 or newer, because the exercises call the global `fetch`. The dev container uses Node 20, which is the safest reference.

2. Install LearnPack and its Node plugin globally:

    ```bash
    npm install -g @learnpack/learnpack@5.0.13 && learnpack plugins:install @learnpack/node@1.1.15
    ```

3. Clone the repository and start the tutorial from its root:

    ```bash
    git clone https://github.com/4GeeksAcademy/getting-data-from-apis-for-beginners.git
    cd getting-data-from-apis-for-beginners
    learnpack start
    ```

4. In a second terminal, start the practice API on port 3001:

    ```bash
    npm run api
    ```

5. To run a single test directly with Jest (the package declares no local dependencies, so Jest must be installed globally):

    ```bash
    npm run test:sample
    ```

> 💡 On a cloud environment, do not assume `localhost` points at the API from your own machine. Use the forwarded URL the environment gives you.

## 📚 How the exercises are organized

- `exercises/` — 11 numbered folders, from `00-welcome` to `10-item-status`.
- Each graded folder holds `README.md` and `README.es.md` (the statement), `app.js` (where you write), `test.js` (the grader) and `solution.hide.js` (the reference solution, hidden by LearnPack).
- `00-welcome/` holds only the two READMEs, because there is nothing to grade yet.
- [`api/server.js`](https://github.com/4GeeksAcademy/getting-data-from-apis-for-beginners/blob/HEAD/api/server.js) — the practice API, written with Node's `http` module and no dependencies.
- [`tests/shared/api-test-utils.js`](https://github.com/4GeeksAcademy/getting-data-from-apis-for-beginners/blob/HEAD/tests/shared/api-test-utils.js) — the shared helpers behind the grading: `runExercise` and `assertRequestMade` (plus `assertRequestSequence`, available for multi-step checks).
- [`learn.json`](https://github.com/4GeeksAcademy/getting-data-from-apis-for-beginners/blob/HEAD/learn.json) — the LearnPack configuration: title, duration, difficulty, technologies and grading mode.
- `.github/workflows/learnpack-audit.yml` — a GitHub Action that runs `learnpack audit` on every push and pull request to `main`.

## 🤝 Contributors

Created by [@ehiber](https://github.com/ehiber) and [other contributors](https://github.com/4GeeksAcademy/getting-data-from-apis-for-beginners/graphs/contributors).

This and many other projects are built by students as part of the [career programs](https://4geeksacademy.com/compare-programs) at [4Geeks Academy](https://4geeksacademy.com/).

<!-- endhide -->
