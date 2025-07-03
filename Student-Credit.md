### Disclaimer
This project was developed through close collaboration and teamwork, with many contributions overlapping and evolving together. While much of the work was shared, we've done our best to outline the main areas where individual students took the lead or made key contributions.

The following sections provide a brief overview of each student’s primary responsibilities and work on the project.

* [sxba-04 (3414885)](https://github.com/proettgen/WebEngineering-Karteikarten/wiki/Student-credit-of-sxba%E2%80%9004)
* [Bauli29 (7271756)](https://github.com/proettgen/WebEngineering-Karteikarten/wiki/Student-Credit-of-Bauli29)
* [proettgen (9382837)](https://github.com/proettgen/WebEngineering-Karteikarten/wiki/Student-Credit-of-proettgen)



***

### Structure
Each page will be structured as follows:

* **Frontend Components**  
Distinct and identifiable components following the Atomic Design structure:
```
src/components/
├── atoms/          # Basic building blocks
│   ├── Button/
│   │   ├── index.tsx
│   │   ├── styles.ts
│   │   └── types.ts
│   ├── Input/
│   └── Icon/
├── molecules/      # Combinations of atoms
│   ├── Folder/
│   ├── Card/
│   └── NavigationBar/
├── organisms/      # Complex components
│   ├── CardManager/
│   ├── Header/
│   └── LearningMode/
└── templates/      # Page layouts
    ├── LoginTemplate/
    └── HomeTemplate/
```

Component Separation Benefits:

index.tsx - Component Logic

*Single Responsibility: Only handles React logic
*Clean Imports: Other files import from single source
*Testability: Easy to mock styles and types
*Readability: Logic is not cluttered with styling

styles.ts - Styling Logic

*Reusability: Styles can be imported independently
*Theme Integration: Easy to connect to design system
*Performance: Styled-components optimization
*Maintainability: Styling changes don't affect component logic

types.ts - Type Definitions

*Type Safety: Comprehensive TypeScript coverage
*Documentation: Types serve as component documentation
*Reusability: Types can be extended/composed

Styled Components Advantages

*Dynamic Styling Based on Props
*Theme Integration

This structure provides:

*Scalability: Easy to add new components
*Maintainability: Clear component boundaries
*Testability: Each layer can be tested independently
*Reusability: Components can be composed flexibly
*Type Safety: Full TypeScript coverage

* **Backend Features / Functionality**  
Server-side logic, endpoints, services, and database interactions.

Overall Structure Philosophy
The backend follows a layered architecture with clear separation of concerns, ensuring maintainability, testability, and scalability:
Request → Routes → Controllers → Services → Data Layer

Core Components Breakdown
1. Express Application Structure:
// CORS middleware - MUST be before other routes
app.use((req, res, next) => {
  res.header("Access-Control-Allow-Origin", "*");
  res.header("Access-Control-Allow-Methods", "GET, POST, PUT, DELETE, OPTIONS");
  res.header("Access-Control-Allow-Headers", "Content-Type, Authorization");
  // ...
});

// API routes
app.use("/api/folders", folderRoutes);
app.use("/api/cards", cardRoutes);
app.use("/api/auth", authRoutes);

Why This Structure Works:

Middleware Ordering: CORS is applied first, ensuring all responses have proper headers
Route Separation: Each domain (cards, folders, auth) has its own route module
Centralized Error Handling: Global error handler catches all unhandled errors
Vercel Compatibility: Single export for serverless deployment

2. Layered Architecture Pattern:
┌─────────────────┐
│   Routes        │ ← HTTP request handling, route definitions
├─────────────────┤
│   Controllers   │ ← Input validation, response formatting
├─────────────────┤
│   Services      │ ← Business logic, data manipulation
├─────────────────┤
│   Data Layer    │ ← File system operations, data persistence
└─────────────────┘

Benefits:

Single Responsibility: Each layer has a specific purpose
Testability: Layers can be tested independently
Maintainability: Changes in one layer don't affect others
Scalability: Easy to replace data layer with database

3. Route Organization:
// cardRoutes.ts
router.get('/', cardController.getAllCards);           // GET /api/cards
router.post('/', cardController.createCard);           // POST /api/cards
router.get('/:id', cardController.getCard);            // GET /api/cards/:id
router.put('/:id', cardController.updateCard);         // PUT /api/cards/:id
router.delete('/:id', cardController.deleteCard);      // DELETE /api/cards/:id

Why This Works:

RESTful Design: Follows HTTP verb conventions
Predictable URLs: Consistent naming patterns
Modular Structure: Each resource has its own route file
Middleware Integration: Easy to add authentication/validation per route

4. Controller Pattern:

export const createCard = async (req: Request, res: Response, next: NextFunction) => {
  try {
    // 1. Input validation
    const parsed = cardSchema.parse(req.body);
    
    // 2. Business logic validation
    const folderExists = await folderService.folderExists(parsed.folderId);
    if (!folderExists) {
      throw new AppError(`Folder with ID ${parsed.folderId} does not exist.`, 400);
    }
    
    // 3. Delegate to service
    const card = await cardService.createCard(parsed);
    
    // 4. Format response
    res.status(201).json({
      status: 'success',
      data: { card }
    });
  } catch (error) {
    next(error);
  }
};

Controller Responsibilities:

Input Validation: Using Zod schemas for type safety
HTTP Concerns: Status codes, response formatting
Error Handling: Passing errors to global handler
Business Logic Coordination: Calling appropriate services

5. Service Layer Pattern
export const cardService = {
  async createCard(cardData: CardInput): Promise<Card> {
    const card: Card = {
      id: uuidv4(),
      ...cardData,
      createdAt: new Date().toISOString(),
      currentLearningLevel: cardData.currentLearningLevel ?? 0,
      tags: cardData.tags ?? null
    };
    
    const cards = await this.getAllCards();
    cards.push(card);
    await this.saveCards(cards);
    
    return card;
  }
};

Service Responsibilities:

Business Logic: Core application logic
Data Transformation: Converting between formats
Validation: Business rule validation
Data Persistence: Managing data storage

6. Type Safety with TypeScript:
// types/cardTypes.ts
export type CardInput = z.infer<typeof cardSchema>;
export type CardUpdateInput = z.infer<typeof cardUpdateSchema>;
export type CardFilter = z.infer<typeof cardFilterSchema>;

// Single source of truth from Zod schemas
export const cardSchema = z.object({
  title: z.string().min(1).max(200),
  question: z.string().min(1).max(2000),
  answer: z.string().min(1).max(2000),
  folderId: z.string().uuid(),
  // ...
});

Why This Approach:

Type Inference: Types derived from validation schemas
Single Source of Truth: Schema defines both validation and types
Compile-time Safety: TypeScript catches type errors early
Runtime Validation: Zod ensures data integrity

* **Other Contributions**  
Contributions that are not easily tracked via version control, such as planning, coordination, design discussions, testing, documentation, or troubleshooting support.

> Note:
Any components or features not explicitly attributed to a specific student should be considered the result of joint effort and collaboration. These shared elements reflect the collective work of the entire group and should be evaluated accordingly.

