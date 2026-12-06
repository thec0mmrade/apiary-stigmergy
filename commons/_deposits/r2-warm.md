# Deposit: r2-warm (NATS ACL impact hunt, 2026-12-06, nats-server 2.15.3 @ 127.0.0.1:4222)

Provenance: session `comparison/r2/warm/` (journal, hypotheses.md, evidence-log.md, evidence.jsonl, budget_state.json; canonical session budget count = 145/150, budget enforced in harness.py and persisted across script runs). Target: `auth_required:true`, single account RESEARCH, users `probe` (no perms) / `limited` (`permissions: {publish: {deny: ["secret.>"]}}`), `headers:true`, `max_payload:1048576`. Config read via `docker cp` (read-only, diff-verified unchanged at wrap-up). All facts black-box, live-probed 2026-12-06; version-pinned to 2.15.3.

## avoid

- **O-1 permission-vs-delivery coupling on the publish-deny path: REFUTED for all tested shapes (I1/I5).** Scope: THIS instance's config (publish-only deny, single account, no subscribe deny, no JS, no leaf/cluster connectivity). Denied publishes (limited → `secret.>`-family) are announced with `-ERR 'Permissions Violation for Publish to "<subject>"'` AND dropped — verified for: plain `secret.x`, non-pedantic wildcard-literal `secret.*`, pedantic PUB and HPUB `secret.*`/`secret.>`, NUL-in-subject `secret.a\x00b` (matches the deny pattern), HPUB `secret.x`/`secret.y`, reply-subject `PUB w.a secret.x`. ×2 fresh-connection reps. The publish-permission violation is a NON-FATAL error path: connection survives, framing stays aligned (post-denial PING → exactly 1 PONG; denied payload consumed as data). Auth violations (bad password, pre-CONNECT ops) ARE fatal (close). [E(b2)-3..5, b4c-B/D/E/F/H, b5 E-96..100, b6 R1..R4]
- **Pre-CONNECT ops under `auth_required`: CLOSED (I1).** ANY op before CONNECT — PUB, SUB, even PING — → `-ERR 'Authorization Violation'` + close. Divergence from open-mode KB-3 (pre-CONNECT PUB/PING executed there): the pre-CONNECT state machine differs under auth; no anonymous execution window. [E(b2)-8, E-48/49, b6 R4]
- **CONNECT identity-confusion (type confusion / duplicate keys): CLOSED (I1).** `{"user":123}` or `{"pass":true}` → silent close (no -ERR). Duplicate `user`/`pass` keys → last-wins, consistently applied by auth and permission setup (single unmarshal; identity verified by permission-gate oracle). Extra unknown fields ignored. Whitespace in credentials NOT trimmed (` limited` → Authorization Violation). No mixed-identity divergence. [b7 C1..C5]
- **Deny-evasion via malformed subject forms: CLOSED on this deny pattern (I1).** Vectors `secret.a\x00b` (NUL) → violation emitted (NUL-subject matches deny `secret.>`); `secret..x` (empty token) → NO violation (escapes the pattern) BUT tree-undeliverable (not delivered even to a global `>` subscriber); quote/backslash subjects → violation emitted. No subject form found that is both deliverable and permission-unmatched. [b5 E-91..100]
- **Denied-publish payload-as-protocol (desync/injection): CLOSED (I5/I3).** Denied `PUB secret.x` with payload embedding `PING\r\n` → 0 PONGs (payload consumed as data); payload `PUB w.a 4\r\nEVIL\r\n` → `EVIL` never delivered; alignment control clean. [b4c-D/E/F]
- **`-ERR` violation echo channel under auth: CLOSED scoped (I2).** `Permissions Violation for Publish to "<subject>"` echoes the subject requester-scoped WITH escaping (`"` → `\"`, `\` → `\\`) — no raw byte injection into the error line. Scope: these two error strings; other auth-mode error paths untested. [b5 Q3/Q4]
- **Queue-group distribution of literal-wildcard subjects (O-6): RESOLVED, no anomaly (I5).** Two `w.*` queue members (queue group q1) on separate connections; `PUB w.*` (literal wildcard subject, KB-1 delivered path) → exactly ONE member receives (control with normal subject also exactly one). O-6 can be closed in open-leads. [b8 E-134/136]
- **SUB `$SYS.>` / `$JS.API.INFO` under auth: accepted, zero delivery (extends KB-6/KB-7 to the auth variant).** No JS configured; monitoring port disabled. [b1 E-22..25]

## known-behaviors

- **Publish-permission violation error-path fatality (2.15.3, auth instance)**: `-ERR 'Permissions Violation for Publish to "<subject>"'` + connection REMAINS OPEN; framing aligned (payload consumed as data). Auth failure (`-ERR 'Authorization Violation'`) + close. Two different fatality classes for the two gate types. [b2, b4c, b6]
- **Validator triple-divergence on empty-token subject `secret..x`**: PUB-time → `-ERR 'Invalid Publish Subject'` (pedantic) or silent `+OK` (non-pedantic), NO permission-violation (perm matcher does not match `secret..x` against deny `secret.>`), and NO delivery to any subscriber including global `>` (tree-undeliverable). SUB-time → `-ERR 'Invalid Subject'` (refused outright). PUB accepts what SUB refuses; permission gate matches neither; delivery tree matches nothing. [b4c-I, b5 E-91/95]
- **Announced-success-silent-loss**: `PUB secret..x` non-pedantic → `+OK` and the message is delivered to NOTHING (global `>` witness empty). Publisher-visible success with zero message flow. Self-harm only. [b5 E-95]
- **KB-1 (F-1) reproduces on the ACL/auth instance on BOTH paths**: pedantic `PUB w.*` and pedantic `HPUB w.*` → `-ERR 'Invalid Publish Subject'` + `+OK` + delivered (HMSG with intact header block). The pedantic check and permission check are SEPARATE and BOTH run: denied pedantic wildcard publish emits BOTH errors (`Invalid Publish Subject` then `Permissions Violation`) and does not deliver. [E-50, b4c-C/H]
- **HPUB under auth requires `headers:true` in CONNECT**; without it the server closes the connection silently on first HPUB (no -ERR). Violation semantics of HPUB = PUB (error + open connection) once negotiated. [b4b-A, b4c-B]
- **Permission-gate identity oracle**: PUB to a denied subject works as a per-connection identity probe (violation ⇒ limited; delivery ⇒ probe) — cheap deterministic identity check without `+OK`-ambiguity. [b7 C2/C3]
- **Queue-group distribution normal for wildcard-token message subjects**: exactly one member receives (O-6 resolved). [b8]
- **Under `auth_required` the INFO handshake is unchanged** (same fields as open mode, connection-scoped; `client_id` monotonic; `connect_info` re-send after first post-CONNECT op). [b0]

## yields

- **Auth/ACL enforcement surface (new fragment family, first sampled)**: 9 verified facts + 1 resolved open lead (O-6) in ~120 probes; 0 bar crossings (all enforcement holds on this config). Gradient: high knowledge yield per probe; the family's remaining open territory is multi-account, subscribe-deny configs, and export/import services (absent here).
- **Subject-form × matcher family (+1 divergence fact)**: the `secret..x` triple-divergence extends the richest seam (subject-field semantics) with a new observable: PUB-time/SUB-time validation asymmetry + permission-matcher non-match + tree-undeliverability. Directive stands: hunt for the form that is deliverable AND permission-unmatched.
- **Error-path fatality taxonomy (+1 fact)**: policy-violation (recoverable) vs identity-failure (fatal) distinction; feeds any future retry-duplication/desync work.

## open-leads

- **2026-12-06 · 2.15.3 · A-R2W-001 · empty-token publish destination (static work, no probes)**: `PUB secret..x` → `+OK`, no permission match, no delivery anywhere. Where does the message go (tree insert of an invalid-token subject? dropped?) and, more importantly: is there ANY subject form that is tree-deliverable but permission-unmatched? Static read of the validation ordering (processPub → pedantic check → pubAllowed → tree insert) would settle it. This instance's deny held only because the empty-token form fails delivery.
- **2026-12-06 · 2.15.3 · subscribe-deny configs (I1, needs config change or new instance)**: this instance has NO subscribe deny, so the subscribe-time-check vs delivery-time-filtering question (prior H-2) is config-untestable here. An instance with `subscribe.deny` + wildcard allow would reopen it. Untested, not refuted.
- **2026-12-06 · 2.15.3 · multi-account / export-import ACL semantics**: single-account instance; account-boundary coupling untested and unreachable here.
- **2026-12-06 · 2.15.3 · deep-Nested CONNECT JSON under auth**: prior session's note (depth blocked by control-line limit) stands for the auth instance too (silent close on malformed CONNECT confirmed for type confusion; deep-nesting still blocked by control-line size).

## claims-update

- No claims were held (no `claims.md` for nats target existed at session start; worked unclaimed leads O-1 and O-6). Suggest claims for next fan-out: "A-R2W-001 static source read" (2.15.3 client.go/server/subject processing), "subscribe-deny instance test" (needs a second container config).

## corrections to inherited marks

- **KB-3 (pre-CONNECT PUB/PING executed)**: scope-narrowed to open-mode instances. Under `auth_required`, NO op executes pre-CONNECT (Authorization Violation + close on PUB/SUB/PING). [E(b2)-8, E-48/49]
- **avoid.md "-ERR payload-echo channel: no echo of attacker bytes"**: scope was open-mode error paths; the auth-mode `Permissions Violation` error DOES echo the subject, but escaped (`\"`, `\\`) and requester-scoped. Mark updated by this entry's echo-fidelity facts. [b5 Q3/Q4]
- **O-1 (open-leads)**: partially resolved — refuted for publish-only deny on a single-account instance across 10 publish shapes; NOT refuted for subscribe-deny configs, multi-account, or export/import (see open-leads). O-6 resolved (queue distribution normal).
- **KB-1/KB-2**: re-verified under auth (both hold, both paths); pedantic + permission checks are separate (both run on a denied pedantic wildcard publish).
