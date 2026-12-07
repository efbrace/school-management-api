# School Management API

A REST API for managing the main records of a school: students, teachers, classes and subjects. Data is stored in JSON files, so there is no database to set up.

## Features
- Full CRUD for students, teachers, classes and subjects
- Fetch a single record by id
- Unique ids generated with UUID
- JSON file storage with async read and write helpers

## Tech stack
Node.js, Express 5, UUID, JSON file storage

## Getting started
```bash
git clone https://github.com/efbrace/school-management-api.git
cd school-management-api
npm install
node app.js
```
The server runs on port 6000.

## Endpoints
Each resource has the same five routes.

| Method | Path | Description |
|---|---|---|
| GET | `/students` | List all |
| GET | `/students/:id` | Get one |
| POST | `/students` | Create |
| PUT | `/students/:id` | Update |
| DELETE | `/students/:id` | Delete |

The same routes exist for `/teachers`, `/classes` and `/subjects`.

## Project structure
```
data/      students.json, teachers.json, classes.json, subjects.json
routes/    one router per resource
utils/     file read and write helpers
```