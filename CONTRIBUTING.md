Contributing to Pumpswap Engineering

1. Introduction

Welcome to the Pumpswap engineering repository.

Pumpswap is a non-custodial, no-code staking infrastructure built on Solana. This repository documents the engineering direction, technical architecture, development progress, and contribution standards supporting the project.

We value clear communication, maintainable code, security-conscious development, and responsible engineering practices.

2. Engineering Principles

All engineering contributions should follow these principles:

- Security first: Prioritize user asset safety, authorization checks, and reliable on-chain execution.
- Non-custodial architecture: Preserve user control over wallets and assets.
- Maintainability: Write clear, modular, and well-documented code.
- Compatibility: Consider SPL Token and Token-2022 requirements when modifying token-related functionality.
- Testing: Validate changes before proposing them for integration.
- Transparency: Document important architectural and implementation decisions.

3. Repository Structure

The main production source code is maintained separately:

Production repository:
https://github.com/pumpswapeco/pumpswap

This engineering repository contains technical documentation and engineering coordination materials.

Key documents include:

Document| Purpose
"README.md"| Project and engineering repository overview
"TECHNICAL_ARCHITECTURE.md"| System architecture and technical design
"ENGINEERING_ROADMAP.md"| Engineering priorities and planned development
"SECURITY_OVERVIEW.md"| Security architecture and considerations
"DEVELOPMENT_STATUS.md"| Implementation and testing progress
"CONTRIBUTING.md"| Engineering contribution guidelines

4. Development Workflow

Engineering changes should follow a structured workflow.

Step 1: Understand the Change

Before modifying the production codebase:

- Identify the problem or requested improvement.
- Review the relevant program or application components.
- Understand potential effects on existing functionality.
- Consider security and compatibility implications.

Step 2: Create a Branch

Use a dedicated branch for each feature, fix, or improvement.

Suggested naming conventions:

- "feature/short-description"
- "fix/short-description"
- "security/short-description"
- "docs/short-description"

Avoid making unrelated changes in the same branch.

Step 3: Implement the Change

Changes should:

- Follow the existing project architecture.
- Preserve established coding conventions.
- Include appropriate error handling.
- Avoid unnecessary modifications to unrelated components.
- Consider backward compatibility where applicable.

Step 4: Test the Change

Run relevant tests before proposing a change.

Depending on the affected component, validation may include:

- Unit tests.
- Integration tests.
- Solana program tests.
- Devnet transaction testing.
- Wallet connection testing.
- Token compatibility testing.
- Frontend build validation.

Testing should reflect the actual scope of the change.

Step 5: Submit a Pull Request

Changes intended for integration should be submitted through a pull request.

A pull request should explain:

- What was changed.
- Why the change was necessary.
- Which components are affected.
- What testing was performed.
- Any known limitations or risks.

Include relevant screenshots or transaction references when they help explain the implementation.

5. Code Review

Code review is an important part of the engineering process.

Reviews should consider:

- Correctness of implementation.
- Security implications.
- Account validation and authorization.
- Token handling and compatibility.
- Potential regressions.
- Test coverage.
- Documentation updates.

Security-sensitive changes should receive particular attention before integration.

6. Solana Program Contributions

Changes to Pumpswap's Solana program should be handled carefully.

Contributors working on the on-chain program should consider:

- Anchor instruction validation.
- Account ownership and authority checks.
- PDA derivation and account relationships.
- Token program compatibility.
- Staking and reward accounting.
- Administrative permissions.
- Emergency pause behavior.

Changes affecting staking assets or reward calculations should receive appropriate testing before deployment.

7. Documentation Standards

Technical documentation should remain consistent with the actual implementation.

When making significant engineering changes:

- Update relevant architecture documentation.
- Record important security considerations.
- Update development status where appropriate.
- Keep roadmap items clearly identified as completed, ongoing, or planned.
- Avoid presenting unverified functionality as completed.

Documentation should be clear enough for another engineer to understand the system and its current state.

8. Security Reporting

Potential vulnerabilities should be handled responsibly.

Do not publicly disclose sensitive vulnerabilities before the engineering team has had an opportunity to investigate and address them.

Reports should include:

- A clear description of the issue.
- The affected component.
- Reproduction steps where possible.
- Potential impact.
- Suggested mitigation, if known.

Avoid sharing private keys, seed phrases, access tokens, or other sensitive credentials.

9. Deployment and Release Discipline

Changes should be validated in the appropriate development environment before production deployment.

For Solana program changes, this includes reviewing the deployment configuration, program ID, account compatibility, and relevant test results.

Deployment and release decisions should be documented where they materially affect the system.

Do not describe a feature as production-ready solely because it has passed Devnet testing.

10. Communication and Coordination

Engineering contributors should communicate significant changes, blockers, and technical decisions clearly.

The team should maintain alignment between:

- Product requirements.
- Technical implementation.
- Security priorities.
- Development milestones.
- Public project documentation.

11. Contribution Philosophy

Pumpswap aims to build reliable staking infrastructure for the Solana ecosystem.

Every contribution should support the long-term goals of security, reliability, transparency, and maintainability.

We encourage thoughtful engineering, responsible collaboration, and continuous improvement.

---

Project: Pumpswap
Technical Lead: Abiodun Oyedeji
Production Repository: https://github.com/pumpswapeco/pumpswap
Engineering Repository: https://github.com/Abiodunoye/pumpswap-engineering
Website: https://liquidpump.app
