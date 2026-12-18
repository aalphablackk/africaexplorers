# Business Requirements and Scope

## 1. Business context

Africa Explorers intends to combine tourism discovery and community engagement with paid membership, member benefits, savings goals, rewards and organised travel.

## 2. Membership model — working interpretation

| Tier | Fee | Current understanding |
|---|---:|---|
| Basic/platform | ₦6,000 | Entry membership |
| Direct Platinum | ₦13,000 | Platinum purchased directly |
| Basic-to-Platinum upgrade | ₦10,000 additional | ₦16,000 total paid across both stages |

**Status:** The client described these amounts across separate messages. Confirm whether they are one-time or annual, how renewals work, and whether upgrade pricing is fixed. Do not implement billing from this table until confirmed.

## 3. Business requirements

- BR-01: Everyone must pay the applicable fee to become a platform member, including the founder.
- BR-02: Basic members receive platform membership, a discount card and WhatsApp mobile updates.
- BR-03: Platinum members receive the additional benefits documented in [Membership and Benefits](membership-and-benefits.md).
- BR-04: Membership fees are paid directly to the company's main account.
- BR-05: Each state/FCT community has a Coordinator and Auditor.
- BR-06: The State Auditor monitors the accounting system. The latest client clarification does not assign the Auditor approval of each membership payment.
- BR-07: Members have unique savings account numbers.
- BR-08: A person other than the account-owning member may contribute to that member's savings.
- BR-09: Savings are not withdrawable under the client's current instruction.
- BR-10: Members may postpone trips or transfer savings to another person within the platform.
- BR-11: A 20% loss/deduction applies to a savings transfer, but its exact base, recipient credit and accounting treatment need confirmation.
- BR-12: Members may choose destinations for their own trips.
- BR-13: Family-trip savings and arrangements are managed by the member who owns the savings account.
- BR-14: Platinum membership is required for participation in organised platform tours, based on the earlier client brief. Confirm whether this applies to every tour product.

## 4. Scope domains

1. Public website and tourism content.
2. Registration, identity and membership lifecycle.
3. Membership payments, receipts and reconciliation.
4. State community administration.
5. Savings accounts, goals, contributions and transaction ledger.
6. Trip postponement and savings transfer.
7. Platinum benefits, rewards and discount-card programme.
8. Tours, bookings and trip operations.
9. Notifications and member communications.
10. National administration, reporting, audit and support.

## 5. Out of scope until explicitly agreed

- Building or operating a bank, wallet, payment switch or card-issuing service.
- Direct custody of member funds by the application.
- Issuing debit cards without an identified licensed issuing partner.
- Guaranteeing access to 10,000 discount outlets without a verified provider/partner agreement.
- Automated WhatsApp messaging without an approved provider and consent model.
- Automated Jolly Money disbursement without funding, eligibility and payout rules.
- Native mobile applications unless separately scoped.
- Any third-party integration not named, documented and commercially approved.

## 6. Commercial and delivery dependencies

A delivery estimate requires confirmed user journeys, data ownership, provider APIs, financial rules, content responsibilities, security/compliance obligations, support expectations and acceptance criteria. Scope changes should be handled through written change requests.
