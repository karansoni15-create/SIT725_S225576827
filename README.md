# SIT725 Applied Software Engineering (Deakin University)

Weekly practical tasks for SIT725, building up from a static Express server to a MongoDB-backed MVC app with tests and real-time messaging.

| Folder | Task | Stack |
|---|---|---|
| `1.3  P` | First Express server serving a static page | Node.js, Express |
| `2.2 p` | Express server with client-side script | Node.js, Express |
| `3.2 p` | Book catalogue with JSON data and image uploads | Express, Multer |
| `4.2 p` | Book catalogue backed by MongoDB | Express, Mongoose, dotenv |
| `5.2 p` | Routes, controllers and services (MVC structure) | Express |
| `5.3c` | MVC with a MongoDB database and seed script | Express, Mongoose, CORS |
| `5.4D` | Extended MVC and database task | Express, Mongoose, CORS |
| `6.2c` | Automated tests for an Express app | Express, Mocha |
| `7.2 P` | Real-time messaging | Express, Socket.IO |

## Run a task

```bash
cd "5.3c"
npm install
npm start
```

Tasks that use MongoDB expect a local server on `mongodb://localhost:27017`.
