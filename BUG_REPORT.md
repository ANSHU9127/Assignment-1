# Bug Report

## Issue 1: Hardcoded Database Credentials

Location:
backend/src/config/db.js

Problem:
Database credentials are hardcoded in the source code.

Impact:
This is a security vulnerability because sensitive data is exposed.

Fix:
Move credentials to environment variables using a .env file.


## Issue 2: Incorrect Proxy Configuration

Location:
frontend/package.json

Problem:
Proxy is set to http://backend:3001 which only works with Docker.

Impact:
When running locally, the frontend cannot connect to the backend API.

Fix:
Change proxy to http://localhost:3001.


## Issue 3: Missing Input Validation

Location:
backend/src/routes/orders.js

Problem:
User input such as quantity or product ID is not validated.

Impact:
Invalid or malicious data may enter the database.

Fix:
Add validation checks before processing the request.


## Issue 4: No Proper Error Handling

Location:
backend/src/index.js

Problem:
Database queries do not consistently use try/catch blocks.

Impact:
Server may crash when a query fails.

Fix:
Add proper error handling and return clear error responses.


## Issue 5: Potential SQL Injection Risk

Location:
backend API queries

Problem:
User input may be directly inserted into SQL queries.

Impact:
Attackers could manipulate the database.

Fix:
Use parameterized queries with placeholders.