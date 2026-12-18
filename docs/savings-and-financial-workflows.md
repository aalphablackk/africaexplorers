# Savings and Financial Workflows

**Status:** High-risk domain; business and provider model must be confirmed before implementation.

## 1. Client-confirmed direction

- Each member has a unique savings account number.
- Other people may contribute to a member's account.
- Savings support a member's adventure/travel goals.
- Savings are not withdrawable under the current client instruction.
- A member may postpone a trip or transfer savings to another person within the platform.
- A 20% loss/deduction is associated with a transfer.
- The State Auditor monitors the accounting system.
- Membership fees go directly to the company's main account.

## 2. Separate money flows

The system must distinguish at least:
1. Membership fee payments.
2. Platinum upgrade payments.
3. Savings contributions.
4. Savings transfers and deductions.
5. Tour payments.
6. Jolly Money/reward credits or disbursements.
7. Refunds, reversals and payment adjustments (policy not yet defined).

These must not be merged into one generic member balance.

## 3. Proposed ledger model

Subject to the real-world custody and provider arrangement, maintain an append-only financial transaction journal. Each entry should capture:
- Unique transaction identifier and idempotency key.
- Member savings account identifier.
- Contributor/payer identity where available.
- Transaction type and status.
- Amount and currency.
- Source and destination account references.
- Provider reference and payment channel.
- Created, settled and reconciled timestamps.
- Initiating actor/system and reason.
- Related trip/goal and any transfer request.
- Reversal/correction link rather than destructive edits.

Balances should be derived from verified ledger entries or maintained as a reconciled projection, not treated as the sole source of truth.

## 4. Contribution workflow — proposed

1. Payer enters or selects the member's unique account number.
2. Platform resolves the intended recipient and displays safe confirmation details.
3. Payment is initiated through the approved provider.
4. Provider callback/webhook is authenticated and processed idempotently.
5. Payment is reconciled against provider records.
6. A ledger entry is posted only after the agreed settlement condition.
7. Member and contributor receive an appropriate receipt/notification.

The client must confirm whether contributors need accounts, what identity information is collected, whether contributions can be anonymous, and how mistaken payments are handled.

## 5. Transfer workflow — proposed, not approved

1. Member requests transfer to another eligible platform account.
2. System displays the gross amount, proposed 20% deduction, deduction amount and net recipient credit.
3. Member confirms the transfer and any required terms.
4. System validates ownership, recipient eligibility and available settled balance.
5. The transfer is recorded as linked debit/credit ledger entries plus a separately identifiable deduction.
6. Both parties receive receipts and an audit event is created.

Do not implement this until the client confirms the deduction base, rounding, whether the deduction is retained by the company, who receives the 80%, whether the recipient must be a member, and whether the transfer can be reversed.

## 6. Postponement workflow — proposed

A postponement should change trip/goal scheduling without silently changing the savings balance. Confirm whether there are limits, fees, deadlines, expiry dates or effects on rewards.

## 7. Critical financial questions

- Who legally holds the funds: a bank, licensed payment provider, client company account, or another regulated partner?
- Is the unique account number a virtual account issued by a bank/provider, or an internal platform identifier?
- Are funds pooled or held in individually identifiable accounts?
- Who performs settlement and reconciliation?
- What happens to failed, pending, reversed or disputed deposits?
- What is the exact 20% transfer calculation and beneficiary of the deduction?
- Are any service charges, provider fees or taxes deducted?
- What happens on death, account closure, fraud, mistaken payment or platform shutdown?
- What customer terms and disclosures explain non-withdrawable savings?

## 8. Safeguards

- Never store card PAN, CVV, PIN or banking credentials.
- Use provider-hosted/tokenised payment flows where possible.
- Verify webhook signatures and protect against replay/duplicate events.
- Enforce role-based access and separation of duties.
- Log all financial actions and privileged access.
- Reconcile provider settlement reports to the internal ledger.
- Require documented exception handling and dispute resolution.
- Obtain qualified legal/compliance advice on custody, savings, stored value, rewards and transfer deductions before accepting real funds.
