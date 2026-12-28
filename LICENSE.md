# Helix End User Licence Agreement

<!-- Draft prepared for 合同会社ニュー・ワールド・イングリッシュ (New World English GK). Have a qualified lawyer in Japan review before publishing. Not legal advice. The Licensor's address is intentionally omitted: notices are by e-mail under clause 14.3. Confirm with counsel whether a physical address is required for legal service of process or for any consumer-facing offer (for example under Japan's Specified Commercial Transactions Act). -->

**Version 1.0 — effective 28 December 2026**

This End User Licence Agreement ("Agreement") is a legal agreement between
**合同会社ニュー・ワールド・イングリッシュ (New World English GK)** ("Licensor", "we", "us", "our") and the
individual or legal entity that downloads, installs, accesses or uses the software
("Licensee", "you", "your").

**BY DOWNLOADING, INSTALLING, ACCESSING OR USING THE SOFTWARE, YOU AGREE TO BE BOUND BY THIS
AGREEMENT. IF YOU DO NOT AGREE, DO NOT DOWNLOAD, INSTALL OR USE THE SOFTWARE AND DELETE ALL
COPIES.**

## 1. Definitions

**1.1 "Software"** means the Helix server executable and any bundled Erlang/OTP runtime, compiled
modules, libraries, configuration, Documentation, updates, patches and upgrades made available by
Licensor, together with any Licence Key.

**1.2 "Source Code"** means the human-readable source code, build scripts and other materials used
to build the Software. Source Code is not licensed under this Agreement and is not distributed
with the Software.

**1.3 "Licence Key"** means the signed licence key issued by Licensor that activates the Software
and may specify its term, edition, features and the maximum number of Managed Endpoints.

**1.4 "Managed Endpoint"** means a device or system managed or monitored through the Software.

**1.5 "Order"** means the quotation, order form, invoice, subscription plan or online free/evaluation
tier under which Licensor makes the Software available to Licensee.

**1.6 "Third-Party Components"** means third-party software included in or used with the Software.
They are identified in the software bill of materials ("SBOM") accompanying the Software.

**1.7 "Documentation"** means the installation and operating documentation Licensor provides with
the Software.

**1.8 "Term"** means the period for which the Licence Key is valid, or, if no period is stated,
until this Agreement is terminated.

## 2. Licence grant

**2.1** Subject to this Agreement and any Order, Licensor grants Licensee a limited, non-exclusive,
non-transferable, non-sublicensable, revocable licence during the Term to:

(a) install and execute the Software on servers owned, leased or controlled by Licensee;

(b) use the Software to manage Managed Endpoints owned by Licensee or by Licensee's customers in
the ordinary course of Licensee's business, including providing managed IT services to those
customers; and

(c) allow Licensee's employees, contractors and, only to the extent the Order permits, Licensee's
customers to access the Software's user interface solely for the purposes described in (a) and (b).

**2.2** The licence is limited by the Licence Key, including the Term, the maximum number of Managed
Endpoints, the enabled features and any other limits it states. Exceeding those limits, or
continuing to use the Software after the Licence Key expires, is a material breach of this Agreement.

**2.3** Licensor reserves all rights not expressly granted. No licence is granted to Source Code.

## 3. Restrictions

Licensee must not, and must not permit any third party to:

(a) copy, modify, adapt, translate or create derivative works of the Software, except copying that
is strictly necessary to install, operate, back up or recover the Software as permitted by this
Agreement;

(b) reverse engineer, decompile, disassemble or otherwise attempt to derive Source Code, except to
the extent applicable law expressly permits it, after Licensee has given Licensor written notice
and then only for the purpose of achieving interoperability; information obtained this way is
Licensor's Confidential Information;

(c) sell, resell, redistribute, sublicense, lease, rent, lend, publish or otherwise make the
Software available to any third party, or offer the Software itself (or a derivative of it) as a
hosted, time-sharing, service-bureau or software-as-a-service product. Using the Software to deliver
managed services to Licensee's customers as permitted by clause 2.1(b) is not a breach of this
clause;

(d) give Licensee's customers self-service access to the Software except as expressly permitted by
the Order;

(e) remove, obscure or alter any copyright, trademark or proprietary notice in the Software;

(f) bypass, disable or circumvent any Licence Key, access control, usage limit or other protection
in the Software;

(g) use a Licence Key that was not issued to Licensee, share a Licence Key with another party, or
acquire or use a Licence Key from an unauthorised source;

(h) use the Software to develop or improve a competing product or service, or copy its concepts,
interfaces or functionality for that purpose;

(i) use the Software for any unlawful purpose, in infringement of any third party's rights, or in a
way that would require Licensor to act as a data controller in respect of Licensee's data;

(j) export, re-export or transfer the Software in breach of applicable export-control or sanctions
laws; or

(k) use the Software in life-support, aviation, nuclear, weapons or other high-risk systems where
its failure could reasonably be expected to cause death, personal injury or catastrophic damage.

## 4. Licence Keys and Third-Party Components

**4.1** Licence Keys are confidential and issued to a specific Licensee. The Software may verify
Licence Keys from time to time and may limit functionality, block new enrolments or stop operating
if a Licence Key is missing, expired, invalid, revoked or over its limits. Licence Key enforcement
is a control aid, not a security boundary, and Licensee must not circumvent it.

**4.2** Third-Party Components are licensed under their own terms, which are listed in the SBOM.
Licensor grants no rights to Third-Party Components, and those terms prevail over this Agreement
for those components. Licensee must comply with them. If a Third-Party Component is licensed under
a copyleft licence that entitles Licensee to receive its source code, that entitlement is governed
by the applicable licence and the notices in the SBOM.

## 5. Updates and support

**5.1** Licensor may make updates, patches and new releases available at its discretion. Updates are
licensed under this Agreement unless the Order or the release notes provide otherwise. Licensee is
responsible for testing updates and keeping backups before installing them.

**5.2** Licensor has no obligation to provide support, maintenance, service levels or upgrades
unless an Order expressly provides for them.

## 6. Licensee responsibilities

**6.1** Licensee is responsible for its own environment and operations, including the servers,
PostgreSQL database, network, TLS certificates, reverse proxy, secrets and keys, backups, access
control, endpoint agents, and compliance with its customers' instructions and applicable law.

**6.2** Licensee must keep `ENCRYPTION_MASTER_KEY` and other secrets backed up securely and must
restrict access to them. If `ENCRYPTION_MASTER_KEY` is lost, credentials stored by the Software
cannot be recovered, including by Licensor.

**6.3** Licensee is responsible for all notices, consents and legal bases required to monitor and
manage endpoints, including employee-monitoring, privacy and data-protection requirements, and for
the lawfulness of the data it processes through the Software.

**6.4** Licensee must use reasonable security practices, install updates in a timely way, restrict
privileged access and avoid storing secrets in unsecured locations. The Software is an IT-management
tool and does not replace Licensee's own security programme, legal advice or insurance.

## 7. Confidentiality and privacy

**7.1** The Software, its non-public interfaces, Licence Keys and any non-public performance or
benchmark information are Licensor's Confidential Information. Licensee will protect it with
reasonable care and use it only as permitted by this Agreement.

**7.2** Licensee operates the Software on its own infrastructure. Licensor does not receive
Licensee's data unless Licensee provides it (for example, for support) or enables a third-party
integration. If Licensee provides data to Licensor, Licensor will use it only to provide the Software
and support and as described in its privacy notice.

**7.3** The Software can be configured to send data to third-party services (including breach
monitoring, SIEM, e-mail, remote-control and AI integrations). Licensee is responsible for the terms
of those services and for any data it sends to them.

## 8. Warranty disclaimer

**THE SOFTWARE IS PROVIDED "AS IS" AND "AS AVAILABLE". TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE
LAW, LICENSOR DISCLAIMS ALL WARRANTIES AND CONDITIONS, EXPRESS OR IMPLIED, INCLUDING IMPLIED
WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, TITLE, NON-INFRINGEMENT, ACCURACY,
SECURITY, AND UNINTERRUPTED OR ERROR-FREE OPERATION.** The Software does not guarantee the detection
or prevention of any threat, breach, data loss or other harm and is not a substitute for professional
security, legal, compliance or insurance advice. Some jurisdictions do not allow the exclusion of
implied warranties, in which case those exclusions apply to the maximum extent permitted.

## 9. Limitation of liability

**9.1** TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW, LICENSOR WILL NOT BE LIABLE FOR ANY
INDIRECT, INCIDENTAL, SPECIAL, CONSEQUENTIAL, EXEMPLARY OR PUNITIVE DAMAGES, OR FOR LOST PROFITS,
REVENUE, DATA, GOODWILL OR BUSINESS INTERRUPTION, ARISING OUT OF OR RELATED TO THIS AGREEMENT OR THE
SOFTWARE, EVEN IF LICENSOR WAS ADVISED OF THE POSSIBILITY OF SUCH DAMAGES.

**9.2** LICENSOR'S TOTAL AGGREGATE LIABILITY ARISING OUT OF OR RELATED TO THIS AGREEMENT OR THE
SOFTWARE IS LIMITED TO (A) THE FEES LICENSEE PAID FOR THE SOFTWARE DURING THE 12 MONTHS BEFORE THE
EVENT GIVING RISE TO THE CLAIM, OR (B) **JPY 10,000** IF NO FEES WERE PAID.

**9.3** Nothing in this Agreement excludes or limits liability for fraud, wilful misconduct, death or
personal injury caused by negligence, or any other liability that cannot be excluded or limited by
applicable law. Mandatory rights under consumer-protection laws are not affected.

## 10. Indemnity

**10.1** Licensee will defend, indemnify and hold Licensor harmless from and against third-party
claims, losses, liabilities, damages and costs (including reasonable legal fees) arising from
Licensee's breach of this Agreement, Licensee's data, Licensee's customers, or Licensee's violation
of law.

**10.2** Licensor will defend Licensee against a third-party claim that the Software (excluding
Third-Party Components, Licensee's data and any modification not made by Licensor) infringes a
patent, copyright or trade secret, and will pay damages finally awarded or agreed in settlement of
that claim. If such a claim is made or appears likely, Licensor may, at its option, procure the right
for Licensee to continue using the Software, modify or replace the Software, or terminate this
Agreement and refund any prepaid, unused fees for the affected Software. This clause states
Licensee's sole remedy for intellectual-property claims.

## 11. Term and termination

**11.1** This Agreement starts when Licensee first downloads, installs, accesses or uses the Software
and continues until the Term ends or it is terminated under this clause.

**11.2** Licensor may terminate this Agreement immediately if Licensee materially breaches it
(including exceeding Licence Key limits or non-payment). Licensee may terminate by ceasing all use
and deleting all copies. On termination, all licences end, Licensee must stop using the Software
and delete all copies (except copies retained solely for legal or archival purposes) and Licence
Keys may be disabled.

**11.3** Clauses that by their nature should survive termination do survive, including clauses 3, 4,
7, 8, 9, 10, 13 and 14.

## 12. Evaluation and free tier

If the Software is provided free of charge, for evaluation, or under a free tier, it is provided
"AS IS" without support or service levels, Licensee may use it only within the limits of the Licence
Key, Licensor may change or discontinue the free tier with reasonable notice, and the liability cap
in clause 9.2(B) applies. Licensee should not use a free or evaluation tier for production-critical
systems without its own backups and mitigations.

## 13. Governing law and disputes

**13.1** This Agreement is governed by the laws of **Japan**, without regard to
conflict-of-law rules. The courts located in **Tokyo, Japan** have exclusive jurisdiction, except
that either party may seek injunctive or other equitable relief in any court of competent
jurisdiction to protect its intellectual-property or confidentiality rights.

**13.2** The United Nations Convention on Contracts for the International Sale of Goods does not
apply.

**13.3** Nothing in this Agreement limits rights that cannot be limited under the mandatory laws of
Licensee's country.

## 14. General

**14.1** This Agreement and the Order are the entire agreement between the parties on its subject and
supersede prior agreements on that subject. Licensor may publish updated versions of this Agreement
for future releases of the Software; the version accepted with a given release governs that release.

**14.2** Licensee may not assign this Agreement without Licensor's prior written consent, except to a
successor in a merger or sale of substantially all its assets. Licensor may assign this Agreement to
an affiliate or successor.

**14.3** If any provision is held unenforceable, the rest remains in force. A failure to enforce is
not a waiver. Notices must be in writing: to Licensor at helixrmm@gmail.com and to Licensee at the
e-mail address associated with the Order or Licence Key, or another address a party notifies. E-mail
is sufficient and notice is deemed received on the next business day after sending. Neither party is
liable for delay caused by events beyond its reasonable control. There are no third-party
beneficiaries except the indemnified parties.

**14.4** Licensee will comply with applicable anti-corruption, anti-money-laundering, export-control
and sanctions laws in its use of the Software.

**14.5** Licensee acknowledges that it has read and understood this Agreement and agrees to be bound
by it.

---

**Licensor:** 合同会社ニュー・ワールド・イングリッシュ (New World English GK)  
**Contact e-mail:** helixrmm@gmail.com  
**Copyright © 2026 合同会社ニュー・ワールド・イングリッシュ (New World English GK). All rights reserved.**
