---
name: "marketcast-engineering-standards"
displayName: "MarketCast Engineering Standards"
description: "Organization-wide engineering guardrails and steering for MarketCast developers. Covers clean code practices, security, AWS infrastructure, CI/CD pipelines, and git workflow standards."
keywords: ["marketcast", "engineering-standards", "guardrails", "steering", "coding-standards", "develop", "plan", "fix", "analyze", "bugfix", "issue", "feature", "implement", "refactor", "debug", "build", "deploy", "test", "review", "jira", "task"]
author: "MarketCast Engineering"
---

# MarketCast Engineering Standards

## Overview

This power provides MarketCast Engineering's organization-wide development standards and guardrails. When installed, these guidelines are automatically applied during all development interactions, ensuring consistency across teams and projects.

These standards cover code quality, security, infrastructure, CI/CD, and git workflow practices that every MarketCast developer should follow.

## Engineering Guardrails

### 1. Dependency Impact Analysis

Before modifying any component, check for interdependent components and assess the impact of the change on them. Search the codebase for all callers and consumers of any interface being modified. Update every dependent site in the same change to prevent integration breaks.

**Key actions:**
- Identify all downstream consumers before making changes
- Update all dependent call sites in the same changeset
- Document breaking changes clearly

### 2. Hard-Coded Values

Check if code contains any hard-coded values. Flag them and ask for an explanation before proceeding.

**What to flag:**
- Magic numbers or strings embedded in logic
- URLs, ports, or hostnames written directly in code
- Thresholds, limits, or configuration values not externalized
- Any value that could change between environments

**Acceptable exceptions (with explanation):**
- Mathematical constants
- Protocol-defined values
- Values that are truly invariant

### 3. Unit Testing

Write unit test cases for every new feature and bug fix. Tests should be written alongside the implementation, not as an afterthought.

**Requirements:**
- Cover happy path and edge cases
- Test error handling paths
- Use descriptive test names that explain the scenario
- Mock external dependencies appropriately
- Aim for meaningful coverage, not just line count

### 4. Documentation Updates

Update `README.md` and `CHANGELOG.md` after a feature is developed or a bug is fixed.

**README.md updates:**
- New features or capabilities
- Changed configuration options
- Updated setup instructions
- New dependencies or prerequisites

**CHANGELOG.md updates:**
- Use semantic versioning categories (Added, Changed, Fixed, Removed)
- Include date and brief description
- Reference ticket/issue numbers where applicable

### 5. Clean Code Practices

Follow clean code practices across all codebases.

**Principles:**
- Single Responsibility: Each function/class does one thing well
- DRY (Don't Repeat Yourself): Extract common logic
- KISS (Keep It Simple): Prefer simple solutions over clever ones
- Meaningful naming: Variables, functions, and classes should be self-explanatory
- Small functions: Keep functions focused and concise
- Consistent formatting: Follow the project's established style
- No dead code: Remove unused imports, variables, and functions

### 6. Documentation Strings

Every function, class, and method should have self-explanatory docstrings. Include `reference from` and `reference to` annotations. Whenever an object is changed, update its docstrings as well.

**Docstring requirements:**
- Purpose: What the function/class does
- Parameters: Type and description of each parameter
- Returns: Type and description of return value
- Raises: Exceptions that may be raised
- Reference from: Where this is called from
- Reference to: What this calls or depends on

**Example (Python):**
```python
def calculate_discount(price: float, tier: str) -> float:
    """Calculate the discount amount based on customer tier.

    Args:
        price: The original price of the item.
        tier: Customer tier level ('gold', 'silver', 'bronze').

    Returns:
        The discount amount to subtract from the price.

    Raises:
        ValueError: If tier is not a recognized level.

    Reference from:
        - order_service.process_order()
        - cart_service.apply_promotions()

    Reference to:
        - tier_config.get_discount_rate()
    """
```

### 7. Sensitive Information

Make sure no sensitive information exists as constants, in `.env` or `.ini` files committed to version control.

**Rules:**
- Never commit secrets, API keys, tokens, or passwords
- Use environment variables or secret management services (AWS Secrets Manager, Parameter Store)
- Add `.env`, `.ini`, and credential files to `.gitignore`
- Use placeholder values in example config files (e.g., `.env.example`)
- Audit commits before pushing for accidentally included secrets

### 8. AWS Resource Provisioning

If the requirement involves using an AWS resource, confirm with the user whether the AWS resource needs provisioning or already exists.

**Before writing infrastructure code:**
- Ask: "Does this resource already exist, or should I provision it?"
- If provisioning: Use CDK with proper tagging, encryption, and least-privilege IAM
- If existing: Get the resource ARN/name and reference it appropriately
- Never assume a resource exists or needs creation without confirmation

### 9. Local Testing Output

Any output files created during local testing should go in `.data/{module_name}/` directory.

**Rules:**
- Create output directory structure: `.data/{module_name}/`
- Never commit test output files
- Ensure `.data` is in `.gitignore`
- Clean up test artifacts after use

### 10. Gitignore Configuration

`.data` directory should always be part of `.gitignore`.

**Standard .gitignore entries:**
```
.data/
.env
*.ini
__pycache__/
node_modules/
.venv/
```

### 11. ARM64 Architecture for Docker

Use ARM64 architecture for creating Docker images and deploy on ARM64-compliant infrastructure in AWS.

**Docker build requirements:**
- Build images targeting `linux/arm64` platform
- Use ARM64-compatible base images
- Test locally on ARM64 if possible
- Deploy to ARM64 instances (e.g., AWS Graviton)

**Example Dockerfile:**
```dockerfile
FROM --platform=linux/arm64 python:3.11-slim
# ... rest of Dockerfile
```

### 12. Bitbucket Pipeline Architecture

Use ARM architecture in Bitbucket pipelines to ensure images are built using ARM64 architecture.

**Pipeline configuration:**
```yaml
pipelines:
  default:
    - step:
        name: Build and Deploy
        runtime:
          cloud:
            arch: arm
        script:
          - docker build -t my-image .
          - docker push my-image
```

### 13. Production Access

Never access production systems directly. All production interactions must go through proper deployment pipelines and approved access mechanisms.

**Rules:**
- No direct SSH to production instances
- No manual database queries on production
- Use read replicas for data investigation
- All changes go through CI/CD pipelines
- Use staging/UAT environments for testing

### 14. Git Branching

Always work in a feature branch. Never push to `development`, `main`, or `master` branches directly.

**Branch naming convention:**
- Feature: `feature/{ticket-id}-{short-description}`
- Bugfix: `bugfix/{ticket-id}-{short-description}`
- Hotfix: `hotfix/{ticket-id}-{short-description}`

**Workflow:**
- Create branch from `development`
- Make changes in feature branch
- Create pull request for review
- Merge only after approval

### 15. No Direct Push

Never push code directly to any branch from the development environment. All code must go through pull requests and code review.

**Process:**
- Commit locally
- Create pull request via Bitbucket
- Get peer review and approval
- Merge through the PR interface

## Additional Standards

### Python Environment

- Always use a virtual environment for any `pip` commands
- Use `loguru` instead of `print` statements in Python files
- Follow PEP 8 style guidelines

### AWS CDK Compliance

When writing CDK code, ensure compliance with all AWS standards, rules, and policies:
- Enable encryption at rest and in transit
- Apply least-privilege IAM policies
- Use proper tagging strategies
- Enable logging and monitoring
- Follow Well-Architected Framework principles

## Quick Reference Checklist

Use this checklist before submitting any pull request:

- [ ] Checked for interdependent components
- [ ] No hard-coded values (or justified exceptions)
- [ ] Unit tests written for new/changed code
- [ ] README.md updated (if applicable)
- [ ] CHANGELOG.md updated
- [ ] Clean code practices followed
- [ ] Docstrings added/updated with references
- [ ] No sensitive information in code or config
- [ ] AWS resource provisioning confirmed
- [ ] Test outputs in `.data/` directory
- [ ] `.data` in `.gitignore`
- [ ] Docker images target ARM64
- [ ] Pipeline uses ARM architecture
- [ ] No production access
- [ ] Working in feature branch
- [ ] Code submitted via pull request
