# MarketCast Engineering Standards — Kiro Power

This repository contains the **MarketCast Engineering Standards** Kiro Power, which provides organization-wide development guardrails and steering for all MarketCast developers.

## What is this?

A [Kiro Power](https://kiro.dev/docs/powers/) that automatically applies our engineering standards during development. Once installed, Kiro will enforce these guidelines in every interaction — no need to remember them manually.

### Standards covered:

1. Dependency impact analysis
2. Hard-coded value detection
3. Unit testing for features and bug fixes
4. README and CHANGELOG updates
5. Clean code practices
6. Docstrings with reference annotations
7. Sensitive information checks
8. AWS resource provisioning confirmation
9. Local test output in `.data/` directory
10. `.data` in `.gitignore`
11. ARM64 Docker images
12. ARM architecture in Bitbucket pipelines
13. No production access
14. Feature branch workflow
15. No direct push to any branch

## Installation

1. **Clone this repository:**
   ```bash
   git clone <this-repo-url>
   ```

2. **Open Kiro**

3. **Open the Powers panel** (click the Powers icon in the sidebar)

4. **Click "Add Custom Power"**

5. **Select "Local Directory"**

6. **Navigate to the `marketcast-engineering-standards/` folder** inside the cloned repo (the folder containing `POWER.md`)

7. **Click "Add"**

That's it — the engineering standards are now active in your Kiro sessions.

## Updating

When new standards are added to this repository:

1. Pull the latest changes in your cloned copy:
   ```bash
   cd /path/to/engineering-standards
   git pull
   ```

2. Kiro will pick up the changes automatically on next session, or you can refresh the power from the Powers panel.

## Contributing

To add or modify engineering standards:

1. Create a feature branch: `feature/{ticket-id}-update-standards`
2. Edit `POWER.md`
3. Submit a pull request for review
4. After merge, notify the team to pull latest

## Repository Structure

```
.
├── README.md
└── marketcast-engineering-standards/
    ├── POWER.md                                    # Power definition and full standards
    └── steering/
        └── marketcast-engineering-standards.md     # Auto-applied steering rules
```

## Who do I talk to?

- Repository owner: MarketCast Engineering
- For questions about specific standards, raise a discussion in the team channel
