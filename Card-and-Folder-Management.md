# Documentation of Individual Contribution: CRUD Operations for Cards and Folders (End-to-End)

## Overview

This documentation describes the implementation of the CRUD (Create, Read, Update, Delete) operations for the **Card (flashcard)** and **Folder** entities, realized end-to-end across **frontend**, **backend**, and **database**. The feature enables users to create, view, update, and delete their own folders and cards, including hierarchical folder navigation and card management. The documentation covers the architecture, main components, and the communication between frontend and backend, as well as the connection to the database.

---

## Frontend

The frontend is implemented with **React (Next.js)** and **TypeScript**. The main components and services for folder and card management are:

### Type Definitions

- `src/database/cardTypes.ts`
- `src/database/folderTypes.ts`

These files define the data structures for cards and folders, ensuring type safety and consistency with the backend.

### Service Layer

- `src/services/cardAndFolderService.ts`

Provides all API communication functions for CRUD operations on cards and folders (e.g., `getFolders`, `createFolder`, `getCards`, `createCardInFolder`, `updateCardInFolder`, `deleteCardInFolder`). These functions are used throughout the UI.

### UI Components

- **FolderList**, **Folder**, **FolderForm**: Components for displaying folders, editing/creating folders, and navigating the folder hierarchy.
- **CardList**, **Card**, **CardForm**: Components for displaying, editing, creating, and deleting cards within folders.
- **CardManager**: The main orchestrator component that manages state, handles API calls, and coordinates folder/card operations and navigation.
- **Aside**: Sidebar navigation for hierarchical folder structure, search, and sorting.

### Frontend-Backend Communication

- All CRUD operations are performed via **REST API** calls to the backend.
- The frontend handles loading states, error notifications, and updates the UI in response to API results.

---

## Backend

The backend is implemented with **Express.js** and **TypeScript**. The main components are:

### Routes

- `src/routes/cardRoutes.ts`
- `src/routes/folderRoutes.ts`

Define all REST API endpoints for card and folder operations, including filtering, sorting, and pagination.

### Controllers

- `src/controllers/cardController.ts`
- `src/controllers/folderController.ts`

Handle HTTP requests, validate input, call the service layer, and format responses.

### Services

- `src/services/cardService.ts`
- `src/services/folderService.ts`

Implement business logic for CRUD operations, including ownership checks, hierarchical folder management, and card filtering.

### Types & Validation

- `src/types/cardTypes.ts`
- `src/types/folderTypes.ts`
- `src/validation/cardValidation.ts`
- `src/validation/folderValidation.ts`

Use **Zod** schemas for runtime validation and TypeScript for static typing, ensuring data integrity and clear error messages.

### Security

- All endpoints are protected by **authentication middleware**.
- Ownership checks ensure users can only access and modify **their own folders and cards**.

---

## Database Integration

The backend uses a **relational database** (e.g., PostgreSQL) accessed via an **ORM (Drizzle)**.

- Folders and Cards are stored in **separate tables**, with folders supporting **hierarchical (parent-child)** relationships.
- All CRUD operations interact with the database through the **service layer**, ensuring validation and ownership checks before any data is changed.
- **Timestamps** and **user IDs** are managed automatically for auditing and security.

---

## Backend Functions (API Endpoints)

### Folder Endpoints

- `GET /folders`: List all folders for the authenticated user (supports pagination, sorting, and search).
- `POST /folders`: Create a new folder (root or subfolder).
- `GET /folders/:id`: Get a specific folder by ID (ownership enforced).
- `PUT /folders/:id`: Update folder name or parent (move/rename).
- `DELETE /folders/:id`: Delete a folder (and all its cards/subfolders).

### Card Endpoints

- `GET /cards`: List all cards for the authenticated user (supports filtering by folder, tags, title, sorting, and pagination).
- `POST /cards`: Create a new card in a folder.
- `GET /cards/:id`: Get a specific card by ID (ownership enforced).
- `PUT /cards/:id`: Update a card’s content, tags, or learning level.
- `DELETE /cards/:id`: Delete a card.

### Folder-Context Card Endpoints

- `GET /folders/:id/cards`: List all cards in a specific folder.
- `POST /folders/:id/cards`: Create a card directly in a folder.
- `PUT /folders/:id/cards/:cardId`: Update a card within a folder.
- `DELETE /folders/:id/cards/:cardId`: Delete a card from a folder.

---

## Key Design Decisions & Functionality

### Separation of Concerns

- Controllers handle **HTTP logic**
- Services handle **business logic**
- Validation/types are **centralized** for maintainability

### Type Safety

- TypeScript is used throughout the stack
- Types are kept in sync between frontend and backend

### Validation

- **Zod schemas** provide robust runtime validation and clear error messages for all user input

### Security

- All operations are protected by **authentication and ownership checks**, ensuring users can only access their own data

### User Experience

- The frontend provides **instant feedback** for all actions, including loading states and error/success notifications

### Extensibility

- The architecture supports easy addition of new features (e.g., **nested folders**, **advanced search**, **card statistics**)

---

## Summary

This feature demonstrates a **complete, secure, and user-friendly** implementation of CRUD operations for **Cards and Folders**, covering all layers from frontend UI to backend logic and database integration. All code was written and integrated by **myself**, following best practices for **security**, **maintainability**, and **user experience**.
