# AgWorker OS

Proposed in [#53](https://github.com/LF-Decentralized-Trust/lab-proposals/issues/53) by @jorgefl0.

## Section 1: Mission and Scope

### Short Description

**Technology that serves communities**
AgWorker OS helps organizations build privacy-first ecosystems on open standards where Communities keep ownership of their own records. The project was born from a simple need: trusted digital tools for agricultural workers and underserved populations whose records lived on paper, in silos, or in someone else's system.

That mission remains central. The same infrastructure, built to be portable, verifiable, and community-owned, works for any community that wants digital trust it can hold. So we built it in the open, for everyone.

### Scope of Lab

AgWorker OS ships as a broad catalog of software components including digital wallets, widgets, modules, solutions, data sets, APIs, libraries, tools, protocols, interoperability profiles, open-weight LLMs, agent harnesses, skills and more.

### Alignment with LFDT Mission

The AgWorker OS software project aligns well with the LFDT's mission because its resources have roots from efforts aimed specifically at fostering a global community of decentralized trust infrastructure. AgWorker OS is the new iteration of its sister project [Farmworker Wallet OS (FWOS)](https://tac.openwallet.foundation/projects/fwos/#project-description) currently in the process of transitioning from its current host [OpenWallet Foundation](https://github.com/openwallet-foundation-labs/farmworker-wallet-os). The idea behind FWOS originally was to build reusable software tools for community-driven organizations to build wallet and credential ecosystems on open standards.

The AgWorkers OS project team recognizes that in today's context, the internet is undergoing a huge disruption thanks to the advancements of  frontier AI models and agentic workloads. Digital trust has expanded to demand support for technologies beyond digital identification, verifiable credentials and wallets. The AgWorker OS project seeks to expand the breadth of its technology to go beyond its inital scope:

- [DIDs](https://www.w3.org/TR/did/),
- [DIDComm](https://identity.foundation/didcomm-messaging/spec/)
- and [W3C VC](https://www.w3.org/TR/vc-overview-1.0/)

### Relation to Existing LFDT Labs and Projects

The AgWorker OS project maintainers come from the same team that has been stewarding the [Farmworker Wallet OS](https://github.com/openwallet-foundation-labs/farmworker-wallet-os) project since its inception in 2023. The project has had a steady growth in the number of components currently maintained. The hope is that if the project is LFDT Lab project is approved, the AgWorker OS organization in Github can be seeded with all corresponding FWOS open-source repositories.

The FWOS project builds on top of open-source projects already hosted at LFDT including
- [Credo-TS](https://github.com/digital-credential-frameworks/credo-ts)
- [Askar](https://github.com/digital-credential-frameworks/askar).
- AnonCreds

Our lead maintainer also regularly attends the Credo-TS developer meetings.

## Section 2: Lab Details

### Does this lab produce code?

Yes

### Does this lab produce a specification?

No

### Pre-existing Repositories

- https://github.com/openwallet-foundation-labs/farmworker-wallet-os
- https://github.com/openwallet-foundation-labs/farmworker-wallet-os-kms
- https://github.com/Entidad/connector_paradym
- https://github.com/Entidad/credo-ts-survey
- https://github.com/Entidad/farmworker-wallet-os-video
- https://github.com/Entidad/fwos-cloudagent-core
- https://github.com/Entidad/fwos-cloudagent-didcomm
- https://github.com/Entidad/mendix-aws-kms-connector
- https://github.com/Entidad/mendix-react-native-icontextbox
- https://github.com/Entidad/mendix-react-native-imageviewer
- https://github.com/Entidad/mendix-react-native-jsonforms
- https://github.com/Entidad/mendix-react-native-linkextractor
- https://github.com/Entidad/mendix-react-native-maplibre
- https://github.com/Entidad/mendix-react-native-onchange
- https://github.com/Entidad/mendix-react-native-pininput
- https://github.com/Entidad/mendix-react-native-qrcode
- https://github.com/Entidad/mendix-react-native-scrollview
- https://github.com/Entidad/mendix-react-native-searchselect
- https://github.com/Entidad/mendix-react-native-twilio-video-webrtc
- https://github.com/Entidad/mendix-react-native-url-imageviewer
- https://github.com/Entidad/mendix-react-native-verification-code
- https://github.com/Entidad/mendix-react-web-internationalphone
- https://github.com/Entidad/mendix-react-web-jsonforms
- https://github.com/Entidad/mendix-react-web-verification-code
- https://github.com/Entidad/mendix-web-twilio-video-webrtc
- https://github.com/Entidad/react-easy-image
- https://github.com/Entidad/react-native-isemulator

### Initial Committers

-https://github.com/jorgefl0

### Sponsor

Sean Bohan - LFDT (sbohan@linuxfoundation.org)

### Licensing

- [x] I understand that all code hosted in LFDT Labs must be made available under an Apache 2.0 license with DCO sign-off.
- [x] I understand that all specification and standards work in LFDT Labs is done under the Community Specification License 1.0 and the rest of the CSL framework.

### Governance Model or Practice

The leadership team is composed of the individuals responsible for maintaining of the source repositories under the scope of the AgWorker OS project. The team has a demonstrated track record of delivering enterprise level digital trust solutions to the market. Current members are from [Entidad](https://www.entidad.io). We hope to continue to lead with a balanced and diverse perspective that is representative of the three core communities this project hopes to serve.

All are committed to the AgWorker OS project and each leader plays a different role in its success:

As the principal, Jorge Flores is responsible for maintaining the vision of the project, sourcing outside advisors, participants, and new ideas for collaboration and industries to serve. His extensive background as a CTO and his passion for digital trust technologies, communication platforms, and mobile application frameworks makes him a prime candidate to be the technical advisor for this project.

Jesus Torres wears a number of hats but is actively helping in research activities, setting product direction and prioritization.

The team’s philosophy for the AgWorker OS project will be a continuation of the social good principles that have driven the project since its origin. Having worked together for years, the team has a well-established working relationship. Decisions will be evaluated through the lens of agricultural worker benefit, security, privacy, and impact.

### Security

Github repositories are routinely upgraded to address critical vulnerabilities such those identified in automated reports from Github's **dependabot** notifications.

### Infrastructure and Tooling

We currently host the new AgWorker OS live website at https://agworkeros.com/. If the project is accepted and ends up with the agworkeros.org domain, we would hope to be able to register an DNS alias for the site.

### Evidence of Adoption and Use Cases

Teams are already pulling some of those pieces into their own apps.

These counts come from the public package registry.
1. [Twilio Video widget [300]](https://marketplace.mendix.com/link/component/242852)
2. [MapLibre Native MarkerView widget [280]](https://marketplace.mendix.com/link/component/257222)
3. [Native Key Management [190]](https://marketplace.mendix.com/link/component/302039)
4. [DIDComm SDK [340]](https://marketplace.mendix.com/link/component/226667)
5. [Entidad's commercial offering Unmio is powered by AgWorker OS](https://www.unmio.com/)

### Roadmap

1. Upgrade agent-sdk to [credo-ts@v0.7.5](https://github.com/digital-credential-frameworks/credo-ts/releases/tag/v0.7.5)
2. Personal Voice Interpreter for Farmworkers
3. Farmworker Digital Services
4. [Portable Web Spaces](https://github.com/w3c-ccg/portable-web-spaces-spec) implementation
5. DIDComm v2 support

## Section 3: Existing Assets

### Existing Name and Logo

https://www.farmworkerwalletos.community/

### Website URL

https://agworkeros.com/

### Social Media Accounts

https://github.com/agworkeros

### Trademark and Accounts Signoff

- [x] If the lab is accepted, I agree to donate all related trademarks and accounts to the LFDT.

## Section 4: Contact Information

### Contact name(s) and email(s)

Jorge Flores - jorge@entidad.io
Jesus Torres - jesus@entidad.io
Rene Solorzano - rene@entidad.io

### Contributing or sponsoring entity signatory information

| Name | Address | Type (e.g., Delaware corporation) | Signatory name and title | Email address |
|-----------|-----------|-----------|-----------|-----------|
|   Linux Foundation Europe  |   Kunstlaan 56, Brussels, Belgium    |            |       CFO - Stephanie Wigle     |            |

### Additional Information

Tracing back to its original open-source entry, the FWOS project originally got its start at the Hyperledger Foundation when it was accepted as the [HyperLedger Labs aries-sdk-mendix](https://github.com/hyperledger-labs/aries-sdk-mendix).
