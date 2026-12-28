# Trusted AI Assets Lab

Proposed in [#45](https://github.com/LF-Decentralized-Trust/lab-proposals/issues/45) by @joaoalbertocsjunior.

## Section 1: Mission and Scope

### Short Description

A specification and Rust reference implementation for decentralized trust
infrastructure over reusable autonomous work: (a) verifiable provenance of
agent-produced features, (b) an authority boundary (PDP/PEP) that constrains
autonomous execution and preserves authority under composition, (c) peer-to-peer
distribution and composition of signed features, (d) a non-financial reputation
signal for contributors and features, and (e) an empirical cost-qualification
harness demonstrating that borrow cost is a fraction of direct-executor cost.
A conformance test suite accompanies the specification.

### Scope of Lab

The Lab delivers three artifacts.

1. A specification describing a protocol for decentralized trust over
   agent-produced software work. The specification defines five primitives,
   which together form the required conformance surface:
   (i) verifiable provenance of executor-produced features (any executor
       class; AI agents are the primary class in the reference
       implementation) — what a feature is as a durable, composable,
       verifiable unit of autonomous work; what evidence must accompany it;
       a patch is one shape of feature evidence;
   (ii) an authority boundary (PDP/PEP) that constrains autonomous execution,
        including composition authority: a composed feature's authority is a
        subset of the union of its constituent fragments' authorities;
   (iii) peer-to-peer distribution and composition of signed features;
   (iv) a non-financial reputation signal computed and exchanged between
        peers for contributors and features;
   (v) cost-qualification: an empirical method by which a conformant
       implementation demonstrates, on a published corpus, that reusing a
       verified feature costs less than invoking an executor directly.
2. A Rust reference implementation of the specification, covering the five
   primitives above.
3. A conformance test suite — functional tests for primitives (i)–(iv) and
   an empirical harness for primitive (v) — that independent implementations
   can run to demonstrate compliance.

**Terminology.** In the Lab name, "assets" refers to software artifacts
produced or verified under the Lab's deliverables — specifically patches,
specifications, and builds. It does not refer to tokens, cryptocurrencies,
digital bearer instruments, or financial assets of any kind.

"Reputation" refers to a non-financial quality signal attached to
contributors and patches, comparable to a Stack Overflow–style reputation
score. It is not redeemable, not transferable, and not a token. "Paid Mode"
refers to an opt-in operator-network capability under which participants
may elect, with granular configuration, to also earn or pay for patch
reuse.

**Shipped in the reference implementation.** The reference implementation
ships the five required primitives above. It also ships, as code, a set of
optional operator-scope capabilities that are not part of the required
conformance surface and that the Lab does not operate:

- opt-in Paid Mode economics (acceptance-reward engine, treasury safeguards,
  tranche redemption, sub-pool separation, equity veto, bootstrap subsidy),
  providing the acceptance-reward and reserve-protection primitives an
  operator deployment uses to back UCR accounting;
- settlement rails as reference code (EVM stablecoin adapter; Lightning
  behind a cargo feature, disabled by default), shipped so operators can run
  a conformant network without re-implementing the rail;
- Solidity reference contracts as source under Apache-2.0, with no deployment
  keys and no mainnet addresses baked in, covering custody cold reserve and
  view proxy, governance quorum attestation, and builder trust root —
  covering the minimum on-chain surface a Paid-Mode operator deployment
  needs (custody, governance quorum, builder trust);
- a two-phase upgrade launcher with canary shadow-shard and bicameral
  ratification;
- marketplace primitives (feature catalog, composition pricing, price
  ceiling, equity accounting, dependency DAG, gap detection, semantic
  deduplication). The marketplace primitives are internal accounting
  structures; they do not issue, transfer, or custody any bearer instrument;
- a multi-executor substrate with heterogeneous agent adapters and an
  execution-integrity layer (sandboxing, isolation, determinism guards);
- supply-chain attestation adapters (including Sigstore and in-toto), policy
  engines, workload identity, and secrets-broker integration;
- key-management primitives (HSM and TPM interfaces, multisig, Shamir
  delivery, key ceremony and lifecycle);
- reserve-transparency endpoints and proof-of-reserves reports;
- an MCP integration layer;
- a product and goal management layer that drives agent work loops;
- a benchmarking and cost-qualification harness that implements the
  primitive (v) conformance method.

Each Tier-2 capability exists to support an opt-in operator deployment of
the required Tier-1 primitives; none are gratuitous. An implementation is
conformant if it implements the five required primitives. The capabilities
listed above are optional and do not affect conformance.

**Out of Lab scope.** The Lab ships the capabilities above as code; the Lab
does not operate any of them. Specifically, the Lab does not operate a live
network, does not issue UCR, does not sign or deploy contracts, does not
custody keys, does not run a settlement rail, does not run a marketplace,
and does not hold any on-chain artifact. UCR issuance, contract signing,
key custody, mainnet deployment, any resulting on-chain artifacts,
reserve-pool operation, fiat or stablecoin settlement, and marketplace
activity are the responsibility of independent operator-run networks and
are outside the Lab's deliverables and governance. UCR is not a
cryptocurrency and is not issued, hosted, operated, or endorsed by the
Linux Foundation or LFDT; operator deployments of the reference contracts
are likewise not endorsed by LFDT. Paid Mode, UCR, Solidity contracts,
settlement rails, marketplace primitives, and key-management primitives
are reference code for operator-run deployments and are not part of the
specification's required conformance surface. Lab governance covers only
the specification, reference code, and conformance suite; operator-network
governance is outside Lab governance.

The default quality signal in the specification and reference implementation
is a non-financial reputation score, comparable in shape to a Stack
Overflow–style reputation system, used as a slop filter and meritocracy
signal for contributors and patches. An implementation may adopt the
reputation signal on its own, layer the UCR Paid Mode on top, substitute
its own scoring model, or omit scoring entirely while remaining conformant
on provenance and authority.

### Alignment with LFDT Mission

The Lab contributes open specification and reference-implementation work
for decentralized trust infrastructure over reusable autonomous work:
verifiable features, governed autonomy with authority preserved under
composition, peer-to-peer composition of signed features, a non-financial
trust signal, and empirical cost-qualification. This aligns with LFDT's
focus on open, decentralized trust infrastructure: the Lab produces code
and specifications that independent parties can adopt and implement, not a
hosted service or an operated network. The optional operator-scope
capabilities shipped in the reference implementation compose with existing
LFDT work on decentralized identity, verifiable credentials, and
supply-chain attestation; concrete integrations will be identified in
coordination with the relevant maintainers.

### Relation to Existing LFDT Labs and Projects

The proposed Lab complements existing LFDT work on decentralized identity and
verifiable credentials by applying related primitives to a specific domain:
provenance of AI-generated code and governed autonomous execution. Concrete
integrations will be identified in coordination with relevant maintainers
once the artifact scope is confirmed.

## Section 2: Lab Details

### Does this lab produce code?

Yes — the Rust reference implementation and conformance tests.

### Does this lab produce a specification?

Yes — the provenance and authority-gated distribution specification under the
Community Specification License 1.0.

### Pre-existing Repositories

https://github.com/joaoalbertocsjunior/URACE

### Initial Committers

- http://github.com/joaoalbertocsjunior

Additional committers will be identified before the Labs stewards review.

### Sponsor

_Seeking an LFDT member sponsor. The proposer does not self-sponsor this
Lab._

### Licensing

- [x] I understand that all code hosted in LFDT Labs must be made available under an Apache 2.0 license with DCO sign-off.
- [x] I understand that all specification and standards work in LFDT Labs is done under the Community Specification License 1.0 and the rest of the CSL framework.

The repository's `NOTICE` file has been updated so that nothing in it narrows
the patent grants of Apache License 2.0 or the Community Specification
License 1.0, including grants that extend to independent implementations of
the specification.

### Governance Model or Practice

The specification and reference implementation separate user authority from
autonomous execution. Users define intent and constraints; executors
perform bounded work under a policy decision point / policy enforcement
point (PDP/PEP) boundary and cannot expand their own authority. In this
specification, an executor is any autonomous agent — human-written task
runner, deterministic tool chain, or AI agent — that performs bounded work
on behalf of a user; AI agents are the primary executor class in the
reference implementation.
Composition preserves the boundary: a composed feature's authority is a
subset of the union of its constituent fragments' authorities, so reuse
across peers cannot amplify authority scope. Delegation preserves the
boundary: a child capability is a subset of its parent, so re-delegation
cannot amplify authority.

Participation in any economic layer (Paid Mode, UCR, earnings) is opt-in and
granularly configurable by the operator and the participant; the reputation
signal is the default and is non-financial.

The Lab will adopt transparent, community-driven governance consistent with
LFDT requirements: open technical discussion, documented decisions, public
contribution procedures, and maintainer review. Governance of operator-run
networks that may run the reference implementation is distinct and outside
Lab governance.

### Security

Autonomous execution introduces risks involving authorization, isolation,
supply-chain integrity, and dependency trust. The reference implementation
includes authority boundaries and validation mechanisms but is pre-release
and has not undergone independent security audit.

The Lab understands LFDT does not provide funded security audits. Priorities
include execution isolation, authorization enforcement, contribution
integrity, dependency security, and clear vulnerability reporting. Community
security review is welcomed.

### Infrastructure and Tooling

The Lab expects standard LFDT infrastructure: GitHub organization hosting,
Discord or mailing lists, and governance framework. The Lab does **not**
expect LFDT to provide dedicated settlement or peer-to-peer test environments,
funded security audits, or letters of support for external grant or funding
applications.

### Evidence of Adoption and Use Cases

The reference implementation is public and under active development. It
includes the autonomous execution runtime, authority boundary, P2P
distribution layer, governance mechanisms, web and CLI interfaces, modular
source adapters, automated testing, and continuous integration. The project
is pre-release; no production adoption is claimed.

The intended use is to let independent participants produce, verify, and
reuse AI-generated patches with cryptographic provenance and enforced
authority limits. The specification and conformance tests allow independent
implementations.

Reference implementation: https://github.com/joaoalbertocsjunior/URACE

### Roadmap

1. Specification draft — the five required primitives: verifiable feature
   provenance, authority boundary with composition authority, P2P
   distribution and composition, non-financial reputation, and
   cost-qualification.
2. Reference implementation alignment with the specification; conformance
   test suite covering functional tests for primitives (i)–(iv) and the
   empirical harness for primitive (v).
3. Independent implementer feedback and specification refinement.
4. Community growth and partnerships identified in coordination with LFDT
   maintainers.

## Section 3: Existing Assets

### Trademark and Accounts Signoff

- [x] If the lab is accepted, I agree to donate all related trademarks and accounts to the LFDT.

## Section 4: Contact Information

### Contact name(s) and email(s)

Joao Alberto Cambauva dos Santos Junior - joaoalbertocsjunior@gmail.com

### Additional Information

The lab is named "Trusted AI Assets Lab". In this name, "assets" refers to
software artifacts (patches, specifications, builds) produced or verified
under the Lab's deliverables, not to tokens or financial instruments; the
Scope of Lab section states this explicitly.

The URACE name is retained by the original project and is not part of this
donation, because an unrelated third-party application already uses the
"URACE" name and keeping it would risk trademark conflict and user
confusion. The reference implementation code is donated; repository
relocation under the LFDT GitHub org will be coordinated with LFDT staff
during onboarding, as described in the Labs README.

**Alternate names considered**, in order of preference after the primary:

1. Trusted AI Artifacts Lab (second preference)
2. Trusted AI Outputs Lab
3. Trusted AI Agent Lab
4. AI Contributor Trust Lab
5. Trusted AI Commits Lab
