# Bug Report

## Issue 1: Hardcoded Database Credentials

Location:
backend/src/config/db.js

Problem:
Database credentials are hardcoded in the code.

Impact:
Security risk because credentials are exposed.

Fix:
Use environment variables (.env).


## Issue 2: Incorrect Proxy Configuration

Location:
frontend/package.json

Problem:
Proxy is set to http://backend:3001 which works only with Docker.

Impact:
When running locally, frontend cannot connect to backend.

Fix:
Change proxy to http://localhost:3001.


## Issue 3: Missing Input Validation

Location:
backend/src/routes/orders.js

Problem:
User inputs are not validated.

Impact:
Invalid data may be stored in database.

Fix:
Add validation checks before inserting.


## Issue 4: No Proper Error Handling

Location:
backend/src/index.js

Problem:
Database queries are not wrapped in try/catch.

Impact:
Server may crash on error.

Fix:
Add proper error handling.


## Issue 5: Potential SQL Injection Risk

Location:
backend SQL queries

Problem:
User input may be directly used in SQL queries.

Impact:
Database manipulation possible.

Fix:
Use parameterized queries.