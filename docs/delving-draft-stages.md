# Draft — Delving Bitcoin post

**SUPERSEDED, never published (noted 2026-12-20).** The material shipped
instead as the dated logbook on hacknodes.com (es/en, `pubDate`
2026-08-03, `updatedDate` 2026-08-15), which is the version to cite: it
carries the A/B test of `MaxCircuitDirtiness`, the 1/N retraction and an
explicit note on machine authorship, none of which are in this essay. b10c
cites that logbook on BNOC (t/213 #4). Keep this file as the essay-format
draft; do not publish it anywhere without reconciling it against the
logbook first.

Status: draft 2026-07-23, peak numbers filled from the 2026-07-22/23
post-UseEntryGuards plateau; stage 9 (egress economics + cost-anomaly
false positive) added 2026-08-01. Ready for author review. Target venue:
Figures for stage 9 in `docs/delving-assets/`: `chart_egress_daily.png`
(daily GB with stage annotations), `chart_egress_composition.png`
(I2P/Tor/Bitcoin split), `chart_cost_per_nodes.png` ($/day vs nodes).
https://delvingbitcoin.org, category "Implementation" or "Research".

---

# Your node tracker's "reachable node count" measures its own infrastructure

Over the last two months I revived a bitnodes-style crawler (a fork of
the unmaintained `ayeowch/bitnodes`) and scaled it from **~1,400 to
~22,000 reachable Bitcoin nodes** — without the network changing
underneath it. Every jump came from removing a bottleneck in *my*
infrastructure, not from nodes appearing. Each fix exposed the next
ceiling, and every ceiling looked exactly like "the real size of the
network" until it broke.

The thesis, in one line: **a tracker's reachable node count is a
property of the tracker, not of the network.** When two trackers
disagree, the interesting question is not who is right — it's which
bottleneck each one has not hit yet.

The crawler is a fork of `ayeowch/bitnodes` — the codebase behind the
original bitnodes.io, unmaintained upstream — which I've extended into
its living lineage: a fourth ring (I2P, via a SAM v3 client written from
scratch), a multi-daemon Tor pool, and the reliability work that keeps a
pipeline this size from freezing silently. How each of those came about
is the story below.

Live instance: https://pesquisa.hacknodes.xyz (dashboard, REST API,
MCP server). Crawler fork: https://github.com/ifuensan/bitnodes.

## The stages

Each stage ended at a hard, reproducible ceiling that looked like a
plateau of the network itself.

### Stage 1 — Tor eats the CPU (ceiling: ~1,390)

On a 2-vCPU t4g.medium with upstream defaults, a single Tor daemon sat
at 100% CPU dropping ~1M circuit requests per 10 minutes, and the
crawler's sweep couldn't finish inside the export window: snapshot
counts oscillated 55 → 1,384 → 95. De-tuning the crawler (fewer
workers, onion sampling) stabilized it at ~1,390. That number held for
weeks and looked like a fact about the network.

### Stage 2 — handshake CPU (ceiling: ~4,170)

Resizing to a c7g.2xlarge (8 vCPU) tripled the count to ~4,170, which
held for **two months**. Nothing in the data suggested it was an
artifact; it took a composition check to break the illusion.

### Stage 3 — composition reveals the artifact (same ceiling)

Of those ~4,170, only **12** were onion nodes. Adding a pool of 6 Tor
daemons and full onion peer sampling ramped onion into the hundreds —
and the total did not move: every onion node gained displaced one IPv4
node, 1:1. That is the smoking gun that the ceiling was structural.

### Stage 4 — the snapshot is a socket count (ceiling broken: ~11.6k)

The realization: in this architecture, a snapshot can only contain as
many nodes as there are *simultaneously open sockets*, which is
`ping processes × workers per process`. 7 × 600 = 4,200 ≈ the observed
4,170. Scaling to 12 × 2,000 = 24,000 slots broke the ceiling: 11,600
nodes in five hours, with the IPv4 population (~6.4k) finally complete.

### Stage 5 — Tor is single-threaded (lever: more daemons, not bigger ones)

Onion counts kept decaying over days. `sar` showed the box 36% idle
while onion starved — each Tor daemon is single-threaded and tops out
at ~1 core regardless of how many cores you buy. The lever is *more
daemons* (pool of 9), not a bigger instance. Raising
`MaxClientCircuitsPending` treats a symptom; parallelism treats the
cause.

### Stage 6 — I2P needs seeds, not bandwidth (+4.7k nodes)

Clearnet peers do not gossip `.b32.i2p` addresses, so an I2P-capable
crawler discovers exactly zero I2P nodes on its own. Seeding 512 known
destinations from Bitcoin Core's fixed seeds bootstrapped the ring, and
the count went from 0 to **~4,700 reachable I2P nodes** — a population
few public trackers count, though not none: `btcnodes.io` publishes I2P
(and CJDNS) snapshots too, and in December 2026 reported 4,304 reachable
I2P nodes against our ~4,700 — two independent crawlers landing in the
same place. (The original claim here, "a population essentially no public
tracker counts", was wrong when written: btcnodes.io was already listed
with Tor/I2P/CJDNS in the BNOC crawler wiki on 2026-07-08.) (Two real bugs on the way: the
fork's address serializer classified `.b32.i2p` as IPv4 because it
contains dots, crashing the version handshake; and i2pd itself died
when my own debug logging filled the disk.)

### Stage 7 — the silent freeze (availability is part of measurement)

With ~123k Redis keys per cycle, the crawler's `restart()` sent one
giant MULTI transaction — a multi-MB single `send()` that stalled under
full load until TCP gave up (~16 min), and the uncaught exception
killed the scheduler greenlet. Every process stayed alive, every
systemd unit stayed green, and the dashboard served a frozen snapshot
for **21.5 hours**. The fix was boring (batched pipelines, supervised
greenlet); the lesson isn't: at this scale the tracker itself becomes a
distributed system, and its failure modes look like network changes.
(Diagnosed and hot-patched via gdb + `PyRun_SimpleString` injection
into the live process — greenlet stacks are invisible to thread-level
profilers.)

### Stage 8 — Tor's guard anti-DoS throttles crawlers (onion: 0 → ~10,800)

After a restart, onion never re-ramped: 17 → 21 → 0 over a day, while
the same Tor daemons sat nearly idle and manual onion dials succeeded.
The guard logs told the story: `247,230 circuits timed out` vs `212
completed`, "Guard is failing more circuits than usual." A crawler
concentrates all circuit creation through 1–2 entry guards per daemon,
and the guards' per-IP DoS defense throttles exactly that pattern —
politely, invisibly, and increasingly with load.

For a crawler with no anonymity requirement the fix is one line per
torrc: **`UseEntryGuards 0`** — a random entry relay per circuit,
spreading creation across the whole relay set. Under identical crawler
load, onion went from 3 to 2,532 in two hours, kept compounding (more
reachable onion nodes → more onion addr gossip → more discovery), and
plateaued ~13 hours later.

- Onion at the plateau: **~10,700–10,800 simultaneously open
  connections** (previous best snapshot: 3,394 — a 3.2× jump from one
  torrc line)
- Total reachable at the plateau: **~22,100** (previous ceiling: ~13.5k)
- Two footnotes the raw numbers hide: per-sweep crawl counts still
  oscillate 3k–9k depending on momentary circuit luck — the same
  crawler, minutes apart, "measures" wildly different networks — and
  our *instantaneous* onion count now exceeds the 8-day *windowed* Tor
  count bitnod.es reports (~10.6k), which says less about who is right
  and more about how much measurement infrastructure shapes the number.

### Stage 9 — the egress bill is a ceiling too (and your own cloud can't tell a crawler from malware)

Two weeks after the guards fix, AWS Cost Anomaly Detection flagged the
instance: data-transfer spend **2,307% over expected**. An
incident-response pass read the evidence — constant 330–350 GB/day
outbound, 24/7, ramping since mid-July, "compatible with a compromised
instance used as a proxy/relay" — and quarantined the box, taking the
dashboard down for ~30 minutes. It was a false positive: the "malware"
was the crawler. The misdiagnosis is the interesting part: **at this
scale, a Tor+I2P crawler's traffic profile is indistinguishable from a
compromised relay, even to its own operator.**

Measuring where the egress actually goes (per-process TCP `bytes_sent`
deltas over 60 s windows, cross-checked against i2pd's router console)
settled it:

| Component | Share of ~356 GB/day | What it actually is |
|---|---|---|
| Bitcoin protocol, clearnet | **~0.1%** | version/verack/ping/pong to ~6.4k IPv4/IPv6 nodes |
| Tor | ~45% | ~1,000 fresh TLS connections/min — the direct price of `UseEntryGuards 0` (stage 8): every circuit build now opens a new connection to a random relay |
| I2P | ~55% | tunnel building at 67% success rate, leaseset lookups against ~1.5k floodfills, NetDb maintenance, SSU2 — with **zero transit** carried for other routers |

The Bitcoin traffic itself is a rounding error; **over 99% of the bill
is overlay machinery.** And each stage left its signature in the daily
cost curve:

- **$0.30/day** — pre-scaling baseline (~4k nodes)
- **$1.60/day** — full 24k socket budget, overlays still small
  (stage 4: 11.6k nodes for pocket change — clearnet is cheap to see)
- **$9–15/day** — I2P handshakes actually working + Tor pool at 9
  daemons
- **$22/day** — from the exact day `UseEntryGuards 0` shipped
  (stage 8's plateau, ~22k nodes)

At AWS's ~$0.09/GB that is **~$660/month of data transfer** for a
research observatory. This is a hyperscaler phenomenon, not a cloud
phenomenon: the same ~10.7 TB/month is included in a €40 Hetzner box,
unmetered on an OVH one, and a non-event on self-hosted hardware
(~33 Mbit/s sustained upload). So the thesis gains a corollary: the
reachable node count is bounded by your infrastructure, and your
infrastructure is bounded by egress economics. A number as unglamorous
as your provider's data-transfer rate ends up shaping how much of the
network you can afford to see. This instance is migrating to
self-hosted Proxmox.

## What this means for node-count numbers

- **Instantaneous vs windowed counts measure different things.** Tor
  connections are transient; an instantaneous snapshot structurally
  undercounts onion. Over an 8-day rolling union my instance sees
  27,063 unique nodes where bitnod.es reports 22,232 — and both are
  "right" for their definition.
- **Cross-tracker comparisons are infrastructure comparisons.** IPv4
  counts converge across trackers because IPv4 is cheap to enumerate.
  Onion and I2P counts diverge wildly because they are bounded by Tor
  circuit capacity, guard throttling, and seed availability — none of
  which are properties of the Bitcoin network.
- **The interesting metric is the derivative.** If your count plateaus,
  before concluding "that's the network", check composition (stage 3),
  socket budget (stage 4), and upstream throttling (stage 8).
- **Overlay visibility has a price tag, and it is not paid in Bitcoin
  bytes.** Seeing the clearnet is nearly free; seeing Tor and I2P costs
  two orders of magnitude more traffic in circuit and tunnel machinery
  (stage 9). On metered-egress providers, tracker completeness is
  partly a budget decision — one more reason cross-tracker numbers
  diverge.

## A retraction: the deduplicated count I published was wrong

While writing this I checked a metric my dashboard had been serving
since late July: a "unique nodes" estimate that weighted each reachable
address 1/N, where N was the number of network types that node
advertised. It is withdrawn, and the endpoint now answers 410 with the
reason. Two things were wrong with it.

The input was the wrong data. N came from the crawler's `peer:*` keys,
which cache the response to a `GETADDR` — the addresses a peer knows
about *other* nodes, i.e. a sample of its addrman. That is not the set
of addresses the peer itself is reachable on. Since Core stores onion
and I2P addresses whether or not it can dial them, a clearnet-only node
with a varied address book was weighted 1/3 or 1/4 and counted as a
fraction of a machine. The estimate deflated silently, and the numbers
looked plausible the whole time.

Fixing the input would not have saved it. Deduplicating across networks
means linking a node's IPv4 address to its `.onion` or `.b32.i2p`
address, and that link is never disclosed: Core self-advertises through
`GetLocalAddrForPeer()`, which picks an address belonging to the network
of the peer it is talking to — a node reached over IPv4 announces its
IPv4, a node reached over Tor announces its onion. Unlinkability across
networks is what Tor and I2P are for. No amount of crawling defeats it.

So there is no deduplicated node count on my dashboard, and there should
not be one on anyone else's. The comparable figure is the windowed
count: distinct addresses observed per network over a rolling window,
which makes no claim to count machines. That is the 27,063 above, and
it is what bitnod.es's 22,232 is too.

This belongs in a post about measurement artifacts more than anywhere
else: the previous nine stages are about mistaking infrastructure limits
for network properties, and this one is the same error committed by me,
in public, in a number with a decimal point on it.

## What's in the fork

For anyone who wants to reuse this rather than repeat it, these are the
substantive changes on top of `ayeowch/bitnodes`:

- **I2P as a fourth ring** — a SAM v3 client written from scratch
  (`sam.py`, one persistent session per process, following Bitcoin
  Core's flow), I2P branches through `crawl`/`ping`/`resolve`, and
  destination seeding, because clearnet peers never gossip `.b32.i2p`.
- **The I2P handshake fix** — the address serialiser classified
  `.b32.i2p` as IPv4 because it contains dots; addrv2 now gets its 32
  bytes and the legacy `version` field a null address, as Core does.
  This was the actual reason I2P reported zero nodes.
- **Multi-daemon Tor support** — multi-line `tor_proxies` so circuit
  creation spreads across a pool instead of one saturated daemon.
- **Pipeline reliability** — `restart()` split into batched Redis
  pipelines instead of one multi-megabyte MULTI, plus a supervised
  `cron_forever`, after a dead greenlet froze the crawler for 21.5 hours
  with every process alive and every systemd unit green.

Happy to share configs, the fork's diffs, or raw snapshots — everything
is public at the links above.
