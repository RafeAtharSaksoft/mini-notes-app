# Mini Notes Backend

Minimal Express server for the Mini Notes App.

## Prerequisites

- Node.js >= 18

## Running

```bash
cd backend
npm install
npm start
```

The server listens on port 3000 by default. Override with the `PORT` environment variable:

```bash
PORT=8080 npm start
```

## Health check

```bash
curl http://localhost:3000/health
# {"status":"ok"}
```

## Tests

```bash
npm test
```
