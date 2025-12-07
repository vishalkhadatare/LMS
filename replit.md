# Overview

This is a comprehensive school management dashboard application built with Next.js 14, featuring role-based access control for admins, teachers, students, and parents. The system manages school operations including class scheduling, attendance tracking, student/teacher records, assignments, exams, events, and announcements. It uses Clerk for authentication, Prisma as the ORM, and integrates with Cloudinary for image uploads.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture

**Framework**: Next.js 14 with App Router architecture
- Server and client components used strategically (server components for data fetching, client components for interactivity)
- File-based routing under `src/app/(dashboard)` for authenticated routes
- Separate authentication routes (`/sign-in`, `/sign-up`) using Clerk's components
- Tailwind CSS for styling with custom color scheme (lamaSky, lamaPurple, lamaYellow variants)

**Component Strategy**:
- Separation of container components (data fetching) from presentational components
- Dynamic imports with lazy loading for form components to improve performance
- Reusable components: Table, Pagination, FormModal, InputField
- Chart components using Recharts library (BarChart, PieChart, RadialBarChart, LineChart)
- Calendar components using react-big-calendar and react-calendar

**State Management**:
- Server-side rendering with React Server Components
- Form state managed with react-hook-form
- Form actions using React's useFormState hook (server actions pattern)
- Client-side routing with Next.js router for search params and navigation

## Backend Architecture

**Database & ORM**:
- Prisma as the ORM layer
- Database schema includes: Admin, Teacher, Student, Parent, Grade, Class, Subject, Lesson, Exam, Assignment, Result, Attendance, Event, Announcement
- Relationships: Many-to-many (teachers-subjects, students-classes), One-to-many (class-students, teacher-lessons)
- Seed script provided for initial data population (`prisma/seed.ts`)

**Server Actions Pattern**:
- CRUD operations defined as server actions in `src/lib/actions.ts`
- Actions: createSubject, updateSubject, deleteSubject, createClass, updateClass, deleteClass, createTeacher, updateTeacher, deleteTeacher, createStudent, updateStudent, deleteStudent, createExam, updateExam, deleteExam
- Server-side validation using Zod schemas before database operations
- Revalidation strategy using Next.js `revalidatePath` for cache invalidation

**API Design**:
- No traditional REST API; uses Next.js server actions for data mutations
- Server components fetch data directly from Prisma
- Webhook endpoint for Clerk authentication (`/api/webhooks`)

## Authentication & Authorization

**Clerk Integration**:
- Authentication provider wrapping entire application
- Custom sign-in/sign-up pages with styled Clerk components
- User metadata stores role information (admin, teacher, student, parent)
- UserButton component for user profile/logout

**Role-Based Access Control**:
- Middleware-based authorization (`src/middleware.ts`)
- Route access map defines which roles can access specific routes
- Public routes: sign-in, sign-up, webhooks
- Protected routes redirect unauthorized users to their role's homepage
- Role extracted from Clerk session claims metadata

**Access Patterns**:
- Admin: Full CRUD access to all entities
- Teacher: Read access to most data, limited create/update for assignments/exams
- Student: View own schedule, grades, attendance
- Parent: View children's information and schedules

## Data Flow & Business Logic

**Query Patterns**:
- Role-based data filtering in components (announcements, events filtered by class/user)
- Pagination implemented with ITEM_PER_PAGE constant (10 items)
- Search functionality using URL search params
- Date-based filtering for attendance, events, and calendar views

**Form Handling**:
- Zod schemas for validation (`formValidationSchemas.ts`)
- Multi-step form submission: client validation → server action → database → revalidation → toast notification
- Image uploads handled via Cloudinary widget integration
- Optimistic UI updates with loading states

**Calendar & Scheduling**:
- Schedule adjustment utility to map lessons to current week
- Support for work week and day views
- Time constraints: 8 AM to 5 PM
- Integration with Prisma for lesson/event data

## External Dependencies

**Authentication Service**: Clerk
- User management and authentication
- Role-based metadata storage
- Session management
- Webhooks for user lifecycle events

**Image Storage**: Cloudinary via next-cloudinary
- Profile picture uploads for teachers and students
- CldUploadWidget component for file handling
- Secure URL generation

**Database**: Prisma ORM
- Currently schema-agnostic (can work with PostgreSQL, MySQL, etc.)
- Connection string managed via environment variables
- Migration system for schema changes

**Third-Party Libraries**:
- react-hook-form: Form state management and validation
- zod: Schema validation
- recharts: Data visualization
- react-big-calendar: Schedule/timetable views
- react-calendar: Date picker
- react-toastify: User notifications
- moment: Date manipulation for calendar

**Development Tools**:
- TypeScript for type safety
- ESLint with Next.js configuration
- Tailwind CSS for styling
- ts-node for running TypeScript seed scripts