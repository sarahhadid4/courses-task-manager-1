# Courses Task Manager

## About the project

We developed Courses Task Manager to help students and instructors organize their university work in one place. Students can manage their courses, assignments, projects, exams and quizzes. Instructors have additional tools for lectures, online sessions, attendance and grading. Administrators have a separate area for managing users, reviewing admin requests and checking activity logs.

A new account starts with an empty course list. Each user adds the courses they want to manage.

## Team members

This project was prepared by the following five-member team:

- Sarah Ahmed Saeed
- Omar Saeed Mahran
- Amr Mohamed Nasr-Eldin
- Mohamed Saleh
- Mohamed Ayman

We worked on the project as a team across the application, database, security, testing and project setup. Individual contributions should be reflected in each member's own Git commits and pull requests.

## Main features

### Student account

- Create an account and sign in.
- Add and remove courses.
- Create and manage assignments, projects, exams, quizzes and other tasks.
- Set due dates, priorities and notes.
- Attach files to tasks and download them later.
- Search and filter tasks and view deadline reminders and notifications.

### Instructor account

- Use the course and task management features.
- Create lectures and online sessions.
- Manage attendance and grading-related items.
- Use the instructor-specific interface and task types.

### Administrator account

- View users and their account roles.
- Approve or reject requests for administrator access.
- Activate or deactivate user accounts.
- Review activity logs and uploaded files.

## Technology used

- **Front end:** HTML, CSS and JavaScript.
- **Back end:** Node.js and Express.
- **Database:** PostgreSQL.
- **Authentication:** JWT access and refresh tokens, with passwords hashed using Argon2id.
- **Validation and security:** Zod, Helmet, CORS restrictions and rate limiting.
- **Testing:** Node's test runner, Supertest and Playwright.
- **Project delivery:** GitHub Actions and a Render Blueprint configuration.

## How the application is structured

The browser displays the front end and sends requests to the Express API. The API checks the user's session and permissions before reading or changing information in PostgreSQL. Task attachments are stored in PostgreSQL as binary data and remain linked to their tasks.

```mermaid
flowchart LR
    Browser[Browser / Front end] -->|HTTPS requests| API[Node.js and Express API]
    Browser <-->|WebSocket notifications| API
    API -->|SQL queries| DB[(PostgreSQL database)]
    GitHub[GitHub Actions] -->|Tests and deployment workflow| Hosting[Render hosting]
```

## Run the project locally

### Requirements

- Node.js 22 or later.
- PostgreSQL 14 or later.

### 1. Set up the database

Create a PostgreSQL database named `student_task_manager`:

```bash
psql -U postgres -c "CREATE DATABASE student_task_manager;"
```

### 2. Configure and start the back end

Open a terminal in the project folder and run:

```bash
cd server
cp .env.example .env
```

Open `server/.env` and update `DATABASE_URL` with your local PostgreSQL username, password and database name. Add strong, separate values for `JWT_ACCESS_SECRET` and `JWT_REFRESH_SECRET`.

Then run:

```bash
npm install
npm run seed
npm start
```

The API runs at `http://localhost:4000`. Its health endpoint is `http://localhost:4000/api/health`.

### 3. Start the front end

Open a second terminal in the project root and run:

```bash
npm install
npm start
```

The local front end is served at `http://localhost:3000`.

Do not commit `server/.env`. The example file contains placeholders and can be shared safely.

## Demo accounts

The seed script creates accounts for testing the three interfaces:

| Role | Email | Password |
|---|---|---|
| Administrator | `admin@campusflow.edu` | `Admin#2026` |
| Instructor | `instructor@campusflow.edu` | `Instructor#2026` |
| Student | `student@campusflow.edu` | `Student#2026` |

These are demonstration credentials only. They must not be reused for a real deployment. A new administrator registration is held for approval by the existing administrator.

## Security work

We added security controls in the API and front end, including:

- Parameterized SQL queries to keep user input separate from SQL commands.
- Server-side validation and text sanitization, together with HTML escaping in the front end.
- A Content Security Policy and security-related HTTP headers.
- A CORS allow-list for approved front-end origins, including WebSocket connections.
- Rate limits for general API requests and stricter limits for sign-in and registration.
- JWT algorithm verification and checks for strong production secrets.
- Upload validation using both the file extension and file content signature.
- Role and ownership checks for protected routes and user data.
- Error handling that avoids returning stack traces to clients.
- Git ignore rules and a secret scan in the GitHub Actions workflow.

Uploaded attachments are stored in PostgreSQL rather than on the server's local disk. This avoids losing attachment files when a cloud host replaces an application instance during deployment.

## Automated tests

The repository includes three test groups:

| Test group | Coverage | Approximate count in the current test files |
|---|---|---:|
| Backend unit tests | Sanitization, rate limits, upload validation, JWT checks, CORS and error handling | 16 |
| API integration tests | Authentication, permissions, courses, tasks, attachments and security cases | 28 |
| Front-end browser tests | Sign-up, role-specific screens, courses, dates, attachments, XSS protection and logout | 16 |

Run the backend unit tests with:

```bash
cd server
npm run test:unit
```

The API integration tests need a running PostgreSQL database with the demo accounts seeded:

```bash
cd server
npm run seed
npm run test:integration
```

Run the front-end browser tests from the project root:

```bash
npm install
npx playwright install chromium
npm run test:frontend
```

The full `npm test` command runs the back-end and front-end test suites. The back-end integration tests require the database setup described above.

## GitHub Actions and deployment configuration

The `.github/workflows/ci.yml` workflow is configured to run when a pull request is opened or when code is pushed to `main`. It:

1. Starts a PostgreSQL service for the back-end tests.
2. Installs dependencies and prepares the test database.
3. Runs the backend unit and API integration tests.
4. Runs the Playwright front-end tests and a production-build check.
5. Runs a secret scan.
6. On a push to `main`, triggers the Render deploy hooks after the required test jobs pass and checks the deployed API and front end.

The `render.yaml` file describes three Render resources: a PostgreSQL database, the Express API and the static front end. The API and front end use HTTPS in production.

### Deployment status

The repository includes the deployment configuration, but a public deployment is only complete after the repository has been connected to Render, the required environment values and GitHub secrets have been added, and the live health check has succeeded. Add the actual GitHub and Render URLs below after completing those steps.

| Resource | URL / status |
|---|---|
| GitHub repository | Add the repository URL |
| Front-end website | Add the Render URL after deployment |
| Backend API | Add the Render URL after deployment |
| API health check | Add the `/api/health` URL after deployment |

For the exact setup steps, see [Deployment guide](#deployment-steps).

### Deployment steps

1. Create a GitHub repository and push this project to it.
2. In Render, choose **New → Blueprint** and connect the GitHub repository. Render reads `render.yaml` and creates the database, API and front-end services.
3. Set `CORS_ORIGINS` on the API to the deployed front-end origin.
4. Set `API_BASE` on the front end to the deployed API origin.
5. Copy the API and front-end Deploy Hook URLs from their Render service settings.
6. In the GitHub repository, create an environment named `production`. Add `RENDER_API_DEPLOY_HOOK` and `RENDER_WEB_DEPLOY_HOOK` as secrets, and `API_URL` and `WEB_URL` as variables.
7. Run the GitHub Actions workflow and confirm that the tests, deployment steps and live health checks succeed.
8. Add the real URLs to the table above.

Never put deploy-hook URLs, database credentials or JWT secrets in this README or in source code.

## Git workflow

We use feature branches and pull requests so that changes can be reviewed before they are merged into `main`. The `CONTRIBUTING.md` file explains the workflow. Each team member should use their own Git name and email for commits so the contribution history remains accurate.

## Current release checks

Before presenting or using the hosted version, we still need to complete the account-dependent deployment steps above, confirm that the live API and front end work, and review dependency-audit findings. In particular, the current back-end package manifest still specifies Multer 1.x; upgrade it to a maintained 2.x release and commit the updated package lock before treating the hosted version as the final release.
