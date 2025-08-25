# Overview

This is a full-stack web application featuring a personal portfolio website for Aakash Pundhir, an Assistant Professor. The application includes a React frontend showcasing professional information (experience, education, skills, projects, certifications) and a Node.js/Express backend with a contact form system. The project follows a modern monorepo structure with shared types and utilities.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Build Tool**: Vite for fast development and optimized production builds
- **UI Library**: Shadcn/ui components built on Radix UI primitives
- **Styling**: Tailwind CSS with custom CSS variables for theming
- **State Management**: TanStack Query (React Query) for server state management
- **Routing**: Wouter for lightweight client-side routing
- **Form Handling**: React Hook Form with Zod validation resolvers

## Backend Architecture
- **Runtime**: Node.js with TypeScript
- **Framework**: Express.js for REST API endpoints
- **Database ORM**: Drizzle ORM with PostgreSQL dialect
- **Schema Validation**: Zod for runtime type checking and validation
- **Session Storage**: PostgreSQL session store using connect-pg-simple
- **Development Server**: Custom Vite integration for SSR and HMR

## Data Storage
- **Database**: PostgreSQL with Neon serverless driver
- **Schema**: Two main tables - users and contact_messages
- **Migrations**: Drizzle Kit for database schema management
- **Storage Interface**: Abstracted storage layer with in-memory fallback for development

## API Design
- **Pattern**: RESTful API with JSON responses
- **Endpoints**: 
  - POST /api/contact - Submit contact form messages
  - GET /api/contact - Retrieve contact messages (admin)
- **Error Handling**: Centralized error middleware with proper HTTP status codes
- **Validation**: Zod schemas for request/response validation

## Development Environment
- **Monorepo Structure**: Shared types and utilities between client/server
- **Hot Reload**: Vite middleware integration for development
- **TypeScript**: Strict configuration with path mapping
- **Build Process**: Separate client (Vite) and server (esbuild) builds

# External Dependencies

## Database
- **Neon Database**: Serverless PostgreSQL hosting
- **Connection**: Uses DATABASE_URL environment variable

## UI Components
- **Radix UI**: Comprehensive component library for accessibility
- **Lucide Icons**: Icon library for UI elements
- **React Icons**: Additional icon sets (specifically for technology logos)

## Development Tools
- **Replit Integration**: Custom plugins for development environment
- **PostCSS**: CSS processing with Tailwind and Autoprefixer
- **ESBuild**: Fast bundling for production server build

## Fonts & Assets
- **Google Fonts**: Inter, DM Sans, Fira Code, Geist Mono, Architects Daughter
- **Font Loading**: Preconnected for performance optimization

## Form & Validation
- **React Hook Form**: Form state management and validation
- **Zod**: Schema validation for both client and server
- **Date Handling**: date-fns for date manipulation and formatting