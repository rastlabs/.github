# Contributing to Rast Labs

This document defines the development standards and contribution guidelines for Rast Labs repositories.

## 1. Project Management

Jira is the primary platform for task and project management.

- Every planned development activity should have a Jira issue.
- Branches, commits and pull requests should reference the related Jira issue.
- Technical documentation should be maintained in Confluence or in the repository when appropriate.

## 2. Branch Strategy

The main branch is the primary stable branch.

Development must be performed in dedicated branches.

### Branch Naming

| Prefix | Purpose |
|---|---|
| feature/ | New functionality |
| fix/ | Bug fixes |
| hotfix/ | Urgent production fixes |
| refactor/ | Code restructuring |
| docs/ | Documentation |
| test/ | Automated tests |
| chore/ | Maintenance and configuration |
| perf/ | Performance improvements |

Format:

`<type>/<jira-key>-<short-description>`

Examples:

- `feature/KAN-15-user-authentication`
- `fix/KAN-23-login-error`
- `refactor/KAN-31-database-service`
- `docs/KAN-42-api-documentation`

## 3. Commit Convention

Rast Labs follows Conventional Commits.

Format:

`<type>(<scope>): <description>`

Include the Jira issue key in the commit message.

### Commit Types

| Type | Purpose |
|---|---|
| feat | New functionality |
| fix | Bug fix |
| docs | Documentation |
| style | Formatting changes |
| refactor | Code restructuring |
| perf | Performance improvement |
| test | Tests |
| build | Build system changes |
| ci | CI/CD changes |
| chore | Maintenance |
| revert | Reverting changes |

Examples:

- `feat(auth): implement login endpoint (KAN-15)`
- `fix(api): handle invalid requests (KAN-23)`
- `docs(readme): update setup instructions (KAN-42)`
- `refactor(database): simplify queries (KAN-31)`

### Commit Guidelines

- Write commit messages in English.
- Keep commits focused on a single purpose.
- Use clear and descriptive messages.
- Avoid committing unrelated changes together.
- Never commit credentials or sensitive information.

## 4. Development Workflow

1. Select or create a Jira issue.
2. Move the issue to In Progress.
3. Update the local main branch.
4. Create a dedicated development branch.
5. Implement the required changes.
6. Run relevant tests.
7. Commit and push the changes.
8. Open a pull request.
9. Move the Jira issue to In Review.
10. Request code review.
11. Address review feedback.
12. Merge after approval and successful checks.
13. Validate the changes.
14. Update documentation when necessary.
15. Move the Jira issue to Done when acceptance criteria are met.

## 5. Pull Requests

Pull requests must:

- Reference the related Jira issue.
- Clearly describe the changes.
- Follow the organization pull request template.
- Include relevant tests.
- Include documentation updates when necessary.
- Be reviewed before merging.

Title example:

`KAN-15 feat(auth): implement user authentication`

## 6. Code Review

Reviewers should evaluate:

- Correctness
- Readability
- Maintainability
- Architecture
- Security
- Performance
- Test coverage
- Documentation

At least one reviewer should approve a pull request before merging.

Authors should not approve their own pull requests.

Review feedback must be constructive, respectful and focused on technical improvements.

## 7. Merge Strategy

Squash and merge is the default merge strategy.

The final commit message should follow the commit convention and reference the related Jira issue.

Delete development branches after merging.

## 8. Code Quality

- Follow the project's coding standards.
- Use meaningful variable and function names.
- Avoid unnecessary complexity.
- Remove unused code.
- Avoid unnecessary dependencies.
- Maintain consistent formatting.
- Write tests for relevant functionality.
- Document important technical decisions.

## 9. Security

- Never commit passwords, API keys or access tokens.
- Use environment variables for sensitive configuration.
- Follow the principle of least privilege.
- Keep dependencies updated.
- Report security vulnerabilities privately.
- Do not expose confidential company information.

## 10. Documentation

Confluence is the primary platform for organizational and technical knowledge.

Repositories should contain documentation necessary to understand, configure, develop and execute the project.

Significant architectural decisions should be documented using Architecture Decision Records (ADRs).

## 11. Definition of Done

A development task is considered complete when:

- [ ] Acceptance criteria are satisfied.
- [ ] Implementation is complete.
- [ ] Relevant tests are passing.
- [ ] Code review is complete.
- [ ] Changes are merged.
- [ ] Documentation is updated when necessary.
- [ ] Security and quality requirements are satisfied.
- [ ] The Jira issue is updated.

## 12. Exceptions

Project-specific requirements may extend these guidelines when necessary.

Exceptions must be discussed and documented by the responsible team.

---

Rast Labs — Engineering Standards
