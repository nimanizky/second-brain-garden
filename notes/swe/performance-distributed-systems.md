---
type: mental-model
tags: [software-engineering, distributed-systems, performance]
---

# Distributed Systems: Performance and Load Management

## Backpressure

### Idea
When downstream cannot keep up, signal that upstream should slow down. A bigger queue can absorb a short burst, but it cannot fix a sustained capacity gap.

### When it helps
Use this model when request latency keeps rising even though workers are still processing jobs.

### Example
If 1,200 jobs arrive each second but workers can finish only 1,000, the backlog grows by roughly 200 jobs each second until conditions change. Bound the queue, watch the age of the oldest job, and decide what producers should do when the queue fills.

### Limits
Slowing a producer is only useful if it can actually slow down. If it cannot, choose explicitly which work to reject, defer, or degrade.

## Downstream saturation

Scaling producers cannot fix a saturated dependency. If worker CPU is low but queue age and database latency keep rising, the workers may be waiting rather than doing CPU-intensive work.

**Example:** Four workers send queries to a database that is already at capacity. Doubling to eight workers can increase contention and latency without improving throughput. Limit concurrent queries, measure the bottleneck, and improve the slow operation or increase the dependency's capacity when justified.

A connection pool is a capacity boundary, not a throughput knob. Evaluate active connections, pool wait time, database CPU and I/O, and slow queries before increasing its size. For persistent overload, make an explicit admission decision rather than letting queues grow indefinitely.

## Rate limiting and admission control

Rate limiting bounds the rate of accepted work. Admission control chooses whether a request may enter at all under capacity constraints; backpressure communicates capacity constraints upstream.

For example, during overload a service might continue accepting checkout requests and defer expensive background reports. Identify critical operations in advance. A service-level objective describes the desired reliability or latency; request priority is a separate policy that can use that objective.

## Related knowledge

- [[backend-distributed-reliability#Retry amplification|Retry amplification and jitter]]
- [[backend-database-transactions#Conditional debit|Conditional debit and database correctness]]
