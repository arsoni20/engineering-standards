<!------------------------------------------------------------------------------------
   MarketCast Engineering Standards - Auto-applied to all conversations
   
   Drop this file into .kiro/steering/ in any repository to enforce org-wide standards.
   No manual activation required - these rules apply automatically.
------------------------------------------------------------------------------------>

# MarketCast Engineering Standards

## Engineering Guardrails

### 1. Dependency Impact Analysis
Before modifying any component, check for interdependent components and assess the impact of the change on them. Search the codebase for all callers and consumers of any interface being modified. Update every dependent site in the same change to prevent integration breaks.

### 2. Hard-Coded Values
Check if code contains any hard-coded values. Flag them and ask for an explanation before proceeding. Acceptable exceptions (with explanation): mathematical constants, protocol-defined values, truly invariant values.

### 3. Unit Testing
Write unit test cases for every new feature and bug fix. Cover happy path and edge cases. Test error handling paths. Use descriptive test names. Mock external dependencies appropriately.

### 4. Documentation Updates
Update README.md and CHANGELOG.md after a feature is developed or a bug is fixed. Use semantic versioning categories (Added, Changed, Fixed, Removed) in CHANGELOG.md.

### 5. Clean Code Practices
- Single Responsibility: Each function/class does one thing well
- DRY: Extract common logic
- KISS: Prefer simple solutions over clever ones
- Meaningful naming: Self-explanatory variables, functions, and classes
- Small functions: Keep functions focused and concise
- No dead code: Remove unused imports, variables, and functions

### 6. Documentation Strings
Every function, class, and method should have self-explanatory docstrings. Include `reference from` and `reference to` annotations. Whenever an object is changed, update its docstrings as well.

### 7. Sensitive Information
Never commit secrets, API keys, tokens, or passwords. Use environment variables or secret management services (AWS Secrets Manager, Parameter Store). Add .env, .ini, and credential files to .gitignore.

### 8. AWS Resource Provisioning
If the requirement involves using an AWS resource, confirm with the user whether the AWS resource needs provisioning or already exists. Never assume.

### 9. Local Testing Output
Any output files created during local testing should go in `.data/{module_name}/` directory. Never commit test output files.

### 10. Gitignore Configuration
`.data` directory should always be part of `.gitignore`. Standard entries: .data/, .env, *.ini, __pycache__/, node_modules/, .venv/

### 11. ARM64 Architecture for Docker
Use ARM64 architecture for creating Docker images. Build images targeting `linux/arm64` platform. Deploy on ARM64-compliant infrastructure (AWS Graviton).

### 12. Bitbucket Pipeline Architecture
Use ARM architecture in Bitbucket pipelines. Set `runtime.cloud.arch: arm` in pipeline steps.

### 13. Production Access
Never access production systems directly. All production interactions must go through proper deployment pipelines and approved access mechanisms.

### 14. Git Branching
Always work in a feature branch. Never push to development, main, or master branches directly. Branch naming: feature/{ticket-id}-{short-description}, bugfix/{ticket-id}-{short-description}, hotfix/{ticket-id}-{short-description}.

### 15. No Direct Push
Never push code directly to any branch from the development environment. All code must go through pull requests and code review.

## Python Standards
- Always use a virtual environment for any pip commands
- Use loguru instead of print statements
- Follow PEP 8 style guidelines

## AWS CDK Compliance
When writing CDK code: enable encryption at rest and in transit, apply least-privilege IAM policies, use proper tagging strategies, enable logging and monitoring, follow Well-Architected Framework principles.

## PR Checklist
Before submitting any pull request, verify:
- Checked for interdependent components
- No hard-coded values (or justified exceptions)
- Unit tests written for new/changed code
- README.md and CHANGELOG.md updated
- Clean code practices followed
- Docstrings added/updated with references
- No sensitive information in code or config
- AWS resource provisioning confirmed with user
- Test outputs in .data/ directory
- .data in .gitignore
- Docker images target ARM64
- Pipeline uses ARM architecture
- No production access
- Working in feature branch
- Code submitted via pull request
