# On-chain Permissioning Plugin

Proposed in [#39](https://github.com/LF-Decentralized-Trust/lab-proposals/issues/39) by @rayangustavo.

## Section 1: Mission and Scope

### Short Description

A Besu plugin that lets permissioned networks use smart contracts to decide which peers may connect and which transactions may proceed.

### Scope of Lab

The lab’s mission is to help permissioned networks upgrade Besu while continuing to enforce their access rules through smart contracts. The lab will maintain an on-chain permissioning plugin and provide documentation and tests that operators can use to verify that their rules still work when they upgrade.
The plugin runs inside each Besu node and evaluates the network’s permissioning contracts against local chain state. Each network can use its own compatible contracts to decide which nodes may connect and which transactions may proceed. [Plugin documentation](https://github.com/RBBNet/besu-permissioning-plugin#readme)
The work grew out of a challenge facing networks that relied on Besu’s native on-chain permissioning when Besu removed the feature in version 25.6.0. Rede Blockchain Brasil (RBB) was one such network. It needed a way to upgrade beyond the 25.5 series while preserving its existing rules. That need prompted CPQD to develop the plugin. [Besu 25.6.0 release notes](https://github.com/besu-eth/besu/releases/tag/25.6.0)

### Alignment with LFDT Mission

An operator planning a Besu upgrade needs to know whether the new release will still enforce the rules encoded in the network’s contracts. Operators can share that work across networks. A test contributed by one operator can help another detect a change in permissioning behavior before deploying an upgrade.
LFDT’s commitment to open development and governance makes it a suitable home for this work. Through the lab, operators and developers could help decide which combinations of Besu releases and contract interfaces to test, contribute cases from their deployments, and review the fixes they will rely on. This would give the people who operate permissioned networks a direct role in maintaining the software.

### Relation to Existing LFDT Labs and Projects

The plugin carries forward Besu’s former native on-chain permissioning capability through Besu’s plugin APIs. Its contribution is to enforce a network’s contract-defined policy at two points inside the node: when deciding whether to connect to a peer and when validating a transaction. Besu’s transaction simulation service lets the plugin consult the contracts locally.
Permissioned Privacy Control is a related LFDT lab that enforces access rules at an RPC gateway between applications and EVM nodes. Its gateway can determine which methods a caller may invoke and which data an organization may see. Our plugin addresses decisions made by Besu itself, including whether to accept a peer connection and whether a transaction received from a peer satisfies the network’s rules. [Permissioned Privacy Control](https://lf-decentralized-trust-labs.github.io/labs/approved/permissioned-privacy-control.html)

## Section 2: Lab Details

### Does this lab produce code?

Yes

### Does this lab produce a specification?

No

### Pre-existing Repositories

- https://github.com/RBBNet/besu-permissioning-plugin

### Initial Committers

- [rayangustavo](https://github.com/rayangustavo) — Rayan Lima (CPQD)
- [lmaciel-dev](https://github.com/lmaciel-dev) — Lucas Maciel (CPQD)

### Licensing

- [x] I understand that all code hosted in LFDT Labs must be made available under an Apache 2.0 license with DCO sign-off.
- [x] I understand that all specification and standards work in LFDT Labs is done under the Community Specification License 1.0 and the rest of the CSL framework.

### Governance Model or Practice

We propose discussing technical changes in public GitHub issues and reviewing implementations through pull requests. For a change that affects a permissioning decision, the contributor would describe which connections or transactions would be affected and provide a reproducible test case. The committers would review the change and record their decision and rationale in the issue or pull request so that operators can assess the impact on their networks.

### Security

The repository’s security policy provides a private email channel for reporting suspected vulnerabilities to the maintainer. It asks reporters to identify the affected version or commit, describe the potential impact, and include enough detail to reproduce the issue. [Security policy](https://github.com/RBBNet/besu-permissioning-plugin/blob/main/SECURITY.md)

### Infrastructure and Tooling

The plugin builds with Java 21 and Gradle. GitHub Actions checks formatting, builds the distributable JAR, runs the plugin’s unit tests, and builds and tests the testbench framework. [CI workflow](https://github.com/RBBNet/besu-permissioning-plugin/blob/main/.github/workflows/ci.yml)
Operators and contributors can also run container-based, multi-node Besu tests to check behavior across client versions. The testbench covers scenarios such as a permissioning contract upgrade or a failed contract call. Hyperledger Caliper workloads let operators measure transaction throughput with the plugin enabled and disabled. [On-chain testbench](https://github.com/RBBNet/besu-permissioning-plugin/tree/main/test-tools/onchain-testbench) · [Caliper workloads](https://github.com/RBBNet/besu-permissioning-plugin/tree/main/test-tools/caliper)

### Evidence of Adoption and Use Cases

The project team is deploying release candidate v1.0.0-rc.2 on the Rede Blockchain Brasil (RBB) testnet. The rollout is underway on non-validator nodes, with validator nodes planned for the next phase. This staged deployment gives RBB operators a way to verify their existing permissioning rules on the testnet as they upgrade Besu. [Plugin version used in the rollout](https://github.com/RBBNet/besu-permissioning-plugin/releases/tag/v1.0.0-rc.2)

### Roadmap

The lab proposes three priorities for its first 12 months.

1. Maintain compatibility with Besu. Test the plugin against new Besu releases, publish which versions were tested, and document any changes operators need to make before upgrading.
2. Help networks integrate their contracts. Document the supported contract interfaces and provide a reproducible example that operators can adapt to verify permitted and denied transactions and peer connections.
3. Broaden participation in maintenance. Invite operators to contribute regression cases from their networks and involve contributors in reviewing changes and testing release candidates.

## Section 3: Existing Assets

### Trademark and Accounts Signoff

- [x] If the lab is accepted, I agree to donate all related trademarks and accounts to the LFDT.

## Section 4: Contact Information

### Contact name(s) and email(s)

- Rayan Lima — rayang@cpqd.com.br
- Lucas Maciel — lmaciel@cpqd.com.br

### Additional Information

The contributors provided retroactive Developer Certificate of Origin (DCO) sign-offs for all 26 commits identified in the December 1, 2026 audit. Their signed declarations were merged into the repository’s main branch and identify the commits covered by each contributor. [DCO attestation record](https://github.com/RBBNet/besu-permissioning-plugin/blob/main/docs/dco-attestations.md)
LFDT’s onboarding guidance specifies a single signed-off import commit for repositories whose history lacks the required sign-offs. If the repository is put forward for transfer, we would disclose the attestation status and coordinate the import with LFDT staff.
