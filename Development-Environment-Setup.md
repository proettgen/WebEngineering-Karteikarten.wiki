This guide will help you set up your local development environment for the **WebEngineering-Karteikarten** project. Follow these steps to get started.

## Prerequisites

- **Node.js** (version 18 or higher recommended)
- **Git** (for cloning the repository)

## 1. Clone the Repository

Open your terminal and run:

```bash
git clone https://github.com/proettgen/WebEngineering-Karteikarten.git
cd WebEngineering-Karteikarten
```

## 2. Install Dependencies

Install all required dependencies for the root, frontend, and backend:

```bash
npm i
cd Frontend
npm i
cd ..
cd Backend
npm i
```

## 3. Running the Application

### Development Mode

To start both the frontend and backend in development mode, run from the **root directory**:

```bash
npm run dev
```
- Frontend: [http://localhost:3000](http://localhost:3000)
- Backend: [http://localhost:8080](http://localhost:8080)

### Production Build

To build the application for production:

```bash
npm run build
```

To start the production frontend locally:

```bash
cd Frontend
npm run start
```

## 4. Useful Scripts

### In the Root Directory
- `npm run dev` – Starts both frontend and backend in development mode.
- `npm run build` – Builds the production application and generates Swagger documentation.

### In the Frontend Directory
- `npm run dev` – Starts the Next.js development server.
- `npm run build` – Builds the production frontend.
- `npm run start` – Starts the production frontend locally.
- `npm run lint` – Runs ESLint for code quality checks.

### In the Backend Directory
- `npm run dev` – Starts the backend Express.js server.
- `npm run build` – Builds the production backend and generates Swagger documentation.
- `npm run test` – Runs backend tests.
- `npm run lint` – Runs ESLint for code quality checks.
