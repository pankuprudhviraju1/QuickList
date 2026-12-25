# QuickList

**Trace a task from a React form to an Express endpoint.** The client creates, lists and deletes tasks through a JSON API. The server stores tasks in memory, so each restart begins with an empty list.

[React client](client/src/App.jsx) · [Express routes](server/index.js)

## Architecture

```text
React + Axios client  →  Express REST API  →  in-memory task store
```

## Features

- Fetch and render tasks from the API
- Create non-empty tasks
- Delete tasks by ID
- CORS-enabled JSON API
- Separate client and server projects

## Run locally

Start the API from a fresh clone.

```bash
git clone https://github.com/pankuprudhviraju1/QuickList.git
cd QuickList
cd server
npm install
node index.js
```

In a second terminal, start from the repository root. To use the local server, set the API base URL in [App.jsx](client/src/App.jsx) to `http://localhost:3001`. The checked-in client points to a hosted API.

```bash
cd client
npm install
npm run dev
```

## Scope

Task data is intentionally stored in memory and resets whenever the server restarts. `mongoose` is present in the server manifest but is not wired into this version.

## Production roadmap

Move the API URL to an environment variable, persist tasks in MongoDB, validate request bodies, add update/completion states, return structured errors, and cover the API with automated tests.

---

[QuickList on GitHub](https://github.com/pankuprudhviraju1/QuickList) · [Prudhvi Raju Panku](https://github.com/pankuprudhviraju1) · [LinkedIn](https://www.linkedin.com/in/p-prudhvi-raju/)
