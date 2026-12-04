# Courses Task Manager — Team Project Report

## Introduction

We developed Courses Task Manager as a web application for managing university courses and academic tasks. Our aim was to provide separate workspaces for students, instructors and administrators while keeping each user's information protected.

This report describes the work included in our project repository and the way the main parts fit together.

## Team

The project was prepared by five team members:

1. Sarah Ahmed Saeed
2. Omar Saeed Mahran
3. Amr Mohamed Nasr-Eldin
4. Mohamed Saleh
5. Mohamed Ayman

We worked as one team on the application and its supporting project files. Git commits and pull requests are the record to use for identifying each person's individual contribution.

## What the application does

### Student workspace

Students can register and sign in, add the courses they are taking, and organize assignments, projects, exams, quizzes and other tasks. Each task can include a due date, priority, notes and file attachments. Students can also search and filter their tasks and access reminders and notifications.

### Instructor workspace

Instructors have the course and task-management features, with additional task types for lectures, online sessions, attendance and grading. Their workspace is separate from the student interface.

### Administrator workspace

Administrators can review user accounts, approve or reject administrator-access requests, activate or deactivate accounts, and view audit records and uploaded files.

New accounts start without preloaded courses. Users add the courses they need themselves.

## Application structure

The front end is built with HTML, CSS and JavaScript. It communicates with a Node.js and Express API. The API validates requests, checks authentication and permissions, and reads or updates the PostgreSQL database.

Task attachments are stored in PostgreSQL as binary data and linked to their tasks. This avoids depending on the local disk of the web server, which may not persist when a cloud service is redeployed.

## Security work

We included security measures in the application and its deployment configuration:

- SQL statements use parameterized queries.
- Request data is validated, and free-text content is sanitized before it is stored.
- The front end escapes values before rendering them.
- A Content Security Policy and security-related HTTP headers are configured.
- The API and WebSocket connections use an origin allow-list.
- Rate limits are applied to API requests, with tighter limits for login and registration.
- Passwords are hashed with Argon2id.
- JWT verification checks the permitted signing algorithm, and production startup checks secret configuration.
- File uploads are checked by extension and file signature.
- Routes check account roles and ownership so that users cannot access another user's private records.
- Error responses do not expose server stack traces.
- Local environment files are excluded from Git, and the CI workflow includes a secret scan.

## Testing

We added automated tests in three areas:

| Test area | What it covers | Tests in the current suite |
|---|---|---:|
| Backend unit tests | Input sanitization, rate limiting, upload checks, token verification, CORS and error handling | 16 |
| API integration tests | Authentication, course and task operations, roles, attachments, ownership and security cases | 28 |
| Front-end browser tests | Sign-up, role-specific views, course management, date handling, attachments, XSS handling and logout | 16 |

The API integration tests require PostgreSQL and seeded demo accounts. The GitHub Actions workflow is configured to provide a PostgreSQL service, seed it and run the back-end tests. The front-end job installs Playwright's Chromium browser, runs the browser tests and checks the production build.

## Git and deployment setup

The repository includes:

- A GitHub Actions workflow for pull requests and pushes to `main`.
- A secret scan as part of the CI checks.
- A Render Blueprint (`render.yaml`) describing the PostgreSQL database, API service and static front end.
- A contribution guide and pull-request template for team collaboration.
- This report and the project README, which explain the application and setup process.

The workflow is configured to trigger Render deployment hooks after the required test jobs pass on `main`, then check the API health endpoint and front-end URL.

## Project status

The application source code, automated test files, security configuration, GitHub Actions workflow and Render Blueprint are included in the project. The source repository is prepared for deployment.

A public deployment should only be described as complete after the team has connected the GitHub repository to Render, entered the required environment values and GitHub secrets, and confirmed that the live health checks succeed. The actual public URLs should be recorded in the README after deployment.

Before the final release, the team should also upgrade the current Multer 1.x dependency to a maintained Multer 2.x version and commit the updated lock file. This is visible in the current `server/package.json` and is not described here as an already completed change.

## Conclusion

Courses Task Manager brings course and academic task management together in one application, with separate interfaces for students, instructors and administrators. Alongside the main features, we prepared automated tests, security controls and deployment configuration so the project can be reviewed, tested and deployed as a team.
