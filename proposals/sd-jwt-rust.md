# SD-JWT Rust

Proposed in [#41](https://github.com/LF-Decentralized-Trust/lab-proposals/issues/41) by @AlexanderShenshin.

## Section 1: Mission and Scope

### Short Description

This is the reference implementation of the [IETF SD-JWT specification (RFC 9901)](https://www.rfc-editor.org/rfc/rfc9901.html) written in Rust.

### Scope of Lab

This Lab is a library that implements the [IETF SD-JWT specification (RFC 9901)](https://www.rfc-editor.org/rfc/rfc9901.html), which is an important building block for decentralized identity ecosystem (de facto a standard, mandated by EU Digital Identity Wallet).
Rust-based implementation can be used as part of high-performance identity applications as well as a universal starting point for native platform-specific implementation for both mobile and desktop.

The project was initially created as OWF Lab and we'd like to migrate it over to LFDT, keeping the Lab status here. While the project is started as a reference implementation, it is intended to be evolved to a production-ready, high-performance implementation in the long-run.
The implementation has recently aligned with 1.0 version of the specification and received several external contributions as well.

### Alignment with LFDT Mission

The Lab mission is to provide Rust implementation of SD-JWT specification and the specification itself is a crucial building block for decentralized trust models implemented by LFDT projects. The SD-JWT Rust can be considered as a library component for LFDT ecosystem similar to SD-JWT JS library, previously hosted in OWF and currently part of [identity-common-ts](https://github.com/openwallet-foundation-labs/identity-common-ts).

### Relation to Existing LFDT Labs and Projects

SD-JWT Rust is one of several SD-JWT implementations initially hosted at the OWF, alongside JS (now part of LFDT `identity-common-ts`), Python and .NET. Now, as OWF projects are moving to LFDT, it makes sense for such set of sibling projects to continue to provide ready-to-use SD-JWT implementations for a variety of languages / platforms from under a new umbrella.

From integration & interoperability perspective, the Rust implementation includes an interop tool that checks it against the Python and JS implementations using shared test fixtures.

## Section 2: Lab Details

### Does this lab produce code?

Yes

### Does this lab produce a specification?

No

### Pre-existing Repositories

- https://github.com/openwallet-foundation-labs/sd-jwt-rust

### Initial Committers

- https://github.com/ashcherbakov
- https://github.com/AlexanderShenshin
- https://github.com/Abdulbois
- https://github.com/Vanderkast

### Licensing

- [x] I understand that all code hosted in LFDT Labs must be made available under an Apache 2.0 license with DCO sign-off.
- [x] I understand that all specification and standards work in LFDT Labs is done under the Community Specification License 1.0 and the rest of the CSL framework.

## Section 3: Existing Assets

### Trademark and Accounts Signoff

- [x] If the lab is accepted, I agree to donate all related trademarks and accounts to the LFDT.

## Section 4: Contact Information

### Contact name(s) and email(s)

Alexander Shcherbakov - alexander.sherbakov@dsr-corporation.com
Alexander Shenshin - alexander.shenshin@dsr-corporation.com

(But already in contact due to transition from OWF)
