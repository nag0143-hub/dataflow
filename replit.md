# DataFlow - Data Connector Platform

## Project Overview

A React + Vite single-page application called **DataFlow**, a Data Connector Platform. Originally built on the Base44 SDK, it has been converted to run fully on Replit with a local Express.js API backend and PostgreSQL database.

## Tech Stack

- **Framework**: React 18 with Vite 6
- **Styling**: Tailwind CSS + Radix UI components (shadcn/ui)
- **Routing**: React Router DOM v6
- **State/Data**: TanStack React Query
- **Backend**: Express.js (embedded in Vite dev server via plugin, standalone for production)
- **Database**: PostgreSQL with JSONB storage for all entities
- **Language**: JavaScript (JSX) with some TypeScript utilities
- **Build**: Vite (ESM)

## Project Structure

```
src/
  api/base44Client.js  - SDK client (uses local-sdk adapter)
  components/          - Reusable UI components and shadcn/ui components
  hooks/               - Custom React hooks
  lib/
    local-sdk.js       - Local SDK adapter replacing @base44/sdk
    AuthContext.jsx     - Authentication context (local mock user)
    NavigationTracker.jsx - Page navigation logging
    app-params.js      - App parameter management
  pages/               - Route-level page components
  utils/               - Shared utilities
server/
  middleware.js        - Express API middleware (used in Vite dev server)
  production.js        - Standalone production server (serves API + static files)
  db.js                - PostgreSQL connection pool and table initialization
functions/             - Original Base44 serverless functions (reference, not active)
```

## Database Entities (12 tables, JSONB storage)

Pipeline, Connection, PipelineRun, ActivityLog, AuditLog, IngestionJob, AirflowDAG, CustomFunction, ConnectionProfile, ConnectionPrerequisite, PipelineVersion, DataCatalogEntry

## Architecture

- **Development**: Vite dev server on port 5000 with Express middleware plugin handling `/api/*` routes
- **Production**: Express server on port 5000 serving both API routes and static built files from `dist/`
- **SDK Adapter**: `src/lib/local-sdk.js` implements the same interface as `@base44/sdk`'s `createClient`, making REST calls to the local API instead of Base44 servers
- **Auth**: Mock local user (admin role) - no external auth required
- **Security**: SQL injection prevention via `sanitizeFieldName()` for JSONB field names and `entityNameToTable()` allowlist validation
- **Entity Name Mapping**: CamelCase entity names → snake_case table names (handles acronyms: AirflowDAG → airflow_dag)

## API Endpoints

- `GET /api/auth/me` - Returns mock local user
- `GET /api/entities/:entityName` - List entities (supports sort, limit, skip)
- `POST /api/entities/:entityName/filter` - Filter entities (MongoDB-style queries)
- `GET /api/entities/:entityName/:id` - Get single entity
- `POST /api/entities/:entityName` - Create entity
- `PUT /api/entities/:entityName/:id` - Update entity
- `DELETE /api/entities/:entityName/:id` - Delete entity
- `POST /api/functions/:functionName` - Invoke serverless functions

## Running the App

```bash
npm run dev
```

Runs on `http://0.0.0.0:5000`

## Deployment

Configured as autoscale:
- Build: `npm run build`
- Run: `node server/production.js`
