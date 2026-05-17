## Implementation Technologies

### Data Sharing & Database
HawksRFit shares data among users (accounts, workouts, streaks, leaderboards).

- **Database Server:** MySQL  
- **ORM:** Prisma  

**Why MySQL + Prisma?**
- Relational structure fits user, workout, and leaderboard data
- Prisma simplifies schema design and database queries
- Compatible with university-hosted environments

---

### Web Application

#### Client Technology (Front-End)
- React.js
- TypeScript
- Vite
- Tailwind CSS

**Purpose:**
- Component-based UI using React
- Type safety with TypeScript
- Tailwind CSS for fast, consistent styling

---

#### Server Technology (Back-End)
- Node.js
- Prisma ORM
- MySQL

**Purpose:**
- Prisma connects application logic to the MySQL database
- Unified frontend and backend codebase

---

### DevOps & Collaboration Tools
- GitHub Actions – CI/CD pipeline

---

## Developer Guide

This guide explains how to install the required tools and begin developing HawksRFit.

---
### Required Tools

#### Homebrew (For Mac)

Package manager required for installing MySQL and other native dependencies on macOS.

Install:
`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

Add Homebrew to PATH (Apple Silicon):
`echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile`
`eval "$(/opt/homebrew/bin/brew shellenv)"`

---

#### Node.js
Required to run the Next.js application and backend services.

Download:  
https://nodejs.org/en/download/

OR

With Homebrew:
`brew install node`

---

#### MySQL
Database server used to store application data.

Download:  
https://dev.mysql.com/downloads/mysql/

Install with Homebrew:
`brew install mysql`

Start MySQL:
`brew services start mysql`

MySQL driver: 
`npm install mysql2`

---

#### Prisma CLI
Used to manage database schema and queries.

Documentation & Install:  
https://www.prisma.io/docs/getting-started

Install via NPM:
`npm install prisma --save-dev`
`npm install @prisma/client`

---

### Project Setup

Clone the repository:
`git clone https://github.com/UNCW-CSC-450/450project-team-3.git`
`cd 450project-team-3`

Install dependencies:
`npm install`

Start the development server:
`npm run dev`

# For future DB use

Initialize Prisma:
`npx prisma init`

Configure the database connection in .env:
DATABASE_URL="mysql://username:password@localhost:3306/hawksrfit"

Create the database:
CREATE DATABASE hawksrfit;

Run Prisma migrations:
`npx prisma migrate dev`

### Videos

React.js
https://www.youtube.com/watch?v=hn80mWvP-9g