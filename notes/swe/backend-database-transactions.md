---
type: mental-model
tags: [software-engineering, backend, databases, transactions]
---

# Database Transactions: Concurrent Updates and Idempotency

## Conditional debit

Imagine an account with Rp100,000 and two concurrent requests to debit Rp80,000. Reading the balance and later writing a calculated value without coordinating the transactions can lead to concurrent-update anomalies.

One approach is to lock the account row with `SELECT ... FOR UPDATE`, check the current balance, and update within the transaction. The second transaction must wait for the conflicting row lock; under PostgreSQL's READ COMMITTED isolation it then sees the remaining Rp20,000 and cannot debit Rp80,000.

For a simple balance invariant, an atomic conditional update can combine the check and the modification:

```sql
UPDATE accounts
SET balance = balance - 80000
WHERE account_id = :account_id
  AND balance >= 80000;
```

If the account exists and the competing debit succeeded, the second update affects zero rows: the debit must not proceed. A real transfer must also keep the debit, credit, and ledger records consistent in a transaction. A single conditional update is not, by itself, a complete payment protocol.

## Related knowledge

- [[backend-distributed-reliability#Ambiguous outcomes|Ambiguous outcomes and idempotency]]
- [[backend-ddd-strategic-design#Bounded contexts|Ledger ownership and bounded contexts]]
