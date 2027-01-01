# EXIOM for Financial Institutions and Regulated Businesses
## Financial Privacy, Selective Disclosure and Auditability
### XEQM Labs | Draft v0.2 | December 31, 2026

> **For review.** Both pilots are proposals. The cases and financial assumptions are fictional. Neither pilot has run. This paper makes no claim of regulatory approval, audit assurance or production readiness.

On March 12, a fund administrator accepts a provider's confirmation of an investor's eligibility. On March 13, the provider withdraws it. At year-end, the provider's service is offline. **Can the fund show what it knew, which decisions were affected and what it did next?**

The reviewer needs the original decision, the correction and the fund's response. How much of the investor's financial history must the fund copy into its systems to provide that evidence?

We propose starting with one fund administrator, one offering and one authorized provider. The provider examines the documents. The administrator evaluates a signed conclusion under the fund's rules. The fund keeps the evidence needed to explain its decision and continues to settle through its bank.

The first pilot compares that process with and without EXIOM. A committee attestation earns a place only if it adds a check the fund can identify and value. We would measure the number of parties handling raw documents, the time to find affected decisions and the full cost per completed case.

The second pilot asks a separate question. A manufacturer supplies ten genuine proofs of payment. **How would an auditor discover an eleventh payment?** We show one omission that changes the closing balance and two that leave it unchanged.

Both proposals build on existing interfaces and records held by the business. Neither needs a network-wide viewing key, a central archive of business transactions or changes to network consensus. An institution can evaluate verification independently of any decision to make payments in XEQM.

*This companion expands on the [community Q&A](https://github.com/XEQMLabs/announcements/blob/main/XEQM_Financial_Privacy_QA.md) and the [EXIOM Tokenomics Whitepaper](./README.md).*

---

## 1. When would EXIOM justify its cost?

A fund administrator might handle hundreds of eligibility checks for one offering. A provider can already issue written confirmations. The business case for EXIOM depends on how much work remains after the administrator receives them. Staff must match each confirmation to an applicant, apply the right rule, manage exceptions and find every affected case when evidence changes.

### Compare the same cases three ways

| Approach | What the administrator does | What would justify it |
|---|---|---|
| Direct confirmation | Check the provider's confirmation and maintain the case in the existing system. | Use this as the baseline. Keep it if it meets the fund's needs at lower cost and risk. |
| EXIOM policy verification | Check a signed result against a versioned rule and save the outcome with the fund's evidence. | Fewer document recipients, less manual work or faster correction and review. |
| Additional Oracle attestation | For a supported fact, verify what a committee signed and compare it with direct verification. | A distinct check or a measurable reduction in the work of reconciling results across parties. |

### A break-even calculation

Assume 1,000 completed cases a month and a staff cost of USD 60 per hour. If the current process takes 18 staff minutes per case and a proposed process takes 12, the difference is 100 staff hours, or **USD 6,000 per month**. This is the maximum additional monthly cost that the time saving alone would cover.

Suppose all additional costs total USD 4,500 a month, regardless of volume, and the business can use every hour it saves. At USD 6 saved per case, the break-even volume is 750 cases. These figures illustrate the calculation. Actual costs and savings remain to be measured.

| Cases per month | Value of time saved | Additional cost | Net monthly benefit |
|---:|---:|---:|---:|
| 500 | $3,000 | $4,500 | -$1,500 |
| 750 | $4,500 | $4,500 | $0 |
| 1,000 | $6,000 | $4,500 | +$1,500 |

Include integration spread over its useful life, provider charges, reviews, training, exceptions, support, downtime and any XEQM acquisition or custody costs. Distinguish staff time available for other work from cash savings. Measure privacy and accuracy separately. A lower cost cannot excuse an incorrect approval or a disclosure outside the agreed scope.

---

## 2. What the signatures establish

EXIOM is a network and developer platform. XEQM is its native coin. The platform can check evidence under a policy. The EXIOM Oracle is a committee of operators that can sign a defined statement. The reviewer needs to know which party supplied the facts and which statement each signature covers.

| Capability | What the reviewed interface does | Limit on reliance |
|---|---|---|
| [Policy verification](https://github.com/XEQMLabs/exiom-samples/tree/5b859aa2beace2f4e1a128bfeeb4b98d245a8041/typescript/policy-verification) | Checks signed evidence from a registered source against a policy and returns an outcome. | The fund must establish the provider's authority, accuracy and suitability for the offering. |
| [Selective disclosure](https://github.com/XEQMLabs/exiom-samples/tree/5b859aa2beace2f4e1a128bfeeb4b98d245a8041/typescript/credentials) | The credential issuer requests a presentation of selected fields. The service stores the claim values submitted at issuance. | Limiting what the recipient sees leaves the service with the submitted values. |
| [Platform claim](https://github.com/XEQMLabs/exiom-samples/tree/5b859aa2beace2f4e1a128bfeeb4b98d245a8041/typescript/kyc-gate) | An approved integrator supplies an address and jurisdiction. The platform checks the jurisdiction against the permitted list and signs the claim. | The signature alone cannot establish the holder's identity, residence or financial qualification. |
| [Oracle committee](./README.md#10-exiom-oracle) | Operators can attest to a shared policy, such as the list of jurisdictions permitted under a particular version. | Agreement on a list leaves the investor's own evidence to be checked separately. |
| [XEQM wallet](https://github.com/XEQMLabs/xeqm-core/blob/core-v1.1.5/src/simplewallet/simplewallet.cpp#L8040-L8220) | Generates and checks a proof of receipt for a specified destination and transaction. | Separate evidence must establish the payer, purpose and completeness of the books. |

### Can two parties rely on the same result?

Two applications could check the same signed policy. If every operator relies on one provider, all can agree on an incorrect fact. Before relying on a committee, obtain dated evidence of who controls the signing keys, what sources operators consult, what infrastructure they share and who can change membership or policy. The historical operator figures in Section 10 of the tokenomics paper need a current assessment.

**Proposed capabilities.** An investor-specific committee conclusion, an offline decision archive and scoped monthly reporting all require further work. The linked examples document interfaces. Before relying on a service, record the version tested and demonstrate the entire process from source evidence through verification, correction and retrieval.

---

## 3. One fund, one offering, one rule

Consider a fictional US issuer, Fund A, evaluating a natural person's application for Offering 7. The fund administrator handles the file. The issuer owns the admission decision. The applicant continues to subscribe through the fund's bank.

### The legal question

Assume the offering relies on Rule 506(c) of Regulation D. All purchasers must be accredited investors and the issuer must take reasonable steps to verify that status. Other conditions apply. [SEC overview of Rule 506(c)](https://www.sec.gov/resources-small-businesses/exempt-offerings/general-solicitation-rule-506c)

For this exercise the issuer chooses one optional verification method. Provider P is a registered broker-dealer. Its written confirmation states that it took reasonable steps within the prior three months to verify the purchaser's status and determined that the purchaser was accredited. The issuer checks P's authority and investigates contrary evidence. The method assumes the issuer has no knowledge that the purchaser is unaccredited. [17 CFR 230.506(c)(2)(ii)(C)](https://www.govinfo.gov/content/pkg/CFR-2025-title17-vol3/pdf/CFR-2025-title17-vol3-sec230-506.pdf#page=2)

The issuer retains the actual confirmation. A software result saying “threshold met” leaves three questions open. Who performed the check, under what authority and when? Securities counsel must assess the offering and the sufficiency of the evidence before live use.

### How the proposed check works

1. **Open the case.** The administrator links a fresh request reference to the applicant, fund, offering, intended recipient and purpose in its private records. It records the rule version and expiry.
2. **Obtain the evidence.** P examines the financial documents and sends the confirmation to the issuer. For the proposed EXIOM check, P supplies only a signed conclusion, the case reference and necessary verification fields.
3. **Evaluate the result.** Match applicant and recipient, authenticate the source and check rule version, dates, revocation and prior use. Record which checks the service made and which the fund performed. A successful API response can contain a negative outcome.
4. **Decide and retain.** Consume the request once. Record the eligibility result separately from the final admission decision. The issuer completes any other required checks, records the responsible reviewer and preserves the evidence under its own control.

> **Proposed minimum record for EXIOM.** Bind the provider's signed result to a single case reference, intended recipient, purpose, rule version, observation time and expiry. Include a way to check status and locate corrections. Keep the name, bank balances and written confirmation in the authorized parties' private files.

---

## 4. Reconstructing a decision after a correction

The administrator links two records. The fund's private file holds the applicant's identity, written confirmation and decision history. A narrower verification record holds the case reference, source, policy version, times and result. Access to one record should never automatically grant access to the other.

### Case R-2048, Fund A, Offering 7

| Time in UTC | Event | Evidence to preserve |
|---|---|---|
| March 12, 14:05 | P's confirmation passes rule version 3. The administrator completes the eligibility step. The subscription remains on hold pending other checks. | Original signed evidence, provider authority, verification method and date, applicant match, rule text, status at decision time, reviewer and March 15 operational expiry. |
| March 13, 09:00 | P reports a source error effective March 11. The administrator blocks reuse and opens a review of affected cases. | Signed correction, original reference, effective and receipt times, scope of the error, affected decisions, notices, acknowledgments and resolution owner. |
| December 31 | A reviewer reconstructs both events while the provider and EXIOM are offline. | Archived evidence and verification instructions, the original decision, the correction, actions taken, closure approval and unresolved questions. |

The March 15 expiry is a fictional operating rule. The provider's verification date and the applicable legal time limit are separate facts.

### The date of the change matters

If the source error existed on March 11, the reviewer asks whether the March 12 conclusion was supportable. Repeat the case with an investor who qualified on March 12 and whose circumstances genuinely changed on March 13. Both cases can show the same current status. The historical conclusions and required remedies may differ.

Preserve the original result alongside the correction. Search every case tied to the affected source, evidence batch and policy period. Include completed subscriptions. The issuer's compliance owner determines which decisions need reconsideration, what to communicate and when to involve counsel. A named reviewer records any appeal and the final resolution.

> **Offline acceptance test.** A reviewer must be able to explain what the issuer knew, when it learned more and how it responded. If the archive lacks reliable evidence of status at decision time, record that limitation. Today's status cannot fill the gap.

---

## 5. Who can see what?

The most consequential privacy decision happens before the first upload. If a credential issuer submits five claim values to the current credential service, the service stores all five. The issuer can later disclose one to the fund. The other four remain in storage.

**For the fund pilot, minimize data at the source.** Have P examine the statements and send the narrow conclusion to EXIOM. Test the actual requests, responses, logs, support tools and backups against the following proposed boundaries.

| Participant | Needed for the task | What to check |
|---|---|---|
| Evidence provider | Source documents, applicant match and qualification rule | Whether copies persist, who has access and how corrections reach the fund. |
| Fund and administrator | Private case mapping, confirmation, result, validity and required customer records | Whether a result can be reused for a different investor, offering or fund. |
| EXIOM platform | Minimum signed conclusion and verification fields for the selected operation | Which identifiers, values, outcomes and timestamps enter storage or logs. |
| Oracle operators | Only the inputs required for a supported statement | Whether an operator can identify the applicant or link unrelated cases. |
| Manufacturer | Its invoices, approvals, wallet records and accounts | Whether a report includes unrelated business units or wallets. |
| Auditor or regulator | Evidence within the authorized or legally required scope | Whether access exposes unrelated activity or grants any ability to spend. |
| Public observers | Information visible in public network records | Whether timing, identifiers or reused addresses reveal commercial relationships. |

### Follow each field through its lifetime

For every field, document purpose, legal authority, responsible party, recipients, location, transfers, retention, legal holds and deletion. Include negative decisions and backups. Protect records in storage and in transit. Log access and define how people request their records or correct errors. A random reference can still identify someone when combined with an address or time.

Keep case references, invoices, financial documents and individual case outcomes off public chains in the pilots. If a proposed service requires publication, stop and reassess the design. For a lawful request, verify authority, release the required records securely and retain a disclosure log. Ending portal access cannot recall a downloaded copy.

---

## 6. A manufacturer proves one payment

Invoice S-118 covers components priced at 75 XEQM. The manufacturer says it paid on March 18. The auditor must establish that the supplier received the funds, that the manufacturer funded the transfer and that the payment belongs to this invoice. Each proposition needs evidence of its own.

| Question | Evidence supplied | Independent check |
|---|---|---|
| Was the purchase genuine? | Purchase order, invoice and approval history | Compare delivery records and confirm with the supplier where appropriate. |
| Was the destination correct? | Supplier record and payment address | Verify the address through an established contact independent of the invoice. |
| Did the address receive 75 XEQM? | Transaction identifier, destination, payment proof and any accompanying proof message | Verify the proof, actual amount received, chain inclusion and confirmations. |
| Who funded the payment? | Treasury authorization, wallet mandate and execution record | Match the funding source to the legal entity. Investigate agents or third-party payers. |
| Was it recorded once? | Journal entry, fee, date and invoice reference | Check cutoff, trace settlement and look for a proof reused for another invoice. |

### The third-party payment test

Suppose another company pays the supplier exactly 75 XEQM. The supplier can confirm receipt and the proof can validate. The auditor still needs to establish whether the other company acted for the manufacturer and how the business accounted for that arrangement. A valid receipt can coexist with an unsupported claim about the payer.

The [wallet verification routine](https://github.com/XEQMLabs/xeqm-core/blob/core-v1.1.5/src/simplewallet/simplewallet.cpp#L8153-L8220) reports the amount and confirmation information. A zero receipt, a different amount or inadequate confirmation under the agreed policy leaves the payment unresolved.

### How much access does one invoice justify?

The wallet supports an [incoming-only view](https://github.com/XEQMLabs/xeqm-core/blob/core-v1.1.5/src/simplewallet/simplewallet.cpp#L135-L136). A view key can reveal receipts beyond this invoice. It gives no spending power and cannot establish the full outgoing history alone. For one invoice, share the specific proof privately and keep spending keys, recovery material and reusable wallet access out of the report.

The reviewer may learn the supplier's identity, address and price. That proof grants no general access to the supplier's wallet. Repeated addresses and dates can still reveal relationships. Record who approved the disclosure and why those fields were required.

---

## 7. The eleventh payment

The manufacturer supplies ten valid payment proofs totaling 400 XEQM for March. All ten checks succeed. Would an auditor discover that S-118 was missing?

Assume a single business wallet, independently supported opening and closing balances, a separately checked fee total and no pending items or internal transfers. These are conditions of the example. Section 8 examines whether a reviewer could establish them in practice.

### Test one. Omit a supplier payment

| March activity in XEQM | Submitted books | After investigation |
|---|---:|---:|
| Opening balance | 1,000 | 1,000 |
| Receipts | +500 | +500 |
| Supplier payments | -400 | -475 |
| Network fees | -1 | -1 |
| Calculated closing balance | **1,099** | **1,024** |
| Independently supported closing balance | 1,024 | 1,024 |
| Unexplained difference | **75** | **0** |

The 75 XEQM difference gives the auditor a lead. Separately retained payment approvals and wallet activity identify S-118. The auditor checks the supplier, funding and receipt. The manufacturer records the correction while preserving the original books.

### Test two. Omit a matching receipt as well

Remove both the 75 XEQM payment and a 75 XEQM receipt from the complete records. The report now shows 425 in receipts and 400 in payments. The opening 1,000 plus 425, less 400 and the fee of 1, still yields **1,024 XEQM**. The difference is zero. Both omissions survive the balance check.

Trace independently obtained activity into the books to find missing items. Then trace entries in the books back to supporting records to find unsupported items. Distinguish supplier payments, network fees, change returned to the wallet, internal transfers and reversals before comparing totals.

### What a signed period statement adds

Keep a signed, dated statement under separate control at close. Link each subsequent correction to the original, with the reason, time and approver. Checking the original can expose later edits. An omission made before the statement was signed can survive every later signature check.

---

## 8. Where the auditor must stop

Before reconciling amounts, the reviewer must establish which accounts belong in the review. Agree on the entity, period, time zone, custodians, business wallets and treatment of pending transfers. Compare the declared inventory with treasury mandates, bank funding records, service agreements and third-party confirmations.

### Two custody arrangements

**Custodian-held assets.** Where confirmations are appropriate, the auditor chooses the confirming party, sends the request and receives the response through a channel the auditor controls. Ask about balances, restrictions, pledged assets and activity. Resolve differences with the institution's records.

**Self-custody.** Observe a [wallet export](https://github.com/XEQMLabs/xeqm-core/blob/core-v1.1.5/src/simplewallet/simplewallet.cpp#L8578), document how it was produced and compare it with independent sources such as supplier confirmations and external funding records. Examine signing mandates, legal ownership and who could change the records. A second export from the same system cannot reveal an entirely undeclared wallet.

| Audit question | Evidence still needed |
|---|---|
| Does the business control the assets? | Legal rights, custody terms, control arrangements, claims by others and relevant liabilities. Key access alone settles none of these. |
| Does the activity belong in March? | Time zone, settlement cutoff, confirmation policy and treatment of transfers still pending at close. |
| Are the amounts stated correctly? | Accounting basis, functional currency, exchange-rate source and valuation time, fees and reversals. A total in XEQM is only one input. |
| Can the reviewer trust the export? | Source, version, extraction steps, access and change history, evidence of the controls used and an independent repeat check. |

> **Illustrative finding.** The reviewer verified that the designated address received 75 XEQM. Evidence supporting the completeness of outgoing activity across the business was insufficient. The reviewer leaves that conclusion open and identifies the missing sources.

The auditor determines the procedures and scope of any assurance. For engagements under US Public Company Accounting Oversight Board standards, relevant guidance includes [AS 1105 on evidence](https://pcaobus.org/oversight/standards/auditing-standards/details/AS1105), [AS 2310 on confirmations](https://pcaobus.org/oversight/standards/auditing-standards/details/AS2310) and [AS 2601 on service organizations](https://pcaobus.org/oversight/standards/auditing-standards/details/AS2601).

---

## 9. Responsibility for decisions and exceptions

Before introducing a live workflow, identify the legal entity, location, activity, customer population, asset and service providers. The institution should assign a named owner to each decision. An application can check a result. Someone with authority must decide what to do with it.

| Owner | Responsibility | Record to retain |
|---|---|---|
| Legal and compliance | Determine whether the activity is permitted. Identify licensing, identity, sanctions, monitoring, reporting and transfer information duties. | Dated assessment of the specific activity, reviewers, limits and reasons to suspend it. |
| Business owner | Approve evidence providers, define acceptable rules and supervise the handling of disputed results. | Provider assessments, rule versions, decisions, exceptions, overrides and corrections. |
| Finance and treasury | Maintain the account inventory, separate payment approval from execution and reconcile activity. | Account mandates, source records, reconciliations and evidence of review. |
| Security and privacy | Control access, protect records, respond to incidents and administer retention. | Access history, authorized disclosures, restoration tests, holds and deletion records. |
| Independent reviewer | Evaluate the evidence for each assertion and identify limitations. | Sources, procedures, unresolved differences and the scope of each conclusion. |

### Three outcomes for an applicant

**Requirement satisfied.** Complete only the specific check. A verified eligibility result leaves the institution's remaining due diligence, approvals and transaction monitoring in force.

**Evidence insufficient.** Missing records, an unavailable provider or an uncertain status put the case on hold. Ask for the missing evidence or use an approved alternative. A service outage says nothing about the applicant's qualifications.

**Adverse finding.** Route the case to an authorized reviewer. Preserve the reason and evidence, provide a correction or challenge process where applicable and document the outcome. Restrict overrides and record their rationale. Protect legally restricted reports and follow the institution's escalation procedures.

If a provider loses authority or a rule changes, suspend affected reliance, preserve earlier versions and assign a review of prior decisions. Where transfer information must be available before execution, a missing field stops the transfer. A later audit cannot cure the missed checkpoint.

---

## 10. What a buyer should require in writing

A fund needs to know whom it can call, what the service promises and what it can recover if the relationship ends. The following are proposed procurement requirements. Contract terms, operating targets and commercial availability remain open until the parties document them.

| Decision | Evidence required before live use | Status in this proposal |
|---|---|---|
| Who stands behind the service? | Contracting entity, accountable service owner, escalation contacts, support hours, liability, insurance and remedies. | Terms outstanding. |
| Where does information go? | Providers and subprocessors, processing and storage locations, onward transfers, security controls and change notices. | Map and test every data flow. |
| How resilient is the service? | Measurable uptime, maximum recovery time, acceptable data loss, incident notice deadlines, restoration results and fallback procedure. | Targets to agree and exercise. |
| Who may inspect it? | Evidence of relevant controls, independent review rights, regulatory access and treatment of findings. | Scope and rights to establish. |
| What happens at exit? | Export formats, retention, archive access after plan lapse, transition support, fees and deletion obligations. | Rehearsal required. |

### Separate settlement from access costs

Fund A would continue accepting subscriptions and paying redemptions through its bank. If EXIOM access requires XEQM, identify who procures the coin, the permitted funding route, custody and key controls, price exposure, accounting treatment and who absorbs conversion costs. Confirm what a lapsed service plan does to new checks, status queries and older evidence. No fiat billing option is assumed.

### Rehearse a service exit

The institution should retain an authorized archive of the evidence, historic policy text, provider authority, verification instructions, relevant public verification keys, status records and correction history. Keep the archive under controls independent of the live dashboard. During a rehearsal, disable access to the service, restore the archive and have a separate reviewer reconstruct R-2048.

Record any step that still needs a provider, the time to complete the review and any evidence that cannot be recovered. Agree an alternative source or a hold procedure before proceeding. An archive of historical status cannot establish current eligibility for a new transaction.

---

## 11. How the pilots would be judged

Use fictional identities, synthetic transfers and isolated systems. The sponsoring institution and independent reviewer agree the test cases, acceptable costs and decision thresholds in advance. Keep the payment pilot separate so a restriction on one activity does not decide the other.

### Pilot A. Eligibility and correction

Run the same cases through the direct and EXIOM paths. Add a committee comparison only for a statement demonstrated end to end. Record exclusions and failures as well as successful decisions.

| Measure | Proposed acceptance test |
|---|---|
| Decision accuracy | Zero automatic approvals for expired, revoked, reused, mismatched or unavailable evidence. Every valid result completes only its intended check. |
| Privacy | No raw statements reach EXIOM or operators. No unauthorized recipient gets a record. Count document recipients in each path. |
| Corrections and exit | Find every seeded affected case. Reconstruct the original decision and correction offline within an agreed time. Record any missing evidence. |
| Business value | Compare cost per completed case, staff time, exception rates, document exposure and correction time. Require a pre-agreed benefit over direct confirmation. |

### Pilot B. Two independent tests of the books

1. **Test known records.** Give the reviewer a known account inventory. Seed a missing payment, offsetting omissions, duplicate proof, incorrect address, third-party payer, late transfer, altered statement and access request for an unrelated wallet. Each detectable discrepancy must surface. No report may confer spending power.
2. **Test the evidence.** Withhold the answer key and the account inventory. The reviewer must obtain evidence through channels available in an actual engagement. Include an undeclared account discoverable through an external funding record and a separate case with no independent records. Record the conclusions before opening the answer key.

When the records cannot support a conclusion, the correct result is “insufficient evidence.” That case passes the test only if the reviewer identifies the limitation and withholds reliance. A false approval, an unsupported completeness claim, a missed detectable exception or an unauthorized disclosure stops the affected pilot.

Publish the synthetic method, case counts, failures, costs and remaining gaps. Before any live pilot, require a legal assessment, accountable service terms, privacy and recovery tests, an independent evidence review and sign-off by the institution's designated owners. Proceed only with the workflow that meets its own criteria.

---

## Appendix A. Regulatory boundaries by activity

**Reference date December 31, 2026.** These examples identify questions for qualified counsel. They do not classify XEQM, establish a right to operate or determine the outcome of either pilot. Recheck the rules for the exact entity, activity, customer and location before live use.

### European Union

**Verification and record handling.** Where applicable, identify the controller and processor roles, lawful basis, minimum data, security, retention and transfer safeguards. Assess whether the processing calls for an impact assessment and which safeguards apply to solely automated decisions. [GDPR, Articles 5, 6, 22, 25, 28, 32 and 35 and Chapter V](https://eur-lex.europa.eu/eli/reg/2016/679/oj)

**Service procurement.** Financial entities within scope should classify their technology services and assess the contract. Additional oversight, audit and exit requirements apply when services support critical or important functions. [DORA, Articles 28 to 30](https://eur-lex.europa.eu/eli/reg/2022/2554/oj)

**Trading and accounts.** Trading platforms face conditions on admitting assets with built-in anonymisation, including whether the operator can identify holders and transaction histories. A report from one business cannot resolve that question across the platform. [MiCA, Article 76(3)](https://eur-lex.europa.eu/eli/reg/2023/1114/oj)

The EU definition of an anonymity-enhancing coin covers both optional and systematic features. From July 10, 2027, the relevant restrictions prohibit covered institutions from keeping specified anonymous accounts and accounts that enable anonymisation or greater concealment of transactions. [Regulation 2024/1624, Articles 2(1)(25), 79 and 90](https://eur-lex.europa.eu/eli/reg/2024/1624/oj)

**Transfers.** For covered crypto-asset transfers, the originating provider must transmit prescribed party information securely before or with the transfer. The information can travel separately. [Regulation 2023/1113, Article 14](https://eur-lex.europa.eu/eli/reg/2023/1113/oj/eng)

### Japan, South Korea and Dubai

[Japan's Financial Services Agency](https://www.fsa.go.jp/common/law/guide/kaisya/16.pdf#page=11) describes exchange restrictions where tracing is especially difficult and financial crime and audit concerns remain unresolved. [South Korea's Financial Services Commission](https://www.fsc.go.kr/no010101/75591) announced restrictions on providers handling high-risk assets whose transaction histories are difficult to establish.

[Dubai's Virtual Assets Regulatory Authority](https://rulebooks.vara.ae/rulebook/c-prohibited-virtual-assets) prohibits issuance of anonymity-enhanced cryptocurrencies and related virtual asset activities within its jurisdiction, which excludes the Dubai International Financial Centre. Where a prohibition applies, exclude that activity. Selective disclosure cannot override it.
