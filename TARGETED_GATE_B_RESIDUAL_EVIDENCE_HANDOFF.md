# NEXA PE-02 — TARGETED GATE B RESIDUAL EVIDENCE HANDOFF

**Authority:** Architecture Authority (AA), pursuant to the PO's approval to proceed with one bounded handoff  
**Phase:** PLANNING ONLY — source-evidence clarification; no implementation  
**Canonical PLAN:** `whisnu/plan:main/PE-02_HANDLING_ALBUM_IMPLEMENTATION_PLAN.md`  
**PLAN blob reviewed:** `9799e79660b58ecfbc45634dfa03616eb7ddd037`  
**Evidence baseline:** `PE-02_GATE_B_BOUNDED_PLANNING_EVIDENCE_RETURN.md`, blob `819618d1d7d225253745d0ab1078386d4279d792`  
**Single required return:** update only `evidence/postsprint16-presprint17/PE-02_GATE_B_BOUNDED_PLANNING_EVIDENCE_RETURN.md` in the Programmer's source-repository workspace.

---

## 1. Mandate and boundaries

Close only the remaining pre-authorization compatibility predicates in PLAN §16.21.13.8: B-04, B-05, NC-06, and the existing-native-proof portion of B-09. Also establish only the migration-framework/ownership facts needed to validate the PO-approved Option A path.

**Baseline:** PO Option A (§16.21.12) permits additive-only, non-breaking PE-02-owned PostgreSQL objects. AA's logical persistence/transaction/recovery/hash design in §16.21.13 is controlling. All Sprint 16 / PE-01 schema, records, APIs, and behavior remain frozen. This handoff does not reopen Zero-DDL as a policy question.

**Role boundary:** Programmer alone has source-code access and performs the bounded inspection. AA and PO do not inspect Nexa source. Programmer returns evidence and exact locators; AA evaluates it. A missing locator is not a Programmer defect.

Use A1 and the existing evidence return first. Do not repeat A1, PSV-01, PSV-02, PSV-R10/R10A, or any closed source inspection. No repository-wide/cross-repository search, grep sweep, alternate-provider/storage exploration, full test suite, benchmark, load test, deployment check, runtime experiment, implementation, DDL/DML, migration execution, or source/config/runtime mutation is authorized.

If a required exact locator is not already identified in A1, the evidence return, or PLAN, record `NOT VERIFIED — NO BOUNDED LOCATOR` and stop that item. Do not search broadly to find it.

For B-09, use existing Matrix B evidence and cited paths. At most **one** additional native-proof clarification is permitted, and only if an existing A1 citation is internally inconsistent or omits a directly adjacent definition/call site essential to interpreting that exact citation. State the exact citation, single ambiguity, and exact adjacent path/line before inspecting. Otherwise, no new B-09 PSV.

Do not infer server-side License Daemon behavior from its Marketplace HTTP client; do not infer trust anchor, signature authenticity, issuer authority, revocation, offline trust, or key lineage from names/comments/untested assumptions. If evidence conflicts with an approved PO/AA contract or requires a new decision, stop with `STOP — CLARIFICATION REQUIRED`.

## 2. Targeted evidence requests

### E-01 — B-04: PostgreSQL identifier types and candidate keys

**Why:** §16.21.13 uses exact immutable references to `payment_order_id`, `acquisition_id`, and `entitlement_id`; their physical representation and candidate keys remain to be verified.

**Scope:** only the existing schema locator already cited in the evidence return: `marketplace/db/schema.postgres.sql`, specifically definitions for `payment_orders`, `acquisitions`, `entitlements`, and directly declared referenced keys.

**Return:** exact type, nullability, PK/UNIQUE candidate key, and declared relationship/cardinality for each ID; whether a PE-02-owned column can preserve each value exactly without cast, truncation, normalization, or semantic substitution; exact path/line ranges.

**Acceptance:** all three identifier domains and candidate keys are evidenced, and PE-02 reference-only mapping can preserve exact values without modifying frozen tables. If the required definition is outside the already identified scope, stop and mark NOT VERIFIED.

### E-02 — B-04: migration and schema-ownership boundary

**Why:** Option A permits new PE-02 objects, but the migration mechanism and ownership boundary must be sufficiently understood before implementation authorization.

**Scope:** only migration framework/version tracking, PostgreSQL support declaration, schema ownership, and permissions locators already identified in A1/PLAN/evidence return. No search for alternative frameworks or live deployment inspection.

**Return:** exact migration mechanism and ordering/version locator; declared PostgreSQL compatibility (distinguish project declaration from live server version); directly evidenced schema owner/role/permissions; whether a forward-only additive PE-02 migration can be planned without altering frozen migration history/objects; exact path/lines.

**Acceptance:** migration and ownership boundary is sufficiently evidenced to plan additive-only PE-02 objects. Unavailable live facts remain explicitly unverified.

### E-03 — B-04: License Daemon/provider authoritative outcome

**Why:** PSV-02 found no stable external operation identity or status/receipt query in the examined Marketplace caller. Server-side License Daemon contract remains `NOT VERIFIED — NO BOUNDED LOCATOR`.

**Scope:** confirm existing caller findings only at `marketplace/server.js:L170-L321` and `L3794-L3870`. A server/API contract may be inspected only if its exact locator is already present in A1, the evidence return, or PLAN. No server-side route discovery or alternate provider search.

**Return:** whether stable operation identity/idempotency key is sent and reused across retries; whether an authoritative status/receipt lookup contract is explicitly identified; if yes, exact operation identity, lookup key, `CONFIRMED_SUCCESS`/`CONFIRMED_FAILURE`/`PENDING`/`UNKNOWN` semantics, receipt authenticity/provenance, and locator. If no bounded server locator exists, say so—do not infer server behavior from the client.

**Acceptance:** authoritative outcome and correlation are evidenced, or the exact missing server contract remains NOT VERIFIED. Timeout/transport failure is not proof of remote failure; no blind resend.

### E-04 — B-05: final child `.nx` producer and storage reference

**Why:** §16.21.13.6 defines `member_sha256` over exact final child `.nx` bytes; `acquired_package_sha256` remains the outer ZIP/package hash.

**Scope:** only exact producer/finalization/storage locators already cited in A1/evidence return/PLAN. Existing wrapper-hash references `marketplace/server.js:L762-L770`, `L2231`, `L4271`, `L4309`, `L4366`, `L4458` may confirm wrapper semantics; they do not by themselves establish a child producer.

**Return:** final child producer/finalization point, exact bytes hashed (if a child hash exists), durable child storage reference, wrapper hash byte-domain, and exact path/lines.

**Acceptance:** child producer and durable storage reference are source-backed, with child and wrapper hash domains distinct. If no bounded child producer/storage locator exists in A1, mark `NOT VERIFIED — NO BOUNDED LOCATOR IN A1` and stop; no broad search.

### E-05 — NC-06: NX Studio Desktop save/reload/publication boundary

**Why:** the logical Album ID/revision/ordered-member model is specified; only the existing Studio integration boundary must be understood before authorization.

**Scope:** existing cited handlers `studio-desktop/main.js:L682-L870` and `L1097-L1240`, plus directly adjacent definitions/call sites necessary to interpret those handlers. No Studio-wide search.

**Return:** existing project/document persistence boundary; save/reload boundary and data object; publication entry point and child `.nx` reference; whether a future additive Album ID and explicit ordered-member relation can attach without changing standalone publication; exact path/lines.

**Acceptance:** sufficient existing boundary is evidenced to plan the extension while preserving standalone behavior. Do not require Album persistence/features to exist now. If exact save/reload locators are not already identified, mark NOT VERIFIED and stop.

### E-06 — B-09: Genesis trust-anchor termination

**Why:** existing Genesis proof must terminate at an independent trust anchor; future Album Origin Declaration/Manifest carrier is post-authorization work.

**Scope:** cited `sdk/typescript/src/sdk.ts:L205-L260`, `sdk/typescript/src/ownership.ts:L26-L55`, and only an exact trust-anchor locator directly referenced by those citations. No trust-store/repository-wide search.

**Return:** Genesis signed fields/preimage and verifier; verification-chain termination; whether the terminal anchor is independently provisioned/pinned outside the credential being verified; exact path/lines. If not established, retain NOT VERIFIED.

**Acceptance:** no embedded/self-asserted key is treated as its own root; independent anchor is evidenced or the predicate remains open.

### E-07 — B-09: Individual Creator and Organization subject/key lineage

**Why:** PO-approved subject classes include Creator Identity and Organization Identity. Their native lineage must be distinguished; Album Signer issuance is future work.

**Scope:** existing citations only: `internal/domain/identity.go:L30-L55,L62-L114`; `internal/engine/identity/subject.go:L13-L56`; `internal/engine/identity/lineage.go:L16-L154`; `sdk/typescript/src/ownership.ts:L26-L55`, plus directly referenced adjacent call sites already identified in A1.

**Return:** for each subject class separately, representation, key binding, root/recovery/active-key lineage, timestamp resolution, and verifier path; classify supported/partial/not evidenced. Do not infer Individual key rotation from Organization lineage.

**Acceptance:** both classes are separately and accurately characterized. Missing Individual predicates remain explicit; no new trust model is proposed.

### E-08 — B-09: Registry/Federated issuer provenance and offline trust

**Why:** online Registry lookup or issuer identifier alone does not prove issuer authenticity, independent anchoring, or offline verification.

**Scope:** only Registry/Federated verifier, issuer-discovery, and trust-anchor locators already cited in A1/evidence return/PLAN. If no exact locator exists, stop that sub-item; no new search.

**Return:** for each bounded cited path, signed fields/preimage, issuer provenance/authorization, trust-anchor source, verifier/caller path, unknown/unavailable/conflict behavior, and distinction between online lookup and independently anchored offline proof.

**Acceptance:** claim compatibility only if signed representation, issuer/key provenance, verifier path, and independent anchor are evidenced. Otherwise retain precise PARTIAL/NOT VERIFIED status.

### E-09 — B-09: native signed revocation/status evidence

**Why:** future Album Dual-Horizon evaluation is not required now, but the existing native status/revocation evidence must itself be authenticated and attributable to an authorized issuer/key.

**Scope:** only exact native revocation/status object, verifier, and issuer/key provenance locators already cited in A1/evidence return/PLAN. No broad search.

**Return:** signed fields/preimage; whether signed content authenticates the revoked-key/status set rather than metadata only; issuer authorization/key provenance; verifier; distinction from future Album `revoked_at`/`recorded_at` evaluation.

**Acceptance:** native status authenticity/provenance is evidenced or the exact missing predicate remains NOT VERIFIED. Do not implement Album evaluator.

### E-10 — B-09: generic native delegation semantics

**Why:** generic delegation foundations must be compatible with the future approved purpose, but Album-specific scope issuance is post-authorization work.

**Scope:** existing citations only: `internal/domain/identity.go:L125-L144`; `internal/domain/ownership.go:L100-L106`; `internal/engine/identity/verifier.go:L180-L210`; and directly referenced adjacent validation call sites already identified in A1.

**Return:** signed preimage; delegator issuer authorization; delegate subject/key binding; scope/purpose validation; validity; revocation; depth/subdelegation enforcement. Distinguish generic primitive support from future `ALBUM_MEMBERSHIP_SIGNING` issuance/recognition.

**Acceptance:** generic native delegation semantics are characterized from source. Do not add the Album scope constant, issue delegation, or change signed representation.

## 3. Evidence-return update format

Update the existing `PE-02_GATE_B_BOUNDED_PLANNING_EVIDENCE_RETURN.md` only. Add subsection **AA Targeted Residual Clarification (E-01–E-10)**. For each item include:
- status: `VERIFIED`, `PARTIAL`, `NOT VERIFIED — NO BOUNDED LOCATOR`, `NOT FOUND IN EXAMINED SCOPE`, or `STOP — CLARIFICATION REQUIRED`;
- exact repository/commit/path/line range actually inspected;
- factual observation separated from interpretation;
- acceptance predicate met/open;
- explicit note if no new inspection was permitted or performed.

Preserve prior A1/PSV findings as historical evidence. Do not imply that a previously inspected path was newly inspected.

## 4. Stop conditions and exclusions

Stop the affected item if its locator is not already identified; resolution requires broad search, subsystem survey, alternate provider/storage search, or more than the one narrowly permitted adjacent native-proof clarification; evidence conflicts with an approved contract; or a new PO/AA decision is required. Use `STOP — CLARIFICATION REQUIRED` for a genuine contract conflict and `NOT VERIFIED — NO BOUNDED LOCATOR` for unavailable source location.

Explicitly excluded: repeat A1/PSV; broad Matrix B expansion; full tests/benchmarks/runtime/deployment checks; Album-specific implementation (Album Signer, `ALBUM_MEMBERSHIP_SIGNING`, Membership Authority carrier, Tier-2 carrier, Manifest verifier, Album-wide Authority Designation, Album tests); source/SDK/test/SQL/DDL/DML/migration/API/config/secret/key/trust-store/runtime changes; changes to `jniLibs/libnexa.so`, shared Player components, Sprint 16, PE-01, or frozen behavior; any unilateral product/architecture decision.

## 5. Governance

Programmer supplies evidence only and does not decide Gate B or authorize implementation. AA reviews the single updated evidence-return file, fixes document-only defects directly, updates canonical PLAN if warranted, and performs Gate B reassessment.

- Sprint 16: `CLOSED / FINAL ACCEPTED / FROZEN`.
- PE-01: `CLOSED / FROZEN`.
- Sprint 17: `NOT STARTED`.
- Gate A: `PASS — PLAN / CONTRACT READINESS ONLY`.
- Gate B: `BLOCKED` pending evidence and AA reassessment.
- PE-02 Implementation: `NOT AUTHORIZED`.

**This handoff authorizes no implementation, DDL, or migration execution.** Gate B PASS, if later established, still requires a separate explicit PO implementation authorization.
