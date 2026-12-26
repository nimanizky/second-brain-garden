---
type: mental-model
tags: [software-engineering, backend, distributed-systems, performance, reliability, databases]
---

# Backend Engineering: Distributed Systems

## Backpressure

1. **Idea:** Signal to upstream producers that downstream cannot keep up.
2. **Example:** 1,200 jobs arrive per second; workers complete 1,000. The backlog grows by 200 jobs per second.
3. **Handling:**
   1. Bound the queue and measure the age of the oldest job.
   2. Slow the producer when capacity runs low.
   3. If the producer cannot slow down, explicitly reject, defer, or degrade work.
4. **Limit:** A larger queue absorbs a short burst, not a sustained capacity gap.

## Downstream saturation

1. **Symptom:** Worker CPU is low, but queue age and database latency are rising. Workers may be waiting for a dependency rather than doing CPU-intensive work.
2. **Example:** Scaling four workers to eight when PostgreSQL is already saturated can worsen contention without increasing throughput.
3. **Handling:**
   1. Limit concurrent queries and investigate slow queries or lock waits.
   2. Measure active connections, pool wait time, database CPU and I/O before increasing the pool size.
   3. Optimize the bottleneck or increase the dependency's capacity when justified.
4. **Limit:** A connection pool is a capacity boundary, not an automatic throughput improvement. Sustained overload requires reducing admitted work or increasing capacity.

## Rate limiting and admission control

1. **Rate limiting:** Bounds accepted work per unit of time.
2. **Admission control:** Decides which work may enter when capacity is limited.
3. **Backpressure:** Communicates downstream capacity constraints so upstream can slow down.
4. **Example:** Keep checkout available and defer expensive background reports during overload.
5. **Distinction:** A service-level objective defines desired reliability or latency; request priority is a separate policy informed by those objectives.

## Retry amplification

1. **Problem:** Retries add traffic. One original request and three retries create up to four attempts.
2. **Failure mode:** Overloaded dependencies can suffer a feedback loop where immediate retries make an outage worse.
3. **Handling:**
   1. Exponential backoff increases the delay between attempts.
   2. Jitter spreads retry times across clients to prevent a thundering herd.
   3. Bound attempts and total time.
   4. Retry only when the operation can safely be repeated.
4. **Related:** [[backend-distributed-systems#Backpressure|Backpressure]] controls how work reaches a capacity boundary.

## Ambiguous outcomes and idempotency

1. **Problem:** A timeout does not establish that an operation failed.
2. **Example:** A payment service commits the transaction but its response is lost. The caller does not know whether the payment happened.
3. **Handling:**
   1. Use the same idempotency key for retries of one logical operation.
   2. If the operation already succeeded, return its recorded result rather than applying the business effect again.
   3. Persist the result consistently with the business effect.
4. **Limits:**
   1. Two payments with the same amount can be different logical operations.
   2. A separate check for a missing key is insufficient when two workers race.
5. **Related:** [[backend-ddd-strategic-design#Context mapping|Contracts across bounded contexts]].

## Database transactions and conditional debit

1. **Problem:** An account has Rp100,000. Two requests concurrently try to debit Rp80,000 each. An uncoordinated read and later write can produce concurrent-update anomalies.
2. **Pessimistic locking:**
   1. Lock the account row using `SELECT ... FOR UPDATE` inside the transaction.
   2. Check the balance and debit if sufficient.
   3. Under PostgreSQL READ COMMITTED, the competing transaction waits for the lock and sees the remaining Rp20,000 after the first commits.
3. **Atomic conditional update:** Combine the check and modification into one statement:

   ```sql
   UPDATE accounts
   SET balance = balance - 80000
   WHERE account_id = :account_id
     AND balance >= 80000;
   ```

   1. The first debit succeeds, leaving Rp20,000.
   2. If the account exists, the competing debit affects zero rows: do not proceed.
4. **Limit:** A real transfer also needs debit, credit, and ledger records to remain consistent within a transaction. A conditional update alone is not a complete payment protocol.
5. **Related:** [[backend-ddd-strategic-design#Bounded contexts|Ledger ownership and bounded contexts]] and [[backend-distributed-systems#Ambiguous outcomes and idempotency|Idempotency]].
