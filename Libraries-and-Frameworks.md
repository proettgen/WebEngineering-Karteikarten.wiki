This page documents the main frameworks and libraries used in the WebEngineering-Karteikarten project, along with explanations for their selection.

---

## Frontend

**Frameworks & Libraries:**

- **Next.js**: Provides a powerful React framework for server-side rendering, static site generation, and optimized performance. Chosen for its developer experience and scalability.
- **React**: The core UI library for building interactive user interfaces. React's component-based architecture enables modular and maintainable code.
- **Styled Components**: Enables writing CSS-in-JS, allowing for scoped, dynamic styling within components. Chosen for its flexibility and ease of use with React.
- **TypeScript**: Adds static typing to JavaScript, improving code quality, maintainability, and developer tooling.
- **ESLint & Prettier**: Used for code linting and formatting to ensure code quality and consistency across the team.
- **gh-pages**: Used to deploy the frontend as a static site to GitHub Pages.
- **Serve**: Simple static file server for serving the production build locally.

**Why these?**

The combination of Next.js and React provides a modern, high-performance frontend stack with great developer ergonomics. Styled Components and TypeScript further enhance maintainability and reliability. Linting and formatting tools ensure a consistent codebase.

---

## Backend

**Frameworks & Libraries:**

- **Express.js**: Minimal and flexible Node.js web application framework, chosen for its simplicity and large ecosystem.
- **Drizzle ORM**: TypeScript ORM for SQL databases, providing type safety and easy database migrations.
- **Zod**: TypeScript-first schema validation library, used for validating API request and response data.
- **Swagger (swagger-jsdoc, swagger-ui-express)**: Used to generate and serve API documentation, making the backend easy to understand and consume.
- **Bcrypt**: For secure password hashing.
- **jsonwebtoken**: For handling authentication via JWTs.
- **Nodemon**: Automatically restarts the server during development on file changes.
- **Vitest**: Modern unit testing framework for TypeScript projects.
- **TypeScript**: Ensures type safety and better developer tooling.
- **ESLint & Prettier**: For code quality and formatting.
- **dotenv**: Loads environment variables from a `.env` file for configuration.

**Why these?**

Express.js is a proven, lightweight backend framework that integrates well with TypeScript and the Node.js ecosystem. Drizzle ORM and Zod provide type-safe data handling. Swagger tools make the API self-documenting. Security and testing libraries ensure a robust and maintainable backend.
