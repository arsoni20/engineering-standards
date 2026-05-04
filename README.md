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

### Option 1: Git Repository (Recommended)

1. Open Kiro
2. Open the **Powers** panel (click the Powers icon in the sidebar)
3. Click **"Add Custom Power"**
4. Select **"Git Repository"**
5. Paste this repository URL
6. Click **Add**

### Option 2: Local Directory

1. Clone this repository locally
2. Open Kiro
3. Open the **Powers** panel
4. Click **"Add Custom Power"**
5. Select **"Local Directory"**
6. Navigate to `powers/marketcast-engineering-standards/` inside the cloned repo
7. Click **Add**

## Updating

When new standards are added to this repository:

1. Open the **Powers** panel in Kiro
2. Find **MarketCast Engineering Standards** in your installed powers
3. Click the **refresh/sync** button
4. Kiro pulls the latest version automatically

That's it — no reinstallation needed.

## Contributing

To add or modify engineering standards:

1. Create a feature branch: `feature/{ticket-id}-update-standards`
2. Edit `powers/marketcast-engineering-standards/POWER.md`
3. Submit a pull request for review
4. After merge, notify the team to refresh their power

## Repository Structure

```
.
├── README.md                              # This file
└── powers/
    └── marketcast-engineering-standards/
        └── POWER.md                       # The power (all standards live here)
```

## Who do I talk to?

- Repository owner: MarketCast Engineering
- For questions about specific standards, raise a discussion in the team channel
