# 100M/Min Rate Limiter — System Design

**Status:** Design proposal for assessment  
**Scope:** Globally distributed API rate limiting at a stated peak of 100 million requests per minute  
**Audience:** Engineering, platform, security, and operations reviewers

> **Assumptions at a glance**
>
> | Confirmed facts | Planning assumptions used for examples | Unknown requirements |
> |---|---|---|
> | Stated target is 100M requests/minute; scope is a global API rate limiter; this is design documentation only. | Three regions; even split for base arithmetic; one limiter decision and one Redis script per request; two quota dimensions; illustrative active-key examples. | Burst shape/duration, region count and skew, latency and availability objectives, quota semantics, acceptable overshoot, active key cardinality/TTL, cloud and Redis deployment, cost ceiling, RTO/RPO. |
>
> Derived figures are assumptions-based examples, not measured performance or approved capacity.

## 1. Scope, assumptions, and requirements

### 1.1 Confirmed inputs

- The design target is an API rate limiter for a globally distributed service.
- The stated load is 100 million requests per minute (100M/min).
- This document is a design only; it contains no application implementation.
- There are no supplied workload traces, provider constraints, latency objectives, availability objectives, or quota policy details.

### 1.2 Explicit planning assumptions

The calculations below use a three-region example, with traffic evenly split unless otherwise stated. This is a planning model, not a confirmed deployment requirement. The rate is treated as a sustained peak for arithmetic; a burst envelope must be supplied separately. One API request is assumed to make one logical decision and, in the base case, to check two quota dimensions (for example, account and API key). One atomic Redis script is assumed to update/check both dimensions. These assumptions must be replaced with measured or product-specified values before procurement or capacity commitment.

Memory examples later use low/base/high active-key scenarios. Per-key bytes are illustrative placeholders only; actual Redis memory depends on encoding, key lengths, allocator, version, and deployment and must be measured. These figures are not production capacity recommendations.

### 1.3 Functional requirements

1. Associate each request with authenticated quota subjects and applicable versioned policies.
2. Evaluate one or more dimensions (such as tenant, credential, user, IP, route, and weighted cost) and return allow or deny.
3. Support burst-tolerant rate policies and standard throttling responses with retry guidance. Expose remaining/reset values only where their semantics are well-defined.
4. Support policy validation, staged rollout, rollback, audit, and bounded propagation time once that objective is agreed.
5. Provide controlled degraded behavior when the limiter or counter store is impaired.
6. Prevent duplicate charging on bounded retries, using request identity or an explicitly accepted at-least-once accounting model.

### 1.4 Non-functional requirements to ratify

Targets are intentionally not fabricated. Product and platform owners must set: added p50/p99 latency budget; availability SLO; maximum quota overshoot; regional recovery time and data-loss objectives; maximum burst and duration; policy propagation objective; and cost ceiling. The service must be horizontally scalable, regionally isolated, observable, secure, and capable of operating under defined dependency failures.

### 1.5 Out of scope

Application business logic, API implementation, identity-provider design, client SDK implementation, and a claim of a particular cloud provider or Redis product are out of scope. Queue-based shaping is discussed but is not the default for synchronous API calls.

## 2. Architecture and request flow

### 2.1 System context

```mermaid
flowchart LR
  C[API clients] --> D[Global DNS / traffic manager]
  D --> G1[Regional API gateway: Region A]
  D --> G2[Regional API gateway: Region B]
  D --> G3[Regional API gateway: Region C]
  G1 --> L1[Regional limiter workers]
  G2 --> L2[Regional limiter workers]
  G3 --> L3[Regional limiter workers]
  L1 --> R1[(Redis cluster A)]
  L2 --> R2[(Redis cluster B)]
  L3 --> R3[(Redis cluster C)]
  P[Policy control plane] -->|versioned async distribution| G1
  P --> G2
  P --> G3
  G1 --> S[Upstream API services]
  G2 --> S
  G3 --> S
  G3 --> O[Metrics / logs / traces]
  G1 --> O
  G2 --> O
  L1 --> O
  L2 --> O
  L3 --> O
```

### 2.2 Regional deployment

```mermaid
flowchart TB
  U[Users] --> GTM[Global traffic management and health routing]
  subgraph A[Region A: independent failure domain]
    ALBA[Regional load balancer] --> GA[Gateway fleet]
    GA --> LA[Limiter fleet]
    LA --> RA[(Redis Cluster A: shards and replicas)]
    GA --> UA[Regional upstream services]
  end
  subgraph B[Region B: independent failure domain]
    ALBB[Regional load balancer] --> GB[Gateway fleet]
    GB --> LB[Limiter fleet]
    LB --> RB[(Redis Cluster B: shards and replicas)]
    GB --> UB[Regional upstream services]
  end
  subgraph C[Region C: independent failure domain]
    ALBC[Regional load balancer] --> GC[Gateway fleet]
    GC --> LC[Limiter fleet]
    LC --> RC[(Redis Cluster C: shards and replicas)]
    GC --> UC[Regional upstream services]
  end
  GTM --> ALBA
  GTM --> ALBB
  GTM --> ALBC
  CP[Durable policy control plane] -. versioned policy .-> GA
  CP -. versioned policy .-> GB
  CP -. versioned policy .-> GC
```

Each region owns its fast-path counter state. Policy data is distributed asynchronously from a durable control plane. Regional counter independence avoids cross-region synchronous calls on every request, at the cost of bounded global quota overshoot or the need to preallocate regional budgets. Redis replicas improve regional availability but do not make writes globally atomic or eliminate loss of acknowledged recent state during some failovers.

**Redis Cluster atomicity and hash slots:** Redis Cluster divides keys among shards using hash slots. A script or transaction that touches multiple keys is generally restricted to keys in the same slot. Account and API-key buckets therefore cannot be assumed to update atomically if they hash to different shards. A shared hash tag can place related keys together, for example `acct:{account-42}:bucket` and `key:{account-42}:key-9:bucket`, so one script can check both. The trade-off is concentration: traffic for that account is pinned to one shard, which can create a hot shard and reduce distribution. If keys stay on separate slots, use another design and document that cross-key all-or-nothing updates are unavailable. Verify exact scripting constraints for the selected Redis-compatible deployment.

### 2.3 Component responsibilities and major decisions

| Component | Responsibility | Decision and trade-off |
|---|---|---|
| Global traffic manager | Route to healthy regions, honor residency and capacity constraints | Global routing supports regional recovery; health convergence and DNS/client caching mean failover is not instantaneous. |
| Regional load balancer | Distribute traffic, health-check gateway targets, enforce connection limits | Keeps unhealthy instances out; it cannot protect a saturated downstream datastore by itself. |
| API gateway | Authenticate/validate identity, derive trusted quota IDs, enforce allow/deny, forward accepted requests | Enforcement at gateway avoids application duplication. A separate limiter gives independent scaling and isolation but adds a network hop; embedding logic reduces hops but couples releases and resource contention. Proposed choice: gateway calls a regional limiter service initially, subject to latency validation. |
| Limiter service | Resolve cached policy, compute costs, atomically check/update counters, return decision | Separately scalable and language-neutral; adds service and network failure modes. Use bounded timeouts and no unbounded retries. |
| Regional Redis | Store short-lived bucket/counter state | Fast shared regional state, but memory, hot keys, failover write loss, and shard operations require explicit handling. |
| Policy control plane | Validate, version, audit, stage, distribute and roll back policy | Durable, off the request path. Gateways retain last-known-good policy; stale-policy age is observable. |
| Observability | Aggregate service health and sampled diagnostics | Avoid per-subject metric labels to control cardinality and protect privacy. |

### 2.4 End-to-end request flow

```mermaid
sequenceDiagram
  participant C as Client
  participant D as Global routing
  participant G as Regional gateway
  participant L as Regional limiter
  participant R as Regional Redis
  participant A as API service
  C->>D: HTTPS request
  D->>G: Route to healthy region
  G->>G: Authenticate and derive trusted quota subjects
  G->>L: Check(policy version, subjects, cost, request ID)
  L->>R: Atomic script checks all dimensions and updates if allowed
  R-->>L: Allow/deny, remaining, reset
  L-->>G: Decision
  alt Redis decision returned: allowed
    G->>A: Forward request
    A-->>G: API response
    G-->>C: Response plus applicable quota headers
  else Redis decision returned: throttled
    G-->>C: 429 with Retry-After and stable error body
  else Redis timeout/error
    L-->>G: Dependency failure within bounded timeout
    G->>G: Apply policy-class fallback
    G-->>C: Forward if allowed, otherwise controlled error
  end
```

Example allowed request: a valid account and credential each have budget; the script verifies both and consumes cost 1 atomically, then the gateway forwards the request. Example denied request: the account bucket is empty; neither dimension is consumed (the script must check all dimensions before changing any), and the gateway returns 429 with retry guidance. Example store timeout: after the configured short timeout, the gateway applies the selected policy-class fallback (local emergency budget, fail-open, or fail-closed), emits a decision reason, and does not blindly retry the charge. Request IDs can support deduplication if the chosen state design and retention make that worthwhile; this has extra memory/write cost and is not assumed in capacity numbers.

**Worked token-bucket request (illustrative):** Account bucket A has capacity 10, refill 1 token/s, and 6 tokens; API-key bucket K has capacity 5, refill 0.5 token/s, and 2 tokens. A cost-1 request is allowed only if both have at least 1 token. The atomic decision changes A: 6→5 and K: 2→1, then forwards. If K instead has 0.4 tokens, the request is denied and neither is decremented: A stays at 6 and K at 0.4. This all-or-nothing result depends on both keys being script-accessible in the same slot or another coordination design.

## 3. Rate-limiting algorithm comparison

| Algorithm | Practical behavior | Boundary/burst behavior | State and cost | Distributed implications | Fit |
|---|---|---|---|---|---|
| Fixed window | Permit 100 calls in each clock-aligned minute. | A client can make 100 just before and 100 just after the boundary. | One integer per subject/window; low cost. | Easy atomic increment; synchronized boundaries can create load spikes. | Simple coarse quotas where boundary burst is acceptable. |
| Sliding log | Store timestamps for each accepted call; count timestamps in the last minute. | Accurate rolling window; no fixed-boundary double burst. | O(requests in window) timestamps and cleanup; expensive at high rates. | Many writes and larger state; impractical as the general default at this scale. |
| Sliding-window counter | Combine current and previous fixed-window counts weighted by elapsed fraction. | Smooth approximation; may differ from exact rolling count near transitions. | Small constant state, commonly two counts. | Efficient atomic update; clock/window alignment and approximation must be understood. | Useful when approximate rolling semantics are required. |
| Token bucket | Bucket capacity 120 tokens, refill 2 tokens/s; each request costs 1. | Allows a burst up to 120, then sustains about 2/s. | Tokens plus last-refill time per subject; constant state. | Atomic read/refill/consume script. Regional independent buckets multiply allowed burst/rate unless budgets are partitioned. | Recommended default for burst-tolerant API limits. |
| Leaky bucket / paced queue | A 10/s drain smooths a burst by queueing or rejecting excess. | Smooth output, but can introduce delay and queue growth. | Queue or virtual-time state. | Coordination and bounded queue management required. | Better for asynchronous work shaping than synchronous gateway requests. |

For a token bucket with capacity B and refill rate r, elapsed time Δt refills `min(B, tokens + r × Δt)`; a request costing c is allowed if tokens ≥ c, then c is deducted. The state transition must be atomic. A bucket with B=120 and r=2 tokens/s permits an initially full burst of 120 and then approximately 2 requests/s; this is an illustrative policy, not a workload requirement.

After an initially full 120-token bucket admits a burst of 120 cost-1 requests, it is empty. After 10 seconds without traffic it has 20 tokens and can immediately admit 20 more, while continuing to refill at 2/s. Burst capacity and sustained refill are distinct.

For a two-window sliding counter, let `C` be the current-window count, `P` the previous-window count, and `e` the elapsed fraction of the current window (0≤e≤1). Estimate the rolling count as `C + P × (1 − e)`. For C=40, P=80, and e=0.25, the estimate is `40 + 80×0.75 = 100`. This assumes prior-window requests were evenly distributed, so it is an approximation rather than an exact rolling count.

**Proposed decision:** token bucket for the general synchronous API case; sliding-window counters where product semantics require a rolling-window approximation; fixed window only for coarse low-cost quotas. Do not use a global sliding log on every request at the target scale without evidence that exactness is necessary and capacity-tested. For a hard global quota, choose an explicit coordination approach: (a) synchronous global authority with higher cross-region latency and partition unavailability, or (b) allocated regional sub-budgets with bounded utilization loss and controlled overshoot during reallocation. The default proposal is regional enforcement with allocated budgets for selected hard quotas and best-effort aggregate enforcement otherwise. “Hard” must be defined as a numerical overshoot bound.

**Three-region quota example (illustrative 900 requests/minute):** Independent regional buckets each configured for the full 900/min can collectively admit up to 2,700/min, an overshoot of 1,800, if all three are used. Allocating 300/min to each region bounds their combined budget to 900/min while allocations remain valid, but a quiet region's unused share is stranded. Reallocation needs leases/epochs that prevent an old region from spending after its budget has moved. During a coordinator partition, regions must either stop spending after lease expiry (safety, reduced availability) or keep spending (availability, possible overshoot). Regional burst capacities also need to sum to the intended global burst allowance.

## 4. Capacity and Redis memory model

### 4.1 Request and operation rates

Confirmed input: 100,000,000 requests/minute. Arithmetic conversion:

`100,000,000 / 60 = 1,666,667 requests/second` globally (rounded).

With three equally loaded regions: `1,666,667 / 3 = 555,556 requests/second/region`. This is not a safe failover capacity: if one of three regions fails and its traffic is evenly redistributed to two, survivors each need `1,666,667 / 2 = 833,334 requests/second`, before burst headroom. If the traffic is skewed, the required capacity is higher in the most-loaded survivor.

Base operation model: one limiter decision and one atomic Redis script per request, checking two dimensions in that script, if keys can be handled in one slot. Thus base Redis script rate is 1.667M/s globally and 556k/s/region under even split. If d separate operations are required per request, rate is `1.667M × d`. Here q means the fraction of original requests that each incur exactly one additional attempt; only under that restricted model is attempted rate `base × (1+q)`. Repeated retries and overload feedback are excluded: timeouts cause retries, retries add load, and added load causes more timeouts, potentially creating a retry storm. Use bounded retries, jitter, circuit breaking, and admission control; an ambiguous state-changing timeout should not be blindly retried.

Illustrative burst sensitivity: if instantaneous traffic is 2× or 3× the stated rate, the global request and script rates are respectively 3.33M/s or 5.00M/s under the same one-script model. These multipliers are sensitivity points, not asserted burst characteristics. A per-region independent fleet must be sized to its actual regional peak and the chosen failover scenario, not average split.

### 4.2 Redis key and memory calculation

Illustrative active-key sensitivity: assume 400 bytes per logical key (200 bytes payload plus 200 bytes placeholder overhead). Low: 10M global regional keys; base: 60M; high: 180M. One interpretation of base is 10M active subjects × two dimensions × three regions, but actual dimensions can differ in cardinality and activity.

Illustrative bytes per logical key:

- Key and encoded value: 200 bytes (assumption).
- Redis object, allocator, and metadata overhead: 200 bytes (placeholder assumption, validate by measurement).
- Total primary logical memory: 400 bytes/key.

| Scenario | Active keys (illustrative) | Primary at 400 B/key | One full replica | With 30% headroom sensitivity |
|---|---:|---:|---:|---:|
| Low | 10M | 4 GB (≈3.7 GiB) | 8 GB | 10.4 GB |
| Base | 60M | 24 GB (≈22.4 GiB) | 48 GB | 62.4 GB |
| High | 180M | 72 GB (≈67.1 GiB) | 144 GB | 187.2 GB |

All figures are illustrative arithmetic, not production capacity recommendations, shard counts, or measured Redis footprints. The 30% multiplier is an arbitrary sensitivity point, not a justified sufficient reserve. Fragmentation, buffers, resharding, persistence, and service overhead may require more. Measure representative state on the selected deployment.

Token bucket values may be compact, while key strings, hash structures, object headers, allocator rounding, expiry metadata, and replication can dominate. Measure representative keys and values using the target version/configuration, then multiply by measured active cardinality and replica count. Set memory alerts below eviction onset; eviction of live limiter keys changes enforcement semantics. Prefer explicit expiry and a no-eviction policy if the chosen Redis service supports it, with capacity alarms and a defined degraded path.

### 4.3 Sharding, hot keys, and capacity validation

Hash quota keys across shards; keep all dimensions that must be updated atomically in a compatible hash slot (for Redis Cluster, use a hash tag), while recognizing this can concentrate a large tenant on one shard. A single very hot subject is inherently serialized if strict per-subject accounting is required. Local token allocations can spread work but introduce bounded overshoot. Do not split a hot key without specifying the overshoot contract.

No shard count, node count, or per-node throughput is asserted. The next engineering phase should benchmark representative token-bucket scripts, key distributions, pipelining, replication/failover settings, payload sizes, and realistic p99 latency on the selected service. Test normal, burst, hot-key, failover, and resharding workloads. Record environment and methodology; do not extrapolate blindly from a vendor headline figure.

### 4.4 Illustrative latency budget (for validation)

This is a decomposition to frame later measurement, not an approved SLO or benchmark: gateway identity/policy work 1–3 ms; gateway-to-limiter hop 1–5 ms; limiter-to-Redis operation 1–5 ms; internal processing/serialization 1–2 ms. The illustrative added path sums to roughly 4–15 ms before queueing and network variance. Tail latency can be materially higher during congestion or failover. Validate end-to-end in the chosen environment; these values are placeholders, not provider capability claims.

## 5. Failure, recovery, security, and operations

### 5.1 Regional failure scenarios

| Scenario | Detection and response | Enforcement and client effect | Recovery concern |
|---|---|---|---|
| Single Redis shard unavailable | Cluster health and command-error alerts; client timeout bounded; failover to replica if supported | Requests to affected keys use policy-class fallback. Some recent writes may be lost; retries are bounded and not assumed exactly-once. | Example: a primary records a token deduction and acknowledges it to the limiter, then fails before the replica receives it. After promotion the bucket may show one extra token, so a later request can be allowed. Exact behavior depends on selected replication/failover semantics. Verify recovery/reshard and restore traffic gradually. |
| Regional Redis cluster unavailable | Regional limiter health fails; gateway uses fallback; global manager may drain region if broader region health is bad | Fail-open preserves API availability but weakens quota/abuse control; fail-closed protects quota but rejects legitimate traffic. Use per-policy risk classification. | Do not immediately replay stale counters as truth. Rewarm or reset ephemeral state under documented overshoot policy. |
| Complete region loss | Health routing removes region; traffic moves to surviving regions | Survivors face increased load; independent counters can permit extra aggregate quota. Capacity must cover failover traffic plus headroom. | Rebalance traffic only as survivors demonstrate health. Rejoin region with fresh state and current policy. |
| Global routing/control-plane failure | Existing regional traffic continues where possible; gateways retain last-known-good policy | New policy rollout pauses; stale policy age is surfaced. A routing failure can prevent new sessions from reaching healthy regions. | Restore control plane/routing separately; reconcile policy versions and audit state. |
| Policy service unavailable | Gateways and limiter retain validated cached policy | Continue until a defined staleness ceiling; after that, apply policy-class fallback. | Restore durable policy source, verify versions, then resume staged distribution. |
| Counters lost/stale on recovery | Detect reset/failover and mark state epoch if supported | Temporary over-allowance or over-denial depends on reconstruction choice; do not claim exact quota continuity. | Reinitialize token state conservatively or accept a documented bounded reset window; measure impact and communicate via operations. |

For failover capacity, the equal three-region example implies survivors each rise from ~556k/s to ~833k/s with one regional loss. The global limiter state remains region-local in the default design, so quota overshoot is not automatically bounded to zero. For strict quotas, preallocated regional sub-budgets can bound aggregate issuance while wasting unused capacity in quiet regions. Reallocation needs coordination and a timeout/lease model; during a partition, safety and availability cannot both be guaranteed for a single global counter.

**Combined region failure and burst scenario:** Starting at 100M/min (1.667M/s), suppose a 2× instantaneous burst coincides with loss of one of three evenly loaded regions. Global offered load is about 3.333M/s; if evenly redistributed, each survivor receives about 1.667M/s, three times its normal 556k/s average. This is sensitivity arithmetic, not a claimed burst profile. If survivors lack that headroom, queueing and retries can amplify overload. The design needs bounded admission/fallback and must only route into verified capacity. No capacity conclusion is possible without burst duration, skew, upstream limits, and testing.

### 5.2 Failure policy and recovery objectives

Define per policy class: fail-open or fail-closed, maximum fallback duration, local emergency budget, accepted overshoot, and client error mapping. Low-risk public read endpoints may favor availability; abuse-sensitive or costly operations may favor fail-closed or a small local allowance. This is a product/security decision, not a universal default.

Durable policy/configuration and audit records need backup, tested restore, and explicit RPO/RTO. Short-lived counters are ephemeral and generally need not be backed up; recovery semantics instead define how quota is re-established. Numeric RPO/RTO targets remain open pending SLO approval.

### 5.3 Security and monitoring

- Derive quota identity from authenticated claims or trusted gateway context; reject untrusted client-supplied identity headers. Canonicalize identifiers and protect against spoofing and normalization collisions.
- Use least-privilege credentials, network isolation, encrypted transport, managed secret rotation, and restricted administrative access where supported by the selected platform.
- Version and audit policy updates, emergency overrides, and access to diagnostic data.
- Avoid logging raw API keys or high-cardinality subject identifiers. Use keyed hashes or sampled, access-controlled diagnostics where investigation requires correlation.
- Protect against key enumeration, deliberate hot-key load, oversized policy fanout, and retry storms through admission controls and bounded work.
- Monitor decision rate, allow/deny/fallback outcomes, limiter latency/errors, Redis command latency/errors/memory/connections/failovers, gateway saturation, retry rates, region balance, policy age, and rollout status. Use aggregate labels; keep subject-level detail out of routine metric labels.
- Alert thresholds must be tied to approved SLOs and tested runbooks, not arbitrary universal values.

## 6. Design decisions and trade-offs

| Decision | Proposal | Benefit | Cost / risk | Revisit when |
|---|---|---|---|---|
| Fast-path state locality | Regional Redis, no synchronous cross-region call for ordinary quotas | Low-latency regional path and failure isolation | Global quota is approximate unless budgeted; regional state may diverge | Requirements demand a numerical strict-global bound |
| General algorithm | Token bucket | Natural burst allowance and constant per-key state | Requires clear refill/burst semantics; distributed copies multiply allowance | Product needs exact rolling-window semantics |
| Counter update | Atomic script checks all dimensions before changing any | Avoid partial consumption and race-prone read/write logic | Script cost and hot key serialization; deployment-specific testing required | A datastore offers a better measured atomic primitive |
| Policy path | Durable asynchronous control plane plus last-known-good regional cache | Keeps policy dependency off request path | Stale policy during outage; rollout consistency is eventual | Policy changes require immediate global effect |
| Limiter placement | Separate regional limiter service called by gateway | Independent scale and blast-radius control | Extra hop and service failure domain | Latency testing shows gateway-local enforcement is necessary |
| Failure behavior | Per-policy fallback, not one global fail-open/closed rule | Aligns availability and abuse risk | More policy and operational complexity | Product owners standardize risk classes |
| Exact global quota | Regional budget leases for selected classes; best-effort otherwise | Bounded usage without per-request global coordination | Budget underuse, lease management, partition trade-offs | Strictness/latency/cost targets change |
| Redis data durability | Treat counters as ephemeral; persist policies and audit separately | Avoids expensive backup assumptions for short windows | Failover may reset recent quota usage | Business semantics require continuity of counters |

## 7. Open assumptions, decisions, and review checklist

### Confirmed

- Target headline rate: 100M requests/minute.
- The artifact is a design document, not implementation code.
- No benchmark results are available or claimed.

### Proposed decisions in this design

- Regional request handling with regional Redis state.
- Token bucket as the general algorithm, with alternatives for specific semantics.
- Atomic multi-dimension checks and updates.
- Durable asynchronous policy distribution with last-known-good caching.
- Per-policy-class dependency fallback.
- Strict global quotas only where a numerical overshoot contract justifies regional budget coordination.

### Open questions before implementation or committed capacity

1. Is 100M/min sustained, and what are the sub-second/second burst envelope and duration?
2. How many regions, what traffic split/skew, and what regional failover target are required?
3. What are the latency, availability, maximum overshoot, policy propagation, RTO, and RPO objectives?
4. Which identities and dimensions are limited, how many dimensions are checked per request, and what is active key cardinality/TTL?
5. Which endpoints need hard global quotas, weighted cost, concurrency caps, or exact rolling windows?
6. What are the required client response headers and retry semantics?
7. Which cloud, API gateway, Redis service/version/topology, residency rules, and cost ceiling apply?
8. What fail-open/fail-closed policy is acceptable for each API risk class?
9. Is per-request deduplication required to make retries idempotent, and what storage cost/retention is acceptable?

### Review checklist

- [x] System context, regional deployment, and request-flow Mermaid diagrams included.
- [x] End-to-end allowed, denied, and dependency-failure examples included.
- [x] Algorithms compared with practical behavior and trade-offs.
- [x] Capacity and Redis memory arithmetic shown with explicit assumptions.
- [x] Regional failure and recovery scenarios included.
- [x] Assumptions, estimates, and confirmed inputs distinguished.
- [x] Major architectural decisions explained with benefits and costs.
- [x] No application implementation code or unverified benchmark claims included.

**Assessment caveat:** The plan is technically suitable as a reviewable architecture proposal, but production sizing remains conditional on the open workload inputs and representative load/failover testing. In particular, Redis throughput and memory overhead must be validated for the selected deployment rather than inferred from this arithmetic model.
