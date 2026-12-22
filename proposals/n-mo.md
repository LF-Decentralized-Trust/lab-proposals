# Némo

Proposed in [#47](https://github.com/LF-Decentralized-Trust/lab-proposals/issues/47) by @jay-fsl.

## Section 1: Mission and Scope

### Short Description

Némo is an open-source, EVM-compatible ledger for public permissioned networks, focused on performance efficiency and programmable compliance. It provides an interface and common execution rules through which institutions connect their own policy modules, which the ledger applies during transaction validation and execution.

### Scope of Lab

Financial institutions already run on rules: transfer limits, account freezes, eligibility and KYC checks, approvals. When many issuers, wallets and services share one ledger, these rules are usually re-implemented in each application, and a bypass path or two concurrent transactions can break them. Némo explores a ledger foundation on which institutions can connect their own policies, without giving up performance or standard EVM tooling.

**Programmable Compliance.** Némo defines a policy interface and common execution rules; it does not itself define any institution's rules. Implementers of the interface apply institution-specific policies. Transfer limits, freezes and eligibility checks are used as examples.

- **Check points.** Policies are evaluated during transaction validation and execution, at three points: before execution, at contract-call entry, and when a registered asset moves.
- **Failure semantics.** A transaction that is invalid before execution cannot be included in a block. A policy violation during execution reverts the affected call or transfer; a block that records such a failure correctly can still be valid. Policy evaluation is attached to the existing block execution and re-execution paths, so every validator evaluates the same policies.
- **Policy changes and upgrades.** Changes to limits, groups and policy bindings are on-chain configuration changes. Changes to mandatory check points, new operators or failure semantics are execution-specification changes and follow the network's upgrade process. Validators on the same network must reproduce the same result from the same specification and state.
- **Audit records.** Which outcomes are recorded, where, and who can read them is a separate design item. We do not assume that transactions excluded from a block, calls reverted during execution, and rejected block proposals produce the same kind of audit record.

This is a mechanism for applying rules on the ledger, not a guarantee of regulatory compliance.

**Public Permissioned Network.** We distinguish three things. Consensus is run by approved, accountable institutions. The network is publicly queryable through standard JSON-RPC. Independent verification of finality and state (which data, which trust basis, for example validator signatures and state commitments) is a design item of the Lab and will be specified before it is claimed. The software project is separate from any network operator; users of the open-source core are not required to join a Némo-operated network.

**Permissioning.** The network permissions that make a network permissioned are part of the ledger itself:

- **Validator membership:** approved institutions only.
- **Contract deployment and upgrade:** limited to allowlisted accounts.
- **Transaction submission:** allowlisted by default; a network can choose to open it.
- **Reading the chain:** open to anyone through JSON-RPC.

These permissions are protocol-level features governed by on-chain configuration, and they apply whichever policy modules a network connects. Programmable Compliance is separate: it defines which rules a permitted participant's transaction must satisfy, such as limits, freezes or eligibility. Both can use the pre-execution check point, but permissioning is built into the ledger, while policies are connected through the policy interface.

**Performance.** Execution is built on revm (Rust), consensus is a single-round BFT protocol with deterministic finality and no reorganisation, and state is kept in an authenticated store (QMDB). Every figure will be published with its build, workload, configuration, scripts and raw results, and policy-on and policy-off runs will be measured on the same hardware. Slot length and submission-to-finality latency are reported separately; latency figures will be given only with their start and end points and p95.

**Modularity.** The initial public scope separates the roles of execution, consensus and storage and defines the interfaces between them, including the policy interface. Replacing an implementation on a running network must still satisfy state-transition, commitment and upgrade-compatibility conditions; modularity does not mean that components can be swapped freely on a live network.

**Fees.** Zero transaction fees by default. Gas metering and block work limits still apply. Fees in a designated token, such as a stablecoin, are a setting each network can choose; no native coin is required.

**First public release.** The Lab will publish the interfaces, a minimal reference implementation, policy examples and conformance tests. The success criterion is that an external developer can run the examples from a public tag, without any proprietary service, and reproduce the same policy decisions and the same state.

Out of initial scope: issuing any token, operating a production network, general-purpose VM work, jurisdiction-specific rule content, privacy guarantees that are not yet implemented, and any commercial service.

### Alignment with LFDT Mission

LFDT's mission includes open, trusted infrastructure for regulated digital assets and payments. Némo aims to contribute in four ways:

- **Technical contribution:** an open policy interface with a minimal reference implementation, conformance tests that any implementer can run, and reproducible benchmarks that measure performance and policy evaluation under the same conditions.
- **Institutional adoption:** translating practical requirements from financial institutions, starting in Korea, into anonymised, publishable tests. We are in close discussions about use cases with client institutions of projects we already participate in.
- **Ecosystem development:** integration work, upstream pull requests and joint workshops with existing LFDT communities, and clearly separated interfaces that make it easier for new contributors, including contributors in Asia, to join.
- **Client diversity:** a Rust, revm-based EVM implementation for permissioned networks, alongside existing EVM work in LFDT.

Korea is the first validation market, not a limit on the project's scope.

### Relation to Existing LFDT Labs and Projects

Némo is proposed as a complementary open-source effort. It will distinguish implemented capabilities from research, and will evaluate opportunities to reuse or contribute to existing LFDT projects before duplicating their functionality.

**Hyperledger Besu.** Besu is the established Java EVM client for Ethereum mainnet and permissioned networks. Némo is not a fork of Besu and does not aim to replace it. It is a separate Rust implementation. Its compatibility goal is limited to EVM execution semantics and a documented set of supported JSON-RPC methods; its state commitments and proofs (QMDB) and its consensus are different from Besu's and are outside the compatibility scope. The list of supported JSON-RPC methods will be published, and only behaviour verified on a public Némo tag will be stated as compatible. We would welcome working with Besu maintainers on shared EVM conformance tests, and will contribute improvements upstream where they belong.

**OTAS (LFDT Lab).** OTAS develops building blocks for tokenized-asset contracts, including ERC-3643 permissioned tokens. Némo is different in kind: it is the execution interface through which policies are connected at the ledger. We do not assume that every OTAS contract runs unmodified on Némo; we would like to review compatibility through shared tests and welcome collaboration on reference deployments.

**Paladin and Open Privacy Suite (LFDT Lab).** Both address privacy for EVM ledgers. We would like to explore compatibility and welcome collaboration with their maintainers, so that operators can choose the privacy approach that fits their network.

**Lineth.** Lineth provides a ZK rollup stack built on Besu. Némo is a permissioned layer-1 ledger, so the two serve different deployment models.

**revm (outside LFDT).** Némo builds on revm (MIT-licensed), the Rust EVM used by several Ethereum clients, layer-2 networks and developer tools. We intend to contribute general improvements upstream rather than maintain a divergent fork.

**Prior art.** Research on programmable compliance, such as the BIS Project Mandala, will be cited where relevant. We do not reuse other projects' module names or designs.

## Section 2: Lab Details

### Does this lab produce code?

Yes

### Does this lab produce a specification?

Yes

### Initial Committers

- Soyoon Jeong: https://github.com/cocoyoon
- Sangil Mo: https://github.com/SangIlMo
- Ilsup Yoon: https://github.com/ilsup-yun
- Byungil Kim: https://github.com/DevUreak
- Seungsoo Ha: https://github.com/seungsoo-fsl

### Licensing

- [x] I understand that all code hosted in LFDT Labs must be made available under an Apache 2.0 license with DCO sign-off.
- [x] I understand that all specification and standards work in LFDT Labs is done under the Community Specification License 1.0 and the rest of the CSL framework.

### Governance Model or Practice

The Lab will follow standard LFDT Labs governance. Decisions are made by lazy consensus among committers in public channels; maintainers are listed in a MAINTAINERS file and approved through public, contribution-based criteria. Design discussion, issues and roadmap are public. The Lab starts with at least five maintainers from Fairsquarelab, covering execution, consensus, storage and performance, the policy interface, and developer tooling, so that reviews and decisions do not depend on one or two people; we aim to have maintainers from more than one organization before applying for incubation.

Changes to the policy interface, mandatory check points or failure semantics are execution-specification changes and go through public review in the project. A Financial Infrastructure Working Group will let institutions propose non-confidential requirements, which become public tests; technical decisions remain with the open project's governance. Maintainers, contributors, network operators, institutional adopters and LFDT members will be reported as separate figures.

### Security

Vulnerabilities will be reported privately through GitHub Security Advisories and handled under the LFDT security process. Public CI will include dependency scanning; fuzzing of the consensus, execution and policy-evaluation paths; and tests for concurrent transactions, reverted calls and policy changes during operation. We plan to publish an independent security audit of the node and consensus code.

### Infrastructure and Tooling

Anticipated needs from LFDT:

- A GitHub repository in the LFDT Labs organization, with GitHub Actions for build, test, dependency scanning and conformance tests
- Tagged releases with reproducible builds, published through GitHub Releases
- A Discord channel for contributors, and a calendar entry for public community calls

### Evidence of Adoption and Use Cases

Némo has no production adoption yet; the first public release is in preparation. The scope comes from requirements we see in our work with financial institutions in Korea, where our team has built and operated tokenized-securities platforms since 2025. We are in close discussions about the use cases below with client institutions of projects we already participate in.

**1. Multi-issuer stablecoin transfers.** Several issuers share one ledger, each with its own limits, freeze rules and eligibility checks. Némo is intended to let each issuer connect its own policy module, so that every wallet and service is subject to the same rules.

**2. Tokenized securities.** Investor eligibility, holding limits and transfer restrictions need to hold across every venue and application. The aim is to evaluate them on the ledger instead of re-implementing them in each platform.

**3. Settlement between institutions.** Approved institutions run the validators and settle tokenized money or assets with deterministic finality, using existing EVM contracts and tools.

For each use case, we plan to publish a policy example and conformance tests that anyone can run from a public tag. Adopters will be listed publicly once they agree to be named.

### Roadmap

- **Dec 2026 – Q1 2027:** public repository and reproducible build; policy interface and execution-rule documentation; minimal reference implementation; policy examples (limits, freezes, eligibility) with conformance tests, including concurrent transactions and reverted calls; Ethereum execution-spec and JSON-RPC test results in CI; benchmark package with policy-on and policy-off runs.
- **2027 H1:** generalised contract-call-entry and asset-movement hooks with conformance tests across all three check points; first draft of the policy-interface specification; audit-record design; specification of independent verification for the public permissioned model; exploration of compatibility with Paladin, Open Privacy Suite and OTAS
- **2027 H2:** Financial Infrastructure Working Group; external re-measurement of performance; contributors from more than one organization; incubation readiness review.
- **Longer-term research (not part of the initial scope):** extensible execution and validation to improve software portability, cross-ledger interoperability, and quantum-resistant signature options.

## Section 3: Existing Assets

### Existing Name and Logo

Trademark filings for Némo are in preparation. Once filed, we will transfer the mark to the Linux Foundation in accordance with LFDT’s policies.

<img width="5440" height="1800" alt="Nemo_lockup_mono-black" src="https://github.com/user-attachments/assets/06ff274d-f010-4eba-aa5b-206286f2bc12" />
<img width="5440" height="1800" alt="Nemo_lockup_on-light" src="https://github.com/user-attachments/assets/b5269043-c6ad-4907-954d-e4dfb1a27d05" />
<img width="442" height="360" alt="Nemo_symbol_on-light_small" src="https://github.com/user-attachments/assets/e721c0c4-1404-4d91-8cbe-4bac9daf3f54" />

### Trademark and Accounts Signoff

- [x] If the lab is accepted, I agree to donate all related trademarks and accounts to the LFDT.

## Section 4: Contact Information

### Contact name(s) and email(s)

Jay Huh - doojinh@fairsquarelab.com
Soyoon Jeong - soyoon.jeong@fairsquarelab.com

### Contributing or sponsoring entity signatory information

If an organization:
| Name | Address | Type (e.g., Delaware corporation) | Signatory name and title | Email address |
| Fairsquarelab Co., Ltd.|3F–4F, 514 Bongeunsa-ro, Gangnam-gu, Seoul, Republic of Korea|Republic of Korea corporation|Joonhong Kim, CEO|jake@fairsquarelab.com|
|            |            |            |            |            |

Or, if an individual or individual(s):
| Name | Country | Email address |
|-----------|-----------|-----------|
|            |            |            |
|            |            |            |
|            |            |            |

### Additional Information

**Current state.** Execution, consensus and storage are implemented: revm-based execution, single-round BFT with 500 ms slots, and QMDB state with authenticated roots. The pre-execution policy check is implemented in the devnet's block execution and validation path, and validators re-run it when they execute a block. Generalised hooks at contract-call entry and on registered asset movement, and conformance testing across all three check points, are follow-on scope.

Trademark filings for Némo are in preparation. Once filed, we will transfer the mark to the Linux Foundation in accordance with LFDT’s policies.

We intend to grow this Lab toward an LFDT incubation project as the contributor and adopter base diversifies.
