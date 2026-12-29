# Service Mesh and Tenant Isolation — a simulator

## The story first: one food court, four restaurant brands

Imagine a food court. Each **cook is a pod**, each **kitchen is a node**,
and **Kubernetes is the manager** who assigns cooks to kitchens and hires
more during the rush.

Now put four different restaurant brands in that one shared kitchen:
Checkout (the busy burger counter), Search (the noodle bar), a
Growth Campaign stall that occasionally goes viral, and Internal Tools
(the staff canteen). They share burners, counters and cooks. That sharing
is **multi-tenancy** — one platform, many tenants, because running four
separate kitchens would waste money most of the day.

Sharing creates two problems, and this project is about both:

1. **The noisy neighbour.** One Friday, the Growth Campaign stall gets
   featured on television and its queue grows six-fold. Without rules, it
   grabs every burner. Checkout customers — who did nothing wrong — wait
   five times longer. One tenant's success becomes everyone's outage.
2. **Who talks to whom, and how?** Cooks shout orders across the kitchen.
   Anyone can shout. Nobody checks identity, nobody counts plates, and
   when one oven breaks, cooks keep sending it orders and re-shouting them
   louder (retries), making the pile-up worse.

The fixes, in restaurant language:

| Restaurant | Platform |
|---|---|
| A trained waiter standing beside every cook, checking staff badges, counting plates, timing every dish | **Service mesh sidecar proxy** (Envoy-style) |
| Badges checked on every single order, not just at the door | **mTLS / workload identity** (zero-trust networking) |
| "Your stall may use at most 6 burners, however long your queue is" | **Per-tenant quota / rate limiting** |
| Burners split in proportion to what each brand paid for, spare burners shared | **Fair sharing (weighted)** |
| Each brand gets its own locked section of kitchen | **Dedicated pools / hard isolation** |
| "That oven is broken — stop sending it orders for five minutes" | **Circuit breaker** |
| "Re-shout a failed order at most twice, and only a few re-shouts total" | **Retry policy with a retry budget** |
| New menu served to 5% of tables first | **Canary traffic splitting** |
| The waiter's own wages and the seconds he adds per dish | **Sidecar overhead** (CPU + latency) |

A service mesh does not make cooks faster. It makes the *rules* —
identity, quotas, retries, breakers, telemetry — consistent everywhere,
enforced by the waiter beside each cook instead of re-implemented (badly,
differently) inside every recipe. The price is real: extra latency on
every request and extra CPU on every node. This simulator puts numbers on
both sides of that trade.

## What this project does

An original, dependency-free Python simulator (standard library only):

- **Queueing latency** — the classic `base / (1 - utilisation)` curve:
  fine at 50% load, ~10x latency at 90%, collapse past ~95%. This one
  curve explains most "it was fast yesterday" incidents.
- **Noisy-neighbour experiment** — four tenants on a 32-core,
  4,000 requests/second platform; `growth-campaign` spikes 6x for
  20 simulated minutes under four isolation modes.
- **Fairness and SLOs** — per-tenant p50/p95 latency, SLO attainment,
  served vs throttled requests, and Jain's fairness index.
- **Circuit breaker** — a downstream fails for 15 minutes; compare
  hammering it versus failing fast and probing cautiously.
- **Retry amplification** — at 50% errors with 3 retries, load multiplies
  by **1.875x**; a 20% retry budget caps it at **1.2x**.

## Headline results (from `outputs/metrics.json`)

Worst *innocent* tenant (everyone except the spiker) during the 6x spike:

| Isolation mode | Worst victim p95 | Victim SLO attainment | Spiker requests throttled | Fairness |
|---|---:|---:|---:|---:|
| None (shared, no rules) | 279 ms | 76.7% | 0 | 1.000 |
| Per-tenant quota | **59 ms** | **100%** | 1,660,515 | 0.926 |
| Weighted fair sharing | 168 ms | 100% | 183,513 | 0.999 |
| Dedicated pools | 72 ms | 100% | 1,460,515 | 0.944 |

Read the fairness column carefully — it is the trap. With no isolation,
fairness is a perfect 1.000 because *everyone suffers equally* and nobody
is throttled; the victims still breach their SLOs. Quotas look "unfair"
to the spiker precisely because protecting everyone else is the point.
Fair sharing throttles least and keeps everyone inside SLO, but lets
utilisation run hotter, so victim latency (168 ms) is worse than under
hard quotas (59 ms). Dedicated pools protect victims well but waste idle
capacity that neighbours cannot borrow. There is no free mode — there is
only choosing which cost you prefer, per tenant tier.

Circuit breaker: during a 15-minute downstream failure, the breaker cut
requests sent to the dead downstream from 2,400,000 to 1,500,000, failing
900,000 fast locally instead of letting them time out slowly and hold
connections. The sidecar itself costs 1.5 ms per request and about 7% of
request CPU in this model — worth paying when you need uniform identity,
policy and telemetry, hard to justify for a single small service.

## Run it

```bash
python3 -m src.evaluate          # prints the tables, writes outputs/metrics.json
python3 -m unittest discover -s tests -v   # 16 tests
```

Open `notebook.ipynb` and choose **Run All** (standard library +
matplotlib only; it also runs unchanged in Google Colab). The notebook
rebuilds the experiment with charts: latency during the spike with and
without quotas, the four isolation modes side by side, fairness vs SLO,
and breaker/retry behaviour. `LAYMAN-GUIDE.md` explains it without
jargon, with interview scripts.

## Layout

```
README.md            this story
LAYMAN-GUIDE.md      plain-English guide + interview scripts + claim limits
notebook.ipynb       executed notebook, charts, Run All
src/simulator.py     tenants, queueing, quotas/fair/dedicated, breaker, retries
src/evaluate.py      runs the spike experiment, writes outputs/metrics.json
tests/               16 unittest tests (pytest-compatible)
outputs/metrics.json generated results
requirements.txt     matplotlib (notebook only; src/ is stdlib-only)
```

## Honest limits

This is a **simulator, not a service mesh**. It does not run Istio,
Linkerd, Envoy or Kubernetes, and no real traffic was proxied. Latency
follows a textbook queueing curve, which captures the *shape* of collapse
but not thread pools, connection pools, garbage collection or kernel
behaviour; demand patterns are synthetic. Real isolation also needs
namespaces, network policies, resource requests/limits, admission control
and per-tenant observability — a mesh alone does not isolate CPU or
memory. Use the numbers to build intuition and draft quota values, then
load-test the real platform before promising any tenant an SLO.
