**3ISA - Laboratory Activity #3: Authentication API with JWT**

In this project, we will build a simple authentication system using Express.js, MySQL, and JWT (JSON Web Tokens). The system allows users to sign up, log in, view their profile, and securely log out through token revocation. This activity demonstrates project structuring, database integration, and API security with middleware.

**Step 1: Setup Database**  
Create a new database in MySQL named `lab_auth`. Inside it, create the tables: <br>
`1. users (id, username, password, created_at)` <br>
`2. revoked_tokens (id, token, revoked_at)`  

Verify the tables using **phpMyAdmin or MySQL CLI.**

**Step 2: Install Dependencies**  
Install the required packages:  
`npm install express cors bcryptjs jsonwebtoken mysql2 uuid`  

**Step 3: Project Structure**  
Create the following files and folders:  
a) `env – store MySQL credentials and JWT secret/expiry`  
b) `server.js – main server entry point`  
c) `controllers/ – contains authentication logic (signup, login, logout, profile)`  
d) `routes/ – defines endpoints for user actions`  
e) `middleware/ – JWT validation and token revocation checks`  

**Step 4: Build Controllers**    
Following clean project structure, create:
- `authController.js – handles signup, login, logout, and profile retrieval.`  

**Step 5:Define Routes**  
Create routes under routes/ and connect them in server.js:
- `POST /api/auth/signup → Register new user`
- `POST /api/auth/login → Authenticate & receive JWT`
- `GET /api/auth/profile → View profile (with valid token)`
- `POST /api/auth/logout → Revoke token`

**Step 6: Test in Postman**
Perform the full authentication cycle:
= `Signup → Create a new user.`
- `Login → Receive a valid JWT.`
- `Profile → View authenticated user details using the JWT.`
- `Logout → Revoke the token; it can no longer be used.`
