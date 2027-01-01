# EXIOM for Financial Institutions and Regulated Businesses
## Financial Privacy, Selective Disclosure and Auditability
### XEQM Labs | Draft v0.1 | December 31, 2026

> **First draft for review.** This paper proposes two institutional pilots. All examples use fictional records. Neither pilot has run. This paper makes no claim of regulatory approval, audit assurance or production readiness.

A fund administrator needs to know whether an investor qualifies for a particular offering. The investor's bank statements may contain years of unrelated family finances. How much of that information needs to reach the fund's software?

A manufacturer needs to show its auditor that it paid a supplier. Publishing the payment details could tell competitors who makes a critical component, how often the company buys it and what it pays. Giving the auditor ten genuine payment receipts raises a different question. **How would the auditor know whether there was an eleventh payment?**

These problems call for different kinds of evidence. The fund wants the narrowest reliable answer to a specific question. The auditor needs a complete record within a defined scope. Both need to know where the evidence came from, who could change it and what it leaves out.

**We recommend starting with investor eligibility.** A fund could evaluate EXIOM while keeping subscriptions and redemptions with its existing bank. That lets the fund measure whether a signed result reduces repeated handling of sensitive documents. It can assess the cost, dependencies and legal implications of using the service before considering XEQM for settlement.

A second pilot would test confidential business payments and reporting where permitted. We propose keeping the records with the business, using existing wallet proofs for individual payments and testing a separate process for a full month of activity. Neither pilot requires a network-wide viewing key, a central archive of customer transactions or a change to EXIOM consensus.

This companion expands on our [community Q&A](https://github.com/XEQMLabs/announcements/blob/main/XEQM_Financial_Privacy_QA.md). It is written for the people who would approve, operate and examine these workflows.

---

## 1. What EXIOM can establish today

EXIOM is a network and developer platform. XEQM is its native coin. The EXIOM Oracle is a committee of operators that can sign a defined statement, called an attestation. An institution evaluating a statement should first ask **who checked the underlying evidence and who signed the result?**

| Available building block | What a reviewer can check | What still needs evidence |
|---|---|---|
| [Policy verification](https://github.com/XEQMLabs/exiom-samples/tree/main/typescript/policy-verification) | The verification service checks signed evidence from a registered source against a policy and returns an outcome. | The source's authority, the quality of its work and whether the policy fits the decision. |
| [Selective disclosure](https://github.com/XEQMLabs/exiom-samples/tree/main/typescript/credentials) | A credential holder can present selected fields to a verifier. | What the issuer, platform, service logs and backups retain or can infer. |
| [Platform-signed claim](https://github.com/XEQMLabs/exiom-samples/tree/main/typescript/kyc-gate) | An application can request a signed jurisdiction claim for an address. | Who controls that address and whether the institution has completed its customer checks. |
| [Oracle committee](./README.md#10-exiom-oracle) | An application can check that enough registered operators signed a supported statement, such as jurisdiction eligibility for an address. | The independence of operators, their data sources and the accuracy of the original records. |
| [XEQM wallet](https://github.com/XEQMLabs/xeqm-core/blob/core-v1.1.5/src/simplewallet/simplewallet.cpp#L8040-L8220) | A recipient-specific transaction proof can be generated and checked. | The identity of the supplier, the business purpose and the completeness of the accounts. |

A platform signature and a committee signature answer different questions. A committee that relies on one provider can agree on a result even if that provider made a mistake. Counting signing keys also tells a reviewer little about who controls them. Obtain current evidence of operator control, shared infrastructure and how the service handles an outage before relying on a committee.

**When does the Oracle add value?** A fund and its administrator might need to verify the same narrowly defined fact independently. A common attestation could give them consistent evidence. If both can already verify the provider's signature directly, the pilot should measure whether a committee adds enough value to justify another dependency.

The proposed institutional reports, the fund-specific rule and the integration between providers and the committee remain design work. The pilots can begin with existing interfaces and institution-controlled software.

---

## 2. A fund checks investor eligibility

Consider a fund that accepts subscriptions only from investors who satisfy an offering-specific rule. For example, an approved provider might confirm that the applicant meets a financial threshold without forwarding each account balance. The fund's compliance officer defines the rule, acceptable evidence and validity period. The fund keeps its own customer file and continues to settle through its bank.

### From application to decision

1. **Open one request.** The fund links a fresh random reference to the investor and offering inside its own system. It records the intended recipient, rule version, purpose and expiry. The fund and provider agree how to match the reference to the correct applicant.
2. **Check the documents.** The provider examines the evidence. Where the rules permit, it returns a signed conclusion with the minimum fields required. The fund retains or obtains underlying records whenever its obligations require them.
3. **Verify the result.** The fund checks the issuer, signature, investor, intended recipient, rule version, validity and revocation status. It records what EXIOM verified and what its own application checked. A successful API call can still carry a negative result.
4. **Make and preserve the decision.** The fund applies its remaining controls, records the decision and consumes the request reference once. A reviewer must be able to reconstruct the decision under the policy in force at that time.

### A worked decision record

The fund could retain the following entry in its private case file alongside the signed evidence.

| Field | Example |
|---|---|
| Request and recipient | R-2048, Fund A, Offering 7 |
| Evidence | Provider P, qualification rule version 3, signed result on file |
| Decision time | 14:05 UTC on March 12, with validity through March 15 |
| Status checked at decision | Verified, current and unrevoked for this request |
| Permitted next step | Eligibility check complete. Hold subscription until remaining checks pass. |

If Provider P corrects the result on March 13, the fund preserves the March 12 record, blocks reuse, identifies affected decisions and assigns a reviewer. A correction may require action on a subscription already accepted. The fund needs a way to receive corrections as well as a way to check expiry.

Customers could continue investing in the fund's usual currency. The institution must assess who obtains and pays for EXIOM access, including any XEQM purchase, custody or accounting exposure that the service itself creates.

---

## 3. A manufacturer proves one payment

Invoice S-118 covers a delivery of components priced at 75 XEQM. The manufacturer says it settled the invoice on March 18. Its auditor wants evidence of the amount received, the identity of the recipient and the reason for the transfer. Each part of that statement needs a different check.

### What the business provides

| Question | Evidence from the business | Independent check |
|---|---|---|
| Was the purchase genuine? | Purchase order, invoice and approval history | Compare with delivery records and, where appropriate, confirm with the supplier. |
| Was the destination correct? | Supplier record and approved payment address | Confirm the address through an established supplier contact independent of the invoice. |
| Did the address receive 75 XEQM? | Transaction identifier, destination, payment proof and any message used in the proof | Verify the proof against the destination, check the actual amount received and confirm inclusion in the chain. |
| Did the company account for it once? | Journal entry, fee, settlement date and invoice reference | Trace the payment to the books, check the period and look for duplicate use of the same evidence. |

A valid signature alone is insufficient. The [wallet's verification routine](https://github.com/XEQMLabs/xeqm-core/blob/core-v1.1.5/src/simplewallet/simplewallet.cpp#L8153-L8220) reports the amount received and whether the transaction is still awaiting inclusion. If the address received zero, the amount differs, or confirmation evidence is inadequate under the institution's policy, the reviewer leaves the invoice unresolved.

### Why a view key is a different disclosure

The XEQM command-line wallet supports an [incoming-only wallet](https://github.com/XEQMLabs/xeqm-core/blob/core-v1.1.5/src/simplewallet/simplewallet.cpp#L135-L136). A view key can expose incoming activity beyond this invoice. It confers no spending authority and cannot establish the complete outgoing history on its own.

For this request, the manufacturer should share the specific proof through an authorized private channel. It should keep spending keys, recovery material and reusable wallet access out of the evidence package. The proposed reporting tool would operate locally on business records and record who approved each disclosure.

**The supplier has a privacy interest too.** The reviewer may learn its identity, address and the price of the components. The payment proof grants no general access to the supplier's wallet. Repeated addresses, dates and amounts can still help a recipient link transactions. The business should evaluate those risks before releasing the evidence.

---

## 4. How an auditor finds the eleventh payment

Now the auditor is reviewing March. The manufacturer supplies ten valid payment proofs totaling 400 XEQM. All ten checks succeed. The books still fail to reconcile.

### Establish the scope first

Agree on the legal entity, business wallets, custodians, reporting period, time zone and treatment of pending transfers. Check the account list against treasury approvals, funding records and available third-party confirmations. A report from one wallet cannot establish that a business disclosed every wallet it controls.

For a custodial account, the auditor could request a statement directly from the custodian. For a business that holds its own keys, the auditor could observe a [wallet export](https://github.com/XEQMLabs/xeqm-core/blob/core-v1.1.5/src/simplewallet/simplewallet.cpp#L8578) and compare it with separate approvals and supplier confirmations. The export alone cannot establish completeness.

Assume one dedicated wallet, independently supported balances and a separately checked fee total. All amounts are in XEQM. There are no pending items or internal transfers.

| March activity | Submitted books | After investigation |
|---|---:|---:|
| Opening balance | 1,000 | 1,000 |
| Receipts | +500 | +500 |
| Supplier payments | -400 | -475 |
| Network fees | -1 | -1 |
| Calculated closing balance | **1,099** | **1,024** |
| Independently supported closing balance | 1,024 | 1,024 |
| Unexplained difference | **75** | **0** |

The 75 XEQM difference gives the auditor a lead. A comparison with separately retained payment approvals and wallet activity identifies S-118. The auditor checks the destination and receipt as described above. The manufacturer records the correction and preserves the original entry history.

### What if the balances agree?

Start the test again. This time omit the 75 XEQM payment **and** a receipt for 75 XEQM. The report now shows 425 in receipts and 400 in payments. Opening funds of 1,000 plus 425, less 400 and the fee of 1, still produce a closing balance of 1,024. Both omissions survive the balance check.

The auditor must trace activity in both directions. Compare independently obtained evidence to the books to find omissions. Trace the books back to evidence to identify unsupported entries. Distinguish payments, fees, change returned to the wallet, internal transfers and reversals before comparing totals.

If the only available evidence is a second export of the same editable records, **completeness remains unproven**. The reviewer must identify what could be verified, which sources were missing and how that limits the conclusion.

---

## 5. Who can see what?

Every disclosure has a recipient. This table defines the intended boundaries for the pilots. The team must verify them in the actual requests, responses, storage and logs before making privacy claims.

| Participant | Information needed for the proposed task | Exposure to test |
|---|---|---|
| Evidence provider | Source documents and the rule it is qualified to assess | Which copies persist, who can retrieve them and how corrections reach the fund. |
| Fund and administrator | Result, source, scope, validity and any records they must hold | Whether one fund can reuse another fund's result or link a customer across offerings. |
| EXIOM platform | The data required by the chosen verification or credential operation | What enters the service at issuance, even if the final presentation reveals only one field. |
| Oracle operators | The exact statement and inputs needed for a supported duty | Whether payloads or logs expose identities, private documents or reusable references. |
| Manufacturer | Its own invoices, approvals, wallet records and accounts | Whether a report can include another business unit or an unrelated wallet. |
| Auditor or regulator | Evidence within the authorized or legally required scope | Whether the recipient gains unnecessary access to other transactions or any ability to spend. |
| Public observers | Information visible in chain records and any published attestation | Whether timing, identifiers or repeated addresses reveal commercial relationships. |

### A record can be private at one step and exposed at another

A provider might issue a credential with five fields. The fund's application might receive only one. The issuer and any service processing the original five fields may still see all five. For the fund pilot, send a narrow signed conclusion at the earliest possible step. Inspect what reaches each participant, including support systems and backups.

Keep the customer-to-request mapping with the institution. A random reference can still become identifying information when combined with timing or an address. Avoid publishing customer references, invoice data, source documents or individual case results on a public chain.

A lawful request may require more detail than a routine audit sample. The institution must be able to retrieve the required records for the specific matter. Document how it confirms the requester's authority, transfers the records securely and records exactly what left its control. Closing portal access cannot recall copies a recipient has already downloaded.

---

## 6. Controls the institution must own

Before using real customer information or funds, define one legal entity, activity, location, asset and customer population. Identify which parties provide services, hold assets, make decisions and receive data. A firm that buys XEQM for platform access has a different question to resolve from a firm that holds XEQM for customers. Assess each activity on its own merits.

### Who makes each decision?

| Owner | Decision or control | Evidence retained |
|---|---|---|
| Legal and compliance | Assess permitted activities, licensing, customer identification, sanctions, anti-money laundering controls, transfer information and reporting duties. | Dated assessment for the specific activity, named reviewers and reasons to suspend it. |
| Business owner | Approve providers, define the rule and decide which exceptions need human review. | Provider assessment, policy versions, approvals, overrides and correction history. |
| Finance and treasury | Maintain the account inventory, separate payment approval from execution and reconcile activity. | Account register, supporting records, exception log and evidence of review. |
| Security and privacy | Limit access, protect records and monitor disclosures. | Access history, retention schedules, restoration tests and evidence of deletion where allowed. |
| Independent reviewer | Determine whether the evidence supports the conclusion being requested. | Sources examined, tests performed, unresolved differences and limitations. |

### What happens when evidence fails?

**Required information is missing.** An eligibility result cannot replace required identity records or transaction monitoring. If a transfer requires sender and recipient details before execution, hold the transfer until those conditions are met. Escalate suspicious activity through the institution's existing reporting process.

**A provider is unavailable.** Pause automatic approval. Record the last successful status check and use a documented alternative only if the institution accepts it. Keep an inconclusive result distinct from an adverse finding about the applicant.

**The rules change or a provider loses authority.** Stop relying on affected results, identify decisions that depended on them and preserve the earlier policy. Assign a reviewer to determine whether new evidence or customer remediation is required.

**A record changes after close.** Keep a signed, dated copy of the original period statement under separate control. Link corrections to the original and record the reason and approver. A matching signature helps identify later edits. It cannot reveal an omission present when the original was signed.

**A service ends.** The institution should be able to retrieve its evidence, policy history and verification instructions during an outage or after leaving the service. Test whether a reviewer can reconstruct a past decision from an authorized archive with the service offline.

---

## 7. How we would test the proposal

Start with fictional identities, synthetic transactions and a reference record held separately by the test reviewer. Establish the results the institution expects before running the tests. No participant should need to submit real financial documents, move customer funds or change network rules.

### Pilot A. Investor eligibility

Run the institution's existing process and the proposed verification process on the same cases. Where a committee statement is supported, compare it with direct verification of the approved source. Record the number of parties receiving raw documents, time to decision, manual reviews, service costs and the effect of an outage.

| Test | Required result |
|---|---|
| Correct source, investor, offering and current rule | Only the intended eligibility step succeeds. The fund retains the final admission decision. |
| Expired, revoked, reused or mismatched evidence | No automatic approval. The case file records the reason. |
| Provider outage, invalid response or unavailable status | No automatic approval. Preserve an exception for review. |
| Correction after a decision | Identify affected cases, preserve the original evidence and start a documented review. |

### Pilot B. Supplier payments and monthly review

Give the reviewer an independently prepared inventory and reference history. Test the report without disclosing which entries the test team changed. Then assess whether equivalent independent evidence could be obtained in an actual engagement.

| Test | Required result |
|---|---|
| Wrong address, amount or invoice, duplicate proof or unconfirmed transfer | Each exception remains unresolved until independently supported. |
| Missing payment, offsetting omissions and a transfer outside the period | Find each discrepancy, including both offsetting entries, and explain the corrected balances. |
| Unrelated wallet or unauthorized recipient | Exclude unrelated activity and deny unauthorized access. No export grants spending authority. |
| Edited report after close | Detect the change and reproduce the original version from separate custody. |

### Decision after the pilots

Publish the test method, counts, failures, privacy findings and unresolved dependencies using synthetic examples. Require every seeded exception to be identified. A missed exception, an unauthorized disclosure or a false approval stops progression for that workflow. Passing the tests supports a decision about a limited next phase. It cannot establish general compliance.

The first question for a pilot partner is simple. **What evidence would your own reviewer need to accept one decision or one payment, and how would they know if something were missing?**

---

## Appendix A. Regulatory and audit references

**Reviewed December 31, 2026.** These examples explain why the proposed pilots require separate legal and operational reviews. They do not classify XEQM or determine whether a particular institution may use it. Qualified counsel should check the current rules, territorial scope and facts before any live use.

### European Union

**Admission to trading.** [MiCA, Article 76(3)](https://eur-lex.europa.eu/eli/reg/2023/1114/oj/eng) restricts trading platforms from admitting crypto-assets with built-in anonymisation unless the operator can identify holders and their transaction history. A voluntary report from one business would leave the operator's broader identification question unresolved.

**Accounts.** [Regulation (EU) 2024/1624, Articles 79 and 90](https://eur-lex.europa.eu/eli/reg/2024/1624/oj/eng) prohibits covered institutions and crypto-asset service providers from keeping specified anonymous accounts or accounts that enable anonymisation or greater concealment of transactions, including through anonymity-enhancing coins. The relevant restriction applies from July 10, 2027.

**Transfer information.** For covered transfers, [Regulation (EU) 2023/1113, Article 14](https://eur-lex.europa.eu/eli/reg/2023/1113/oj/eng) requires the originating provider to transmit prescribed information about the parties securely within the required time. The information can travel separately from the transfer. A later audit report cannot substitute for an obligation that applies at transfer time.

### Japan, South Korea and Dubai

[Japan's Financial Services Agency](https://www.fsa.go.jp/common/law/guide/kaisya/16.pdf#page=11) describes restrictions on exchanges handling assets whose transfers are especially difficult to trace. Those restrictions apply while the risks of financial crime and inadequate audits remain unresolved. [South Korea's Financial Services Commission](https://www.fsc.go.kr/no010101/75591) announced restrictions on providers handling high-risk assets whose transaction histories are difficult to establish. Review the applicable provider rules in each jurisdiction.

[Dubai's Virtual Assets Regulatory Authority](https://rulebooks.vara.ae/rulebook/c-prohibited-virtual-assets) prohibits issuance of anonymity-enhanced cryptocurrencies and related virtual asset activities within its jurisdiction, which excludes the Dubai International Financial Centre. Where a prohibition applies, the institution must exclude that activity. Selective disclosure cannot override it.

### Audit evidence

For audits under US Public Company Accounting Oversight Board standards, [AS 1105, paragraphs .10 and .10A](https://pcaobus.org/oversight/standards/auditing-standards/details/AS1105) addresses accuracy, completeness and reliability when using company-provided information. The independent reviewer determines the applicable standard and evidence needed for the engagement.

---

*XEQM Labs | Companion to the [EXIOM Tokenomics Whitepaper](./README.md)*
