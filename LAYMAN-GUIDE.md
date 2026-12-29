# Layman Guide: Service Mesh and Tenant Isolation

## Why this exists (the one-minute version)

Running one platform for many teams or customers — **multi-tenancy** — is
far cheaper than running a separate platform for each. But sharing creates
a fairness and safety problem: one tenant's traffic spike, bug or runaway
job can slow everyone else down. That is the **noisy neighbour** problem,
and it is the main reason shared platforms fail their customers' trust.

Two families of tools address it:

- **Tenant isolation:** quotas, fair sharing and dedicated pools that cap
  how much of the shared platform any one tenant can consume.
- **Service mesh:** a small proxy (a "sidecar") placed beside every
  service that handles identity, encryption, retries, circuit breaking,
  traffic splitting and telemetry consistently, instead of every team
  re-implementing those rules inside their own code.

Restaurant picture: a cook is a pod, a kitchen is a node, Kubernetes is
the manager. Four restaurant brands share one food-court kitchen. A
service mesh is a trained waiter beside every cook, checking staff badges
on every order and counting plates. A quota is "your stall may use at
most six burners, however long your queue is." A circuit breaker is "that
oven is broken — stop sending it orders for five minutes." The noisy
neighbour is the stall that goes viral on television and grabs every
burner while innocent customers at other stalls wait five times longer.

## The ideas, one by one

**Queueing collapse.** Latency does not degrade gently. At 50% utilisation
response time roughly doubles; at 90% it is about ten times worse; past
roughly 95% queues effectively never drain. This is why a platform feels
fine on Monday and melts on Tuesday with only slightly more traffic, and
why isolation must act *before* saturation, not after.

**Quotas (rate limiting).** Cap each tenant's admitted request rate. In
this simulator, when `growth-campaign` spiked 6x, quotas kept the worst
innocent tenant's p95 latency at 59 ms with 100% SLO attainment, by
throttling 1.66 million of the spiker's requests. The spiker suffers;
everyone else does not notice. That is the point.

**Fair sharing.** Split capacity by weight and redistribute spare
capacity. It throttled far less (183k requests) and kept everyone inside
SLO, but ran the platform hotter, so victim p95 was 168 ms — legal, but
closer to the edge.

**Dedicated pools.** Give each tenant a private slice. Victims were well
protected (72 ms p95), but idle capacity in one slice cannot help a busy
neighbour, so you pay for headroom four times over.

**The fairness trap.** With no isolation at all, Jain's fairness index was
a perfect 1.000 — because everyone suffered equally and nobody was
throttled — while innocent tenants breached their SLOs (76.7% attainment,
279 ms p95). Fairness of *suffering* is not the goal; protecting
promised service levels is.

**Circuit breaker.** When a downstream service is failing, continuing to
send it traffic wastes threads and connections on slow timeouts and
prevents its recovery. The breaker fails requests fast, locally, for a
cooldown, then probes cautiously. Here it cut traffic to a dead
downstream from 2.4 million to 1.5 million requests during a 15-minute
failure.

**Retry budgets.** Retries feel harmless and are not: at a 50% error rate
with three retries, load multiplies 1.875x, which can push a struggling
service into total collapse (a retry storm). A mesh-enforced retry budget
— retries capped at, say, 20% of original requests — bounds the damage
at 1.2x.

**Sidecar cost.** The waiter is not free: about 1.5 ms added latency per
request and roughly 7% of request CPU in this model, plus operational
complexity on every node. A mesh earns that cost when you need uniform
identity (mTLS), policy and telemetry across many services; for one small
service it is usually overkill.

## Where else this shows up (concrete examples)

- **SaaS platforms:** one enterprise customer's bulk import must not slow
  every other customer's dashboard; per-tenant quotas and fairness are
  contractual, not cosmetic.
- **Internal developer platforms:** dozens of product teams share
  Kubernetes clusters; namespace quotas, limit ranges and network
  policies stop one team's load test becoming another team's outage.
- **AI / GPU platforms:** teams share scarce GPUs; quotas, fair-share
  scheduling and preemption decide whose training job waits — the noisy
  neighbour problem with much more expensive burners.
- **Banking and payments:** payment traffic gets hard isolation from
  reporting and analytics workloads; mTLS identity between services is a
  regulatory expectation, not a nice-to-have.
- **Marketplaces and delivery apps:** a viral restaurant or a flash sale
  is a legitimate spike that must be absorbed or throttled gracefully
  without taking checkout down for everyone else.
- **Any microservices estate past ~10 services:** retries, timeouts,
  circuit breaking and canary releases implemented per-team drift into
  inconsistency; a mesh makes them one policy, observable in one place.

## When you need this — and when you do not

You need deliberate tenant isolation when: multiple customers or teams
share capacity, SLOs were promised, one tenant can plausibly spike or
misbehave, or a regulator requires separation. You need a service mesh
when: many services must authenticate to each other, traffic policy
(canary, retries, breakers) must be uniform, or you need per-service
telemetry without code changes everywhere.

Keep it simple when: there is one tenant, a handful of services, or the
team is small enough that library-level retries/timeouts and Kubernetes
resource limits already solve the real problem. A mesh adds moving parts
to every request path; adopting it for fashion is how platforms become
fragile. The professional judgement is matching the mechanism to the
blast radius you actually face.

## Interview scripts

### 30-second version

> "Multi-tenancy is cheap until one tenant spikes and becomes everyone's
> outage — the noisy neighbour problem. I built a simulator with four
> tenants on a shared platform, spiked one tenant six-fold, and compared
> no isolation, per-tenant quotas, weighted fair sharing and dedicated
> pools. Without isolation innocent tenants breached SLO at 279
> milliseconds p95; quotas held them at 59 milliseconds with full SLO
> attainment by throttling the spiker. I also modelled the service-mesh
> side: sidecar overhead, circuit breaking, and retry budgets, because
> retries at 50 percent errors multiply load 1.875 times without a cap."

### 2-minute version

> "The core physics is queueing: latency follows roughly base divided by
> one minus utilisation, so a platform is fine at 50 percent load, ten
> times slower at 90, and effectively collapsed past 95. That is why one
> tenant's spike hurts everyone sharing the pool.
>
> In my simulator, four tenants — checkout, search, a growth campaign and
> internal tools — share a 32-core platform doing about 4,000 requests a
> second. I spike the campaign tenant six-fold for twenty simulated
> minutes. With no isolation, checkout's p95 goes to about 279
> milliseconds and SLO attainment drops to roughly 77 percent, even
> though checkout did nothing wrong. Interestingly, fairness looks
> perfect in that mode, because everyone suffers equally — which taught
> me to measure victim SLO, not fairness alone.
>
> With per-tenant quotas enforced at the mesh or gateway, the spiker is
> throttled — about 1.66 million requests — and victims stay at 59
> milliseconds p95 with 100 percent SLO attainment. Weighted fair
> sharing throttles much less and is fairer, but runs hotter, so victim
> latency is 168 milliseconds. Dedicated pools protect victims at 72
> milliseconds but waste idle capacity. So the choice depends on the
> tenant tier: hard quotas or dedicated pools for critical tenants, fair
> sharing for the long tail.
>
> On the mesh side, the sidecar costs about 1.5 milliseconds and roughly
> 7 percent of request CPU, and buys uniform mTLS identity, telemetry
> and policy. Two policies matter most in incidents: circuit breaking,
> which in my model cut traffic to a failing downstream from 2.4 million
> to 1.5 million requests by failing fast, and retry budgets, because
> uncapped retries at 50 percent errors amplify load 1.875 times and can
> turn a partial failure into a total one. A 20 percent budget caps that
> at 1.2 times.
>
> My honest caveat: this is a queueing model, not Istio. Real isolation
> also needs namespace quotas, network policies and resource limits, and
> real quota values come from load testing, not from a simulator."

## What not to claim

- Do **not** claim you ran Istio, Linkerd or Envoy in production, or
  operated a multi-tenant platform at scale, unless you actually did.
  This project is a simulator and a design exercise.
- Do **not** present the latency, fairness or throttling numbers as
  measurements from a real system, or promise a tenant an SLO from them.
- Do **not** claim a service mesh alone provides tenant isolation; it
  does not isolate CPU or memory — that needs quotas, limits, network
  policies and scheduling controls working together.
- Safe, truthful framing: "I modelled noisy-neighbour behaviour and
  isolation trade-offs quantitatively, including mesh overhead, circuit
  breaking and retry budgets, and I can explain which mechanism fits
  which tenant tier and why." Depth on the trade-offs is the credible
  signal; invented production history is not.
