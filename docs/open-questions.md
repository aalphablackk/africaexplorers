# Open Questions and Decision Log

This document separates confirmed client statements from unresolved decisions. Update it when the client responds. Do not silently convert assumptions into requirements.

## A. Priority questions for client confirmation

### Membership and pricing
- [ ] Confirm ₦6,000 Basic, ₦13,000 direct Platinum and ₦10,000 additional upgrade fee (₦16,000 total after Basic).
- [ ] Confirm whether fees are annual, one-time or subject to another renewal cycle.
- [ ] Define renewal, grace period, expiry, suspension and reactivation.
- [ ] Define application approval and payment verification.
- [ ] Confirm whether Basic members have a savings account and personalised page, given the latest description of Basic benefits.

### Platinum benefits
- [ ] Jolly Money amount, funding source, eligibility, start date and payout method for 11 months.
- [ ] Card issuer and whether the card is a payment card, discount card or combined product.
- [ ] Discount network provider and verifiable merchant coverage.
- [ ] Catalogue delivery schedule, address handling and fulfilment responsibility.
- [ ] WhatsApp group moderation, privacy and consent.
- [ ] Reward thresholds, choice, stock, delivery and funding for souvenirs/arts.
- [ ] Benefit treatment on expiry, suspension, cancellation or mid-cycle upgrade.

### Savings and financial operation
- [ ] Legal entity/provider holding the funds.
- [ ] Whether the unique account number is a provider-issued virtual account or internal identifier.
- [ ] Whether contributors must register and what identity information is collected.
- [ ] Whether contributions can be anonymous and how mistaken deposits are handled.
- [ ] Whether a member can have multiple simultaneous savings goals.
- [ ] Exact transfer rule: 20% of which amount, recipient gets what net amount, who receives the deduction, and can transfer be reversed?
- [ ] Whether postponement is free and whether postponements are limited.
- [ ] Rules for fraud, disputes, death, account closure and platform termination.
- [ ] Reconciliation owner, settlement timing and treatment of failed/reversed payments.
- [ ] Legal/compliance review of non-withdrawable savings and transfer deductions.

### Administration
- [ ] Coordinator permissions and state content responsibilities.
- [ ] Auditor access: read-only, discrepancy flags, reconciliation notes, exports and escalation.
- [ ] National administrator and national finance/audit roles.
- [ ] Whether FCT follows the same state structure.
- [ ] Who can suspend members, adjust entitlements, approve refunds and manage financial exceptions.

### Tours and family travel
- [ ] Confirm whether all organised tours are Platinum-only.
- [ ] Booking, capacity, pricing, deadlines, cancellations and refunds.
- [ ] Whether family participants need profiles or membership.
- [ ] Whether family contributions are visible to the account owner and contributors.

### Integrations and operations
- [ ] Payment gateway and provider.
- [ ] Virtual account/bank partner.
- [ ] Card issuer and discount network.
- [ ] WhatsApp, email and SMS providers.
- [ ] Source and ownership of destination, event, member and partner content.
- [ ] Support process, operating hours and escalation contact.

## B. Confirmed statements captured from client

- [x] Coverage: 36 states and FCT.
- [x] Each state has a Coordinator and Auditor.
- [x] Everyone pays to join the platform, including the founder.
- [x] Membership fee goes to the company's main account.
- [x] State Auditor monitors the accounting system.
- [x] Members have unique savings account numbers.
- [x] Other people can contribute to a member's savings.
- [x] Savings are not withdrawable under the current instruction.
- [x] Members can postpone trips or transfer savings within the platform.
- [x] A 20% loss/deduction is associated with savings transfer; mechanics unresolved.
- [x] Platinum benefit list captured in [Membership and Benefits](membership-and-benefits.md).

## C. Decision log

| ID | Decision | Current status |
|---|---|---|
| DEC-001 | Membership pricing interpretation | Provisional: ₦6k Basic; ₦13k direct Platinum; ₦10k upgrade; ₦16k total after Basic. Awaiting confirmation. |
| DEC-002 | Membership renewal cycle | Unconfirmed; earlier brief described annual fees. |
| DEC-003 | Savings fund custody/provider | Unconfirmed; must resolve before live money handling. |
| DEC-004 | Auditor permissions | Monitoring confirmed; exact tools and scope unconfirmed. |
| DEC-005 | Transfer deduction mechanics | 20% stated; calculation and beneficiary unconfirmed. |
| DEC-006 | Production hosting and providers | Proposed only; selection pending. |

## D. Change control

Record each material change with date, source/person confirming, old rule, new rule, affected documents/modules and implementation impact.
