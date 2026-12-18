# Africa Explorers — Project Handover

## 1. Project identity

- Name: Africa Explorers.
- Repository: https://github.com/aalphablackk/africaexplorers
- Frontend demonstration: https://theafricaexplorers.web.app/
- Current stage: discovery and frontend prototype.
- Documentation branch: `docs/project-foundation`.

## 2. Project summary

Africa Explorers is intended to be a Nigeria-wide tourism, membership, savings, rewards and travel-management platform covering 36 states and the FCT.

## 3. Current implementation status

The deployed website is an initial frontend demonstration. It must not be described as a complete production system. Authentication, backend APIs, database persistence, real payment processing, savings ledger, virtual accounts, debit-card issuance, discount network, Jolly Money payouts and automated communication integrations are not confirmed as implemented.

## 4. Current technical proposal

React + TypeScript + Tailwind frontend; Django REST Framework backend; PostgreSQL database; Cloudinary for media. Hosting and third-party providers remain subject to review.

## 5. Key business rules captured

- Basic/platform membership: ₦6,000.
- Direct Platinum membership: ₦13,000 (provisional interpretation).
- Upgrade from Basic: additional ₦10,000 (provisional; total ₦16,000).
- Everyone pays to join.
- Membership fees go to the company's main account.
- State Auditor monitors accounting records.
- Unique savings account numbers; third-party contributions allowed.
- Savings are not withdrawable under current instruction.
- Trip postponement or in-platform transfer is allowed.
- 20% deduction/loss applies to transfers; detailed mechanics unresolved.
- Platinum benefit list is recorded in membership-and-benefits.md.

## 6. Critical risks and dependencies

1. Financial custody and regulatory model for member savings is not established.
2. Payment gateway, virtual account provider and card issuer are not selected.
3. Discount network coverage and partner agreement need verification.
4. Jolly Money funding, payout amount and eligibility need definition.
5. Membership pricing/renewal rules need written confirmation.
6. Auditor and Coordinator permissions need a signed access matrix.
7. Transfer deduction, postponement, refunds and disputes need explicit policy.
8. Project scope, schedule, budget, acceptance and support terms need commercial agreement.

## 7. Immediate next steps

1. Send the concise priority clarification questions to the client.
2. Record answers in [Open Questions and Decision Log](open-questions.md).
3. Hold a discovery meeting to map membership, payment, savings and tour journeys.
4. Identify financial/card/discount/communications providers and obtain API documentation.
5. Finalise PRD, permission matrix, financial workflows and architecture.
6. Produce a phased estimate and written statement of work.
7. Begin implementation only after scope and commercial terms are agreed.

## 8. Handover checklist

- [ ] Client confirms membership prices and renewals.
- [ ] Client approves PRD and scope.
- [ ] Financial custody/provider model documented.
- [ ] Savings, transfer and postponement policies approved.
- [ ] Roles and permissions matrix approved.
- [ ] External providers and sandbox access confirmed.
- [ ] Acceptance criteria and UAT owners agreed.
- [ ] Commercial terms, milestones, change control and IP ownership agreed.
- [ ] Production security, backup and support plans approved.

## 9. Repository conventions

- Keep work on feature branches; do not develop directly on the default branch.
- Use pull requests for review and integration.
- Never commit credentials, API keys, customer records or real financial data.
- Update the decision log and relevant documents whenever the client changes a requirement.
- Label prototype/demo content clearly.
