# Africa Explorers

A Nigeria-wide tourism, membership, savings, rewards and travel-management platform covering the 36 states and the Federal Capital Territory (FCT).

> **Project status:** Discovery and prototype stage. The deployed frontend is a demonstration, not a production financial or membership system. Requirements below distinguish client-confirmed information from decisions still awaiting confirmation.

## Vision

Africa Explorers aims to help people discover tourism opportunities across Nigeria, join a national and state-based community, plan personal or family adventures, save towards trips, access member benefits and participate in organised tours.

## Product areas

- Public tourism website and destination discovery.
- Paid platform membership and Platinum upgrades.
- Member profiles and digital membership identity.
- State communities across 36 states and the FCT.
- State Coordinator and Auditor operational roles.
- Member savings goals, third-party contributions and permitted transfers.
- Platinum benefits, discount-card programme and rewards.
- Tour discovery, booking and trip administration.
- National administration, financial monitoring and reporting.

## Membership pricing — current interpretation

| Option | Fee |
|---|---:|
| Basic / platform membership | ₦6,000 |
| Direct Platinum membership | ₦13,000 |
| Upgrade from Basic to Platinum | Additional ₦10,000 |
| Total when upgrading from Basic | ₦16,000 |

The pricing interpretation above is based on the latest discussion and **must be confirmed by the client** before implementation. Renewal rules and whether prices are annual remain to be confirmed.

## Confirmed client direction

- Everyone, including the founder, pays to become a platform member.
- Basic membership includes platform membership, a discount card and WhatsApp mobile updates.
- Platinum includes additional benefits described in [Membership and Benefits](docs/membership-and-benefits.md).
- Membership fees are paid to the company's main account.
- State Auditors monitor the accounting system; they do not approve each membership payment under the latest clarification.
- Members have unique savings account numbers. Other people may contribute to a member's savings.
- Savings are not withdrawable under the current client instruction. Members may postpone trips or transfer savings within the platform; a 20% loss/deduction is associated with a transfer. Exact calculation and handling remain to be confirmed.
- Each state and the FCT has a Coordinator and an Auditor.

## Proposed technical direction

- Frontend: React, TypeScript and Tailwind CSS.
- Backend: Python and Django REST Framework.
- Database: PostgreSQL.
- Media: Cloudinary (proposed).
- Payment, bank-account, card, discount-network and messaging providers: to be selected and validated.

This is a proposed direction, not a final architecture decision.

## Documentation

- [Project brief](docs/project-brief.md)
- [Product requirements document](docs/product-requirements.md)
- [Business requirements and scope](docs/business-requirements.md)
- [Membership and benefits](docs/membership-and-benefits.md)
- [Savings and financial workflows](docs/savings-and-financial-workflows.md)
- [Roles and permissions](docs/roles-and-permissions.md)
- [Proposed system architecture](docs/system-architecture.md)
- [Roadmap and acceptance approach](docs/roadmap-and-acceptance.md)
- [Open questions and decision log](docs/open-questions.md)
- [Project handover](docs/handover.md)

## Important limitations

No live payment processing, bank integration, stored-value account, debit-card issuance, discount network, WhatsApp automation or financial ledger should be considered implemented merely because it appears in the product concept or frontend prototype. These require confirmed business rules, provider agreements, security design and testing.

## Working principles

1. Treat client-confirmed requirements separately from assumptions and proposals.
2. Do not invent financial rules or silently resolve contradictory pricing.
3. Keep financial movements auditable through an immutable transaction history.
4. Apply least-privilege access to member and financial information.
5. Agree scope, deliverables, acceptance criteria, commercial terms and change control before full implementation.
6. Keep production credentials and personal/financial data out of Git.
