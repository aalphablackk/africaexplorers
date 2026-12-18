# Roles and Permissions

**Status:** Draft permission model for client validation.

## 1. Known operating structure

Each of Nigeria's 36 states and the FCT is expected to have:
- A State Coordinator.
- A State Auditor.

The client clarified that the Auditor monitors the accounting system. The Auditor is not currently described as an approver of each membership payment.

## 2. Proposed roles

| Role | Proposed responsibility | Status |
|---|---|---|
| Public visitor | Browse public content and destinations | Expected |
| Member | Manage own profile, membership and permitted savings/trips | Expected; exact rights pending |
| Savings contributor | Contribute to a member's savings account | Client says anyone may contribute; account/identity rules pending |
| State Coordinator | Manage assigned state community and local activities | Proposed from role title; confirm permissions |
| State Auditor | Monitor state accounting information and flag/review discrepancies | Monitoring confirmed; details pending |
| National administrator | Manage national platform configuration and state assignments | Implied; confirm |
| Finance administrator | Reconcile company payments and financial records | Proposed; confirm |
| Tour manager | Manage tours, capacity, bookings and operational updates | Proposed; confirm |
| Support/content editor | Handle support cases and tourism content | Proposed; confirm |

## 3. Permission principles

- Scope state-level users to their assigned state/FCT unless explicitly authorised otherwise.
- Members may access only their own private profile and account information, except permitted public member directory fields.
- Contributors should not gain access to the recipient's private account history merely by contributing.
- Auditors should have appropriate read access and discrepancy-reporting tools without silently editing financial entries.
- Financial corrections should be made through traceable adjustment/reversal transactions.
- National administrators should use individual accounts and strong authentication; avoid shared admin credentials.
- Record sensitive actions in an audit log.

## 4. Decisions required

- Can a Coordinator approve membership applications or only manage community records?
- Can Coordinators see member savings balances or only community membership information?
- Can Coordinators create/edit destination, event and tourism content?
- Can Auditors see all state financial activity or only aggregated reports?
- Can Auditors export reports, flag transactions, annotate findings or close audit cases?
- Who reconciles membership fees paid to the company's main account?
- Who handles savings-provider reconciliation?
- Is there a national Auditor or finance lead?
- Who can suspend members, reverse transactions, approve refunds or change membership tiers?
- Does FCT have its own Coordinator and Auditor?
- Are roles assigned to one person per state, or can multiple staff hold each role?

## 5. Access-control implementation

Use server-side permission checks for every protected API operation. Hiding a button in the frontend is not authorisation. Test allowed and denied actions for every role and state boundary.
