## Documentation of Individual Contribution: User Authentication & Profile Management (End-to-End)

### Overview
This documentation describes the implementation of the user authentication and profile management feature, realized end-to-end (frontend, backend, and database). The feature includes user registration, login/logout, profile viewing and editing, and account deletion. The documentation covers the architecture, main components, and the communication between frontend and backend, as well as the connection to the database.

---

## Frontend


The frontend is implemented with React (Next.js) and TypeScript. The main components for authentication and profile management are:

- **AuthContext**: Provides authentication state (`isLoggedIn`) and methods (`checkLogin`, `setIsLoggedIn`) globally via React Context. It checks login status by calling the backend and updates the UI accordingly.
- **ProfileTemplate**: The main template for the profile page. It fetches the user profile from the backend, handles loading and error states, and manages edit and delete actions. It conditionally renders either the profile view or the profile editor.
- **ProfileView**: Displays user profile information (username, email, user ID, creation and update timestamps). Provides buttons for editing the profile, logging out, and deleting the account. Handles confirmation for account deletion.
- **ProfileEditor**: Allows the user to update their username, email, and password. Validates input, only sends changed fields, and requires the current password for any update. Shows notifications for success or error.
- **useAuthForm (React Hook)**: Central form logic for authentication and profile forms. Handles field state, validation, and submission. Provides live feedback to users (e.g., password complexity, email format, username rules) and prevents form submission until all fields are valid. This reduces the number of invalid/bad requests sent to the backend and improves user experience by showing validation errors in real time. For example, the password field enforces complexity requirements (length, special characters, etc.) and the email/username fields check for correct format before allowing submission.
- **Services (authService.ts)**: Contains functions to communicate with the backend API (register, login, logout, get profile, update profile, delete user, check username/email availability).

**Frontend-Backend Communication:**
- All authentication-related requests are sent to the backend via HTTP (fetch/REST API). For protected routes, cookies (with JWT) are used for authentication. The frontend expects JSON responses and handles errors and success messages accordingly.

---

## Backend

The backend is implemented with Express.js and TypeScript. The main components are:

- **authRoutes.ts**: Defines all authentication-related API endpoints (register, login, check username/email, get profile, update profile, delete account, logout, check login validity). Uses validation middleware for request bodies.
- **authController.ts**: Contains the controller functions for each route. Handles request validation, calls the service layer, manages cookies (for JWT), and formats responses. Handles errors and validation issues.
- **authService.ts**: Implements the business logic for authentication and profile management. Handles user registration, login (with password hashing and JWT creation), profile retrieval, profile updates (with password verification and field change detection), and account deletion. Checks for username/email availability and interacts with the database.
- **authMiddleware.ts**: Middleware to protect routes by verifying the JWT from cookies. If valid, attaches the user to the request; otherwise, returns an authentication error.
- **AppError**: Custom error class for consistent error handling.

**Backend-Frontend Communication:**
- The backend exposes a REST API. For authentication, it uses HTTP-only cookies to store JWT tokens. The frontend sends requests with credentials included. The backend validates the JWT on protected routes and returns user data or error messages as JSON.

---

## Database Integration

- The backend uses a relational database (e.g., PostgreSQL) accessed via a query builder/ORM. User data is stored in a `users` table with fields for ID, username, email, password (hashed), and timestamps.
- All user-related actions (registration, login, profile update, deletion) interact with the database via the service layer. Passwords are securely hashed using bcrypt.
- Username and email availability checks query the database for existing records.

---

## Backend Functions (API Endpoints)

- **POST /auth/register**: Registers a new user. Validates input, checks username/email availability, hashes the password, and stores the user in the database.
- **POST /auth/login**: Authenticates a user by username/email and password. On success, issues a JWT and sets it as an HTTP-only cookie.
- **POST /auth/check-username**: Checks if a username is available.
- **POST /auth/check-email**: Checks if an email is available.
- **GET /auth/profile**: Returns the authenticated user's profile. Protected by JWT middleware.
- **PATCH /auth/update**: Updates the user's profile (username, email, password). Requires the current password for verification. Only changed fields are updated. Checks for username/email availability if changed.
- **DELETE /auth/delete**: Deletes the authenticated user's account. Protected by JWT middleware.
- **POST /auth/logout**: Logs out the user by clearing the auth cookie.
- **GET /auth/valid-login**: Checks if the user is currently authenticated (used by the frontend to check login state).

---

## Authentication Middleware

- **authMiddleware.ts**: Protects routes by verifying the JWT from the `authToken` cookie. If valid, fetches the user from the database and attaches it to the request. If invalid or missing, returns a 401 Unauthorized error. Ensures only authenticated users can access protected endpoints (profile, update, delete).

---

## Key Design Decisions & Functionality

- **Security**: Passwords are always hashed before storage. JWTs are stored in HTTP-only cookies to prevent XSS attacks. All sensitive actions (profile update, delete) require authentication and password verification.
- **User Experience**: The frontend provides clear feedback for all actions (success/error notifications). Profile updates only require changed fields and always require the current password for security.
- **Error Handling**: Consistent error handling is implemented on both frontend and backend. Custom error messages are shown to the user.
- **Extensibility**: The architecture allows for easy extension (e.g., adding more profile fields, multi-factor authentication, etc.).

---

## Summary
This feature demonstrates a complete, secure, and user-friendly implementation of authentication and profile management, covering all layers from frontend UI to backend logic and database integration. All code was written and integrated by myself, following best practices for security, maintainability, and user experience.
