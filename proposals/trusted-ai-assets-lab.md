# Trusted AI Assets Lab

Proposed in [#45](https://github.com/LF-Decentralized-Trust/lab-proposals/issues/45) by @joaoalbertocsjunior.

## Section 1: Mission and Scope

### Short Description

A specification and Rust reference implementation for (a) verifiable provenance
of AI-generated patches, (b) authority-gated peer-to-peer distribution of
those patches, and (c) a non-financial reputation signal for contributor and
patch quality, with conformance tests.

### Scope of Lab

The Lab delivers three artifacts:

1. A specification describing a protocol for verifiable provenance of
   AI-generated software changes — what an "accepted patch" is, what evidence
   must accompany it, how authority boundaries constrain autonomous
   execution, and how a non-financial reputation signal is computed and
   exchanged between peers for contributor and patch quality.
2. A Rust reference implementation of that specification, including the
   provenance pipeline, authority boundary (PDP/PEP), peer-to-peer
   distribution layer for signed patches, and the reputation signal pipeline.
3. A conformance test suite that independent implementations can run to
   demonstrate compliance with the specification.

**Terminology.** In the Lab name, "assets" refers to software artifacts
produced or verified under the Lab's deliverables — specifically patches,
specifications, and builds. It does not refer to tokens, cryptocurrencies,
digital bearer instruments, or financial assets of any kind.

"Reputation" refers to a non-financial quality signal attached to
contributors and patches, comparable to a Stack Overflow–style reputation
score. It is not redeemable, not transferable, and not a token. "Paid Mode"
refers to an opt-in operator-network capability under which participants
may elect, with granular configuration, to also earn or pay for patch
reuse; it is outside the Lab's deliverables.

**Out of Lab scope.** The Lab does not operate a live network, issue or host a
token, run a settlement rail, or run a marketplace. Operator-run networks that
run the reference implementation — including any internal accounting unit
(UCR) used by those networks, any fiat or stablecoin settlement, any reserve
pool, any marketplace activity, and the opt-in Paid Mode by which
participants may earn or pay for patch reuse — are the responsibility of
independent network participants and are outside the Lab's deliverables and
governance. The reputation signal defined in (1) and implemented in (2) is
in scope and is non-financial; economic participation is always opt-in and
outside Lab scope.

The default quality signal in the specification and reference implementation
is a non-financial reputation score, comparable in shape to a Stack
Overflow–style reputation system, used as a slop filter and meritocracy
signal for contributors and patches. The reference implementation also
exposes an opt-in Paid Mode with granular configuration, under which
operator-run networks may layer an internal accounting unit called UCR on
top of the reputation signal to price patch reuse and let participants opt
in to earnings. Paid Mode, UCR, and any associated settlement are opt-in
operator-network concerns and are not operated or hosted by the Lab. UCR is
not a cryptocurrency issued by the Lab, is not hosted by LFDT, and is not
part of the specification's required conformance surface. An implementation
may adopt the reputation signal on its own, layer the UCR Paid Mode on top,
substitute its own scoring model, or omit scoring entirely while remaining
conformant on provenance and authority.

### Alignment with LFDT Mission

The Lab contributes open specification and reference-implementation work for
verifiable provenance and authority-gated distribution of software changes
produced by autonomous agents. This aligns with LFDT's focus on open,
decentralized trust infrastructure: the Lab produces code and specifications
that independent parties can adopt and implement, not a hosted service or an
operated network.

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
autonomous execution. Users define intent and constraints; autonomous agents
perform bounded work under a policy decision point / policy enforcement point
(PDP/PEP) boundary and cannot expand their own authority.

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

1. Specification draft — provenance pipeline, authority boundary, P2P
   distribution, non-financial reputation signal.
2. Reference implementation alignment with the specification; conformance
   test suite.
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
