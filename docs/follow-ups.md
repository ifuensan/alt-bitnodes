# Follow-ups

Backlog of non-blocking work surfaced during operations or research. Not
fechado: items live here until they're scheduled into a real change.
For dated incidents see `docs/postmortems/`. For full research artefacts
see `_bmad-output/planning-artifacts/`.

## Operational

### Deploy dies on a transient GitHub fetch from the VM

**Status**: **Partly fixed 2026-12-23 (PR #4).** The retried `git fetch` was never
the weak point: `clone_or_update` then ran `git pull --ff-only`, a second
connection with no retry, and that is where the ~135 s timeout hit. The
installer now fetches with `--prune` (six attempts, each capped at 45 s; a
fresh clone gets 900 s), advances with a local `merge --ff-only`, and for the
crawler repo keeps the current checkout with a warning if GitHub stays
unreachable. The dashboard repo still fails hard. The first deploy after the
merge went green; the unreachable-GitHub branch has only been exercised
against local repos, not the real router. **Still open:** the workflow's own
`git fetch -q origin main` (`deploy.yml`, run over SSH under `set -e`, before
the installer) has no retry, so a transient failure there still kills the
deploy. The original report follows.

Seen 2026-10-15 (first deploy of PR #1): `install.sh` → "Updating
~/bitnodes" → `fatal: unable to access 'https://github.com/ifuensan/bitnodes.git/':
Failed to connect to github.com port 443 after 133564 ms`, ten seconds
after the dashboard's own `git fetch` had succeeded. The dashboard checkout
was already reset to the new commit, so the host served the new HTML/JS
against the old, un-restarted backend until a manual `workflow_dispatch`
re-run finished the install (the union toggle disabled itself cleanly in
the meantime). The next push failed the same way at the *dashboard's* fetch,
and the third attempt went through. Measured from the VM at the time:
`curl -4 https://github.com/` connected in 11 s, then 1 s, then timed out,
with the clearnet crawler holding ~1,950 established sessions — i.e. the
Digi router's per-host SYN throttling of VM 114 (see the frodo notes), not
a GitHub outage. Until the ONT bridge + OPNsense, expect roughly one deploy
in three to need a `workflow_dispatch` re-run. Options: retry the crawler fetch a few times with a short
timeout inside `install.sh`; or skip the crawler update when the fetch
fails and the profile has not changed, and only fail the deploy if the
dashboard half cannot complete.


### Migrate production off AWS to self-hosted Proxmox

**Status**: **Done. Cut over 2026-09-20 14:15 UTC; AWS torn down the same
afternoon.** pesquisa.hacknodes.xyz is served by VM 114 on the home Proxmox
through a Cloudflare Tunnel. The EC2, its EIP, the CloudFront stack and the
CloudWatch dashboard are gone; two EBS snapshots
(`alt-bitnodes-final-2026-09-20-root/-data`) remain in us-east-1 as the
backup. Change archived as
`openspec/changes/archive/2026-09-20-migrate-to-selfhosted-proxmox/`. Clearnet profile only;
the public count is bounded by the Digi router (see the entry below) until
the ONT bridge + OPNsense work, which the operator cannot schedule yet.
Decided 2026-08-01. Driver: egress cost — the scaled
crawler pushes ~356 GB/day (>99% Tor/I2P overlay machinery, ~0.1%
Bitcoin protocol), ~$22/day at AWS transfer rates (~$660/month). See
`docs/postmortems/2026-08-01-egress-cost-anomaly-false-positive.md`
and stage 9 of `docs/delving-draft-stages.md`.

**2026-08-01, cost contained**: the traffic generators are STOPPED and
disabled on the EC2 host (`bitnodes.service`, `i2pd`, `tor@*`, and
`export-prune.timer` — frozen so the 90-day retention doesn't erode the
snapshot history before the move). Dashboard/API/MCP stay up serving
the last snapshot (~14.4k nodes); egress measured ~8 KB/s afterwards
(≈ $0/day). **Caution**: a non-docs push to main triggers the deploy
and `install.sh` may re-enable the crawler — avoid deploys until the
migration, or guard `install.sh` first.

**Provider cost comparison (2026-08-01)**: AWS resumed ≈ €600-780/mo.
Hetzner CAX31 (8 ARM vCPU/16GB, 20TB included) ≈ €16-21/mo, CAX41
(16/32GB) ≈ €31-41/mo — caveat: Hetzner's netscan/abuse detection may
flag a crawler opening connections to thousands of IPs. OVH VPS
(8 vCore, unmetered) ≈ €25-35/mo. Oracle free tier no longer viable
(cut to 2 OCPU/12GB in June 2026). Second home fiber line, separate
ONT/provider, dedicated to the crawler: Finetwork 1Gb €25/mo (own
network), O2 €31/mo (Movistar network, no permanence) — plus own
router/OPNsense (€0, VM), full isolation from the household line,
unmetered, no cloud AUP risk; needs UPS + DDNS/tunnel for the
dashboard origin. Both paths cut the bill >95%.

**Home-router NAT validation (2026-08-01)**: Digi's Zyxel (MT7988)
rate-limits connection bursts >~100/s (SYN-flood protection; the real
crawler opens ~17/s — compatible), accumulates cleanly to ~6.5k
concurrent sessions, but somewhere between ~7k and 10k held sessions
**the whole household degrades** (new connections from any device fail;
instant recovery on release). Verdict: the 40k-connection crawler
profile does not fit behind the stock Digi router — plan for ONT
bridge + own router (OPNsense VM on Proxmox, high conntrack) and
likely a public IP from Digi, then re-test. Fallback: a detuned
crawler (~5k sessions).

Notes for the migration:
- No urgency: compute is prepaid (all-upfront Savings Plan until
  2026-11-10); data transfer is the only marginal AWS cost, and it
  stops the moment the crawler moves.
- Bandwidth budget on the new host: ~33 Mbit/s *sustained* upload.
  Validated 2026-08-01 from the home LAN (Digi fiber, Madrid):
  **573 Mbit/s** measured upload to Cloudflare, latency under full
  upload load 6.7 ms vs 6.3 ms baseline (no bufferbloat). The crawler
  would use ~6% of uplink. Remaining risks to validate on-site: home
  router NAT/conntrack under ~40k concurrent flows + ~1k new
  connections/min (consider ONT bridge + own router/OPNsense, or raise
  `nf_conntrack_max`); inbound path for the dashboard origin (Digi may
  CGNAT — a Cloudflare Tunnel sidesteps it entirely; the crawler
  itself is outbound-only and unaffected); Digi AUP on ~11 TB/month
  sustained upload (no known caps).
- Current instance is ARM (c7g/Graviton); the stack (Python, Tor,
  i2pd, Redis, nginx) is architecture-portable.
- Decide the public edge: keep CloudFront pointing at the new origin
  (free tier covers the dashboard) or drop it and terminate TLS
  locally. `deploy/install.sh` placeholders make the host swap mostly
  mechanical; the CloudFront prefix-list SG trick has no LAN
  equivalent — rethink origin protection.
- On the way out: release the idle Elastic IPs (34.206.227.120 /
  3.219.165.64), review WAF (~$30/month) and CloudWatch dashboards
  (~$9/month) — they die with the AWS footprint.

### The Digi router caps the crawler host's IPv4 sessions (2026-09-20)

**Status**: Open, measured on the Proxmox VM during the migration
(`archive/2026-09-20-migrate-to-selfhosted-proxmox`, task 3.5). The household is unaffected;
the crawler host alone is throttled on IPv4, and IPv6 is untouched.

Evidence:
- Crawl at 1200 workers (~700 new connections/s): 627 IPv4 reachable
  per cycle. At 40 workers (~90/s): 4842 IPv4 — the SYN-rate part.
- Ping then holds only **~640 IPv4** sockets out of 4233 reachable, while
  it holds all ~1000 IPv6 ones. Snapshots therefore sit at ~1.5k nodes
  even though crawl reports ~6k.
- Direct test: 1000 extra idle IPv4 connections to Cloudflare from the
  VM → 164 succeed (115 s); the same from another LAN host → 1200/1200
  in 2.2 s. The VM's IPv4 is being capped, not the line.
- Working model: a per-host NAT entry budget shared between the crawl's
  half-open attempts to dead addresses (each lives ~our retry window +
  the router's SYN timeout) and the ping's established sockets.

Levers tried (one per ~2 h cycle): crawl `socket_timeout` 60 → 15 and
`max_age` upper bound 5 d → 2 d — adopted 2026-09-20 (6389 reachable, IPv4
5087, in 7742 s vs 6138 / 4842 / 8242 s); the held-IPv4 ceiling did not
move. Not yet tried: crawl workers 40 → 20. Also note the export is taken
60 s after each snapshot, inside the ping's 5-minute dial spread, so under
this regime (where IPv4 sockets do not survive a cycle) the published
count is the trough of the cycle, not its plateau — a ping-side
`socket_timeout` / publish delay above 300 s would move the photo to
after the spread.

**The router itself can be taken out of the path without new hardware
(2026-09-21).** The Digi unit is a Zyxel PE5301-01 (XGS-PON, Wi-Fi 7).
Per bandaancha (thread "Nuevo router Digi Zyxel PE5301-01", posts of
2026-06-29 and 2026-09-03): Digi switches it to **bridge mode on request**
(call support, ask for the PPPoE user/password — mailed instantly — and
for bridge mode; the switch took ~1 week and happens unannounced; once in
bridge you cannot revert it yourself, there is no admin user), and a user
runs it with **OPNsense doing PPPoE directly on the WAN interface, no VLAN
20** (older Digi guides say VLAN 20; on this model that breaks PPPoE).
Digi is CG-NAT unless you have the "plus" connection; irrelevant here
(crawler is outbound-only, dashboard goes through the tunnel). So the
prerequisite for `full` is: OPNsense VM on frodo with a second NIC facing
the Zyxel's LAN port, the household Wi-Fi moved to an AP (the Zyxel's
Wi-Fi is off in bridge), then request the switch. Nothing to buy except,
possibly, an access point. The definitive fix is the
ONT bridge + OPNsense (own conntrack), which is also what the overlays
wait for. Until then the public snapshot shows the clearnet-behind-Digi
number, not the network.

### Duty-cycle the crawler to stay on AWS cheaply (idea, not decided)

**Status**: Idea recorded 2026-08-11, no decision. ifuensan's proposal:
instead of migrating, run the crawler in bursts — crawl for a while,
photograph the best moment, stop, and start again ~5 days later — so
the egress bill scales with uptime.

The arithmetic works. A useful burst is ~14-18h, not two hours: onion
took **13h** to reach its ~10.7k plateau after `UseEntryGuards 0`, and
the socket-budget fix needed 5h to reach 11.6k. At $22/day that is
~$13-17 per photo, ~6 photos/month, so **$80-110/month against $660**.

Two objections, both load-bearing:

1. **Burst hours are the most expensive hours.** Tor's egress is
   circuit construction and i2pd's is tunnel building plus a NetDB
   re-bootstrap; a cold start does nothing but that. Steady state was
   already ~1k new TLS connections/min. Duty-cycling pays the ramp
   every cycle and never amortises it over a plateau, so $13-17 is a
   floor.
2. **It kills the 8-day windowed union**, which is the metric we argued
   is the *correct* one for Tor (onion connections are transient, so
   instantaneous counts structurally undercount) and the one that makes
   us comparable to bitnod.es. One burst per 5 days leaves 1-2 bursts
   inside an 8-day window. Having just retired the 1/N estimate for
   measuring the wrong thing, trading the sound metric for the unsound
   one to save transfer is a bad swap. Collateral: gaps in the daily
   services series, and the archive's GFS tiering assumes one photo per
   day — with bursts, "last snapshot of the period" can land after the
   crawler stopped (a decaying photo), so the selection rule would have
   to become "peak of the period".

**Better variant if we go this way: cycle by network, not by time.**
Clearnet is ~0.1% of egress (python ~0.2 MB/min vs tor ~110 + i2pd
~137). Keep IPv4/IPv6 running 24/7 — it costs pocket change (~$1.60/day
at 24k slots) and preserves continuity, the daily archive and a
*clearnet* 8-day window that stays comparable — and burst only Tor+I2P,
the 99%, for periodic overlay photos.

Practical notes: compute is prepaid to 2026-11-10, so this buys time
until exactly when the Proxmox/ONT-bridge work has to happen anyway;
and a spiky 40k-connection profile trips anomaly detection harder than
a flat line (one false positive already took production down for half
an hour), so the low-threshold budget alarm becomes mandatory, not
optional. Implementation sketch if approved: `i2p = False` + empty
`tor_proxies` for the cheap mode, systemd timers bracketing `i2pd` and
the `tor@` pool around a ~16h window, and the archiver selecting the
period's peak instead of its last snapshot.

### Data lives on its own volume now (2026-08-13)

**Status**: Done. Root was at **87% with 2.0G free** on the 15G volume with
everything parked — the same corner that took i2pd and Tor down on
2026-07-20. Rather than growing root, collected data moved to a separate
30G gp3 volume (`vol-0ea199df66865b6d2`, us-east-1b, ~$2.4/month), mounted
at `/data`:

| bind mount | contents |
|---|---|
| `/data/bitnodes-data` → `~/bitnodes/data` | exports, crawl snapshots |
| `/data/bitnodes-log` → `~/bitnodes/log` | crawler logs |
| `/data/alt-bitnodes-data` → `~/alt-bitnodes/data` | propagation, archive, caches |
| `/data/redis` → `/var/lib/redis` | RDB/AOF |
| `/data/attic` | dead `pcap/` and `rtt.sqlite*` from removed components |

**Bind mounts, not symlinks** — deliberately. The units run
`ProtectHome=read-only` with `ReadWritePaths=` under `/home`, and the
crawler confs use paths relative to their working directory. A bind keeps
every path identical, so no conf, unit or `ReadWritePaths` changed. A
symlink would have put the real target outside `ReadWritePaths` and broken
writes in every hardened unit; the same argument covers Redis's AppArmor
profile, which is path-based.

The point is failure isolation, not capacity: a full data volume now stops
collection instead of taking the OS, sshd, Redis and the dashboard with it.
Also capped journald (`SystemMaxUse=200M`) — 1.4G of journal lives in
`/var/log`, which the data volume does *not* cover. Root ended at **36%**,
`/data` at 21%.

**Gap** (closed by `migrate-to-selfhosted-proxmox` task 0.3): `install.sh` does not create this layout. A rebuilt host would put
everything back on root. Either teach the installer about the data volume
or carry the layout into the Proxmox migration explicitly — where the same
split (system vs collected data) is worth reproducing.

### VM 114 has no backup job on frodo

**Status**: Done 2026-09-20 evening. frodo got a ZFS mirror `backup`
(two spare 1.1 TB SAS disks, ARC capped at 4 GiB) registered as storage
`backup`; the nightly vzdump job now targets it with `keep-last=4` for
104, 108, 112, 113 and 114 (root disk only for 114; `/data` is
reproducible from the archive and the final EBS snapshots in AWS). Old
dumps and ISOs moved off the root (94% → 9%). Test backup of 114: 40 s,
1.33 GB. Found on the way: the host runs on 64 GB because the second
64 GB DIMM (`PROC 1 DIMM 3`) was disabled by the firmware after repeated
uncorrectable ECC errors since January — replace it; and the IPMI SEL was
full since 2026-08-18 (saved to `/root/sel-frodo-2026-09-20.txt`, then
cleared).

### CloudFront access logs to S3

**Status**: Closed 2026-09-20 — CloudFront is gone with the AWS exit. The
equivalent question on Cloudflare (free plan has no raw request logs;
nginx's access log on the VM records every request with the real IP via
`CF-Connecting-IP`) is answered the same way: origin logs suffice.

## Testing

### Unit tests for the `queries/` data layer

**Status**: Done 2026-07-16. Added `tests/` (34 tests over
`snapshots`, `nodes`, `leaderboard`, `util`), `pytest.ini`,
`requirements-dev.txt`, and a CI test job gating the deploy in
`.github/workflows/deploy.yml`. Redis is faked in `tests/conftest.py`;
snapshot fixtures are written to a temp `BITNODES_EXPORT_DIR`.
Remaining idea if ever needed: endpoint-level tests for `app.py` via
`fastapi.testclient` and coverage of `alt_bitnodes_mcp/tools.py`.

## Crawler features

### Onion ramp-up after the multi-Tor pool

**Status**: `scale-onion-crawling-multi-tor` deployed 2026-07-16. Onion
counts went 12 → 226 in the first ~2h and were still climbing, with no
Tor saturation (18 circuit-pending mentions in 30 min vs ~1M/10 min in
the 2026-05-12 incident). Re-check in a few days: if the onion count
plateaus in the hundreds instead of thousands, the next lever is the
ping stack (`ping.workers` 600, 6 slaves) — snapshots count
*simultaneously open* sockets, and slow Tor sockets compete for those
slots — not more Tor instances.

### MaxCircuitDirtiness vs the crawl cadence (investigate)

**Status**: **Done 2026-08-15 — tested, rejected, published.** Result in
the logbook (`2026-08-13 / 15 — A/B test: MaxCircuitDirtiness`, es/en on
hacknodes.com); the open remainder is at the end of this entry.
**Suggested by b10c** (0xB10C) on the stages post — "raising
MaxCircuitDirtiness also cuts handshake churn". Second useful lead from
him after Arti (below). Note on provenance: this was recorded for months
as coming from "the BNOC thread", which does not exist — there is no BNOC
topic of ours (the account has no posts before 2026-12-05). b10c did cite
the published logbook on BNOC in t/213 #4 on 2026-11-19; where the
original comment arrived is not recorded.
Documentation checked; there is a concrete mismatch worth testing, and
one tempting hypothesis that is already dead.

**The mismatch.** `torrc(5)` on `MaxCircuitDirtiness` (default 10
minutes): "Feel free to reuse a circuit that was first used at most NUM
seconds ago, but never attach a new stream to a circuit that is too old.
*For hidden services, this applies to the last time a circuit was used,
not the first.*" For onion circuits it is therefore an **idle** timer,
not an age cap. Our crawl revisits the same onion set every
`snapshot_delay = 1800` (30 min, set in `install.sh:257`) — three times
the default dirtiness window. So every cycle finds every rendezvous
circuit expired and pays a full onion handshake again: descriptor
lookup, introduction circuit, rendezvous circuit. Raising the value past
the revisit interval (test ~2400-3600) should let a re-dial reuse the
circuit that is already there.

This compounds with `UseEntryGuards 0`: without guards, a new circuit
often means a new OR connection and a fresh TLS + link handshake to a
random relay, which is why steady state showed ~1k new TLS
connections/min. Fewer rebuilds means fewer of those.

**The dead hypothesis — do not spend time on padding.** Netflow padding
looked like a large, easy win with ~10k open Tor connections, but
`padding-spec` says: "We pad only the client's connection to the Guard
node, and not any other connection." We run with guards off, so there
is no padded connection to speak of; `ConnectionPadding 0` /
`ReducedConnectionPadding 1` have nothing to remove. Quoted overhead is
~309KB per padded connection anyway (69KB reduced).

**Counter-indication.** Do *not* also raise `NewCircuitPeriod` (default
30s) in the same breath. Preemptively built clean circuits are what get
repurposed as rendezvous circuits, so slowing that down could starve
onion dial throughput — the opposite of what we want.

**Test protocol** (one variable, as with the 256/512 cap test): during a
run, set `MaxCircuitDirtiness 3600` on *half* the `tor@` pool, leave the
rest at default, and compare over several hours: per-process egress
deltas (`bytes_sent` over 60s, the method from the 2026-08-01 egress
autopsy), circuit build counts from the Tor control port, and the onion
count in snapshots. What we want to see is egress down with the onion
plateau unchanged. Risk to watch: circuits held an hour instead of ten
minutes means many more simultaneously open circuits — watch Tor memory
and whether `MaxClientCircuitsPending 512` starts biting.

**Result (38.4 h run, 13-15 Aug 2026; 25.4 h of plateau, 11,832
samples).** Four `tor@` instances at 3600 against four at the default.
The mechanism b10c pointed at is real and large: the treated daemon
opened 1,747 new outbound connections/hour against the control's 4,686,
a 63% cut in handshake churn. It still loses: egress -19.4% but
sustained connections -57.8%, i.e. +90.9% cost per connection carried.
Holding circuits for an hour leaves ~6,400 open circuits per daemon
against ~3,900, and that occupancy throttles throughput. **Not adopted.**
What stays open is narrow and specific: dirtiness must exceed the 30-min
revisit cycle for a circuit to survive it at all, so the gap worth
testing is **35-40 minutes** — just above the cycle, far from the hour —
to see whether any of that 63% survives without the throttling. Untested.
**Cleanup pending:** `deploy/install.sh` still defaults `TOR_DIRTINESS_ARM`
to `1 2 3 4` and `TOR_DIRTINESS_VALUE` to `3600`, so `setup_tor_pool` would
re-apply the rejected treatment to half the pool on the next `full` install.
Harmless while the crawler runs the `clearnet` profile; clear the default
(restarts the affected `tor@` instances) before switching back.
Needs the crawler running with overlays on, so it waits for the Digi
bridge.

### Arti instead of the nine-daemon Tor pool (investigate)

**Status**: Open 2026-08-06, **suggested by b10c** in the same BNOC
thread; ifuensan took this one to investigate personally. The argument:
Arti is Rust on Tokio, so one process uses every core, where C Tor is
single-threaded and forced us into a pool of nine daemons to reach the
idle cores (stage 5).

The question that decides it, per ifuensan: **does Arti let us disable
entry guards?** Our onion ceiling came from `UseEntryGuards 0` (3 →
~10.8k), because guard per-IP anti-DoS throttles exactly the circuit
creation a crawler does. If Arti has no equivalent escape hatch, more
cores buy nothing — we would be back to being throttled at one or two
guards, just in a faster language. Check the Arti config surface before
any porting work.

### IPv6 connectivity

**Status**: Done 2026-07-17, AWS-side only (no repo change). VPC
`vpc-028219a15ed6cde2e` got Amazon-provided `2600:1f18:4614:4600::/56`;
subnet `subnet-013a3bf06e170e6a2` took the first /64; ENI
`eni-03cec437a852efaad` assigned `...:680:fc28:1dcb:db6a`; route
`::/0 -> igw-067cbb0e57ec7e4fb` added to `rtb-0195dc5dc21bc91f2`; SG
egress already allowed `::/0`. On the host, `/etc/netplan/60-ipv6.yaml`
enables `dhcp6: true` on ens5 (persistent). Egress verified with
`curl -6`. The crawler already ran with `ipv6 = True`, so IPv6 nodes
ramp up without a restart. Note: none of this is in CloudFormation
(edge.yaml only covers CloudFront) — if the VPC is ever rebuilt, redo
by hand or codify then.

## Dashboard content

### "About / Methodology" page for pesquisa.hacknodes.xyz

**Status**: Open 2026-07-22. Write an About/Methodology section for our
dashboard, adapted from two sources:

1. **bitnodes.io original "About" text** (to adapt, not copy verbatim —
   ours crawls IPv4/IPv6/onion/I2P and lives in the `ifuensan/bitnodes`
   fork):
   > Bitnodes is currently being developed to estimate the size of the
   > Bitcoin network by finding all the reachable nodes in the network.
   > The current methodology involves sending getaddr messages
   > recursively to find all the reachable nodes in the network,
   > starting from a set of seed nodes. Bitnodes uses Bitcoin protocol
   > version 70001 (i.e. >= /Satoshi:0.8.x/), so nodes running an older
   > protocol version will be skipped. The crawler implementation in
   > Python is available from GitHub (ayeowch/bitnodes) and the crawler
   > deployment is documented in Provisioning Bitcoin Network Crawler.
   >
   > The crawler maintained by Bitnodes connects from these IP
   > addresses: 88.99.167.175, 88.99.167.186, 2a01:4f8:10a:37ee::2
   Our adaptation should state *our* crawl origin addresses (EC2 EIP +
   IPv6), the fork lineage, and the networks covered.

2. **21.ninja methodology pages** (reviewed 2026-07-22), two ideas
   worth considering:
   - `reachable-nodes/methodology`: DNS-seed bootstrap + recursive
     getaddr like ours; they discard advertised addresses older than
     **48h** before dialing (reachability drops exponentially with age).
     We currently rely on the crawler's 5-day max node age instead.
   - `unique-reachable-nodes/methodology`: estimates *unique nodes*
     (vs reachable addresses) by inferring each peer's supported
     network types from the composition of its addr advertisements,
     then weighting each address 1/N (N = network types detected), so a
     dual-stack+Tor node counts 1.0 instead of 3. Known limitation:
     can't dedupe multiple addresses of the same network type.
     **Do not adopt this** — we shipped it in July 2026 and withdrew it
     on 2026-08-07: a peer's addr advertisements describe the addresses
     it knows about *other* nodes, not its own, and the cross-network
     link a dedup needs is never disclosed (`GetLocalAddrForPeer()`
     answers with an address of the asking peer's own network). See
     `openspec/changes/archive/*-retire-unique-nodes-estimate/`. If the
     About page discusses unique counts at all, it should state that we
     publish no deduplicated count and why.

### Retraction fan-out: places that still cite the 1/N unique estimate

**Status**: Open 2026-08-07, opened by the `retire-unique-nodes-estimate`
change. The metric is gone from the code, the API (410), the MCP and the
dashboard, and the Delving draft carries an explicit retraction section.
These live outside this repo or outside the change's reach:

- **NLnet grant draft** — deliverable T3 lists weighted unique-node
  counts as something we produce. It no longer exists and cannot be made
  correct; rewrite T3 around the windowed per-network counts before the
  draft goes out.
- **The published hacknodes.com articles (es/en)** — **done 2026-08-15.**
  The retraction is carried explicitly, as decided (design.md, confirmed
  by ifuensan), as the dated section `2026-08-07 — Retraction: the
  unique-node metric was wrong` in both language versions. There is no
  BNOC post and no Delving post of ours to amend: neither was ever
  published, so no other surface of ours cites the estimate.
- **`openspec/changes/archive/2026-07-23-expose-latent-crawler-data/`** —
  describes the 1/N work as delivered. Archives are history and stay as
  written; this entry is the pointer that says the capability was later
  retired.
- **Host cleanup** — void since 2026-09-20: the EC2 host was terminated
  in the Proxmox migration and the file never existed on VM 114. Tasks
  5.3/5.4 of the change describe a host that is gone; they should be
  struck rather than done.

### I2P SAM crawl integration

**Status**: Done 2026-07-19. Live in production: 4.7k reachable I2P nodes.
Required three fixes beyond the initial SAM client (validated only against
a fake bridge): seed nodes (clearnet peers don't gossip I2P — ship 512
mainnet seeds from bitcoin/bitcoin), INFO instrumentation, and THE bug —
serialize_network_address classified .b32.i2p as IPv4 (it has dots) and
crashed the Bitcoin version handshake on inet_pton. No upstream PR
(ayeowch/bitnodes unmaintained); the fork is the living lineage.
