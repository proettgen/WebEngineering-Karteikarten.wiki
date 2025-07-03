## Overview
This project uses automated Swagger/OpenAPI documentation generation from JSDoc comments in the source code. This ensures the API documentation is always up-to-date and synchronized with the actual implementation.

The API DOCs can be viewed here:

https://petstore.swagger.io/?url=https://web-engineering-karteikarten.vercel.app/api/api-docs/swagger.json#/

Instead of maintaining separate documentation files, we embed API documentation directly in the source code using JSDoc comments with `@swagger` annotations:

```typescript
/**
 * @swagger
 * /api/cards:
 *   get:
 *     summary: Get all cards with advanced filtering and sorting options
 *     tags: [Cards]
 *     parameters:
 *       - in: query
 *         name: folderId
 *         schema:
 *           type: string
 *           format: uuid
 *         description: Filter by specific folder
 *     responses:
 *       200:
 *         description: List of filtered cards
 *         content:
 *           application/json:
 *             schema:
 *               type: object
 *               properties:
 *                 status:
 *                   type: string
 *                   example: success
 *                 data:
 *                   type: array
 *                   items:
 *                     $ref: '#/components/schemas/Card'
 */
router.get('/', cardController.getAllCards);
```

Automated Generation Process

The documentation is generated through an automated build process:

1. **Source Analysis**: The `generateSwagger.ts` script scans all route files
2. **JSDoc Extraction**: Extracts `@swagger` comments from the source code
3. **Schema Generation**: Creates a complete OpenAPI 3.0 specification
4. **Static File Creation**: Generates `generated-swagger.json` file
5. **Version Control**: The generated file is committed to ensure consistency

Vercel Serverless Compatibility

The documentation system is designed to work with Vercel's serverless environment:

- **Static JSON Files**: Generated documentation is stored as static files
- **No Runtime Generation**: Documentation is pre-built during deployment
- **Efficient Serving**: Files are served directly from the filesystem
- **CDN Friendly**: Static JSON files can be cached by Vercel's CDN

