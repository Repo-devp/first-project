# CLAUDE.md - AI Assistant Guide for first-project

**Last Updated:** 2025-12-09
**Repository:** first-project
**Current State:** Initial setup - minimal codebase

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Repository Structure](#repository-structure)
3. [Development Workflow](#development-workflow)
4. [Coding Conventions](#coding-conventions)
5. [Git Practices](#git-practices)
6. [AI Assistant Guidelines](#ai-assistant-guidelines)
7. [Common Tasks](#common-tasks)
8. [Project-Specific Notes](#project-specific-notes)

---

## Project Overview

### Current State
This repository is in its initial stages with minimal setup. It currently contains:
- A basic README.md file
- Git repository initialization
- This CLAUDE.md documentation file

### Purpose
This project is a starter repository that can be developed into any type of application. As the project evolves, this document should be updated to reflect the actual architecture, technologies, and conventions adopted.

### Tech Stack
*To be determined as project develops*

Potential stacks to consider:
- **Web Application:** Node.js, Python (Flask/Django), Ruby on Rails
- **Frontend:** React, Vue, Angular, Svelte
- **Mobile:** React Native, Flutter
- **Backend:** Express, FastAPI, Spring Boot
- **Database:** PostgreSQL, MongoDB, MySQL, SQLite

---

## Repository Structure

### Current Structure
```
first-project/
├── .git/               # Git repository data
├── README.md           # Project documentation
└── CLAUDE.md          # This file - AI assistant guide
```

### Recommended Future Structure

As the project grows, consider adopting one of these common structures:

**For a Node.js/JavaScript project:**
```
first-project/
├── src/                # Source code
│   ├── components/     # Reusable components
│   ├── utils/          # Utility functions
│   ├── services/       # Business logic/API services
│   └── index.js        # Entry point
├── tests/              # Test files
├── docs/               # Additional documentation
├── public/             # Static assets
├── .gitignore          # Git ignore rules
├── package.json        # Dependencies and scripts
├── README.md           # Project documentation
└── CLAUDE.md          # This file
```

**For a Python project:**
```
first-project/
├── src/                # Source code
│   ├── __init__.py
│   └── main.py
├── tests/              # Test files
├── docs/               # Additional documentation
├── requirements.txt    # Python dependencies
├── .gitignore          # Git ignore rules
├── README.md           # Project documentation
└── CLAUDE.md          # This file
```

---

## Development Workflow

### Setting Up Development Environment

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd first-project
   ```

2. **Install dependencies:**
   *Will depend on chosen tech stack*

3. **Create feature branch:**
   ```bash
   git checkout -b feature/your-feature-name
   ```

### Development Cycle

1. **Before starting work:**
   - Read relevant code files
   - Understand existing patterns
   - Check for related issues or PRs

2. **During development:**
   - Write clean, maintainable code
   - Follow established conventions
   - Add tests for new functionality
   - Keep commits atomic and well-described

3. **Before committing:**
   - Run tests if they exist
   - Run linters/formatters if configured
   - Review your changes
   - Ensure no sensitive data is committed

4. **Committing changes:**
   - Write clear, descriptive commit messages
   - Follow conventional commit format (if adopted)
   - Stage only relevant changes

---

## Coding Conventions

### General Principles

1. **Readability First:** Code should be self-documenting where possible
2. **DRY (Don't Repeat Yourself):** Extract common patterns into reusable functions
3. **KISS (Keep It Simple):** Avoid over-engineering solutions
4. **Consistent Style:** Follow language-specific style guides
5. **Error Handling:** Handle errors gracefully with appropriate logging

### File Naming

- Use lowercase with hyphens for files: `user-service.js`, `data-processor.py`
- Use consistent extensions based on file type
- Group related files in appropriate directories

### Code Style

*To be defined based on chosen tech stack. Consider adopting:*
- **JavaScript/TypeScript:** ESLint + Prettier
- **Python:** PEP 8, Black, pylint
- **Ruby:** RuboCop
- **Java:** Google Java Style Guide

### Comments and Documentation

- Add comments for complex logic, not obvious code
- Use JSDoc/docstrings for function documentation
- Keep comments up-to-date with code changes
- Document "why" not "what" when possible

### Testing

- Write unit tests for business logic
- Write integration tests for API endpoints
- Aim for meaningful test coverage, not just high percentages
- Follow AAA pattern: Arrange, Act, Assert

---

## Git Practices

### Branch Naming

Use descriptive branch names with prefixes:
- `feature/` - New features
- `bugfix/` - Bug fixes
- `hotfix/` - Urgent production fixes
- `refactor/` - Code refactoring
- `docs/` - Documentation updates
- `test/` - Test additions or modifications

**Examples:**
- `feature/user-authentication`
- `bugfix/login-validation`
- `docs/api-endpoints`

### Commit Messages

Follow this format for clarity:

```
<type>: <subject>

<body (optional)>

<footer (optional)>
```

**Types:**
- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation changes
- `style:` - Code style changes (formatting, etc.)
- `refactor:` - Code refactoring
- `test:` - Adding or updating tests
- `chore:` - Maintenance tasks

**Examples:**
```
feat: add user registration endpoint

Implement POST /api/register with email validation
and password hashing using bcrypt

Closes #123
```

```
fix: resolve null pointer in data parser

Check for null values before accessing properties
to prevent runtime errors
```

### Merge Strategy

- Keep commits clean and logical
- Squash small fixup commits before merging
- Use pull requests for code review
- Ensure tests pass before merging

---

## AI Assistant Guidelines

### When Working on This Project

1. **Always Read Before Writing:**
   - Never propose changes to code you haven't read
   - Understand the context before making modifications
   - Check for existing patterns and follow them

2. **Be Surgical, Not Creative:**
   - Only make changes that are directly requested
   - Don't add unrequested features or refactorings
   - Don't add comments/docstrings to unchanged code
   - Avoid over-engineering solutions

3. **Security First:**
   - Never introduce vulnerabilities (XSS, SQL injection, etc.)
   - Validate user input at system boundaries
   - Don't commit sensitive data (API keys, passwords)
   - Follow security best practices for the tech stack

4. **Respect Project State:**
   - Don't add backwards-compatibility hacks unnecessarily
   - Delete unused code completely, don't comment it out
   - Use the project's existing tools and dependencies
   - Don't introduce new dependencies without good reason

5. **Use Tools Efficiently:**
   - Use Task tool for complex, multi-step explorations
   - Run independent commands in parallel when possible
   - Use specialized tools (Read, Edit, Write) over bash for file operations
   - Use TodoWrite to track progress on multi-step tasks

6. **Communication:**
   - Be concise and clear
   - Don't use emojis unless requested
   - Output text directly, not through bash echo
   - Reference code locations as `file_path:line_number`

### Error Handling

If you encounter errors:
1. Read the error message carefully
2. Check relevant files and configurations
3. Fix the root cause, not symptoms
4. Test the fix before considering it complete
5. If blocked, explain the issue clearly to the user

### Testing Approach

1. Run existing tests before making changes
2. Ensure tests pass after your changes
3. Add tests for new functionality if test framework exists
4. Don't mark tasks complete if tests are failing

---

## Common Tasks

### Adding a New Feature

1. Read and understand related existing code
2. Plan the implementation (use TodoWrite for complex features)
3. Implement the feature following existing patterns
4. Add tests if testing framework exists
5. Update documentation if needed
6. Commit with clear message
7. Push to feature branch

### Fixing a Bug

1. Reproduce and understand the bug
2. Locate the root cause
3. Implement the minimal fix needed
4. Verify the fix resolves the issue
5. Ensure no regressions
6. Commit with descriptive message

### Refactoring Code

Only refactor when explicitly requested:
1. Ensure tests exist and pass
2. Make incremental changes
3. Run tests after each significant change
4. Keep refactoring separate from feature changes
5. Document any API changes

### Adding Dependencies

Before adding new dependencies:
1. Check if existing dependencies can solve the problem
2. Verify the package is maintained and secure
3. Consider bundle size impact (for frontend projects)
4. Document why the dependency is needed
5. Update relevant dependency files (package.json, requirements.txt, etc.)

---

## Project-Specific Notes

### Current Development Branch

Development should occur on branches following this pattern:
- `claude/claude-md-*` - AI assistant feature branches

### Git Operations

**Push operations:**
```bash
git push -u origin <branch-name>
```
- Branch names should start with 'claude/' and include session ID
- Retry up to 4 times with exponential backoff on network errors (2s, 4s, 8s, 16s)

**Fetch operations:**
```bash
git fetch origin <branch-name>
```
- Prefer fetching specific branches
- Use same retry logic as push on failures

### Updating This Document

This CLAUDE.md file should be updated when:
- Project structure changes significantly
- New conventions are adopted
- Tech stack is chosen or modified
- New tools or frameworks are integrated
- Development workflows change

**How to update:**
1. Read the current CLAUDE.md completely
2. Identify outdated or missing information
3. Make targeted updates to affected sections
4. Update the "Last Updated" date at the top
5. Commit with message: `docs: update CLAUDE.md with [changes made]`

---

## Getting Help

If you're an AI assistant working on this project and encounter ambiguity:
1. Check this CLAUDE.md file first
2. Read relevant documentation files (README, docs/)
3. Examine existing code for patterns
4. If still unclear, ask the user for clarification

If you're a human developer:
- This file is designed to guide AI assistants
- You can also use it as a quick reference for project conventions
- Keep it updated as the project evolves

---

## Changelog

### 2025-12-09
- Initial creation of CLAUDE.md
- Documented minimal repository state
- Established framework for future development
- Added comprehensive guidelines for AI assistants

---

*This document is a living guide that should evolve with the project. Keep it accurate and up-to-date.*
