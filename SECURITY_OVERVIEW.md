Pumpswap Security Overview

1. Purpose

This document describes the security architecture, safeguards, and current security considerations of Pumpswap.

Pumpswap is a non-custodial, no-code staking infrastructure built on Solana. It enables Solana project founders to create and manage staking pools without having to develop their own staking infrastructure.

Security is a core engineering priority because the platform interacts with user wallets, staking assets, reward tokens, and on-chain program instructions.

This document provides a technical overview. It is not an independent security audit or a guarantee that the system is free from vulnerabilities.

2. Security Architecture

Pumpswap uses an on-chain architecture designed to keep staking operations transparent and non-custodial.

The primary security components include:

- Solana programs built with Rust and Anchor.
- Program Derived Addresses (PDAs) for program-controlled accounts.
- Wallet-authorized transactions.
- On-chain validation of staking and administrative instructions.
- Token account ownership and authority checks.
- Emergency pause controls.
- Support for SPL Token and Token-2022 through Solana token interfaces.

The staking program is deployed on Solana Devnet for development and testing.

Program ID:

"BYc1mF65g1JNr44BWefhnhKdPLDWbxcdUoKxcoDeZMWs"

3. Non-Custodial Design

Pumpswap is designed around non-custodial staking operations.

Users connect their own Solana wallets and authorize transactions themselves. The platform does not require users to transfer control of their private keys to Pumpswap.

On-chain instructions enforce the relevant account and authority requirements before executing staking-related operations.

The security objective is to ensure that:

- Users retain control of their wallets.
- Transactions require the appropriate wallet authorization.
- Staking operations are executed through the Solana program.
- Program-controlled vault authorities are derived using PDAs.
- Users can interact with staking pools without relying on a centralized custodian.

4. Program Derived Addresses (PDAs)

Pumpswap uses Program Derived Addresses to manage program-controlled accounts and vault authorities.

PDAs provide deterministic account addresses derived from predefined seeds and the program ID.

The staking architecture uses PDAs for important program-controlled accounts, including:

- Pool-related accounts.
- Staking vault authorities.
- Reward vault authorities.
- User position accounts.

This design allows the program to control designated staking and reward operations through its instruction logic rather than relying on arbitrary external account authorities.

5. Token Compatibility and Account Validation

Pumpswap supports both:

- SPL Token.
- Token-2022.

The program uses Anchor token interfaces to support interactions with both token programs.

Token compatibility is important because Solana projects may use different token standards when creating staking pools.

The engineering approach includes validating relevant token accounts, mints, ownership, and authorities before executing token-related instructions.

Token-2022 extensions can introduce additional transfer behavior and restrictions. Compatibility must therefore be evaluated against the specific extensions used by a token.

Support for SPL Token and Token-2022 should not be interpreted as universal compatibility with every possible Token-2022 extension or configuration.

6. Staking and Reward Security

The staking program handles core operations including:

- Creating and managing staking pools.
- Depositing staking tokens.
- Tracking user staking positions.
- Unstaking tokens.
- Funding reward vaults.
- Updating reward rates through authorized instructions.
- Claiming staking rewards.

The program validates instruction accounts and authorities before executing relevant operations.

Staking and reward assets are managed through designated token accounts and program-controlled vault authorities.

Reward distribution depends on the pool configuration, available reward funding, and the program's reward accounting logic.

7. Administrative Controls

Pumpswap includes administrative controls intended to help pool operators manage staking pools.

These controls include:

- Pool configuration.
- Reward-rate management.
- Emergency pause functionality.

Administrative instructions are subject to authorization checks.

The emergency pause mechanism provides a circuit-breaker control for supported operations when intervention is necessary.

Paused-state restrictions are also enforced for reward-rate updates.

Emergency controls are intended to reduce operational risk, but they do not replace comprehensive security reviews or incident-response procedures.

8. NFT Boost Security

Pumpswap includes NFT-based staking boost functionality.

NFT boost configuration uses a verified Metaplex collection identifier to determine eligible NFT collections.

The user's boost information is recorded in the user's staking position when applicable.

The implementation uses a recorded boost value rather than relying solely on the NFT's current wallet location for subsequent reward calculations.

This approach is intended to make boost accounting more predictable. NFT eligibility, collection verification, and the relevant instruction logic remain important security considerations.

9. Testing and Validation

Development and testing have been performed on Solana Devnet.

Testing has covered important areas of the staking infrastructure, including:

- Pool creation and account initialization.
- PDA derivation and vault authority relationships.
- Staking and unstaking operations.
- Reward funding and claiming.
- Multiple independent staking pools.
- SPL Token interactions.
- Token-2022 interactions.
- NFT boost functionality.
- Emergency pause behavior.

The emergency-pause implementation also received additional unit-test coverage. The reported test suite passed 16 tests after that implementation.

Devnet testing provides useful evidence of functional behavior, but it is not equivalent to an independent security audit or production security certification.

10. Current Security Priorities

The engineering team continues to prioritize:

1. Expanding automated program tests.
2. Reviewing account validation and authorization boundaries.
3. Testing token compatibility against specific Token-2022 extensions.
4. Reviewing staking and reward accounting edge cases.
5. Reviewing administrative and emergency-pause behavior.
6. Improving monitoring and operational procedures.
7. Preparing the program for independent security review before mainnet deployment.

11. Audit and Deployment Status

Pumpswap's staking program has undergone development testing on Solana Devnet.

An independent third-party security audit should be completed before production mainnet deployment.

Unless explicitly documented otherwise, the project does not claim that the program has passed an independent security audit or received mainnet security certification.

Mainnet readiness remains subject to further engineering validation, security review, and deployment checks.

12. Security Philosophy

Pumpswap follows a security-first engineering approach built around:

- Non-custodial architecture.
- On-chain authorization and validation.
- Deterministic program-controlled accounts.
- Transparent staking and reward operations.
- Emergency administrative controls.
- Automated testing and continuous improvement.

The objective is to provide Solana project founders with reliable staking infrastructure while maintaining user control over their assets and transactions.

---

Project: Pumpswap
Category: Solana DeFi Infrastructure
Website: https://liquidpump.app
Production Repository: https://github.com/pumpswapeco/pumpswap
Engineering Repository: https://github.com/Abiodunoye/pumpswap-engineering
