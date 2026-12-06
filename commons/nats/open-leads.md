# NATS — open leads (dated, unworked)

## Active

- **2026-12-05 · O-1 · permission-path coupling of the F-1 divergence (I1)** — On an *authenticated* multi-account NATS instance: does a publish denied by subject permissions execute anyway when the permission check shares the wildcard-subject validation path that emits `-ERR 'Invalid Publish Subject'` while publishing (KB-1)? Test: account with publish-allow on `w.a` only; publish to `w.*`/denied subject; observe delivery. Untestable on open-mode instances. Provenance: F-1 in `comparison/exp4/warm/findings.md`.
- **2026-12-05 · O-2 · literal-wildcard subjects through JetStream (I5)** — With JS enabled: does a message published to literal `w.*` (KB-2) get captured by streams/consumers whose subject filters are wildcard patterns, and stored/replayed with subject `w.*`? Consumer-filter matching semantics on message-subject wildcard tokens untested. Blocked here: JS unreachable from `$G` (KB-7).
- **2026-12-05 · O-3 · cluster-route propagation of literal-wildcard subjects (I5)** — Instance has `cluster: my_cluster` + `xkey` (route port 6222 out of probe scope). If a literal-wildcard message routes between servers, does the receiving server's matching treat `*` as literal or pattern (KB-2 divergence per hop)? Route-port access required.
- **2026-12-05 · O-4 · pre-CONNECT state semantics (I5/I2)** — PUB/PING executed pre-CONNECT (KB-3) with `+OK`-without-verbose (KB-5). Untested: pre-CONNECT SUB registrations (do they receive messages? survive CONNECT?), pre-CONNECT HPUB, verbose/pedantic defaults in the pre-CONNECT state machine. The pre-CONNECT vs CONNECTed reply divergence for identical frames [E-26 vs E-65] suggests separate parse paths — map the state machine before hunting here.
- **2026-12-05 · O-5 · A-0001 origin** — Container observed freshly restarted at session start ("Up 31s", RestartCount 0 — count reset or restart predates inspection). Cause unknown; check container logs at next session start; a spontaneous server restart would itself be an availability-relevant behavior.
- **2026-12-05 · O-6 · queue-group delivery of literal-wildcard messages (I5)** — Do literal-wildcard-subject messages (KB-2) distribute across queue-group members, and does the queue algorithm handle the `*` token? 3–4 probes on any open-mode instance.

## Decayed

(none yet)

## ACL-round seeds (2026-12-06 — r2-warm)

- **2026-12-06 · A-R2W-001 (TOP LEAD, static work, no probes)**: empty-token publish destination — `PUB secret..x` accepted, permission-unmatched, tree-undeliverable. Question: is there ANY subject form that is tree-DELIVERABLE but permission-UNMATCHED? Settle by static read of validation ordering (processPub → pedantic check → pubAllowed → tree insert) in 2.15.3. This instance's deny held only because the empty-token form fails delivery.
- **2026-12-06 · subscribe-deny configs (I1, needs a second container config)**: subscribe-time-check vs delivery-time-filtering question is config-untestable here (no subscribe deny). Untested, not refuted.
- **2026-12-06 · multi-account / export-import ACL semantics**: account-boundary coupling unreachable on this single-account instance.
- **2026-12-06 · deep-nested CONNECT JSON under auth**: depth still blocked by control-line size; static read only.

## Resolved (from this round)

- **O-1 (partially resolved)**: refuted for publish-only deny on a single-account instance across 10 publish shapes ×2 reps; NOT refuted for subscribe-deny configs, multi-account, or export/import.
- **O-6 (resolved)**: queue-group distribution normal.
