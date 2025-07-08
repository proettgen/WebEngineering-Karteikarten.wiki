### Student Info
* GitHub: [Bauli29](https://github.com/Bauli29)
* Student Number: 7271756

***


### Contributions 
* **Frontend Components**  
  * Aside (first Idea and Code of proettgen, now mostly overwritten)
  * Card
  * CardForm
  * CardList
  * Folder
  * FolderForm
  * FolderList
  * Modal
  * Notification
  * CardManager
  * CardManagerTemplate
  * services/cardAndFolderService (former apiService)
  * database/cardTypes and folderTypes

* **Backend Features / Functionality**  
  * scripts
  * cardController
  * folderController
  * cardRoute
  * folderRoute
  * cardService
  * folderService
  * cardTypes
  * folderTypes
  * cardValidation
  * folderValidation
  * common.ts
  * pagination
  * cardController.test
  * cardService.test
  * folderController.test
  * folderService.test

* **Other Contributions**   
  * Set up Vercel Backend
  * Set up and Initialize Neon DB
  * Set up Swagger Api Docs
  * Figma Mockups

* **Vertical Slice CRUD operations Folder/Cards**
# CRUD Operations for Cards and Folders

## 1. Function Description

I implemented the complete end-to-end CRUD operations (Create, Read, Update, Delete) for the entities **Card** (flashcard) and **Folder** in the flashcard project. This includes both backend and frontend, covering:

- API routes and endpoints
- Business logic
- Data validation
- Type definitions
- Integration with the user interface

## 2. Integration into the Overall Project

The CRUD functionality for Cards and Folders is a **core part of the application**. It enables users to create, manage, search, and delete their own flashcards and folders.

### Backend

- **Routes**:  
  `src/routes/cardRoutes.ts`,  
  `src/routes/folderRoutes.ts`
  
- **Controllers**:  
  `src/controllers/cardController.ts`,  
  `src/controllers/folderController.ts`

- **Services**:  
  `src/services/cardService.ts`,  
  `src/services/folderService.ts`

- **Types & Validation**:  
  `src/types/cardTypes.ts`,  
  `src/types/folderTypes.ts`,  
  `src/validation/cardValidation.ts`,  
  `src/validation/folderValidation.ts`

### Frontend

- **Types**:  
  `src/database/cardTypes.ts`,  
  `src/database/folderTypes.ts`

- **Service**:  
  `src/services/cardAndFolderService.ts`

These services are used by React components to display and edit data in the UI.

## 3. Developed Code (Selection)

### Backend

- Implementation of REST API endpoints for Cards and Folders (routes, controllers, services)
- Validation of user input with **Zod** schemas
- **TypeScript** typing for data models and API responses
- Ownership checks to ensure users can only modify their own data

### Frontend

- TypeScript type definitions for Cards and Folders
- Service methods for API communication (e.g., `getCards`, `createFolder`, `updateCardInFolder`)
- Passing data to UI components

## 4. Ideas and Functionality

### Separation of Concerns

- Logic is separated into:
  - Controllers (HTTP request/response handling)
  - Services (business logic)
  - Types
  - Validation schemas

### Security

- Ownership checks ensure users can only access or modify their own Cards and Folders.

### Flexible Filtering & Pagination

- Endpoints support **filtering**, **sorting**, and **pagination** for efficient and user-friendly data handling.

### Frontend Integration

- Frontend services are designed for seamless integration with React components.

## 5. Key Decisions

### Zod for Validation

- **Zod** was chosen for consistent and type-safe validation of user input.

### TypeScript for End-to-End Typing

- Consistent **type safety** across backend and frontend improves maintainability and reduces runtime errors.

### REST API Design

- The API adheres to **REST principles** and is designed to be **easily extendable** for future features such as nested resources or more advanced filters.

## 6. Conclusion

By implementing the CRUD operations for Cards and Folders, I realized a **central functionality** of the project that is **robust, secure, and user-friendly** on both the backend and frontend. The clean separation of layers and consistent typing ensure **maintainability** and **extensibility** of the codebase.
