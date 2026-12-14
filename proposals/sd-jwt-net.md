# SD-JWT .NET

Proposed in [#43](https://github.com/LF-Decentralized-Trust/lab-proposals/issues/43) by @thomas-tran.

## Section 1: Mission and Scope

### Short Description

Open-source .NET libraries and reference implementations for issuing and verifying selectively disclosable credentials and interoperating with digital wallets.

### Scope of Lab

SD-JWT .NET maintains reusable C# libraries for credential issuers, verifiers, relying parties, and wallet integrators. The core implements RFC 9901 SD-JWT, including issuance, selective disclosure, and verification. Companion packages implement OpenID4VCI and OpenID4VP, SD-JWT VC, ISO mdoc, credential status, and related trust and assurance profiles. The repository includes an ASP.NET Core issuer reference implementation, runnable samples, and automated tests. Agent Trust packages remain preview software.

The OpenWallet Foundation TAC approved the original Lab in November 2023 and recorded an archival decision in February 2025. Development later resumed in the original repository, including the 1.0.10 NuGet release and subsequent maintenance. This proposal seeks to continue the active implementation in LFDT Labs as part of the OWF transition. Please confirm how LFDT and OWF staff would like to handle the earlier archival decision.

- OWF TAC project record: https://tac.openwallet.foundation/projects/sd-jwt-dotnet/
- Repository and package maturity: https://github.com/openwallet-foundation-labs/sd-jwt-dotnet/blob/main/MATURITY.md
- NuGet releases: https://www.nuget.org/packages/SdJwt.Net/

### Alignment with LFDT Mission

The Lab provides reusable infrastructure for open, privacy-preserving credential exchange. .NET implementers can use the same public standards and credential formats as other wallet ecosystems while disclosing only the claims an exchange requires. LFDT provides a shared home for maintainers to compare implementations, share interoperability fixtures, and coordinate fixes across issuers, wallets, and verifiers.

### Relation to Existing LFDT Labs and Projects

EUDIPLO provides an issuer/verifier middleware layer for EUDI Wallet exchanges. SD-JWT .NET supplies embeddable C# libraries and reference code for .NET applications implementing similar protocol flows. Identity Common TypeScript is a comparable collection of credential building blocks for the JavaScript ecosystem. Common test vectors and cross-stack issuance and presentation examples are potential areas for collaboration. VC Profile Validator offers a potential way to check sample credentials and presentations against declared profiles.

- EUDIPLO: https://www.lfdecentralizedtrust.org/blog/europe-set-the-wallet-deadline.-eudiplo-joins-lf-decentralized-trust-to-help-meet-it
- Identity Common TypeScript: https://lf-decentralized-trust.github.io/project-proposals/proposals/incubation/identity-common-ts.html
- VC Profile Validator: https://lf-decentralized-trust-labs.github.io/labs/approved/vc-profile-validator.html

## Section 2: Lab Details

### Does this lab produce code?

Yes

### Does this lab produce a specification?

No

### Pre-existing Repositories

https://github.com/openwallet-foundation-labs/sd-jwt-dotnet

### Initial Committers

Thomas Tran, current lead maintainer: https://github.com/thomas-tran
Maintainer record: https://github.com/openwallet-foundation-labs/sd-jwt-dotnet/blob/main/MAINTAINERS.md

### Licensing

- [x] I understand that all code hosted in LFDT Labs must be made available under an Apache 2.0 license with DCO sign-off.
- [x] I understand that all specification and standards work in LFDT Labs is done under the Community Specification License 1.0 and the rest of the CSL framework.

The project publishes its code under Apache-2.0. See Additional Information for the legacy DCO gap. This proposal covers software implementations and supporting documentation for externally governed standards.

### Governance Model or Practice

Technical changes are proposed and reviewed through public GitHub issues and pull requests. The repository documents its lead maintainer, contribution process, and DCO expectations for new commits. Please confirm whether an OWF project charter or contribution agreement exists and which governance documents apply during LFDT onboarding.

- Contribution guide: https://github.com/openwallet-foundation-labs/sd-jwt-dotnet/blob/main/CONTRIBUTING.md
- Maintainer record: https://github.com/openwallet-foundation-labs/sd-jwt-dotnet/blob/main/MAINTAINERS.md

### Security

The project maintains a documented private vulnerability reporting process and runs automated tests and NuGet dependency vulnerability scanning in CI. NuGet releases use OIDC Trusted Publishing.

- Security policy: https://github.com/openwallet-foundation-labs/sd-jwt-dotnet/blob/main/SECURITY.md
- CI: https://github.com/openwallet-foundation-labs/sd-jwt-dotnet/blob/main/.github/workflows/ci-validation.yml
- Publishing workflow: https://github.com/openwallet-foundation-labs/sd-jwt-dotnet/blob/main/.github/workflows/publish-nuget.yml

### Infrastructure and Tooling

The project uses GitHub for source control and issue tracking, GitHub Actions for CI and release automation, GitHub Pages for documentation, and NuGet.org for package distribution. Onboarding should establish how the current package IDs, release tags, and documentation links will be preserved. The existing NuGet owner is openwalletfoundation. The authorized owners and LFDT staff will need to agree on release access and validate Trusted Publishing for any destination repository.

### Evidence of Adoption and Use Cases

The core SdJwt.Net package had about 20,100 total NuGet downloads at the time of review in December 2026. The count indicates package distribution. We have not independently verified named production deployments.

The repository demonstrates issuing a credential and verifying selected claims, integrating with OpenID4VCI and OpenID4VP, and issuing or verifying ISO mdoc credentials. These examples give .NET issuers, verifiers, and wallet integrators runnable starting points.

- Package statistics: https://www.nuget.org/packages/SdJwt.Net/
- Runnable examples: https://github.com/openwallet-foundation-labs/sd-jwt-dotnet/tree/main/samples/SdJwt.Net.Samples
- Tutorial and guide index: https://openwallet-foundation-labs.github.io/sd-jwt-dotnet/

### Roadmap

Proposed priorities for the first 12 months

1. Complete onboarding and establish release continuity, maintainership, and security reporting under LFDT.
2. Maintain RFC 9901 and OpenID4VC support, track SD-JWT VC and status-list specification changes, and expand interoperability coverage for SD-JWT VC and mdoc.
3. Publish a cross-stack interoperability example and invite integrators to document adoption and contribute test fixtures.

Existing roadmap: https://github.com/openwallet-foundation-labs/sd-jwt-dotnet/blob/main/docs/ENTERPRISE_ROADMAP.md

## Section 3: Existing Assets

### Existing Name and Logo

The existing project name is SD-JWT .NET, also known as the SD-JWT .NET Reference Implementation. The repository is sd-jwt-dotnet and the packages use the SdJwt.Net prefix. The proposal requests continuity of the existing descriptive project name, subject to LFDT naming review. Ownership and status of any relevant trademark, logo, or project account are pending confirmation with OWF and LFDT.

### Website URL

https://openwallet-foundation-labs.github.io/sd-jwt-dotnet/

### Social Media Accounts

The OWF TAC project page lists the #sd-jwt-dotnet OWF Discord channel. Ownership and disposition of any project-specific accounts are pending confirmation with staff.
https://tac.openwallet.foundation/projects/sd-jwt-dotnet/

### Trademark and Accounts Signoff

- [x] If the lab is accepted, I agree to donate all related trademarks and accounts to the LFDT.

This acknowledgement applies to project assets the submitting maintainer has authority to transfer. Please coordinate any OWF-controlled assets with the authorized OWF signatory during onboarding.

## Section 4: Contact Information

### Contact name(s) and email(s)

Thomas Tran, lead maintainer: https://github.com/thomas-tran

### Contributing or sponsoring entity signatory information

Pending confirmation of the asset inventory and authorized signatories. Please coordinate OWF-controlled assets with the appropriate OWF signatory.

### Additional Information

A review of origin/main at commit 2086b61 found that 99 of 285 reachable commits lacked a Signed-off-by trailer. Please advise which onboarding approach satisfies LFDT's DCO requirements and how to retain access to original contributor history, tags, and release records if a signed import into a new repository is required.

Please also advise how to handle the prior OWF archival decision, whether an existing charter or contribution agreement applies, and how to preserve the NuGet package IDs and publishing continuity. The details of any asset transfer would be handled during onboarding with the authorized owners.
