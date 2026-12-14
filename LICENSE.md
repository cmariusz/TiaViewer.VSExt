# End User License Agreement (EULA)

**Product:** CMsoft Viewer for TiaPortal (formerly TIA Viewer) — Visual Studio Code extension (`MariuszCzyrnek.tia-viewer`)
**Licensor:** Mariusz Czyrnek CM-SOFT, trading as CMsoft, Kornatka 23, 32-410 Dobczyce, Poland, VAT-ID: PL 894-253-07-59 — `office@cmsoft.com.pl`, [https://shop.cmsoft.com.pl](https://shop.cmsoft.com.pl) ("Licensor", "we", "us")
**Applies to:** version **2.0.0** and later
**Version of this EULA:** 1.6 — 2026-12-14

> **IMPORTANT — READ CAREFULLY.** This End User License Agreement ("Agreement")
> is a legal agreement between you (an individual or a legal entity, "you") and
> the Licensor for the software product identified above, including its
> executable files, bundled assemblies, templates, documentation and any updates
> (collectively, the "Software"). **By installing, copying, activating or
> otherwise using the Software you agree to be bound by this Agreement.** If you
> do not agree, do not install or use the Software, and uninstall it.
>
> The Software is **proprietary, commercial software**. It is **not** open
> source. Versions **1.1.104 and earlier** were released under the MIT License and
> remain governed by it — see [Section 20](#20-prior-versions-mit).

---

## 1. Definitions

- **"Seat"** — the right of one named individual, identified by an e-mail
  address, to use Paid Features on one activated workstation (physical or
  virtual) at a time. A license covers one Seat unless the order names more.
- **"Business Customer"** — anyone who acquires or uses the Software in
  connection with a trade, business, craft or profession, including public
  bodies. **"Consumer"** — a natural person acting for purposes outside such
  activity.
- **"AI Assistant"** — any language-model based tool that you connect to the
  Software, for example GitHub Copilot through the Visual Studio Code Language
  Model Tools API or any client of the built-in MCP server.
- **"Online Session"** — a live connection, initiated by you through the
  Software's preview panels, from your computer to the web server of a physical
  SIMATIC S7 CPU, used to monitor and write variable values.
- **"Free Features"** — the functionality the Licensor makes available without a
  paid subscription, as described in the product documentation for the
  applicable version.
- **"Paid Features"** — functionality that requires a valid, unexpired
  subscription or license key — of the Software, or of CMsoft Import for
  TiaPortal as described in Section 2.
- **"License Key"** — the activation data issued by the Licensor that unlocks
  Paid Features.
- **"Authorized Registry"** — the Visual Studio Marketplace operated by
  Microsoft Corporation, the Open VSX Registry operated by the Eclipse
  Foundation AISBL, and any other distribution channel designated in writing by
  the Licensor.
- **"Third-Party Components"** — the components listed in
  [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

## 2. License grant

Subject to your continuous compliance with this Agreement, the Licensor grants
you a **non-exclusive, non-transferable, non-sublicensable, revocable** license
to install and use the Software:

1. **Free Features** — free of charge, for an unlimited time, for internal
   business or personal purposes, on any number of workstations you control.
2. **Paid Features** — one Seat, one workstation: only on the workstations on
   which the Seats of the license are activated, one workstation per Seat at a
   time, and only for the duration of the corresponding subscription or license
   term.

You may make a reasonable number of backup copies of the installation package
for archival purposes.

**Virtual and remote environments.** You may run the Software in virtual
machines, VDI, terminal-server, RDP, Citrix or cloud workstations. For Paid
Features, each such instance counts as a workstation; the activation must remain
bound to exactly one instance, and cloning an activated instance does not create
additional Seats — a clone running at the same time as the activated instance
is use on more workstations than the license has Seats.

**Licenses of an organisation.** An organisation that needs Paid Features on
several workstations acquires one Seat per workstation. The organisation (a)
assigns each Seat to one named individual and may reassign it when that
individual leaves or changes role (a Seat moves to another workstation through
the license panel of the Software, as described below), (b) ensures that its
users comply with this Agreement, and (c) is responsible for their breaches of
it as for its own. When a license ends, its Paid Features end with it.

**Online confirmation, moving a Seat, simultaneous use.** Paid Features confirm
the license with the Licensor's license server at every start of the Software
and periodically while it runs; without a confirmation they keep working for up
to 30 days after the last one, unless the Licensor issued the license for
offline use. You may move a Seat to another workstation yourself: release it in
the Software, or activate it on the new workstation with the e-mail address,
company and country given at the purchase and the code sent to the e-mail
address of the license — the previous workstation then loses the Seat at its
next confirmation. A Seat can change workstations up to three times in 30 days;
further moves go through the Licensor. A free trial cannot be moved. If more
workstations use a license at the same time than it has Seats, the license
server blocks the license automatically and Paid Features stop on all its
workstations until the Licensor has reviewed the case. You may contact the
Licensor to have the block reviewed by a person; the Licensor answers within two
business days and lifts the block when the use complied with this Agreement.

**Licenses of CMsoft Import for TiaPortal.** A valid license of the Paid
Features of CMsoft Import for TiaPortal (Visual Studio Code extension
`MariuszCzyrnek.tia-import`) — a subscription, another paid license or its free
trial while it runs — activated on a workstation also entitles its holder to use
the Paid Features of the Software on that workstation, for as long as that
license is valid. It gives no Seat of the Software of its own: the Seats, their
moves, renewal and cancellation follow that license and the terms under which it
was acquired. The Software checks such a license on the workstation itself; it
does not confirm it with the license server — CMsoft Import for TiaPortal does.
A license of the Software itself, when one is activated, takes precedence.

## 3. Restrictions

Except to the extent expressly permitted by this Agreement or by mandatory
applicable law, you must **not**:

1. distribute, publish, sublicense, rent, lease, lend, sell, resell or otherwise
   make the Software available to third parties, including by re-uploading it to
   any extension registry, package registry, file-sharing service or internal
   mirror accessible outside your organization;
2. modify, translate or create derivative works of the Software;
3. remove, obscure or alter any copyright, trademark or license notice, or any
   notice contained in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md);
4. circumvent, disable or tamper with the activation, licensing, quota or
   integrity mechanisms of the Software, or use a License Key you did not
   lawfully obtain, or use one License Key on more than one workstation, or let
   several individuals use one Seat (including through a shared account);
5. use the Software to develop a competing product, or to provide the
   functionality of the Software to third parties as a service or in a
   time-sharing, service-bureau or hosting arrangement;
6. use the Software in breach of the license terms of Siemens AG applicable to
   TIA Portal, the SIMATIC S7 web server and its API (see [Section 8](#8-siemens-software)).

## 4. Reverse engineering

You must not decompile, disassemble or otherwise reverse engineer the Software
or attempt to derive its source code, **except** to the extent such acts are
permitted by mandatory law that cannot be excluded by contract — in particular
Articles 5 and 6 of Directive 2009/24/EC of the European Parliament and of the
Council on the legal protection of computer programs, as implemented in the
applicable national law (in Poland: Art. 75 of the Act of 4 February 1994 on
Copyright and Related Rights). Before exercising such statutory rights for
interoperability purposes, you agree to request the necessary information from
the Licensor in writing; the Licensor may supply it on reasonable terms.

## 5. Distribution through Authorized Registries

You acknowledge and agree that the Licensor grants each Authorized Registry the
right to host, reproduce, index, display and distribute the **unmodified**
installation package of the Software to end users under the terms of this
Agreement, and to display its metadata and documentation. Nothing in
[Section 3](#3-restrictions) restricts an Authorized Registry acting in that
capacity. No other party may redistribute the Software.

## 6. Ownership

The Software is **licensed, not sold**. The Licensor and its suppliers retain
all right, title and interest in and to the Software, including all copyrights,
trade secrets and other intellectual property rights. No rights are granted
other than those expressly stated in this Agreement.

Files that you create, export or edit with the Software (for example generated
HTML previews, web preview packages and reports) remain **your** property. The
Licensor claims no rights in your project data, and assumes no responsibility
for its content — see [Section 14](#14-your-content-generated-code-and-safety-critical-use).

## 7. Third-Party Components

The Software includes Third-Party Components that are licensed under their own
terms, which are reproduced or referenced in
[`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md). To the extent a Third-Party
Component's license grants you rights broader than this Agreement, **that
license prevails for that component only**. Nothing in this Agreement limits
your rights under any applicable open-source license.

## 8. Siemens software

The Software is an independent product. It is **not** developed, endorsed,
sponsored by or affiliated with Siemens AG. *TIA Portal*, *SIMATIC*, *STEP 7*,
*WinCC* and *Openness* are trademarks or registered trademarks of Siemens AG,
used here solely for identification and interoperability purposes.

The Software **does not include, and does not redistribute, any Siemens
binaries** (including `Siemens.Engineering.*` assemblies). Viewing exported
project files does not require a TIA Portal installation. The online monitoring
and write features connect to the web server of your SIMATIC S7 CPU; to use
them you must have your own lawfully obtained PLC configuration, a valid TIA
Portal license and, where required, the appropriate Siemens entitlements. You
are solely responsible for complying with Siemens' license terms.

## 9. Activation and license data

Free Features do not require activation. Activation of Paid Features processes a
limited set of data (such as the e-mail address you provide, a derived hardware
identifier, the product and version, and the license status). Details of what is
processed, on what legal basis and for how long, are described in
[`PRIVACY.md`](PRIVACY.md). The Software does not transmit your project files,
PLC programs or source code to the Licensor.

Versions that validate License Keys online may re-check the license status
periodically. Paid Features then remain available without an internet
connection for a grace period stated in the product documentation, which will
not be shorter than **14 days**; after the grace period a successful online
validation is required to continue using Paid Features. Free Features never
require an internet connection.

## 10. Updates and support

The Licensor may, but is not obliged to, provide updates. Updates are governed
by this Agreement unless they are accompanied by separate terms. Support is
provided as described on the product's support page and, for paid plans, as
stated in [`TERMS.md`](TERMS.md). The Licensor may discontinue Free Features or
change the allocation of features between Free and Paid Features in future
versions; your existing installation continues to work under the terms it was
licensed with, but you are not entitled to receive further updates on those
terms.

The extension is updated through the Authorized Registry from which you
installed it, according to your Visual Studio Code update settings. Security
vulnerabilities are handled according to [`SECURITY.md`](SECURITY.md), which
describes how to report them, the handling timeline and the period during which
security updates are provided.

## 11. Term and termination

This Agreement is effective upon installation and continues until terminated.
Paid rights end when the applicable subscription or license term ends or is
cancelled. The Licensor may terminate this Agreement with immediate effect if
you materially breach it, in particular [Section 3](#3-restrictions) or
[Section 4](#4-reverse-engineering). On termination you must stop using the
Software and remove it from all systems under your control. Sections 3, 4, 6, 7,
8, 12, 13, 14, 17, 19, 21 and 22 survive termination.

The Licensor may also suspend or terminate the license with immediate effect
where continuing to provide the Software to you would violate export-control or
sanctions law (see [Section 15](#15-export-control)).

## 12. Disclaimer of warranty

TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW, THE SOFTWARE IS PROVIDED
**"AS IS" AND "AS AVAILABLE", WITHOUT WARRANTY OF ANY KIND**, EXPRESS OR IMPLIED,
INCLUDING BUT NOT LIMITED TO THE IMPLIED WARRANTIES OF MERCHANTABILITY, FITNESS
FOR A PARTICULAR PURPOSE, ACCURACY AND NON-INFRINGEMENT. THE LICENSOR DOES NOT
WARRANT THAT THE SOFTWARE WILL BE ERROR-FREE, UNINTERRUPTED, OR COMPATIBLE WITH
ANY PARTICULAR VERSION OF TIA PORTAL, ANY PARTICULAR PLC FIRMWARE OR VISUAL
STUDIO CODE.

Statutory rights of consumers and the Licensor's liability for conformity of
digital content under mandatory consumer law are not affected.

## 13. Limitation of liability

TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW, THE LICENSOR SHALL NOT BE
LIABLE FOR ANY INDIRECT, INCIDENTAL, SPECIAL OR CONSEQUENTIAL DAMAGES, LOSS OF
PROFITS, LOSS OF PRODUCTION, BUSINESS INTERRUPTION, LOSS OR CORRUPTION OF DATA
OR PROJECTS, OR COST OF SUBSTITUTE SOFTWARE, ARISING OUT OF OR RELATED TO THE
SOFTWARE.

THE LICENSOR'S TOTAL AGGREGATE LIABILITY UNDER THIS AGREEMENT IS LIMITED TO THE
AMOUNT YOU ACTUALLY PAID FOR THE SOFTWARE IN THE TWELVE (12) MONTHS PRECEDING
THE EVENT GIVING RISE TO THE CLAIM, AND TO **EUR 100** WHERE THE SOFTWARE WAS
OBTAINED FREE OF CHARGE.

Nothing in this Agreement excludes or limits liability for damage caused
intentionally, for death or personal injury, for fraud, or any other liability
that cannot be excluded or limited under applicable mandatory law.

## 14. Your content, generated code and safety-critical use

**14.1 No safety-critical use.** The Software is an **engineering productivity
tool**. It renders graphical and HTML previews of TIA Portal exports and can,
when explicitly requested by you or by an AI Assistant acting for you, monitor
and write variable values on physical controllers through the PLC web server.
The Software is **not** certified for and must **not** be relied upon as the
sole safeguard in the design, verification or operation of safety-related,
life-critical or otherwise hazardous systems.

**14.2 Responsibility for displayed and generated content.** The Software
parses, renders and generates engineering content — including but not limited to
program blocks, SCL/LAD/FBD/GRAPH previews, data blocks, PLC data types, tag
tables, hardware configurations, HTML preview files and trend recordings
(collectively, "Your Content"). **Your Content is yours and remains your sole
responsibility**, in particular its correctness, completeness, fitness for your
process, conformity with applicable standards and regulations, and its effect on
any machine, installation or process. This applies regardless of whether Your
Content was written by you, produced by a preview or generation feature of the
Software, or obtained from a third-party source and merely displayed by the
Software. Rendered previews are a visualization aid and may differ from the
actual representation in TIA Portal. The Licensor does not review, validate,
approve or endorse Your Content and assumes **no liability** for it.

**14.3 Going online to a controller.** When you go online — yourself, another
person using your installation, or an AI Assistant through the Software's
language model tools or the built-in MCP server — the Software connects from
your computer to the web
server of a physical SIMATIC S7 CPU and can read and **write variable values on
a running controller**. Every such write can immediately change the behaviour of
the controlled machine or process. **You alone are responsible for every effect
of every Online Session and of every value read or written through it**,
including production downtime, off-specification or damaged product, damaged
equipment and any consequential loss — regardless of whether the access was
initiated by you or by an AI Assistant acting on your behalf. In particular, you
are responsible for:

1. deciding which controllers the Software may connect to, from which
   workstations, and who may trigger that connection;
2. the configuration of the PLC web server, its users and their access levels
   in TIA User Management — the Software only uses the access rights of the
   web-server user whose credentials you provide and never bypasses them;
3. checking the current state of the machine or process before every write;
4. ending Online Sessions when they are no longer needed.

The Licensor is not liable for any consequence of an online read or write.

**14.4 AI-assisted output.** The Software exposes language model tools and a
built-in MCP server that allow AI Assistants (such as GitHub Copilot or other
MCP clients) to list your Online Sessions, to
read online values and trend recordings of your PLC and to write variable
values to it. Output produced by such assistants is **generated automatically,
may be incorrect, incomplete or unsafe, and is not verified by the Licensor**.
The AI models are operated by third parties under their own terms; the Licensor
is not a party to that processing and is not liable for its results. Every write
initiated by an AI Assistant is confirmed by you in a dialog, unless you enable
`tiaViewer.lmTools.autoConfirmPlcWrites`; enabling that setting is your own
decision, and you bear full responsibility for AI-initiated writes that then
reach the controller without an individual confirmation. You are responsible for
reviewing every AI-initiated read or write before it reaches a controller.

**14.5 Verification is on you.** **You remain solely responsible** for
reviewing, testing, simulating, commissioning and validating every value before
it is written to a machine or process — whether the value comes from you, from a
preview or an online reading, or from an AI Assistant — in accordance with the
applicable functional-safety standards and your own engineering procedures.
Writing to a running PLC can affect the controlled process. You are also
responsible for maintaining verified backups of your TIA Portal projects before
applying any change suggested on the basis of a preview or an online value.

**14.6 Third-party rights in Your Content.** You are responsible for holding all
rights necessary to process Your Content with the Software, including rights in
library blocks, know-how protected blocks and vendor-supplied code.

**14.7 Fail-safe controllers and safety-related content.** The Software can
render previews of fail-safe (F-) blocks and can monitor data of F-CPUs online.
A preview of a fail-safe program part is a visualization aid only. The Licensor
makes no statement about, and accepts no responsibility for, the functional
safety of any program or data displayed or accessed with the Software. In
particular:

1. the specification, implementation, verification, validation and approval of
   every fail-safe program part remain entirely with you, in accordance with
   the standards applicable to your machine or plant (for example IEC 61508,
   IEC 62061, ISO 13849-1/-2, IEC 61511) and with the Siemens safety system
   manuals for the respective F-CPU;
2. you must not use online writes through the Software to override, force or
   bypass a safety function — online writes are not a safety-related operation
   and the Software is not certified for it;
3. the SIMATIC S7 web server itself restricts access to safety-related data;
   the Software does not circumvent those restrictions;
4. managing web-server users, their access levels and the PLC access protection
   is your responsibility; the Software never bypasses them.

**14.8 AI providers and transfer of project data.** You choose the AI Assistant
and the model behind it. The Software is not a party to your relationship with
that provider. You are solely responsible for:

1. having a valid agreement and any required subscription or API key with the
   provider;
2. complying with the provider's terms of use, acceptable-use rules and privacy
   terms;
3. deciding whether project and PLC data may be sent to the provider — an AI
   Assistant that calls the Software's tools receives the results (for example
   block and tag names, online values and trend recordings) and typically
   forwards them to its model provider; this is done by the AI Assistant, not
   by the Licensor, and may be restricted by your confidentiality obligations,
   by your customer's requirements or by data-protection law;
4. the consequences of changes, outages, price changes or discontinuation of
   models or services on the provider's side.

**14.9 Built-in MCP server and local automation.** The Software contains a
Model Context Protocol (MCP) server, **enabled by default**, that exposes the
PLC online tools (listing Online Sessions, reading and writing variable
values, trend recordings) to local programs. It listens on `127.0.0.1` only
and requires a per-session Bearer token. Any program that you connect to it,
or that can read the token file `.tia/mcp-viewer.json`, can read online data
from your controllers and request writes. Every write initiated through the
MCP server is confirmed by you in a dialog, unless you enable
`tiaViewer.lmTools.autoConfirmPlcWrites`. You therefore:

1. decide which MCP clients, agents and scripts you connect, and assess their
   trustworthiness yourself;
2. protect your user account and workspace so that untrusted software cannot
   read the token file;
3. switch the MCP server off (`tiaViewer.mcp.enabled = false`) if you do not
   use it.

The Licensor is responsible only for the Software working as described,
including the local-only binding, the token check and the per-write
confirmation safeguard. The Licensor is not liable for actions performed by
clients you connected or for damage caused by malicious or compromised
third-party software on your computer, including data leakage or unauthorised
writes to your controllers.

**14.10 Qualified users.** The Software is intended for automation engineers.
You may use it on PLC projects and Online Sessions only if you — or the persons
you allow to use it — have sound knowledge of PLC programming and TIA Portal,
can assess the effect of online reads and writes on the machine or process, and
can critically evaluate automatically generated or AI-generated content. By
using the Software you confirm that this is the case.

## 15. Export control

You must comply with all applicable export control and sanctions laws and must
not use or transfer the Software in violation of them — in particular Regulation
(EU) 2021/821 (dual-use items), the EU restrictive measures, and, where they
apply to you, the U.S. Export Administration Regulations and OFAC sanctions
programs. You must not make the Software available in embargoed countries or to
persons or entities on applicable sanctions lists. The Software contains
standard cryptographic functions (for example TLS provided by the platform and
the Windows Data Protection API) and interfaces to AI services; you are
responsible for any authorisation your jurisdiction requires for them, and for
export-control compliance when you use the Software or access your projects or
controllers across borders.

## 16. Consumers

If you are a consumer within the meaning of applicable EU or national law:

1. you have a statutory right to withdraw from the purchase of digital content
   within 14 days;
2. by starting to download, activate or use the paid Software before the end of
   that period **at your express request**, and acknowledging that you thereby
   lose the right of withdrawal, the right of withdrawal expires upon full
   performance;
3. nothing in this Agreement deprives you of the protection of the mandatory
   provisions of the law of your country of habitual residence;
4. details of the withdrawal procedure are set out in [`TERMS.md`](TERMS.md).

## 17. Governing law and jurisdiction

This Agreement is governed by the laws of the **Republic of Poland**, excluding
its conflict-of-law rules and the United Nations Convention on Contracts for the
International Sale of Goods. For business customers, the exclusive place of
jurisdiction is the court competent for the Licensor's registered seat. For
consumers, the statutory rules on jurisdiction apply.

## 18. Changes to this Agreement

The Licensor may issue a revised EULA for **future versions** of the Software.
The revised EULA applies only to the versions it is shipped with; it does not
retroactively change the terms of versions already licensed to you. Continuing
to install a new version after the revised EULA has been published constitutes
acceptance of it for that version.

If you hold an active subscription and a revised EULA changes the terms for
the Paid Features you already use, the Licensor will inform you by e-mail or
in-product notice at least **30 days** before the change takes effect. You may
cancel the subscription before that date; the Terms of Sale then govern any
refund of prepaid fees for the unused period. Changes required by law or by a
decision of a public authority may take effect earlier where this is
unavoidable.

## 19. Miscellaneous

If any provision of this Agreement is held invalid or unenforceable, the
remaining provisions remain in full force, and the invalid provision is replaced
by a valid one that comes closest to its economic purpose. Failure to enforce a
provision is not a waiver. This Agreement, together with
[`TERMS.md`](TERMS.md), [`PRIVACY.md`](PRIVACY.md),
[`SECURITY.md`](SECURITY.md) and
[`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md), constitutes the entire
agreement regarding the Software and supersedes all prior understandings. The
authoritative language of this Agreement is **English**; any translation is
provided for convenience only.

## 20. Prior versions (MIT)

Versions **1.1.104 and earlier** of the Software were published under the MIT
License. That grant is **irrevocable for those versions** and remains in force
for copies obtained under it. It does **not** extend to version 2.0.0 or later,
which are licensed exclusively under this Agreement.

For reference, the MIT License applicable to versions ≤ 1.1.104:

```text
MIT License

Copyright (c) 2026 Mariusz Czyrnek

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## 21. Indemnification (Business Customers only)

If you are a Business Customer, you will defend and indemnify the Licensor
against third-party claims, fines imposed by authorities and reasonable costs of
legal defence arising from:

1. Your Content, including AI-generated content, and online reads or writes
   that you or an AI Assistant acting for you applied to a machine, plant or
   controller;
2. your breach of this Agreement, of Siemens' license terms or of an AI
   provider's terms;
3. processing of confidential information or personal data of third parties
   (for example your customers' projects) with the Software or through an AI
   Assistant;
4. your breach of export-control, sanctions or data-protection law.

The Licensor will notify you promptly of such a claim, give you control of its
defence and settlement (a settlement that imposes obligations on the Licensor
requires its consent) and provide reasonable cooperation at your expense. This
obligation does not apply to the extent the claim results from the Licensor's
intentional or grossly negligent conduct. This Section does not apply to
Consumers.

## 22. Artificial-intelligence regulation

The Software is an engineering tool that exposes PLC online data and preview
functionality to AI Assistants chosen by you; it does not contain or train its
own AI model. In the Licensor's assessment it is not an AI system placed on the
market for a high-risk purpose within the meaning of Article 6 and Annex III of
Regulation (EU) 2024/1689 (AI Act), and it is not marketed for such purposes.

1. **Transparency.** This Agreement and the product documentation inform you
   that AI Assistants can read and write PLC data through the Software.
   Content produced in this way is not verified by the Licensor (see
   Section 14.4).
2. **Your own assessment.** If you integrate the Software into a system that
   falls under the AI Act — for example as part of a safety component of
   machinery or of critical infrastructure — you are responsible for the
   classification of that system and for all obligations that result from it,
   including risk management, technical documentation, human oversight and
   conformity assessment.
3. **Prohibited practices.** You must not use the Software for any practice
   prohibited by Article 5 of the AI Act.

The Licensor is not liable for regulatory breaches caused by use of the
Software outside its intended purpose.

## 23. Contact

**Mariusz Czyrnek CM-SOFT**
Kornatka 23, 32-410 Dobczyce, Poland
VAT-ID: PL 894-253-07-59
E-mail: `office@cmsoft.com.pl`
Web: [https://shop.cmsoft.com.pl](https://shop.cmsoft.com.pl)
Issue tracker: [https://github.com/cmariusz/TiaViewer.VSExt/issues](https://github.com/cmariusz/TiaViewer.VSExt/issues)

---

© 2026 Mariusz Czyrnek CM-SOFT. All rights reserved.
