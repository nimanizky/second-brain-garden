---
title: Backend / DDIA
type: knowledge-garden
tags: [software-engineering, backend, distributed-systems, databases, performance, reliability, domain-driven-design]
---

**Backend / DDIA — knowledge garden**

1. Each top-level heading represents one concept; the outline is the knowledge index.
2. Each H1 begins with M (calendar month), W (seven-day week within the month), and D (day of month), followed by the concept title. Entries below were added in 2026; dates record knowledge capture, not certified mastery.
3. Related concepts use intra-note Obsidian links. Examples are fictional and intended to explain the technical reasoning.

# M12 W2 D13 - Domain-Driven Design: Strategic Design

1. **Mental model:** Decide what gives the business an edge, agree on what words mean, give each model a boundary, then make the relationships between those models explicit.

2. [Analyzing business domains](#m12-w2-d13---analyzing-business-domains)
3. [Ubiquitous language](#m12-w2-d13---ubiquitous-language)
4. [Bounded contexts](#m12-w2-d13---bounded-contexts)
5. [Context mapping](#m12-w2-d13---context-mapping)

## One QRIS payment, four lenses

1. Imagine a fictional e-wallet where reliable balances, real-time fraud decisions, and cashback rules are part of the competitive strategy.
2. A customer scans a QRIS code.
3. Payments starts a payment; Risk returns a decision; the Ledger places a hold and then posts or releases it as appropriate.
4. Merchant Settlement uses eligible payment records to calculate what is owed and track payout separately.
5. A successful payment does not, by itself, mean the merchant has already received the funds.
6. This is an illustrative example, not a description of a real payment system.

## Related knowledge

1. [[#M12 W2 D13 - Analyzing business domains|Analyzing business domains]]
2. [[#M12 W2 D13 - Ubiquitous language|Ubiquitous language]]
3. [[#M12 W2 D13 - Bounded contexts|Bounded contexts]]
4. [[#M12 W2 D13 - Context mapping|Context mapping]]

# M12 W2 D13 - Analyzing business domains

#ddd/subdomains

## Idea

1. Classify a **business capability**, not a service or library.
2. Ask: *If everyone bought the same off-the-shelf solution for this, what edge would we lose?*

## When it helps

1. Use this when deciding what deserves custom modeling and engineering, where a simple workflow is enough, and what you can buy or integrate.

## Example: a fictional e-wallet

| Subdomain | Decision rule | In this business |
| --- | --- | --- |
| **Core** | A capability that helps the business win; invest in the rules that create the edge. | Wallet ledger and balance behavior, real-time fraud detection and risk scoring, and a cashback rule engine. The premise is that each has differentiated behavior here. |
| **Supporting** | Needed to run the business, but not what makes customers choose it. Keep it as simple as the business allows. | Merchant onboarding and routine transaction support, such as tracing a payment for customer service. |
| **Generic** | A widely solved problem. Adopt standard solutions when they meet the requirements. | Standard identity/authentication (OTP, OAuth-based integrations), push delivery, and commodity bank connectivity through a gateway. OTP and OAuth are mechanisms, not subdomains by themselves. |

## Limits

1. Mission-critical is not the same as core.
2. A basic ledger can be generic or supporting in another business; bank connectivity may become core if routing or coverage creates the edge.
3. A commodity gateway also doesn't make your own settlement rules generic.
4. Classification can change as strategy changes.

5. **Recall:** If competitors can buy the same gateway tomorrow, which rules would still make this wallet worth choosing?

[Source: Khononov, chapter 1](https://www.oreilly.com/library/view/learning-domain-driven-design/9781098100124/ch01.html)

## Related knowledge

1. [[#M12 W2 D13 - Bounded contexts|Bounded contexts]]
2. [[#M12 W2 D13 - Domain-Driven Design: Strategic Design|Domain-Driven Design: Strategic Design]]

# M12 W2 D13 - Ubiquitous language

#ddd/ubiquitous-language #payments

## Idea

1. Build a shared language with domain experts and use it in conversations, specs, tests, and code.
2. Pronounced roughly **yoo-BIK-wih-tuhs**: used throughout a given context.

## When it helps

1. Use it when a word like “transaction,” “account,” or “success” leaves people with different expectations.
2. Start with a real scenario and ask what changed, for whom, and when.

## Example: don't name every operation `transfer`

| Term                      | Meaning in this example                                                                                                                                           |     |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | --- |
| **Top-up**                | Adds funds to the customer's wallet from an external funding source.                                                                                              |     |
| **Payment**               | Pays for a purchase; may be initiated, authorized, captured, or failed depending on the flow.                                                                     |     |
| **Disbursement / payout** | Sends money to a beneficiary, such as a merchant's bank account.                                                                                                  |     |
| **Merchant settlement**   | Determines what is owed across eligible payments, fees, and adjustments. A payout moves the funds; it needn't happen at the moment that settlement is calculated. |     |
| **Hold**                  | Reserves funds temporarily so the customer can't spend them twice. A hold can be posted against or released.                                                      |     |
| **Escrow**                | A separate arrangement where funds are held subject to release conditions. A simple balance hold is not automatically escrow.                                     |     |

1. Instead of “the transaction succeeded,” say “the payment was captured; merchant payout is pending.” That tells Support what to explain and Engineering which state to inspect.

## Limits

1. Don't impose one vocabulary across the whole company.
2. Agree on meanings **within** a context.
3. Where contexts use words differently, translate at the boundary and check the wording against real scenarios.

4. **Recall:** If a paid order is canceled, when would you say “release the hold” rather than “issue a refund”?

[Source: Khononov, chapter 2](https://www.oreilly.com/library/view/learning-domain-driven-design/9781098100124/ch02.html)

## Related knowledge

1. [[#M12 W2 D13 - Bounded contexts|Bounded contexts]]
2. [[#M12 W2 D13 - Context mapping|Context mapping]]

# M12 W2 D13 - Bounded contexts

#ddd/bounded-contexts

## Idea

1. A bounded context is where a model and its language are valid.
2. Split when the rules, meanings, or ownership diverge, not just because a shared `User` or `Account` struct is getting long.

## Example: four models instead of one universal account

| Context | Owns | Does not need to own |
| --- | --- | --- |
| **Wallet Ledger** | Account ID, available and held balances, debit and credit entries, rules for placing and releasing holds. | Identity documents, merchant display names, or the QRIS workflow. |
| **Payment Orchestration** | The flow from QRIS scan to payment success or failure; sequencing checks and ledger operations by reference. | Balance arithmetic, fraud policy, or payout schedules. |
| **Risk & Fraud** | Risk signals such as behavior and transaction history, score, and approve/challenge/decline decision. | Ledger entries or merchant payouts. |
| **Merchant Settlement** | Merchant settlement schedule, gross and net amounts, fees, adjustments, and payout tracking to the merchant's bank account. | The customer's spendable balance or scan flow. |

1. **MDR** means **Merchant Discount Rate**: a fee charged to the merchant for processing a payment.
2. In a simplified example, a Rp100,000 eligible payment with a Rp500 processing fee contributes Rp99,500 before other adjustments.
3. The fee is illustrative, not a published QRIS tariff.
4. See [Bank Indonesia's QRIS guidance](https://www.bi.go.id/id/fungsi-utama/sistem-pembayaran/ritel/kanal-layanan/QRIS/default.aspx).

## Limits

1. A subdomain describes business work; a bounded context is a modeling decision.
2. The two aren't automatically 1:1.
3. Nor does every context need its own deployable service: a modular monolith can preserve these boundaries.
4. The four contexts here illustrate a payment slice, not every capability in the wallet.

5. **Recall:** If Support asks why a merchant hasn't been paid, which context owns the answer, and which one owns the original payment status?

[Source: Khononov, chapter 3](https://www.oreilly.com/library/view/learning-domain-driven-design/9781098100124/ch03.html)

## Related knowledge

1. [[#M12 W2 D13 - Ubiquitous language|Ubiquitous language]]
2. [[#M12 W2 D13 - Context mapping|Context mapping]]
3. [[#M12 W4 D26 - Database transactions and conditional debit|Database transactions and conditional debit]]

# M12 W2 D13 - Context mapping

#ddd/context-mapping

## Idea

1. Once models have boundaries, map how they work together.
2. For each link, name the upstream provider, downstream consumer, contract, and owner of any translation.
3. The dependency matters more than the choice of protocol.

## Example: contracts around a payment

| Upstream publishes or serves | Downstream depends on it | What crosses, and why |
| --- | --- | --- |
| **Wallet Ledger** | **Payments / Refunds** | A narrow money-movement API. If several teams consume it, the Ledger team can own a versioned gRPC contract and enforce posting rules and idempotency. Consumers don't write its tables. |
| **Risk & Fraud** | **Payments** | An explicit decision (approve/challenge/decline) with a decision reference. Scoring details stay in Risk. |
| **Payments** | **Merchant Settlement** | A published event for an eligible captured payment, with identifiers and amount. Settlement applies its own fees and eligibility rules; it doesn't share the Payments database. |
| **Legacy bank gateway** | **Merchant Settlement** | A downstream **Anti-Corruption Layer (ACL)** translates provider XML, codes, and awkward state conventions into settlement-owned concepts. For instance, “received for processing” must not become “payout completed.” |

1. When multiple teams consume the Ledger, centralize the **ownership of the contract and money invariants**.
2. Do not centralize every workflow in one service.
3. Agree on compatibility, retries, and error meanings up front.

## Limits

1. gRPC is one option for synchronous calls, not a DDD requirement.
2. Events can be a better fit when the consumer can act later, but then you must account for duplicates, delays, and reconciliation.
3. Add an ACL when there is a real mismatch in meanings, not merely because the transport is XML.

4. **Recall:** If a gateway switches from XML to JSON but still conflates “accepted” and “completed,” do you still need the ACL?

[Source: Khononov, chapter 4](https://www.oreilly.com/library/view/learning-domain-driven-design/9781098100124/ch04.html)

## Reading source

1. Vlad Khononov, [*Learning Domain-Driven Design*, Strategic Design](https://www.oreilly.com/library/view/learning-domain-driven-design/9781098100124/part01.html), O’Reilly, chapters 1–4.

## Related knowledge

1. [[#M12 W2 D13 - Bounded contexts|Bounded contexts]]
2. [[#M12 W4 D26 - Ambiguous outcomes and idempotency|Ambiguous outcomes and idempotency]]

# M12 W2 D13 - Backpressure

**Updated:** 2026-12-26

1. **Idea:** Signal to upstream producers that downstream cannot keep up.
2. **Example:** 1,200 jobs arrive per second; workers complete 1,000. The backlog grows by 200 jobs per second.
3. **Handling:**
   1. Bound the queue and measure the age of the oldest job.
   2. Slow the producer when capacity runs low.
   3. If the producer cannot slow down, explicitly reject, defer, or degrade work.
4. **Limit:** A larger queue absorbs a short burst, not a sustained capacity gap.

## Related knowledge

1. [[#M12 W4 D26 - Downstream saturation|Downstream saturation]]
2. [[#M12 W4 D26 - Rate limiting and admission control|Rate limiting and admission control]]
3. [[#M12 W4 D26 - Retry amplification|Retry amplification]]

# M12 W4 D26 - Downstream saturation

1. **Symptom:** Worker CPU is low, but queue age and database latency are rising. Workers may be waiting for a dependency rather than doing CPU-intensive work.
2. **Example:** Scaling four workers to eight when PostgreSQL is already saturated can worsen contention without increasing throughput.
3. **Handling:**
   1. Limit concurrent queries and investigate slow queries or lock waits.
   2. Measure active connections, pool wait time, database CPU and I/O before increasing the pool size.
   3. Optimize the bottleneck or increase the dependency's capacity when justified.
4. **Limit:** A connection pool is a capacity boundary, not an automatic throughput improvement. Sustained overload requires reducing admitted work or increasing capacity.

## Related knowledge

1. [[#M12 W2 D13 - Backpressure|Backpressure]]
2. [[#M12 W4 D26 - Rate limiting and admission control|Rate limiting and admission control]]
3. [[#M12 W4 D26 - Database transactions and conditional debit|Database transactions and conditional debit]]

# M12 W4 D26 - Rate limiting and admission control

1. **Rate limiting:** Bounds accepted work per unit of time.
2. **Admission control:** Decides which work may enter when capacity is limited.
3. **Backpressure:** Communicates downstream capacity constraints so upstream can slow down.
4. **Example:** Keep checkout available and defer expensive background reports during overload.
5. **Distinction:** A service-level objective defines desired reliability or latency; request priority is a separate policy informed by those objectives.

## Related knowledge

1. [[#M12 W2 D13 - Backpressure|Backpressure]]
2. [[#M12 W4 D26 - Downstream saturation|Downstream saturation]]
3. [[#M12 W4 D26 - Retry amplification|Retry amplification]]

# M12 W4 D26 - Retry amplification

1. **Problem:** Retries add traffic. One original request and three retries create up to four attempts.
2. **Failure mode:** Overloaded dependencies can suffer a feedback loop where immediate retries make an outage worse.
3. **Handling:**
   1. Exponential backoff increases the delay between attempts.
   2. Jitter spreads retry times across clients to prevent a thundering herd.
   3. Bound attempts and total time.
   4. Retry only when the operation can safely be repeated.
4. **Related:** [[#M12 W2 D13 - Backpressure|Backpressure]] controls how work reaches a capacity boundary.

## Related knowledge

1. [[#M12 W2 D13 - Backpressure|Backpressure]]
2. [[#M12 W4 D26 - Ambiguous outcomes and idempotency|Ambiguous outcomes and idempotency]]

# M12 W4 D26 - Ambiguous outcomes and idempotency

1. **Problem:** A timeout does not establish that an operation failed.
2. **Example:** A payment service commits the transaction but its response is lost. The caller does not know whether the payment happened.
3. **Handling:**
   1. Use the same idempotency key for retries of one logical operation.
   2. If the operation already succeeded, return its recorded result rather than applying the business effect again.
   3. Persist the result consistently with the business effect.
4. **Limits:**
   1. Two payments with the same amount can be different logical operations.
   2. A separate check for a missing key is insufficient when two workers race.
5. **Related:** [[#M12 W2 D13 - Context mapping|Contracts across bounded contexts]].

## Related knowledge

1. [[#M12 W4 D26 - Retry amplification|Retry amplification]]
2. [[#M12 W4 D26 - Database transactions and conditional debit|Database transactions and conditional debit]]
3. [[#M12 W2 D13 - Context mapping|Context mapping]]

# M12 W4 D26 - Database transactions and conditional debit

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
5. **Related:** [[#M12 W2 D13 - Bounded contexts|Ledger ownership and bounded contexts]] and [[#M12 W4 D26 - Ambiguous outcomes and idempotency|Idempotency]].

## Related knowledge

1. [[#M12 W4 D26 - Ambiguous outcomes and idempotency|Ambiguous outcomes and idempotency]]
2. [[#M12 W2 D13 - Bounded contexts|Bounded contexts]]
3. [[#M12 W4 D26 - Downstream saturation|Downstream saturation]]
