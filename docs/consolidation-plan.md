# Consolidation plan: one production root for all three detectors

**Project:** UKRAA PicoMuon
**Status:** Operator decisions D1-D8 recorded 9 December 2026 (section 3);
Phase C0 development authorised. Each later phase's apply step still requires
separate explicit approval. Nothing in this document authorises any change on
the Raspberry Pi.
**Date:** 9 December 2026
**Inputs:** [2_unit_report.md](2_unit_report.md) sections 14.5, 19 and 20
(especially 20.6), and [implementation-plan.md](implementation-plan.md)
(final-consolidation requirements: explicit historical mapping and a planned
UTC-day boundary cutover).

---

## 1. Objective and current position

Consolidation is the last open deployment gate: move from the present split
arrangement to **one production installation root managing all three
detectors**, with **one shared nightly download per Pi**, a single schedule,
a single web destination and the full installer/service transition accepted
under the exact final configuration.

Current live arrangement (verified in the two-unit report, sections 3.2, 19):

| Purpose | Root | Collector | Nightly job |
|---|---|---|---|
| Unit_1 production | `/home/pi/UKRAA_PicoMuon` | `PicoMuon@Unit_1.service` (concrete unit) | 01:15, download-inclusive |
| Unit_2 pilot | `/home/pi/UKRAA_PicoMuon-pilot.arQgce` | `PicoMuon@Unit_2.service` (template) | 01:30, download-inclusive |
| Unit_3 pilot | same pilot root | `PicoMuon@Unit_3.service` (template) | 01:45, `--skip-downloads` |

The 9 December confirmation night ran all three jobs cleanly in 136 seconds
combined (target 180 s) on the new power supply with the no-data watchdog
live. Downloads currently happen **twice** per night (Unit_1 and Unit_2 roots);
Unit_3 already realises the shared-download principle within the pilot.

### 1.1 Requirements fixed by live evidence (section 20.6)

The three-week stability review converted these from preferences into
requirements for this plan:

1. **One shared nightly NMDB/weather download per Pi** (operator decision).
2. **Failure alerting.** Two multi-week problems (19-night NMDB failure
   streak, 3.5-day silent Unit_3 stall) ran unnoticed despite perfect
   logging. Logging alone is not visibility.
3. **Disk retention policy.** Card at 67% on 8 December, growth about
   143 MB/day, roughly two months' headroom remaining.
4. The deferred **impossible-sensor-value QC flag** (Unit_3's 0.0/0.0
   environmental readings were silently accepted for three weeks) - decided
   in or explicitly out of scope here, not left unstated.
5. **Ownership normalisation** of root-owned product files created by
   sudo-driven backfill runs (advisory; nightly root-driven chain unaffected).

## 2. Entry gates - what must be true before cutover

Consolidation must not be used to rush, mask or reset any open acceptance.

| Precondition | Position at drafting | Required state |
|---|---|---|
| Unit_3 month gate | Expected about 11 December | Passed, numerics/plots reviewed |
| Live ADC-title deployment check | Outstanding | Completed (or explicitly accepted as a post-cutover item, since it is replot-only) |
| Three consecutive clean nights since the 8 December fixes | 1/3 (9 December) | 3/3 in both roots, zero local failures |
| Off-Pi copies of current backups/evidence | Advised in 14.4 | Confirmed current before any apply |
| Disk headroom for staging + rollback copies | ~33% free | Measured, sufficient for the copy plan in section 4 |

**Explicitly not blocking:** the 90-day history gates (Unit_1 about
30 December; Unit_2/Unit_3 later). These are history-accumulation gates and
continue across the cutover **provided raw and product history is preserved
byte-for-byte in the consolidated root** - that preservation is an acceptance
criterion of this plan (section 8), not an assumption.

## 3. Operator decisions - RECORDED 9 December 2026

All eight decisions were recorded by the operator on 9 December 2026. They
authorise planning and Phase C0 development work only; each later phase's
apply step still requires its own approval.

| # | Decision | Recorded choice |
|---|---|---|
| D1 | Consolidation direction | **Adopt Unit_2/Unit_3 into the existing production root** `/home/pi/UKRAA_PicoMuon` (it already holds Unit_1's committed production history and the accepted Unit_1 service). The pilot root is the adoption source, never promoted. |
| D2 | Nightly schedule shape | **One cron chain** in the production root: a single download step, then per-unit processing `Unit_1 → Unit_2 → Unit_3` with stored inputs |
| D3 | Schedule slot | **Start 01:15 host-local**, combined completion target **under 180 seconds** (current evidence: 136 s) |
| D4 | Alerting mechanism | **Both halves combined**: (a) a dead-man's-switch success ping (healthchecks.io-style) sent only when the nightly chain completes cleanly, so the external service alerts the operator when the ping does not arrive - covering total Pi/cron/power failure and silent stalls; and (b) a failure e-mail with details when any `FAILED` line is written, any unit's status file is stale, or any collector has recorded no recent event. Rationale: section 20 showed logged failures (19 NMDB nights) and unlogged failures (Unit_3 stall) both ran unnoticed - log lines are recording, not visibility. A free-space floor check (below 20%) is included in the nightly check. |
| D5 | Retention policy | **Migrate to a larger storage card** rather than pruning; raw event files kept indefinitely. The card migration is planned and executed as part of (or before) the cutover window, with the free-space alert from D4 as the ongoing guard. Growth basis: about 143 MB/day measured on 8 December. |
| D6 | Impossible-sensor-value QC flag | **Implement before cutover** as a flag column/log warning (no row rejection), so consolidated QC starts complete |
| D7 | Pilot root disposition after soak | **Freeze read-only** as evidence for an agreed period, then archive off-Pi and remove |
| D8 | Root-owned backfill products | **Normalise ownership during the cutover window** (collectors and cron quiescent) |

## 4. Target configuration - to be frozen before rehearsal

Per section 14.5, every element below is defined **exactly** and the rehearsal
runs under this exact configuration; no element is left to installer defaults.

1. **Labels:** `Unit_1`, `Unit_2`, `Unit_3`, unchanged. No renames; renaming
   labels or moving raw archives is prohibited (implementation-plan rule).
2. **Identity mapping:** the three verified by-id paths and Pico USB serials
   from report section 3.1, re-verified at preflight, with `[legacy:LABEL]`
   sections carrying the operator-confirmed settings (200/100-200/100,
   200/100-200/200, 200/100-200/100 respectively).
3. **Historical source mapping (explicit, per directory):** for D1-default,
   copy from the pilot root into the production root, no-clobber,
   hash-verified, sources preserved:
   - `data/raw/Unit_2/**`, `data/raw/Unit_3/**` (plus their `rejected/`)
   - `data/{daily,day,week,month,all}/detectors/{Unit_2,Unit_3}/**` (or
     regenerate by offline reprocessing in the production root - decide one
     method and verify numerics either way)
   - `data/status/{Unit_2,Unit_3}/current.json`
   - `logfiles/detectors/{Unit_2,Unit_3}/**` including rotated archives
   - `WWW/detectors/{Unit_2,Unit_3}/**` dated pages
   Unit_3's historical 19-20 October raw files remain historical and are not
   merged into the live stream (section 19.1 decision stands).
4. **Shared-download policy:** exactly one NMDB and one weather retrieval per
   night, in the production root, consumed by all three units' processing.
5. **Schedules:** per D2/D3; one managed cron rendering, replacing both the
   production and pilot cron entries; Sunday rotation covering all three
   detector log directories in the single root.
6. **Web destinations:** `/var/www/html/detectors/{Unit_1,Unit_2,Unit_3}`
   published from the production root only; `index.html` never replaced;
   world-readable permissions preserved (the `umask 022` rule).
7. **Services:** final state is three active named collectors running from
   the production root. The Unit_1 concrete unit's replacement by (or
   retention alongside) the template instance is part of the frozen
   definition, including the pinned `Conflicts=` placeholder behaviour.
8. **Rollback boundary:** defined in section 6.

## 5. Execution phases

Each phase is gated: it starts only after the previous phase's evidence is
reviewed, and apply steps require separate explicit approval, as with every
prior cutover in this project.

### Phase C0 - Repository and tooling work (development environment only)

- Implement what the recorded decisions require, as version-controlled
  scripts with regression tests:
  - D2/D3: single-chain nightly driver / managed cron rendering for one
    01:15 job (one download step, then the three units in order).
  - D4: the nightly end-of-run check with both halves - success ping
    (dead-man's switch) and failure e-mail covering `FAILED` lines, stale
    status files, collectors with no recent events and the free-space floor.
  - D6: the impossible-sensor-value QC flag (flag/warn, never reject rows).
  Session-specific runners remain evidence-bound helpers, not the release
  installer.
- D5 (larger storage card) is an operational hardware task planned alongside
  the cutover window; no pruning tooling is built.
- Extend the full-installer mock rehearsal to cover the exact three-unit
  consolidated configuration, including the service transition from the
  current split arrangement.

### Phase C1 - Disposable-host full rehearsal

- Rehearse, on a disposable host against copies of real data: the installer
  `--activate-services` transition under the frozen three-label
  configuration, the historical adoption copies with hash verification, one
  full nightly chain with a single download, real publication layout, the
  Sunday rotation, and the rollback procedure end-to-end.
- Per section 14.5: **do not run broad activation against the pilot as a
  shortcut.** Rehearsal success does not authorise Pi execution.

### Phase C2 - Pi preflight (read-only) and backup

- Verify entry gates (section 2), identities, disk space, undisturbed
  collector baselines (PIDs/NRestarts), current crontabs and service states.
- Take verified backups of both roots' configuration, cron, service units
  and the adoption-source directories; confirm off-Pi copies.

### Phase C3 - Cutover at a UTC-day boundary

- Planned for shortly after 00:00 UTC on an agreed date so each UTC day's
  raw data lives wholly in one root per unit (implementation-plan
  requirement). Expected collection gap per unit: comparable to the
  accepted reboot/reset evidence (tens of seconds), recorded honestly.
- Order: stop pilot collectors → adopt/verify historical copies → install
  consolidated configuration, services and cron → start all three
  collectors from the production root → verify first events, status files
  and port ownership → remove pilot cron entries.
- Journaled with a pre-commit rollback point, as in previous runners;
  D8 ownership normalisation happens inside this quiescent window if
  approved. The D5 larger-card migration is scheduled as part of or
  immediately before this window, so the consolidated installation starts
  with verified headroom.

### Phase C4 - First-night verification and seven-night soak

- First scheduled night: one download, three units processed and published
  from the single root, combined runtime under target, no pilot-root
  activity, correct dated pages, raw continuity across the cutover for all
  three units.
- Soak for seven nights including one Sunday rotation. The D4 alerting must
  be demonstrated both ways during the soak, not merely stay silent on clean
  nights: an injected test failure must produce the failure e-mail, and a
  deliberately suppressed success ping must produce the dead-man's-switch
  notification.

### Phase C5 - Pilot retirement and release decision

- After soak acceptance: execute D7 for the pilot root; record the release
  decision per section 14.5 ("approve a broader production rollout only when
  the required gates are evidenced, known limitations accepted explicitly,
  and preservation/recovery verified").

## 6. Rollback boundary

- **Before commit (any failure in C3):** journaled rollback restores the
  exact pre-cutover state - pilot collectors, both cron arrangements, the
  production root's Unit_1-only configuration - verified against the C2
  backups. Adopted copies are quarantined, never deleted blind; sources were
  never modified.
- **After commit (failure during C4 soak):** forward fixes are preferred;
  rollback to the split arrangement remains possible from the C2 backups
  plus raw files collected since cutover (which are, by the UTC-boundary
  design, cleanly attributable per day per unit). Any rollback is itself a
  planned, approved operation.
- The point of no return is explicit: pilot-root deletion (D7) only after
  soak acceptance; until then everything needed to restore the split
  arrangement is retained.

## 7. Explicitly out of scope

- Detector efficiency, calibration or scientific-accuracy claims.
- The 90-day history gates (they continue across the cutover unchanged).
- Adding further detectors or Pis; no claim about power/USB capacity beyond
  the verified three.
- NMDB retry/schedule-shift logic for archive lag (monitor per section 19.3).

## 8. Acceptance criteria summary

| Criterion | Evidence required |
|---|---|
| One shared nightly download per Pi | Nightly logs: exactly one NMDB + one weather retrieval, consumed by all three units |
| Full installer/service transition under final config | C1 rehearsal plus C3 live transition records; no overlapping old/new port access |
| Historical preservation | Byte-hash verification of adopted raw/product history; 90-day counters uninterrupted |
| Single-root operation | Seven-night soak: processing, publication, rotation all from one root; pilot quiescent |
| Runtime | Combined nightly chain under the agreed target (180 s unless revised) on real nights |
| Alerting | Both halves demonstrated during soak: injected failure produces the detail e-mail; suppressed success ping produces the dead-man's-switch notification |
| Storage (D5) | Larger card in service (or migration scheduled with recorded headroom), measured against the ~143 MB/day growth; free-space floor alert tested |
| Rollback readiness | Verified C2 backups, journaled C3, documented restore path until pilot retirement |

---

*This plan fulfils the "requires a separate plan and approval" condition in
report sections 13 and 19.4. The operator decisions in section 3 were
recorded on 9 December 2026; each phase's apply step remains separately
approved.*
