# EpochWeft

Proposed in [#51](https://github.com/LF-Decentralized-Trust/lab-proposals/issues/51) by @jiguanding.

## Section 1: Mission and Scope

### Short Description

Offline tests for reconciling asynchronous vault deposit claims with request balances and indexer records.

### Scope of Lab

Two claims of 30 units can leave both request balances correct even if an indexer assigns the first claim to the wrong request. In another vault, one deposit event can cover two requests at different prices. These cases came up while testing asynchronous deposit flows in local EVMs.

EpochWeft replays a receipt alongside before-and-after claimable balances and the receiver's share increase. An optional export lets it check the indexer's rows by log occurrence. It reports when the amounts agree but the available events cannot establish individual request IDs. The initial scope is one vault, controller and receiver per claim-only transaction.

The lab would maintain the checker, small reproducible cases and adapters contributed by implementers. Protocol design, live transaction submission and certification are outside scope.

### Alignment with LFDT Mission

A vault team can supply a reproducible state change while an indexer team supplies the rows it would publish. Running both against the same case makes an accounting discrepancy reviewable across implementations without sharing a node or a customer ledger. LFDT brings together the event-processing and EVM client communities needed to test that boundary.

### Relation to Existing LFDT Labs and Projects

[Naryo](https://github.com/LF-Decentralized-Trust-labs/Naryo) captures, processes and broadcasts ledger events. [Web3j](https://www.lfdecentralizedtrust.org/projects/web3j) provides Ethereum client and contract access. EpochWeft checks a narrower question after collection. Do the records derived from those events agree with request-level state, and which attributions can the evidence actually support? A useful first collaboration would be to replay an independently generated export against the same fixtures. No integration with either project is claimed.

## Section 2: Lab Details

### Does this lab produce code?

Yes

### Does this lab produce a specification?

No

### Pre-existing Repositories

- https://github.com/jiguanding/epochweft

### Initial Committers

- https://github.com/jiguanding

### Licensing

- [x] I understand that all code hosted in LFDT Labs must be made available under an Apache 2.0 license with DCO sign-off.
- [x] I understand that all specification and standards work in LFDT Labs is done under the Community Specification License 1.0 and the rest of the CSL framework.

### Governance Model or Practice

One initial maintainer. Technical decisions and supporting cases are recorded in public issues and pull requests. Changes to attribution rules should include a counterexample and describe the effect on existing cases. See [governance](https://github.com/jiguanding/epochweft/blob/main/GOVERNANCE.md) and [contributing](https://github.com/jiguanding/epochweft/blob/main/CONTRIBUTING.md).

### Security

The checker uses Node.js built-ins and reads bounded local JSON files. It requires no signing keys, wallet or RPC connection. GitHub private vulnerability reporting is enabled. CI uses read-only permissions and pins actions by commit. See the [security policy](https://github.com/jiguanding/epochweft/blob/main/SECURITY.md).

### Infrastructure and Tooling

GitHub repository, issues, pull requests and Actions. Tests run with Node.js 22 and 24. Reproducing the upstream captures also uses Foundry. No hosted service or paid infrastructure is requested.

### Evidence of Adoption and Use Cases

The initial evidence is local. [Altitude test](https://github.com/AltitudeDP/HedgeFundCore/pull/3) covers a single claim across two requests. [Plether indexing notes](https://github.com/Plether-Fi/plether-core/pull/193) cover equal claims in reverse epoch order. Both are contributions submitted for review. Neither project is listed as an adopter or sponsor.

The [reproduction guide](https://github.com/jiguanding/epochweft/blob/main/docs/evidence.md) pins both test revisions. An intentionally swapped export preserves all totals but fails at two log indices. The [initial CI run](https://github.com/jiguanding/epochweft/actions/runs/52316683339) passed on both Node versions.

### Roadmap

[Twelve-month roadmap](https://github.com/jiguanding/epochweft/blob/main/ROADMAP.md). First, reproduce the swapped-ID case with an independent indexer export. Then add another event layout, extend the checks to redemption and compare results from two client environments.

## Section 3: Existing Assets

### Existing Name and Logo

EpochWeft is a new working name for this repository. No logo, registered mark, domain or project-specific account is being contributed separately.

### Trademark and Accounts Signoff

- [x] If the lab is accepted, I agree to donate all related trademarks and accounts to the LFDT.

## Section 4: Contact Information

### Contact name(s) and email(s)

jiguanding - https://github.com/jiguanding (please mention me on the proposal for follow-up).

### Contributing or sponsoring entity signatory information

Individual software submission. No separate entity or pre-existing brand assets are involved.

### Additional Information

Only the EpochWeft repository is proposed for onboarding. The upstream forks and earlier research remain separate. The code is Apache-2.0 with DCO sign-off. No specification is proposed.

The preliminary name search covered GitHub, USPTO, TMview and the WIPO Global Brand Database. No domains were purchased. Alternate names for review are EpochBraid, EpochSplice and ClaimPlait.
