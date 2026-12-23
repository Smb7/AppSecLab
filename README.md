# AppSecLab

**An end-to-end Application Security project** demonstrating vulnerability discovery, remediation, and DevSecOps practices.

This repository contains an intentionally vulnerable web application baseline and its hardened counterpart. It is designed to showcase practical skills in dynamic and static analysis, secure architecture design, vulnerability remediation, and automated security controls in CI/CD.

## ⚠️ Warning

This application is **intentionally vulnerable** and is intended **only** for educational and security testing purposes (e.g., practicing with OWASP ZAP, SAST tools, and secure development workflows).

**Do not deploy this application to any public, production, or internet-accessible environment.**

## Project Overview

AppSecLab follows a realistic Application Security workflow:

1. **Vulnerable Baseline** — A deliberately insecure web application containing common weaknesses.
2. **Discovery** — Identification of vulnerabilities using Dynamic Application Security Testing (DAST) with OWASP ZAP and Static Application Security Testing (SAST)/code scanning.
3. **Analysis & Design** — Review of findings and design of a more secure architecture.
4. **Remediation** — Implementation of code-level fixes and security controls.
5. **DevSecOps** — Integration of automated security checks via GitHub Actions to prevent regression.

## Branches

| Branch | Purpose |
|--------|---------|
| `main` | Hardened / secure version (current state after remediation and security improvements) |
| `vulnerable` | Intentionally vulnerable baseline for testing and comparison |

> **Note:** The vulnerable branch is kept for demonstration and educational purposes only.

## Technologies & Tools

*(Update this section as the project evolves)*

- **Application**: [Your stack — e.g., Python/Flask, Node.js/Express, etc.]
- **DAST**: OWASP ZAP
- **SAST / Code Scanning**: [e.g., Semgrep, CodeQL, Bandit, etc.]
- **CI/CD Security**: GitHub Actions (security workflows, dependency scanning, etc.)
- **Other**: [Docker, dependency management tools, etc.]

## Getting Started

### Prerequisites

- [List any required tools or runtimes]
- Docker (recommended for isolation)
- OWASP ZAP (for dynamic testing)

### Running the Application

```bash
# Clone the repository
git clone https://github.com/Smb7/AppSecLab.git
cd AppSecLab

# Checkout the desired branch
git checkout vulnerable   # or stay on main for the secure version

# [Add your run instructions here]
```

**Always run the application in an isolated environment** (local machine, VM, or container with no external network exposure).

## Security Testing Workflow

1. Deploy the `vulnerable` branch locally.
2. Perform dynamic scanning with OWASP ZAP.
3. Run static analysis and code review.
4. Document findings.
5. Switch to `main` (or apply fixes) to review remediations and CI/CD security controls.

## Project Goals

- Demonstrate understanding of common web application vulnerabilities
- Practice real-world AppSec workflows (DAST + SAST → remediation)
- Design and implement a more secure architecture
- Integrate automated security gates into a CI/CD pipeline
- Create a portfolio project suitable for Application Security roles

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

## Disclaimer

This project is for educational purposes only. The author is not responsible for any misuse of the code or techniques demonstrated. Always obtain proper authorization before testing any system you do not own.
