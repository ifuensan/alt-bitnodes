# BNOC — drafts and thread triage

Written 2026-12-20 after a full sweep of bnoc.xyz. Everything here is a
draft for ifuensan to rewrite in his own voice before posting. Nothing has
been posted; the account `ifuensan` has exactly one post on the forum
(t/213 #12, 2026-12-05).

Context that shapes all of it: **b10c already cites the published logbook
on BNOC** (t/213 #4, 2026-11-19) — "In *Logbook: Measuring the Bitcoin
Network With Our Own Crawler* @ifuensan made the observation that
measuring Tor nodes is really dependent on how well your crawler is set
up" — and ismaelsadeeq then fixed his crawler on exactly that lesson
(t/213 #7: an 8 s handshake budget including Tor circuit build was cutting
off reachable onions; t/213 #10: Tor 2,266 → 10,024 and I2P 2,588 →
5,210). So the *thesis* is already in circulation there, attributed. What
is not in circulation is the mechanism and the negative results.

---

## 1. Wiki row for t/153 (do this first — cheapest, clearly missing)

<https://bnoc.xyz/t/153> — "Wiki: Live Bitcoin DNS seeders and crawler
datasets". The top post is a Discourse wiki (b10c opened it for editing
2026-08-15; it was last wiki-edited 2026-08-17), and it lists bitnod.es,
btcnodes.io, KIT/DSN, achownodes, fish.foo, haf.ovh, 21.ninja, sipa and
blockchair. We are not in it. Row to add, in the table's existing format:

| Source | What you get | Code | Status |
|---|---|---|---|
| https://pesquisa.hacknodes.xyz/ | Fork of the original bitnodes crawler. Snapshots via `/api/v1/snapshots/latest/`, bitnodes-compatible v1 API, archived photos (daily/weekly/monthly tiers) as CSV and Parquet via `/api/v1/archives/`, rolling-window unique counts per network via `/api/v1/stats/window`, plus an MCP server for agents. Overlays (Tor/I2P) parked since 2026-09-20, clearnet-only while on the current uplink. | ifuensan/bitnodes (crawler), ifuensan/alt-bitnodes (dashboard/API) | live, clearnet only |

State the parked overlays in the row itself. Someone will otherwise
compare our ~2.5k live figure against btcnodes.io's ~25k and conclude the
instance is broken.

---

## 2. Draft post — Research category

Title: **What actually bounds a crawler's Tor and I2P node count (four
ceilings, one negative result)**

Why this and not the stages story: the stages story is published and
already cited here. The useful remainder is (a) the mechanisms, which
nobody on this forum has written up — a search for "guard" over the whole
forum returns one hit, about PoW on headers — and (b) the fact that four
independent setups now converge once those mechanisms are dealt with.

### Opening

Over the last months three of us measured reachable onion and I2P nodes
with completely different code, and the numbers converged once each
crawler's own bottleneck was removed:

| Setup | onion | I2P | source |
|---|---|---|---|
| ismaelsadeeq, `peers-probe`, after raising the connect timeout | 10,024 | 5,210 | t/213 #10, 2026-11-24 |
| b10c | ~11,500 | ~5,600 | t/213 #4, 2026-11-19 |
| ifuensan, fork of `ayeowch/bitnodes`, merged with bitnod.es and own peer-observer | 12,153 | 5,136 | t/213 #12, 2026-12-05 |
| btcnodes.io (`brunneis/btcnodes`) | 12,064 | 4,304 | its own `/api/v1/snapshots/latest/`, 2026-12 |

Before the fixes, the same crawlers reported 2,266 and 2,588
(ismaelsadeeq), and in my case 12 onion nodes for two months. The gap
between "12" and "12,000" was never the network.

### The four ceilings, in the order they bite

1. **Connect timeout smaller than a circuit build.** The cheapest and
   most common. A fixed handshake budget that includes the Tor circuit
   build silently classifies reachable onions as dead. This is what
   ismaelsadeeq hit, and it is worth stating as a rule: the budget has to
   be per-phase, not one number for TCP + circuit + version handshake.
2. **One Tor daemon is one core.** C Tor is single-threaded; buying more
   vCPU does nothing for circuit creation. The lever is *more daemons*
   (we run a pool of nine) with the crawler spreading dials across them.
   And pin each `.onion` to one daemon by stable hash, not at random:
   Tor keeps a hidden service's descriptor and rendezvous circuits in the
   daemon that built them, so random selection throws that state away
   pool-size times over. Use a stable hash, not Python's `hash()`, which
   is salted per process — crawl and ping would disagree and every
   restart would reshuffle.
3. **Entry guards throttle crawlers, politely and invisibly.** This is
   the one nobody here has written up. After a restart our onion count
   went 17 → 21 → 0 over a day while the daemons sat nearly idle and
   manual dials succeeded. The guard logs: `247,230 circuits timed out`
   against `212 completed`, "Guard is failing more circuits than usual."
   A crawler funnels all circuit creation through one or two entry guards
   per daemon, and the guards' per-IP DoS defence throttles exactly that
   pattern, increasingly with load. For a crawler with no anonymity
   requirement the fix is one torrc line — `UseEntryGuards 0` — which
   picks a random entry relay per circuit. Under identical load, onion
   went 3 → 2,532 in two hours, kept compounding (more reachable onion →
   more onion gossip → more discovery) and plateaued ~13 h later at
   ~10,700–10,800 simultaneously open connections, total ~22,100. Caveat
   worth stating: this is a deliberate trade of anonymity properties for
   measurement coverage, and it is only defensible because a crawler has
   nothing to hide. It is also not free — see the egress note below.
4. **The snapshot is a socket count.** A snapshot can hold only as many
   nodes as there are simultaneously open sockets: `ping processes ×
   workers`. Ours was 7 × 600 = 4,200, and we "measured" 4,170 nodes for
   two months. Going to 12 × 2,000 = 24,000 slots broke it. If your count
   sits suspiciously close to your own concurrency budget, that is the
   finding.

And for I2P specifically: clearnet peers do not gossip `.b32.i2p`
addresses, so an I2P-capable crawler discovers exactly zero on its own
however long it runs. Seeding 512 destinations from Core's fixed seeds
bootstrapped the ring. (Plus a bug in the fork worth naming because
anyone writing addrv2 code can hit it: the address serialiser classified
`.b32.i2p` as IPv4 because it contains dots, and crashed the version
handshake.)

### The negative result: `MaxCircuitDirtiness`

b10c suggested raising it to cut handshake churn, and the torrc manual
backs the reasoning: for hidden services the expiry counts from the
*last* use, so the 10-minute default is an idle timer, and a crawler
revisiting every onion every 30 minutes expires every rendezvous circuit
each cycle and repays the full onion handshake.

A/B over 38.4 h (four daemons at 3600, four at the default; 25.4 h of
plateau, 11,832 samples):

| | egress | sustained connections | bytes per connection |
|---|---|---|---|
| treated (3600) | 28.65 MB/min | ~2,435 | 12,338 |
| control (600) | 35.52 MB/min | ~5,764 | 6,462 |
| delta | **-19.4%** | **-57.8%** | **+90.9%** |

The mechanism is real and large — by Tor's own counters the treated
daemon opened 1,747 new outbound connections/hour against the control's
4,686, a 63% cut in churn — but the balance is against it. The -19.4% is
not a saving: the treated arm spent less because it *carried 58% less
work*. Holding circuits for an hour leaves ~6,400 open circuits per
daemon against ~3,900, and that occupancy throttles throughput. Per unit
of work it came out at double the cost. **Don't raise it.** The remaining
gap is narrow: expiry has to exceed the revisit cycle for a circuit to
survive at all, so 35–40 minutes is the only interval worth testing.
Untested — it needs the overlays running.

### The egress footnote

Measured per-process (`bytes_sent` deltas over 60 s, cross-checked
against i2pd's console) at ~22k nodes: ~356 GB/day, of which the Bitcoin
protocol on clearnet is **~0.1%**. Tor ~45% (the ~1,000 fresh TLS
connections/min that `UseEntryGuards 0` buys) and I2P ~55% (tunnel
building, leaseset lookups, NetDb, zero transit carried). Seeing clearnet
is nearly free; seeing the overlays costs two orders of magnitude more
traffic in circuit and tunnel machinery. On metered egress that is a
budget decision, not a network fact: ~$660/month at hyperscaler rates,
and included in a €40 box elsewhere. Full dated write-up, with the cost
curve per stage and a retraction of a deduplicated-count metric I
published and withdrew, is in the logbook b10c linked above.

### Closing / asks

- If your onion count is stuck in the hundreds or low thousands, check in
  this order: per-phase timeouts, daemons-per-core, guards, socket budget.
- Open question for anyone with a Tor vantage: matthias measured ~16,000
  concurrently reachable Tor addresses from a Tor-connecting node (t/131,
  2026-05-20) where our best plateau was ~10,800 with guards off and nine
  daemons. What does that setup do differently? That gap is the most
  interesting unexplained number I know of in this space.

### Facts to double-check before posting

- Our overlays have been parked since 2026-09-20 (uplink migration), so
  the dashboard currently serves clearnet only, ~2.5k nodes. Say so in the
  post; the numbers above are from August and the merged December figures
  in t/213 #12 come from three sources, not from the live instance alone.
- The ~22.1k plateau predates the late-October onion disruption (t/230,
  t/197). Do not present it as current.

---

## 3. Threads considered and dropped

- **t/155 (unreachable addresses in GETADDR)** — the plan was to offer our
  composition as independent confirmation of danielabrozzoni's 21,837
  (onion 11,170 / ipv4 4,626 / i2p 4,254 / ipv6 1,787). Dropped: the
  thread has been quiet since 2026-08-15 and the same confirmation now
  lands better as the convergence table in the post above.
- **t/131 (temporary increase in Tor addresses)** — two posts, nothing
  since May. Not worth reviving on its own; the 16,000 question is folded
  into the post's closing ask instead.
- **t/213 (Peers Census)** — nothing owed. Our post #12 is the last in the
  thread and nobody replied to it.
- **t/230 / t/197 (late-October onion disruption)** — we cannot
  contribute. ProbeLab reports onion-reachable nodes down by a third on
  2026-10-29 and stratospher ~7.5k onion addresses (~45%) no longer
  advertised from 10-28. Our archive covers those dates (weekly photos
  2,863 on 10-25 and 2,826 on 11-01) but with `tor: 0, i2p: 0` since the
  migration, so all we could say is that clearnet was flat across the
  event — a null result from a vantage with no onion visibility at all.
  Worth one line only if someone asks for clearnet corroboration.
- **t/200 (collection of public Bitcoin datasets, 2026-10-28)** — second
  listing opportunity after the wiki, same row as section 1.
