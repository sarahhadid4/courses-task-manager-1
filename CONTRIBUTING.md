This repository is maintained by a team of five:

- Sarah Ahmed Saeed
- Omar Saeed Mahran
- Amr Mohamed Nasr-Eldin
- Mohamed Saleh
- Mohamed Ayman

We use GitHub to share changes and keep a clear record of the work. Please make commits under your own GitHub identity so the project history shows each person's actual contributions.

## Branches

Keep `main` in a stable state. Work on a separate branch instead of making changes directly on `main`.

Use a short name that explains the change, for example:

```text
feature/course-management
feature/admin-dashboard
fix/date-validation
test/api-permissions
docs/project-readme
```

Create a branch from the latest `main`:

```bash
git checkout main
git pull
git checkout -b feature/short-description
```

## Commits

Make commits small enough for another team member to understand. Write a short message that describes what changed:

```text
feat(tasks): add task attachment download
fix(auth): reject expired refresh tokens
test(api): cover task ownership checks
docs: update project setup instructions
```

Use your own name and email for Git commits. For example:

```bash
git config user.name "Your Name"
git config user.email "your-github-email@example.com"
```

Replace the example values with your own details.

## Pull requests

When your change is ready:

1. Push your branch to GitHub.
2. Open a pull request targeting `main`.
3. Explain what you changed and how you tested it.
4. Ask another team member to review the change.
5. Fix any issues raised during review.
6. Merge after the required checks pass and the change is approved.

Use the pull-request template in `.github/pull_request_template.md` to keep the description and checks consistent.

## Testing before a pull request

Run the tests related to your change. The back-end integration tests need PostgreSQL and the seeded demo accounts. The front-end tests use Playwright and require its Chromium browser to be installed.

The GitHub Actions workflow also runs the back-end tests, front-end tests, production-build check and secret scan. A pull request should not be merged while required checks are failing.

## Protecting project credentials

- Do not commit `.env` files, passwords, access tokens, database URLs or deploy-hook URLs.
- Use `server/.env.example` as a template for local configuration.
- Store production values in Render environment settings or GitHub Actions secrets and variables.
- If a real secret is accidentally pushed, replace or rotate it. Deleting it in a later commit does not make the exposed value safe again.

## Team contribution record

The five team members are listed above. Record each person's actual work through their commits and pull requests. Do not assign a feature to a member in this document unless that person completed or contributed to it.
