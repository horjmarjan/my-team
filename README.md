# My Team

A team management application for organizing people, roles, and collaboration in one place.

## Overview

My Team helps small and mid-sized teams keep track of who they are, what they do, and how they work together. It provides a clear view of team structure, current responsibilities, and shared context so members can stay aligned without endless status meetings.

## Features

- **Team directory** — Maintain profiles for every member with role, contact info, skills, and availability.
- **Org structure** — Group members into squads, departments, or projects and visualize reporting lines.
- **Roles & permissions** — Define who can view, edit, or administer team data.
- **Task assignments** — Assign work items to members, track status, and view individual workloads.
- **Activity feed** — See recent updates across the team in a single timeline.
- **Search & filters** — Quickly find people by name, role, skill, or project.

## Tech Stack

- Frontend: React + TypeScript
- Backend: Node.js with Express
- Database: PostgreSQL
- Auth: JWT-based session tokens

## Getting Started

### Prerequisites

- Node.js 18+
- npm or pnpm
- PostgreSQL 14+

### Installation

```bash
git clone https://github.com/horjmarjan/my-team.git
cd my-team
npm install
```

### Configuration

Copy `.env.example` to `.env` and set the required variables:

```
DATABASE_URL=postgres://user:pass@localhost:5432/myteam
JWT_SECRET=your-secret-here
PORT=3000
```

### Running Locally

```bash
npm run dev
```

The app will be available at `http://localhost:3000`.

## Project Structure

```
my-team/
├── client/       # React frontend
├── server/       # Express API
├── db/           # Migrations and seed data
└── docs/         # Additional documentation
```

## Contributing

Contributions are welcome. Please open an issue to discuss significant changes before submitting a pull request.

## License

MIT
