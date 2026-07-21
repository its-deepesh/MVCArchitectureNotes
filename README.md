# Full Stack Internship - Day 17

# 1. MVC Architecture

## What is MVC?

MVC stands for:

- **Model** → Handles data
- **View** → What the user sees (Frontend)
- **Controller** → Handles requests and responses

### Restaurant Example

| Restaurant | Code | Responsibility |
|------------|------|---------------|
| Door | Route | Directs request |
| Waiter | Controller | Takes request & returns response |
| Kitchen | Model | Handles data |
| Plate | View | Displays output |

### Flow

User Request

↓

Route

↓

Controller

↓

Model

↓

Database/File

↓

Controller

↓

Response (JSON)

### Important Rule

- Controller knows `req` and `res`
- Model knows only data
- Model should never send responses.
- Controller should never directly manage data storage.

---

# 2. Backend & APIs

## Backend

Backend is the server-side application that processes requests and returns responses.

## Frontend

The visible part of the application that users interact with.

## API

API (Application Programming Interface) allows frontend and backend to communicate.

Example

Frontend

↓

API Request

↓

Backend

↓

Response

---

## Four Important Terms

### Request

Client asks for something.

### Response

Server sends back data.

### Status Code

Shows request result.

| Code | Meaning |
|------|---------|
|200|Success|
|201|Created|
|404|Not Found|
|500|Internal Server Error|

### JSON

Common language used for exchanging data.

---

# Why Postman?

Browser only performs **GET** requests easily.

Postman can test:

- GET
- POST
- PUT
- PATCH
- DELETE

Much easier for backend development.

---

# API Flow

Browser

↓

Route

↓

Controller

↓

Model

↓

Data

↓

JSON Response

↓

Browser

---

# 3. JavaScript Revision

## Object

Stores key-value pairs.

```js
const student = {
    name: "Rahul",
    marks: 92
}
```

Access

```js
student.name
```

---

## Array

Collection of multiple values.

```js
const students = [
    {name:"Rahul"},
    {name:"Aman"},
    {name:"Riya"}
]
```

---

# Array Methods

## forEach()

Loop through every element.

Returns nothing.

---

## map()

Creates a new array.

---

## filter()

Returns matching elements.

---

## find()

Returns first matching element.

---

## some()

Returns true if at least one element matches.

---

## every()

Returns true only if every element matches.

---

## sort()

Sorts the array.

---

## reduce()

Returns a single value.

Example:

```js
const sum = arr.reduce((a,b)=>a+b)
```

---

## Easy Trick

Need...

- Many items → map(), filter()
- One item → find()
- One value → reduce()
- True/False → some(), every()
- Nothing → forEach()

---

# 4. Error Handling

Errors can happen because of:

- Missing files
- Wrong input
- Server issues

Always handle them properly.

---

## try...catch

```js
try{

}
catch(err){

}
```

### Rules

- Never crash the server.
- Always return a response.

---

# Common Status Codes

| Code | Meaning |
|------|---------|
|200|OK|
|201|Created|
|400|Bad Request|
|401|Unauthorized|
|404|Not Found|
|500|Server Error|

Never return **200** for an error.

---

# 5. Backend Revision

## Folder Structure

### routes/

Maps URLs.

---

### controllers/

Handles request & response.

---

### models/

Works with database/files.

---

### middleware/

Runs before routes.

Used for:

- Authentication
- Validation
- Logging

---

## Middleware Order

```js
app.use(express.json())

app.use(logger)

app.use("/api",routes)
```

Order matters.

Always place `express.json()` before routes.

Otherwise `req.body` becomes undefined.

---

## Five Important Backend Terms

### req

Incoming request.

### res

Outgoing response.

### route

Endpoint path.

### controller

Processes request.

### model

Handles data.

---

# Backend Flow

Request

↓

Route

↓

Controller

↓

Model

↓

Database

↓

Controller

↓

JSON Response

---

# 6. Git & GitHub

## Git

Version control system.

Lives on your computer.

---

## GitHub

Online platform to store Git repositories.

---

# Basic Workflow

```bash
git init

git remote add origin <repo>

git add .

git commit -m "message"

git push origin main
```

---

# Useful Commands

## git status

Shows current changes.

---

## git clone

Copies repository.

```bash
git clone <url>
```

---

# Good Commit Messages

❌ update

❌ final

✅ Added login page

✅ Fixed navbar bug

✅ Added authentication middleware

Write clear commit messages.

---

# 7. Same-Origin vs Cross-Origin

## Origin

Origin consists of:

- Protocol
- Domain
- Port

All three must match.

---

## Same Origin

Everything matches.

Browser allows request.

---

## Cross Origin

One value changes.

Browser blocks request.

---

# Why Browser Blocks?

Security.

Prevents malicious websites from accessing your data.

---

# CORS

Cross-Origin Resource Sharing.

Allows frontend to access backend.

Install

```bash
npm install cors
```

Usage

```js
const cors = require("cors")

app.use(cors())
```

Specific origin

```js
app.use(cors({
    origin:"https://myapp.com"
}))
```

---

# Summary

Backend Flow

```
Client

↓

Route

↓

Controller

↓

Model

↓

Database

↓

Controller

↓

Response
```

MVC

```
Route

↓

Controller

↓

Model

↓

Data
```

Git Workflow

```
git add .

↓

git commit

↓

git push
```

CORS

```
Frontend

↓

Backend

↓

Browser checks CORS

↓

Allowed → Response

Blocked → Error
```

---
Backend interview one-liner:

> A request comes to the route, the route sends it to the controller, the controller asks the model for data, the model returns the data, and the controller sends a JSON response with an appropriate status code.
