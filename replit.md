# Overview

This is a full-stack SQL Webhook application built with React, Express, TypeScript, and PostgreSQL. The application demonstrates a workflow where users can execute SQL queries on employee/department data and submit solutions to external webhooks. It features a real-time dashboard that displays database status, API logs, SQL query execution results, and workflow progress.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React 18 with TypeScript in a Vite-powered SPA
- **UI Library**: Shadcn/ui components built on Radix UI primitives with Tailwind CSS
- **State Management**: TanStack Query for server state management and caching
- **Routing**: Wouter for lightweight client-side routing
- **Real-time Updates**: Polling-based updates every 2-5 seconds for different data types

## Backend Architecture
- **Framework**: Express.js with TypeScript running in ESM mode
- **Database Integration**: Drizzle ORM with Neon serverless PostgreSQL
- **Development Setup**: Vite middleware integration for HMR in development
- **API Design**: RESTful endpoints for logs, state, database status, and SQL results
- **Error Handling**: Centralized error middleware with proper HTTP status codes

## Database Schema
The application uses a PostgreSQL database with the following core tables:
- **departments**: Department information with ID and name
- **employees**: Employee records with personal details and department references
- **payments**: Payment records linked to employees with timestamps
- **application_logs**: System logs for tracking workflow progress
- **application_state**: Key-value store for application configuration

## Service Layer Architecture
- **DatabaseService**: Handles database setup, data seeding, and status monitoring
- **SqlService**: Executes predefined SQL queries based on question types
- **WebhookService**: Manages external API communication for webhook generation and solution submission
- **Storage Layer**: Abstracted data access with DatabaseStorage implementation

## Development Workflow
- **Build Process**: Vite for frontend bundling, esbuild for backend compilation
- **Database Migrations**: Drizzle Kit for schema management and migrations
- **Environment Configuration**: Environment-based configuration for database connections
- **Development Server**: Integrated Vite dev server with Express backend

## External Dependencies

- **Neon Database**: Serverless PostgreSQL hosting with connection pooling
- **Drizzle ORM**: Type-safe database queries and schema management
- **Shadcn/ui**: Pre-built accessible UI components
- **TanStack Query**: Server state management and caching
- **External Webhook API**: BFHL API for webhook generation and solution submission (bfhldevapigw.healthrx.co.in)