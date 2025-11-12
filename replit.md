# ExecutiveAI Pro - Business Management SaaS Platform

## Overview
ExecutiveAI Pro is a full-stack SaaS platform designed for comprehensive business management, featuring AI capabilities, an Executive Dashboard, WhatsApp Business integration, a Notion-style workspace, and extensive business tools. The project aims to provide a robust solution for managing various aspects of a business, including CRM, project management, and financial oversight, with a focus on automation and intelligent insights.

## User Preferences
None documented yet.

## Current Project State (Last Updated: November 12, 2025)

### Recent Changes
- ✅ **Fixed Public Form Routes** (Nov 12, 2025): Added `/form/:id` route to both DesktopApp and MobileApp routers to enable public form viewing without authentication
- ✅ **Fixed Lead Sync Credentials Issue** (Nov 12, 2025): Refactored `leadSyncService.syncSubmissionToLead()` to accept Supabase client via options parameter instead of separate URL/key, preventing undefined variable errors and improving credential management
- ✅ **Tested Form Submission Flow** (Nov 12, 2025): Successfully created and submitted test form with 5 questions, 18-point score, and automatic lead synchronization with "Aprovado formulário" label

### Environment Setup
- **Platform**: Replit (NixOS environment)
- **Node.js**: Installed via npm
- **Database**: PostgreSQL (Replit managed) - Connected and migrated
- **Port Configuration**: 5000 (frontend + backend unified server)

### Configured Secrets
- ✅ `JWT_SECRET` - Authentication token encryption
- ✅ `SESSION_SECRET` - Session management (auto-configured by Replit)
- ✅ `DATABASE_URL` - PostgreSQL connection (auto-configured by Replit)
- ✅ `REACT_APP_SUPABASE_URL` - Supabase project URL
- ✅ `REACT_APP_SUPABASE_ANON_KEY` - Supabase public key

### Active Services
- **Frontend**: React + Vite running on port 5000 (webview)
- **Backend**: Express.js integrated with Vite middleware on port 5000
- **Database**: 47 tables migrated successfully via Drizzle
- **Supabase Integration**: Connected to 12 external tables (workspace, forms, products, dashboard, etc.)
- **Background Jobs**: 4 queues running (emails, analytics, notifications, data-processing)
- **Automation**: Form submission sync, client detection, limit monitoring

### Deployment Configuration
- **Type**: VM (persistent server for stateful operations)
- **Build Command**: `npm run build`
- **Run Command**: `npm start` (production mode with pre-built assets)
- **Port**: 5000

### Default Login Credentials
- **Email**: admin@example.com
- **Password**: Check server logs on first startup (auto-generated if not set)

### Known Limitations
- Multi-tenant authentication disabled (requires Supabase Owner credentials)
- Redis caching using in-memory fallback (no Redis configured)
- Email service disabled (no Resend API key configured)
- Sentry monitoring disabled (no Sentry DSN configured)
- WhatsApp labels configured but Evolution API credentials needed for actual WhatsApp integration

## System Architecture
The platform utilizes a modern full-stack architecture with React 18 (TypeScript, Vite) for the frontend and Express.js (TypeScript) for the backend. PostgreSQL with Drizzle ORM serves as the primary database.

### UI/UX Decisions
- **Premium UI**: Features a dark theme with glassmorphism effects.
- **Component Libraries**: Leverages Tailwind CSS, Radix UI, and Shadcn/ui for a consistent and modern design system.
- **Notion-style Workspace**: Provides a rich editor, databases, and Kanban boards for flexible content and project management.

### Technical Implementations
- **Frontend**: React 18, TypeScript, Vite, React Query (TanStack) for data fetching, Wouter for routing, PWA support with offline capabilities.
- **Backend**: Express.js, TypeScript, PostgreSQL (Drizzle ORM), JWT authentication, session management, multi-tenant architecture, background job queues, rate limiting.
- **Unified Server**: A single Express instance serves both the API and the frontend, integrating Vite middleware for development and serving static files from `dist/` in production.
- **Database**: PostgreSQL managed by Replit, with Drizzle ORM for type-safe queries and automatic schema synchronization.
- **Forms Platform**: 100% customizable forms with Supabase persistence, supporting various elements, styles, scoring tiers, and completion pages. Form data includes `welcome_config` and `elements` as JSONB to preserve complete customization.
- **WhatsApp Auto-Labels System**: Automatically syncs Supabase form submissions, creates default color-coded labels, and uses background jobs to check for new forms.
- **Workspace Persistence**: Comprehensive persistence for workspace pages, boards, and databases in Supabase, ensuring all content, metadata, and relationships are correctly stored and retrieved.

### Feature Specifications
- **Executive Dashboard**: Real-time metrics and analytics.
- **Google Calendar Integration**: Automatic event synchronization.
- **Workspace-Calendar Integration**: Automatic aggregation of events from workspace items (boards with due dates and databases with date fields) into a unified calendar view. Events are extracted from three sources: workspace databases (rows with date-type columns), workspace boards (cards with dueDate), and Google Calendar.
- **Biometric Authentication**: Secure login.
- **Pluggy Banking**: Integration with over 200 Brazilian banks.
- **File Management**: Uploads with automatic OCR.
- **PWA**: Installable application with push notifications.
- **WhatsApp Business**: Messaging via Evolution API with automatic labels.
- **Multi-Tenant Support**: Isolated data and configurable credentials for multiple clients.
- **Background Jobs**: Implemented for email queues, analytics, push notifications, data processing, and form submission syncing.
- **Security Features**: Rate limiting, JWT token authentication, session-based auth with secure cookies, multi-tenant data isolation, and Bcrypt password hashing.

## External Dependencies
- **Supabase**: Used for database extensions, form data persistence, and real-time features.
- **Sentry**: Error tracking for both frontend and backend.
- **Better Stack**: Log monitoring.
- **PostgreSQL**: Primary database, managed by Replit.
- **Evolution API**: For WhatsApp Business integration.
- **Pluggy.ai**: For banking integrations.
- **Google Calendar API**: For calendar synchronization.
- **N8N**: For workflow automation, specifically for OCR in file management.
- **Redis (Optional)**: Can be configured for caching (currently using in-memory cache).
- **Resend (Optional)**: Can be configured for email services (currently disabled).