# CLAUDE.md - AI Assistant Guide for first-project

This document provides comprehensive guidance for AI assistants working with this codebase. Last updated: 2025-12-15

## Table of Contents
- [Project Overview](#project-overview)
- [Repository Structure](#repository-structure)
- [Development Workflow](#development-workflow)
- [Git Conventions](#git-conventions)
- [Code Conventions](#code-conventions)
- [AI Assistant Guidelines](#ai-assistant-guidelines)
- [Common Tasks](#common-tasks)

## Project Overview

**Repository:** Repo-devp/first-project
**Status:** Initial setup phase
**Purpose:** [To be defined as project develops]

### Current State
This is a newly initialized repository with minimal structure. The project is in its early stages and will evolve as development progresses.

### Key Files
- `README.md` - Project documentation and overview

## Repository Structure

```
first-project/
├── .git/              # Git version control
├── README.md          # Project documentation
└── CLAUDE.md          # This file - AI assistant guide
```

### Directory Organization Principles
As the project grows, follow these conventions:
- `/src/` - Source code files
- `/tests/` - Test files
- `/docs/` - Additional documentation
- `/scripts/` - Utility scripts
- `/config/` - Configuration files
- `/.github/` - GitHub workflows and templates

## Development Workflow

### Branch Strategy

**Main Branch:** `main` (or default branch)
**Feature Branches:** Use descriptive names prefixed with type
- `feature/` - New features
- `fix/` - Bug fixes
- `docs/` - Documentation updates
- `refactor/` - Code refactoring
- `claude/` - AI assistant automated changes (with session ID suffix)

**Current Working Branch:** `claude/claude-md-mj7ngk8pt9yllzkk-9Odiv`

### Git Workflow Steps

1. **Check Current State**
   ```bash
   git status
   git log --oneline -10
   ```

2. **Make Changes**
   - Read files before modifying
   - Make focused, atomic commits
   - Write clear commit messages

3. **Commit Changes**
   ```bash
   git add <files>
   git commit -m "type: clear description"
   ```

4. **Push to Remote**
   ```bash
   git push -u origin <branch-name>
   ```

### Commit Message Convention

Format: `<type>: <description>`

Types:
- `feat` - New feature
- `fix` - Bug fix
- `docs` - Documentation changes
- `style` - Code style/formatting
- `refactor` - Code refactoring
- `test` - Adding/updating tests
- `chore` - Maintenance tasks

Examples:
- `feat: add user authentication module`
- `fix: resolve null pointer in data parser`
- `docs: update API documentation`
- `refactor: simplify configuration loading`

## Git Conventions

### Push Requirements
- Always use `git push -u origin <branch-name>` for first push
- Branch names starting with `claude/` must end with matching session ID
- Retry network failures up to 4 times with exponential backoff (2s, 4s, 8s, 16s)

### Pull/Fetch Best Practices
- Prefer specific branch fetching: `git fetch origin <branch-name>`
- Use `git pull origin <branch-name>` for updates
- Apply same retry logic for network failures

### Commit Best Practices
- NEVER skip hooks (--no-verify) unless explicitly requested
- NEVER force push to main/master without explicit permission
- Check authorship before amending: `git log -1 --format='%an %ae'`
- Only amend commits that haven't been pushed
- Avoid empty commits

## Code Conventions

### General Principles
1. **Read Before Modifying** - Always read files before suggesting changes
2. **Minimal Changes** - Only modify what's necessary for the task
3. **Avoid Over-Engineering** - Keep solutions simple and focused
4. **Security First** - Check for OWASP top 10 vulnerabilities
5. **No Premature Abstraction** - Don't create utilities for one-time use

### What NOT to Do
- Don't add features beyond what was requested
- Don't refactor code that isn't being changed
- Don't add comments/docstrings to unchanged code
- Don't use backwards-compatibility hacks for unused code
- Don't add error handling for impossible scenarios
- Don't create abstractions before they're needed

### File Operations
- Use `Read` tool to read files (not cat/head/tail)
- Use `Edit` tool to modify files (not sed/awk)
- Use `Write` tool to create new files (not echo/heredoc)
- Prefer editing existing files over creating new ones

## AI Assistant Guidelines

### Before Starting Any Task

1. **Understand Context**
   - Read relevant files
   - Check git status and recent commits
   - Review any related documentation

2. **Plan Complex Tasks**
   - Use `TodoWrite` for tasks with 3+ steps
   - Break down large changes into smaller steps
   - Mark tasks as in_progress/completed as you work

3. **Verify Assumptions**
   - Don't assume file contents - read them
   - Don't guess URLs or paths
   - Ask for clarification when requirements are unclear

### During Development

1. **Track Progress**
   - Update todo list as you work
   - Mark ONE task as in_progress at a time
   - Complete tasks fully before moving on

2. **Make Atomic Changes**
   - One logical change per commit
   - Test changes when possible
   - Fix issues immediately when discovered

3. **Communicate Clearly**
   - Explain what you're doing and why
   - Report errors and blockers
   - Include file:line references when discussing code

### Tool Usage Best Practices

1. **Parallel Execution**
   - Run independent commands in parallel
   - Use single message with multiple tool calls
   - Don't wait unnecessarily between independent operations

2. **Appropriate Tool Selection**
   - `Task` with `Explore` agent for codebase exploration
   - `Glob` for finding files by pattern
   - `Grep` for searching code content
   - `Read` for reading file contents
   - `Edit` for modifying existing files
   - `Write` for creating new files

3. **Specialized Agents**
   - Use `claude-code-guide` for Claude Code/SDK questions
   - Use `Explore` agent for understanding codebase structure
   - Use `Plan` agent for complex architectural decisions

### Code Quality Standards

1. **Security**
   - No command injection vulnerabilities
   - No XSS vulnerabilities
   - No SQL injection vulnerabilities
   - Validate input at system boundaries only

2. **Simplicity**
   - Straightforward implementations
   - Clear variable/function names
   - Self-documenting code preferred over comments

3. **Testing**
   - Run existing tests before committing
   - Fix test failures immediately
   - Add tests for new functionality when requested

## Common Tasks

### Creating a New Feature

1. Read relevant existing code
2. Plan implementation using TodoWrite
3. Make minimal necessary changes
4. Test the changes
5. Commit with clear message
6. Push to feature branch

### Fixing a Bug

1. Reproduce/understand the issue
2. Locate the problematic code
3. Make focused fix
4. Verify fix works
5. Commit and push

### Updating Documentation

1. Read existing documentation
2. Make clear, concise updates
3. Ensure consistency with codebase
4. Commit with `docs:` prefix

### Refactoring Code

1. Understand existing implementation
2. Plan refactoring approach
3. Make behavior-preserving changes
4. Verify functionality unchanged
5. Commit with `refactor:` prefix

### Code Review Checklist

Before committing, verify:
- [ ] All files are read before modification
- [ ] Changes are minimal and focused
- [ ] No security vulnerabilities introduced
- [ ] No over-engineering or premature abstraction
- [ ] Commit message is clear and follows convention
- [ ] Only relevant changes are staged
- [ ] Tests pass (if applicable)

## Project-Specific Conventions

### To Be Defined
As this project evolves, add project-specific conventions here:
- Coding style preferences
- Testing requirements
- Documentation standards
- Dependency management
- Build/deployment procedures
- Environment setup instructions

## Questions and Support

### For AI Assistants
- When uncertain, read the code first
- Ask for clarification rather than making assumptions
- Use TodoWrite to track complex tasks
- Follow the conventions in this document

### For Human Developers
- Update this document as conventions evolve
- Add project-specific guidelines as needed
- Keep examples and instructions current
- Review AI assistant changes carefully

---

**Document Version:** 1.0
**Last Updated:** 2025-12-15
**Next Review:** When project structure significantly changes
