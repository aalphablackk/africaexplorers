# Proposed System Architecture

**Status:** Initial proposal; subject to discovery, provider selection and security review.

## 1. Proposed stack

- Frontend: React + TypeScript + Tailwind CSS.
- Backend: Python + Django REST Framework.
- Database: PostgreSQL.
- Media: Cloudinary (proposed).
- Hosting: to be selected based on production workload, data protection, cost and operational requirements.
- Payments, virtual accounts, debit cards, discount network, WhatsApp and rewards: external providers to be identified.

## 2. Logical components

1. Public website and content.
2. Authentication and identity.
3. Membership and subscription lifecycle.
4. State/community administration.
5. Member profiles.
6. Payment orchestration and reconciliation.
7. Savings accounts and immutable transaction ledger.
8. Trip goals, postponements and transfers.
9. Platinum benefits and reward schedules.
10. Discount-card/provider integration.
11. Tours and bookings.
12. Notifications and communication preferences.
13. Reporting, audit and operational administration.

## 3. High-level request flow

Browser/mobile web client -> HTTPS API -> Django application services -> PostgreSQL.

External payment/card/account providers communicate through authenticated API calls and signed webhooks. Media files are stored with a media provider; the database stores metadata and secure references.

## 4. Architecture principles

- Keep business rules in backend services, not only in the browser.
- Use database transactions for financial state changes.
- Use idempotency for payment and provider callbacks.
- Maintain immutable financial events and auditable adjustments.
- Enforce role and state boundaries server-side.
- Separate membership fees, savings, tour payments and rewards.
- Use background jobs for scheduled benefits, notifications and catalogue operations where appropriate.
- Store secrets in deployment secret management, never in Git.
- Add structured logs, error monitoring, backups and recovery procedures.
- Minimise personal data and define retention/deletion rules.

## 5. Initial domain model candidates

- User
- MemberProfile
- StateCommunity
- StateRoleAssignment
- MembershipPlan
- Membership
- MembershipPayment
- DiscountCard
- BenefitEntitlement
- RewardSchedule / RewardPayout
- SavingsAccount
- SavingsGoal
- Contribution
- FinancialTransaction / LedgerEntry
- SavingsTransfer
- Trip
- Tour
- TourBooking
- TourPayment
- NotificationPreference
- AuditEvent
- ProviderWebhookEvent

This is a conceptual list, not a final database schema. Entity boundaries and relationships depend on client answers and provider capabilities.

## 6. External integration boundaries

Do not assume the platform itself issues bank accounts or debit cards. Identify providers for:
- Payment collection.
- Virtual account numbers and deposits.
- Card issuance and processing.
- Discount merchant network.
- WhatsApp communication.
- Email/SMS delivery.
- Reward funding and fulfilment.

For each provider, document API availability, sandbox, fees, settlement timing, webhook security, support, data processing, service levels and contractual requirements.

## 7. Deployment and environments

Plan separate development, staging and production environments. Use PostgreSQL migrations, automated tests, protected secrets, HTTPS, database backups, restore drills and controlled releases. Final hosting choices require cost and commercial-use review.
