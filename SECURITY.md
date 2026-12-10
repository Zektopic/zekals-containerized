# Security Policy

## Supported Versions

Security fixes are applied to the active `main` branch of
`Zektopic/zekals-containerized`.

## Reporting a Vulnerability

Please report suspected vulnerabilities privately rather than opening a public
GitHub issue.

- **Preferred:** Use GitHub's private vulnerability reporting
  (`Security` tab -> `Report a vulnerability` on
  `Zektopic/zekals-containerized`).
- **If private reporting is unavailable:** Contact a repository maintainer
  privately before publishing exploit details.

When reporting an issue, please include:

- Affected component (`za-frontend`, `za-backend`, `native/gaze-core`, Docker
  configuration, or setup scripts)
- Steps to reproduce using **synthetic data only**
- Impact assessment and any suggested remediation

**Never include** `.env` files, `TRACKER_TOKEN` values, model binaries, camera
images, personal phrases, or clinical/patient information in any bug report.

## Security Model & Controls

zekALS is designed for a trusted local user with no required cloud services or
persisted message history. See [docs/security.md](docs/security.md) for the full
threat model, trust boundaries, container hardening details, and dependency
maintenance guidance.
