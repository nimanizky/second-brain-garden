---
type: mental-model
tags: [software-engineering, distributed-systems, reliability, backend]
---

# Distributed Systems: Failure Handling and Reliability

## Retry amplification

A retry is additional load, not free fault tolerance. If one call fails and immediately triggers three retries, that original call can produce four attempts. When a dependency is overloaded, this feedback loop can worsen the outage.

Exponential backoff increases the delay between attempts; jitter spreads retry times across clients so they do not all retry together (the thundering herd problem). Bound both the number of attempts and the total time available. Retry only when the operation can safely be repeated.

Rate limiting and backpressure solve a different part of the problem: they control how quickly work enters or reaches a capacity boundary. See [[performance-distributed-systems#Backpressure|Backpressure]].

## Ambiguous outcomes

A timeout does not prove that an operation failed. A payment service may commit a transaction successfully and lose its response when the network disconnects. The caller cannot distinguish that case from a request that never arrived merely by observing the timeout.

Use a stable idempotency key for a logical operation, including its retries. If the operation has already succeeded, return the recorded result rather than applying the business effect a second time. Two separate payments with the same amount are not necessarily duplicates.

The recorded result and the business effect need a consistent persistence strategy. A standalone check for an absent key is insufficient when two workers can race; see [[backend-database-transactions|Database transactions]].

## Related knowledge

- [[performance-distributed-systems|Performance and load management]]
- [[backend-ddd-strategic-design#Context mapping|Contracts across bounded contexts]]
