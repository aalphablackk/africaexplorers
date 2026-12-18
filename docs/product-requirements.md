# Product Requirements Document (PRD)

**Status:** Draft for client validation  
**Product:** Africa Explorers  
**Coverage:** Nigeria — 36 states and FCT

## 1. Product vision

Provide a central digital platform through which people can discover Nigerian destinations, become members, connect with state communities, access membership benefits, save towards adventures and participate in organised tours.

## 2. User groups

- Public visitor.
- Prospective member.
- Basic member.
- Platinum member.
- Savings contributor (may or may not be a member; confirm).
- State Coordinator.
- State Auditor.
- National administrator.
- Finance/operations administrator.
- Tour manager (whether separate from Coordinator is unconfirmed).

## 3. Core capabilities

### 3.1 Public discovery
The public site should present the organisation, destinations, state tourism information, events, tours, membership options and contact information. Content ownership and moderation workflow are to be agreed.

### 3.2 Registration and membership
A person should be able to apply for platform membership, pay the applicable fee and receive a membership status after the agreed verification process. The system should support Basic membership, direct Platinum enrolment and Basic-to-Platinum upgrades. Approval requirements, identity checks, renewals and refunds are unresolved.

### 3.3 Member profile
A member profile is expected to include identity and contact information, membership code, state community, occupation, workplace, travel history and biography, subject to data minimisation and client confirmation. Members should be able to view and update permitted profile fields.

### 3.4 State communities
Each of the 36 states and FCT has a community. A Coordinator manages the state community; an Auditor monitors accounting records. Exact permissions and national oversight are specified for validation in [Roles and Permissions](roles-and-permissions.md).

### 3.5 Savings
A member has a unique savings account number and can create one or more adventure goals (multiple goals require client confirmation). Other people may contribute. The current client instruction says savings are not withdrawable. Trip postponement and in-platform transfer are allowed, with a 20% deduction associated with transfer. All transaction rules require confirmation before implementation.

### 3.6 Platinum benefits
Platinum benefits currently described by the client include a discount debit card, monthly Jolly Money for 11 consecutive months, four quarterly state catalogues, WhatsApp community access, a specialised savings/reward account, souvenirs/arts rewards and a personalised savings webpage. Details and dependencies are in [Membership and Benefits](membership-and-benefits.md).

### 3.7 Tours
Members can choose destinations. Earlier requirements state organised tours are for Platinum members. The platform should eventually support tour details, capacity, price, registration, payment status, participant lists and operational updates. Cancellation, refunds and eligibility exceptions remain open.

### 3.8 Notifications
WhatsApp updates and a Platinum WhatsApp community have been described. Email, SMS, in-app alerts and automated WhatsApp messages are not confirmed requirements. Provider, consent, message templates and costs need agreement.

### 3.9 Administration and reporting
National administration should oversee membership, state communities, benefits, savings records, tours, content and reporting. Finance and audit reporting must be traceable to underlying transactions.

## 4. Non-functional expectations

- Security: authentication, authorisation, least privilege, secure secrets and protected personal/financial data.
- Integrity: financial records must be auditable; avoid mutable balance-only accounting.
- Reliability: prevent duplicate payment processing and duplicate webhook effects.
- Privacy: collect only necessary personal data and define retention/access rules.
- Accessibility: responsive, usable interfaces across common mobile and desktop devices.
- Performance: agree measurable targets during technical design.
- Maintainability: documented APIs, automated tests, migrations and deployment procedures.
- Observability: structured logs, error monitoring and operational audit trails.

## 5. Acceptance approach

Each feature requires agreed user stories, testable acceptance criteria, role-based scenarios, negative cases and evidence. Financial workflows require reconciliation and edge-case tests before live use.

## 6. Release strategy — proposed

1. Validated discovery and UX.
2. Public website and tourism content.
3. Identity, membership and state administration.
4. Membership payment integration and reconciliation.
5. Savings ledger and contribution flows, only after financial operating model is approved.
6. Platinum benefits and external provider integrations.
7. Tours, reporting, security hardening and production readiness.

This sequence is provisional and depends on client priorities and partner readiness.
