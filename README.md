::: {align="center"}
# 🎉 College TechFest

### One campus. Many talents. Infinite possibilities.

A modern, full-stack platform for discovering college-fest events,
registering participants, managing competitions, and keeping the campus
connected.

[![Project
Status](https://img.shields.io/badge/status-in%20development-orange?style=for-the-badge)](#)
[![Built
With](https://img.shields.io/badge/built%20with-Next.js-black?style=for-the-badge&logo=next.js)](#)
[![Language](https://img.shields.io/badge/language-TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](#)
[![Database](https://img.shields.io/badge/database-PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](#)

**Explore events · Register · Compete · Celebrate**

[Features](#-features) · [Tech Stack](#-tech-stack) · [Getting
Started](#-getting-started) · [Project Structure](#-project-structure) ·
[Team Workflow](#-team-workflow)
:::

------------------------------------------------------------------------

## 📖 About the Project

**College TechFest** is a web-based platform designed to bring a college
festival experience into one organized digital space. Students can
browse technical and cultural events, view event details and schedules,
register individually or as a team, and stay updated with festival
announcements.

On the organizer side, an admin dashboard provides tools to publish
events, manage registrations, coordinate schedules, and share updates.

The goal is to reduce manual coordination, make event information easy
to access, and provide participants and organizers with a smoother
festival experience.

> **Project type:** Team-based full-stack web application\
> **Repository:** `college-techfest-website`\
> **Current status:** In development

## ✨ Features

### 🎓 For Students & Participants

-   Browse all upcoming TechFest events.
-   Explore event descriptions, rules, dates, venues, and eligibility.
-   Register for individual or team-based events.
-   View registration status and event schedules.
-   Read the latest announcements and updates.
-   Access a responsive interface on desktop and mobile.

### 🛠️ For Admins & Organizers

-   Secure admin authentication.
-   Create, edit, publish, and archive events.
-   View and manage participant registrations.
-   Review team registrations and participant details.
-   Update event schedules, venues, and capacity.
-   Publish announcements.
-   View basic registration statistics.

### 🔐 Platform Capabilities

-   Role-based access control.
-   Input validation and useful error messages.
-   Protected admin routes.
-   Relational database design.
-   Responsive and accessible UI.
-   Centralized API and error handling.

## 🧰 Tech Stack

  Area              Technology               Purpose
  ----------------- ------------------------ ----------------------------------
  Frontend          Next.js + React          User interface and routing
  Language          TypeScript               Type safety
  Styling           Tailwind CSS             Responsive styling
  Backend           Next.js Route Handlers   Server-side API
  Database          PostgreSQL               Persistent data storage
  ORM               Prisma                   Database access and migrations
  Authentication    Auth.js                  User authentication
  Validation        Zod                      Validate API input
  Version Control   Git + GitHub             Collaboration and source control
  Deployment        Vercel                   Application hosting

*The stack is the planned baseline. Update this table if the team
chooses different tools.*

## 🖥️ Application Modules

  -----------------------------------------------------------------------
  Module                              Description
  ----------------------------------- -----------------------------------
  Home                                Festival introduction, highlights,
                                      and featured events

  Events                              Event catalogue with categories and
                                      details

  Registration                        Individual and team registration

  Schedule                            Event dates, timings, and venues

  Announcements                       Important festival updates

  Student Dashboard                   Participant registrations and
                                      relevant updates

  Admin Dashboard                     Event, registration, schedule, and
                                      announcement management
  -----------------------------------------------------------------------

## 🗂️ Project Structure

The following is the recommended structure for the application:

``` text
college-techfest-website/
│
├── prisma/
│   ├── schema.prisma
│   └── migrations/
│
├── public/
│   ├── images/
│   ├── icons/
│   └── logo.svg
│
├── src/
│   ├── app/
│   │   ├── (public)/
│   │   │   ├── page.tsx
│   │   │   ├── events/
│   │   │   │   ├── page.tsx
│   │   │   │   └── [slug]/page.tsx
│   │   │   ├── schedule/page.tsx
│   │   │   └── announcements/page.tsx
│   │   │
│   │   ├── (auth)/
│   │   │   ├── login/page.tsx
│   │   │   └── register/page.tsx
│   │   │
│   │   ├── dashboard/
│   │   │   ├── page.tsx
│   │   │   └── registrations/page.tsx
│   │   │
│   │   ├── admin/
│   │   │   ├── page.tsx
│   │   │   ├── events/
│   │   │   ├── registrations/
│   │   │   └── announcements/
│   │   │
│   │   ├── api/
│   │   │   ├── events/route.ts
│   │   │   ├── registrations/route.ts
│   │   │   └── announcements/route.ts
│   │   │
│   │   ├── layout.tsx
│   │   └── globals.css
│   │
│   ├── components/
│   │   ├── ui/
│   │   ├── layout/
│   │   ├── events/
│   │   └── dashboard/
│   │
│   ├── lib/
│   │   ├── prisma.ts
│   │   ├── auth.ts
│   │   ├── validations.ts
│   │   └── utils.ts
│   │
│   ├── services/
│   │   ├── event.service.ts
│   │   ├── registration.service.ts
│   │   └── announcement.service.ts
│   │
│   ├── types/
│   └── middleware.ts
│
├── .env.example
├── .gitignore
├── package.json
├── package-lock.json
├── prisma.config.ts
├── next.config.ts
├── tsconfig.json
├── postcss.config.mjs
├── eslint.config.mjs
└── README.md
```

## ⚙️ Getting Started

### Prerequisites

Install the following before starting:

-   Node.js (LTS version)
-   npm
-   PostgreSQL
-   Git

### 1. Clone the repository

``` bash
git clone https://github.com/YOUR-USERNAME/college-techfest-website.git
cd college-techfest-website
```

### 2. Install dependencies

``` bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the root directory:

``` env
DATABASE_URL="postgresql://postgres:YOUR_PASSWORD@localhost:5432/college_techfest"
AUTH_SECRET="replace-with-a-secure-random-secret"
NEXTAUTH_URL="http://localhost:3000"
```

Never commit your actual `.env` file or production secrets to GitHub.

### 4. Set up the database

After configuring PostgreSQL and the Prisma schema, run:

``` bash
npx prisma generate
npx prisma migrate dev --name init
```

### 5. Start the development server

``` bash
npm run dev
```

Open **http://localhost:3000** in your browser.

## 🗃️ Database Overview

The initial database design can use these core entities:

  Entity         Purpose
  -------------- ------------------------------------------
  User           Student and admin accounts
  Event          Festival event information
  Registration   Links participants to events
  Team           Stores team information for group events
  TeamMember     Links users to teams
  Announcement   Festival notices and updates
  Venue          Event location details

### Relationship overview

-   A user can create multiple registrations.
-   An event can have multiple registrations.
-   A team can register for a team-based event.
-   A team can contain multiple members.
-   An event can be assigned a venue.
-   Admin users can manage events and announcements.

## 🧑‍💻 Team Workflow

To keep development organized:

1.  Create GitHub Issues for tasks and bugs.
2.  Assign each issue to one team member.
3.  Create a feature branch for each task.
4.  Make small, meaningful commits.
5.  Open a Pull Request instead of pushing directly to `main`.
6.  Review and test changes before merging.
7.  Keep the README and project documentation updated.

### Branch naming

``` text
main
develop
feature/homepage
feature/event-listing
feature/registration
feature/admin-dashboard
fix/auth-validation
docs/readme
```

### Commit message examples

``` text
feat: add event listing page
feat: implement student registration
fix: validate duplicate registrations
docs: update project setup instructions
style: improve mobile navigation
```

## 🗺️ Development Roadmap

-   [ ] Finalize requirements and project scope
-   [ ] Create wireframes and UI design
-   [ ] Set up Next.js and TypeScript
-   [ ] Configure PostgreSQL and Prisma
-   [ ] Implement authentication and roles
-   [ ] Build the public homepage
-   [ ] Build event listing and event details
-   [ ] Implement individual and team registration
-   [ ] Build student dashboard
-   [ ] Build admin dashboard
-   [ ] Implement announcements and schedule
-   [ ] Add validation and error handling
-   [ ] Test core user journeys
-   [ ] Deploy the application
-   [ ] Prepare final project documentation

## 🧪 Testing Checklist

Before release, verify that:

-   [ ] Visitors can browse published events.
-   [ ] Users can register and log in.
-   [ ] Invalid registration data is rejected.
-   [ ] Duplicate registrations are handled.
-   [ ] Team registration works correctly.
-   [ ] Students cannot access admin-only routes.
-   [ ] Admins can create and update events.
-   [ ] Event capacity limits are enforced.
-   [ ] Announcements display correctly.
-   [ ] Pages work on mobile and desktop.
-   [ ] Database migrations run successfully.

## 🔒 Security Notes

-   Hash passwords if implementing custom password authentication.
-   Keep secrets in environment variables.
-   Validate all incoming data on the server.
-   Enforce authorization on the server, not only in the UI.
-   Prevent duplicate registrations with database constraints.
-   Avoid exposing private participant information publicly.
-   Use HTTPS in production.

## 🤝 Contributing

Contributions from project team members are welcome.

1.  Fork or clone the repository.
2.  Create a feature branch.
3.  Make your changes.
4.  Run the application and test your work.
5.  Open a Pull Request with a clear description.

Please avoid committing generated build folders, dependency folders,
local environment files, or secrets.

## 👥 Project Team

  Role                 Responsibility                    Team Member
  -------------------- --------------------------------- ----------------
  Project Lead         Planning, coordination, reviews   To be assigned
  Frontend Developer   UI and responsive pages           To be assigned
  Backend Developer    APIs and business logic           To be assigned
  Database Developer   Schema and database operations    To be assigned
  QA / Documentation   Testing and documentation         To be assigned

*Replace the placeholders with your actual team members.*

## 🎯 Project Objective

The objective of College TechFest is to create a centralized digital
platform that simplifies college festival management and improves the
experience for students, participants, and organizers.

The project also provides practical team-development experience through
requirement analysis, UI/UX design, frontend and backend development,
database management, testing, Git collaboration, and deployment.

------------------------------------------------------------------------

::: {align="center"}
### Built with 💻 by the College TechFest Team

**College TechFest --- Where Technology Meets Talent.**
:::
