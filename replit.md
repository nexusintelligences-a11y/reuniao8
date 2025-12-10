# MeetFlow - Online Meeting Management Platform

## Overview

MeetFlow is a multi-tenant SaaS platform for scheduling and conducting online meetings. It provides a complete solution with video conferencing integration via 100ms, calendar-based scheduling, meeting management, and automation workflows through n8n/WhatsApp integration.

The platform is designed for businesses that need to manage client meetings with features like room creation, participant tokens, recording, and post-meeting transcription capabilities.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 19 with TypeScript
- **Build Tool**: Vite with custom plugins for Replit integration
- **Styling**: TailwindCSS v4 with CSS variables for theming
- **UI Components**: shadcn/ui component library (New York style variant)
- **State Management**: Zustand for local state, TanStack Query for server state
- **Routing**: Wouter (lightweight React router)
- **Forms**: React Hook Form with Zod validation

The frontend follows a page-based structure with protected routes requiring authentication. Components are organized into UI primitives, feature components, and page components.

### Backend Architecture
- **Runtime**: Node.js with Express.js
- **Language**: TypeScript compiled with tsx
- **API Style**: RESTful JSON API at `/api/*` endpoints
- **Authentication**: JWT tokens with bearer header authentication
- **Session Management**: Express sessions with optional PostgreSQL session store

The server serves both the API and static frontend assets in production, with Vite dev server integration for development.

### Data Layer
- **Database**: PostgreSQL via Drizzle ORM
- **Schema Location**: `shared/schema.ts` (shared between frontend and backend)
- **Migrations**: Drizzle Kit with `db:push` command

Key entities:
- `users`: Authentication credentials
- `tenants`: Multi-tenant organization data with 100ms credentials
- `usuariosTenant`: User-tenant associations with roles
- `reunioes`: Meeting records with scheduling and status
- `transcricoes`: Meeting transcription storage

### Multi-tenancy
Each tenant has isolated data with their own 100ms credentials (app access key, app secret, management token). Tenant context is extracted from authenticated user sessions and enforced via middleware.

### Authentication Flow
1. User submits email/password to `/api/auth/login`
2. Server validates credentials with bcrypt
3. JWT token generated and returned
4. Client stores token in localStorage
5. Subsequent requests include `Authorization: Bearer <token>` header
6. Middleware validates token and attaches user context to requests

### Build System
- Development: `npm run dev` - runs Express server with Vite dev middleware on port 5000
- Production: `npm run build` - Vite builds frontend to `dist/public`, esbuild bundles server to `dist/index.cjs`
- Production Start: `npm run start` - runs compiled server from `dist/index.cjs`

## External Dependencies

### Video Conferencing - 100ms
- **Purpose**: Real-time video/audio meetings
- **Integration**: Server-side room creation, JWT token generation for participants
- **Credentials Required**: `HMS_APP_ACCESS_KEY`, `HMS_APP_SECRET`, `HMS_TEMPLATE_ID`
- **API Base**: `https://api.100ms.live/v2`

### Database - PostgreSQL
- **Connection**: Via `DATABASE_URL` environment variable
- **ORM**: Drizzle with node-postgres driver
- **Session Store**: Optional connect-pg-simple for session persistence

### Automation - n8n
- **Purpose**: Webhook-based automation for meeting events
- **Events**: `reuniao.agendada`, `reuniao.iniciada`, `reuniao.finalizada`
- **Configuration**: `N8N_WEBHOOK_URL` environment variable
- **Integration**: Server sends POST requests with meeting data

### Required Environment Variables
```
DATABASE_URL          # PostgreSQL connection string
SESSION_SECRET        # Secret for Express sessions
HMS_APP_ACCESS_KEY   # 100ms app access key
HMS_APP_SECRET       # 100ms app secret
HMS_TEMPLATE_ID      # 100ms room template ID
HMS_MANAGEMENT_TOKEN # 100ms management token (auto-generated if not provided)
N8N_WEBHOOK_URL      # Optional: n8n webhook endpoint
```

## Development Setup

### Running Locally
```bash
npm install --legacy-peer-deps  # Required due to React 19 peer dep conflicts
npm run db:push                 # Push schema to database
npm run dev                     # Start development server on port 5000
```

### Deployment
The app is configured for autoscale deployment:
- Build: `npm run build`
- Run: `npm run start`

## Recent Changes

### December 10, 2025 - Replit Import
- Set up PostgreSQL database with Drizzle ORM
- Configured workflow to run on port 5000
- Used `--legacy-peer-deps` for npm install due to React 19 compatibility with 100ms SDK
- Configured autoscale deployment with build and start commands

### December 10, 2025 - Meeting Booking System (Calendly-like)
**New Feature: Public Meeting Booking Pages**

Added a comprehensive meeting booking system that allows tenants to create customizable public booking pages accessible at `/agendar/{company}/{slug}`. Key features include:

**Database Schema Extensions:**
- `meeting_types`: Configurable meeting types with availability, duration, booking fields, and design settings
- `meeting_bookings`: Client appointments with scheduling and status tracking
- `meeting_confirmation_pages`: Customizable confirmation pages after booking
- `meeting_tenant_mapping`: Public slug-based access for multi-tenant isolation
- `meeting_templates`: Reusable meeting type templates

**Backend API Endpoints:**

*Meeting Types (Authenticated):*
- `GET/POST /api/meeting-types`: List and create meeting types
- `GET/PATCH/DELETE /api/meeting-types/:id`: Manage single meeting type
- `POST /api/meeting-types/:id/publish`: Publish/unpublish meeting type

*Public Booking (No Auth):*
- `GET /api/public/agendar/:companySlug/:meetingSlug`: Get meeting data with available dates
- `GET /api/public/agendar/:companySlug/:meetingSlug/slots?date=YYYY-MM-DD`: Get time slots for specific date
- `GET /api/public/agendar/:companySlug/:meetingSlug/availability`: Get 30-day availability range
- `POST /api/public/agendar/:companySlug/:meetingSlug`: Create booking via public URL
- `GET /api/public/booking/:bookingId/confirmation`: Get booking confirmation details

*Bookings Management (Authenticated):*
- `GET /api/bookings`: List bookings with filters (status, date range, meetingTypeId)
- `GET /api/bookings/:id`: Get single booking with meeting type and reunião details
- `PATCH /api/bookings/:id/status`: Update booking status
- `POST /api/bookings/:id/confirm`: Confirm a booking
- `POST /api/bookings/:id/cancel`: Cancel a booking

*Meeting Templates (Authenticated):*
- `GET/POST /api/meeting-templates`: List and create templates
- `GET/PATCH/DELETE /api/meeting-templates/:id`: Manage single template
- `POST /api/meeting-templates/from-meeting-type/:meetingTypeId`: Create template from existing meeting type

*Confirmation Pages (Authenticated):*
- `GET/POST /api/confirmation-pages`: List and create confirmation pages
- `GET/PATCH/DELETE /api/confirmation-pages/:id`: Manage single confirmation page

**Frontend Components:**
- `MeetingTypesList`: Dashboard page to manage meeting types
- `MeetingTypeEditor`: Comprehensive page editor with side-by-side layout featuring:
  - Left panel: Multi-tab editor (Básico, Boas-vindas, Horários, Campos, Design, Local)
  - Right panel: Real-time preview with step navigation (Início, Data, Hora, Dados, Confirmação)
  - Desktop/Mobile preview toggle
  - All preview content derives from live formData (title, description, time slots, availability, colors, fields)
  - Design customization: logo (URL, alignment, size), colors (primary, secondary, background, text, button), typography (font family, title size)
  - Welcome page customization (title, message, CTA text)
  - Availability configuration (weekdays, time slots, buffer before/after)
  - Custom booking fields with drag-and-drop reordering
  - Location type selection (100ms video, Google Meet, Zoom, in-person, custom link)
- `PublicBookingPage`: Client-facing booking page with date/time selection and customizable design

**Integration:**
- n8n webhook notifications for booking events
- 100ms video room creation for video meeting types
- Calendar link generation (Google, Outlook, ICS)

### Public Video Meeting Room
**New Feature: Public Meeting Room Page (/reuniao/{company}/{roomId})**

Added a public-facing video room page where clients can join meetings with company branding:
- `PublicMeetingRoom.tsx`: Client-facing video room with lobby, company branding, and Meeting100ms integration
- API endpoint `GET /api/public/reuniao/:companySlug/:roomId` for public meeting room data
- API endpoint `POST /api/public/reuniao/:companySlug/:roomId/token` for 100ms participant token generation

**New Feature: Bookings Management Page**
- `BookingsPage.tsx`: Dashboard page to view and manage all client bookings
- Filter by status (pending, confirmed, cancelled, completed, no_show)
- Actions: confirm, cancel, mark as completed, mark as no-show
- Booking details modal with all form answers

**New Feature: Confirmation Pages Editor**
- `ConfirmationPagesEditor.tsx`: Create and customize confirmation pages shown after booking
- Customizable title, subtitle, message, icon color, CTA buttons
- Preview functionality
- Full CRUD API at `/api/confirmation-pages`

**Enhanced n8n Webhook Integration:**
- `booking.criado`: When a new booking is created
- `booking.confirmado`: When a booking is confirmed
- `booking.cancelado`: When a booking is cancelled

### Earlier on December 10, 2025
- Fixed 100ms credential synchronization: Environment variables are now properly synced to the tenant database on startup
- Fixed templateId100ms configuration: Now properly updates in tenant settings from HMS_TEMPLATE_ID env var
- Fixed TypeScript error in Meeting100ms component: Corrected type mismatch for connection state subscription
- Verified production mode video conferencing: 100ms SDK connects to real production servers with WebRTC support

## How It Works

### Video Conferencing Flow
1. User clicks "Reunião Instantânea" (Instant Meeting) or "Agendar Reunião" (Schedule Meeting)
2. Server creates a 100ms room via the 100ms API using tenant credentials
3. When joining a meeting, the client fetches a participant JWT token from the server
4. The 100ms SDK connects to WebRTC servers and requests camera/microphone permissions
5. Real-time video/audio is streamed between participants
