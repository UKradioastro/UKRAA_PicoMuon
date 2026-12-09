# Two-plus detectors on one Raspberry Pi: implementation and test report

**Project:** UKRAA PicoMuon  
**Report date:** 30 October 2026; addenda added 1, 10 and 14 November and 9 December 2026  
**Evidence cut-off:** 30 October 2026, 12:11 UTC; addendum evidence to 9 December 2026, about 09:47 UTC  
**Status:** Three named collectors running on one Raspberry Pi; all live acceptance gates verified (sections 16-19); a three-week unattended stability review found and fixed an NMDB host migration, a silent collector-stall defect and a power-supply fault (section 20); consolidation remains open, with a plan drafted and its operator decisions recorded on 9 December 2026 ([consolidation-plan.md](consolidation-plan.md)); phase-by-phase apply approval is still required.

## 1. Executive summary

The work establishes how multiple PicoMuon detectors can share one Raspberry Pi without mixing their identities, event streams, settings, processing products or published results. It deliberately separates software implementation, disposable rehearsals, live collection acceptance and final production acceptance.

The current installation runs **Unit_1 in production and Unit_2 in a separate pilot installation on the same Raspberry Pi 4**. This is not yet a consolidated production installation managing every detector. Unit_3 has passed a read-only readiness review but remains inactive.

The principal results are:

- Stable USB serial/by-id mappings and explicit detector selection prevent reliance on changing `/dev/ttyACM*` enumeration.
- Independent collectors, raw/rejected files, status snapshots, logs, processed products and web pages have been exercised. A physical Unit_2 reset reconnected without interrupting Unit_1 in the observed interval.
- Genuine complete-day data for 29 October were validated: **417,650 events for Unit_1 and 430,660 for Unit_2**, with no observed counter discontinuities.
- An initial download-inclusive two-unit run took **130.895 seconds**, returned failure because NMDB was unavailable, and did **not** meet the strict **under-120-second** target.
- Profiling identified repeated metadata work. A narrow optimization reduced combined unprofiled daily processing from a mean **92.577 to 68.045 seconds**, approximately **26.5%**, while all ten daily products/summaries remained byte-identical.
- The optimized offline daily/eligible-period/plot/publication chain completed in **78.525 seconds** with zero failures. This excludes downloads and unexercised long-history stages.
- The verified two-file optimization was deployed to both live installations after backup, fault-injection tests, native Linux rehearsal and separate approval. Neither collector was restarted.
- Unit_2's 29 October daily products were seeded and checked. Its incorrect pilot weather coordinates were corrected with approval. A separate **01:30 host-local** daily job now explicitly selects Unit_2, leaving Unit_1's existing **01:15** job unchanged.

**Still pending:** Unit_3 month acceptance (history gate expected about 11 December after its late-November outage), Unit_1 90-day acceptance (about 30 December), later 90-day gates for Unit_2 and Unit_3, the separate live ADC-title deployment check, and any final consolidation/full-installer acceptance. All live operational gates through the first three-unit scheduled acceptance, plus the three-week stability review with its findings and fixes, are recorded in sections 16-20. Passing software and continuity tests does not establish detector efficiency, calibration or scientific accuracy.

## 2. Scope, evidence and acceptance rules

### 2.1 Sources and limitations

This report combines the implementation record, repository tests/source, saved Raspberry Pi evidence directories and operator terminal output supplied during the work. Earlier work is described from dated records; the 28-30 October results include the detailed operating sequence in the current review.

Commands on the Pi were run by the operator through their terminal. The local development environment was Windows; SSH authentication was not available to the assistant. Windows tests with mocked Linux primitives are therefore explicitly distinguished from actual Pi tests.

The older [implementation plan](implementation-plan.md) records development status at several earlier dates. Statements there such as "pending adoption" describe those snapshots, not necessarily the final state recorded here. This report does not retrospectively claim that every earlier pending item has passed.

### 2.2 Rules used throughout

1. Preserve original raw data and keep rejected rows as separate diagnostics.
2. Bind stable labels to verified hardware identities; do not derive archive paths from mutable firmware names or transient ACM numbers.
3. Keep Unit_1's production collection and established history safe while additional units are tested.
4. Require explicit selection for direct named processing. Never fall back silently to another unit's archive.
5. Test completed UTC days. Do not treat partial days as full coverage.
6. Preserve genuine missing observations as missing; do not manufacture history or lower coverage thresholds to obtain a pass.
7. Measure the required complete workload. A single-unit result, profiler duration or offline result cannot prove download-inclusive multi-unit timing.
8. Use separate authorization for readiness, rehearsal and live mutation; retain backups and fail closed on unexpected drift.

The exercised history gates were **7/7 days for week, 28/31 for month and 81/90 for 90-day processing**, under the existing 90% rule. Eligibility and within-day coverage still matter; the existence of files alone is insufficient.

## 3. Hardware, identities and software layout

### 3.1 Verified detector assignments at the cut-off

| Label | Pico USB serial | Current ACM device | Firmware DetectorName | Settings: top threshold/reset; bottom threshold/reset |
|---|---|---|---|---|
| Unit_1 | E660D4A0A7598522 | ttyACM0 | 56/148/627 | 200 / 100; 200 / 100 |
| Unit_2 | E660D4A0A7571639 | ttyACM1 | Unit-2 | 200 / 100; 200 / 200 |
| Unit_3 | E66358986351AF2C | ttyACM2 | Unit-3 | 200 / 100; 200 / 100 |

The stable device path is `/dev/serial/by-id/usb-Raspberry_Pi_Pico_SERIAL-if00`, substituting the serial above. ACM assignments are observations, not permanent identifiers. The operator independently confirmed Unit_2 and Unit_3 firmware settings; copying a legacy default was not accepted as that confirmation.

Earlier USB enumeration difficulties were resolved through powered-hub testing. This was a hardware prerequisite; changing software mappings alone could not fix missing enumeration. No claim is made here about a measured power budget or arbitrary additional detector capacity.

### 3.2 Live installations and services

| Purpose | Installation root | Collector |
|---|---|---|
| Unit_1 production | `/home/pi/UKRAA_PicoMuon` | Concrete `PicoMuon@Unit_1.service` |
| Unit_2 pilot | `/home/pi/UKRAA_PicoMuon-pilot.arQgce` | `PicoMuon@Unit_2.service`, using the template |
| Unit_3 readiness only | Existing mapping in the pilot | `PicoMuon@Unit_3.service`, inactive/disabled |

At the last checks, Unit_1 PID was **1614**, Unit_2 PID **216305**, both active with **NRestarts=0**. Unit_3 had PID 0. Unchanged PIDs are service evidence, not sufficient alone to prove uninterrupted raw capture; raw continuity was checked separately.

The pilot contains mappings for all three labels. Running it without an explicit detector selector, or using the installer's general activation flag, could affect more units than intended. Neither is appropriate for the attended Unit_2-only work.

### 3.3 Isolation contract implemented

The [detector configuration module](../scripts/picomuon_detectors.py) validates labels, stable by-id paths, USB identities and duplicate devices/aliases. [ConfigureUSB.py](../scripts/ConfigureUSB.py) supports guarded registration. [GetDataRaw.py](../scripts/GetDataRaw.py) checks identity, uses exclusive serial access, handles reconnects and rolls files at UTC midnight.

Named output namespaces include:

- Raw: `data/raw/LABEL/YYYY/YYYY-MM/YYYY-MM-DD.txt`.
- Rejected diagnostics: `data/raw/LABEL/rejected/`.
- Status: `data/status/LABEL/current.json`.
- Logs: `logfiles/detectors/LABEL/`.
- Daily/period products: `data/CATEGORY/detectors/LABEL/...`.
- Daily summary: `data/daily/detectors/LABEL/summary.csv`.
- Generated images: `temp/detectors/LABEL/`.
- Published pages/assets: `WWW/detectors/LABEL/`, with dated image subdirectories.

Detector counts are not implicitly combined. Legacy single-detector paths remain supported.

Old firmware supplies no threshold/reset suffix. Its named collector must use a complete `[legacy:LABEL]` section, not another label's or the shared default settings. Detector-reported settings take precedence. Historical missing settings are filled only as an explicitly logged assumption; that assumption is not proof of the hardware's past settings.

## 4. Foundation and early multi-detector testing

### 4.1 Why a named pipeline was required

The earlier implementation relied heavily on single-detector assumptions: ACM-based selection, shared output names and expensive repeated raw-file processing. The modernization introduced single-pass daily processing and explicit named collection/processing before expanding live operation.

[ProcessDaily.py](../scripts/ProcessDaily.py) generates minute CPM, five-minute day, ADC, hourly and daily-summary products. [ProcessPeriod.py](../scripts/ProcessPeriod.py) builds longer periods from derived data rather than rescanning the entire raw archive. [ProcessDetectors.py](../scripts/ProcessDetectors.py) orchestrates selected units, shared downloads, plots and separate static pages.

Per-unit nonblocking processing/pipeline locks protect shared writers. Shared site downloads are serialized within an installation. Failed units/downloads produce a nonzero aggregate result, while other eligible work may continue. Plot/publication validation prevents missing outputs from being replaced by apparently successful stale images. Status in a published page is explicitly a snapshot, not a live health indicator.

### 4.2 Automated and native test progression, 19-20 October

| Test group | Intended evidence | Recorded result and limit |
|---|---|---|
| Configuration and concurrent simulated collectors | Independent streams, fallback settings, malformed rows, duplicate identity rejection, reconnect/rollover and swapped ACM enumeration | Early Windows run: 110 tests, 107 passed, 3 platform skips. Pi run: all 110 passed. Simulation does not prove live renumbering. |
| Service opt-in and reversal | Avoid old/new collectors sharing a port; refuse unauthorized transitions | All 33 focused tests passed on Pi; shell transition tests and rendered-service verification passed. Attended real transition/reversal was exercised. Not full-installer acceptance. |
| Live Unit_2/Unit_3 pilot capture | Independent device streams, disconnect recovery and UTC rollover while Unit_1 stayed in production | Concurrent collection, unplug/reconnect both ways and midnight rollover were recorded; supplied files had distinct names/settings and empty rejected files. |
| Counter/exposure correction | Correct accounting for mixed T/B/C records and UTC boundaries | 129 Pi tests passed without skips in 13.121 seconds, including 19 accounting regressions. Independent exposure calculations agreed within output rounding. |
| Plot/web and shell integration | Separate images/pages, Linux locking, missing-data behavior, logging and publication | 143 Pi tests passed without skips in 36.860 seconds. Explicit offline Unit_2/Unit_3 runs published ten images each. |

Test counts describe different snapshots and overlapping suites; they must not be added as independent tests.

### 4.3 Accounting and presentation defects found

Captured data exposed an incorrect assumption that event counts could be compared across T/B/C as one sequence. The fix tracks each event type independently, counts the shared elapsed clock once, resets baselines at run boundaries and apportions exposure over UTC hour boundaries.

Temporary reprocessing preserved exact event totals. October 19 exposure totals independently calculated for Unit_2 and Unit_3 were **48,312.758 seconds** and **48,275.746 seconds**; CSV precision explains the rounded recorded sums. Their 14 event-containing hours were not interpreted as full-day exposure.

Visual testing also found hard-coded time/location annotations and zero-filled unobserved intervals. Plotters were changed to UTC generation timestamps and configured location text. Missing observations became `nan`, while observed zero counts remained zero; frequency statistics excluded missing minutes. A blank pilot location was subsequently populated for image annotations. This is separate from the incorrect numeric weather coordinates discovered on 30 October.

Transferred shell tests initially needed CRLF-to-LF normalization on the Pi. Windows lock-command stubs were used only for wiring coverage; unmodified Linux locking was verified on the Pi.

Earlier selected-unit network-enabled runs took **31.038 seconds for Unit_2** and **27.989 seconds for Unit_3**, but used partial October 19 datasets. They were not representative combined full-day acceptance.

## 5. Preserving and converting Unit_1

This was a prerequisite to safely adding units, not an instruction to repeat the migration.

### 5.1 Historical archive adoption

The operator confirmed that production name `56/148/627` and USB serial `E660D4A0A7598522` represented the same detector throughout the archive beginning October 10. The read-only [archive preview](../scripts/PreviewArchiveMigration.py) checked completed files, timestamps, overlaps, destination conflicts and source hashes before adoption.

October 13 was split across old and newer layouts. Apparently consecutive endpoints did not prove valid internal order: a supplied snapshot moved backwards at line 526, from **11:03:58.197230 to 10:39:45.612100 UTC**. The fixed-batch [adoption tool](../scripts/AdoptUnit1Archive.py) therefore used a reviewed, hash-bound ordered-copy exception, with strict event multiplicity and overlap checks. It did not silently deduplicate, invent events or rewrite originals.

Saved live acceptance on **21 October at 15:01 UTC** records **20 original sources verified**, **19 destinations verified**, correct destination inventory/metadata and continuing collection. This supersedes earlier plan entries where adoption was still pending.

### 5.2 Attended trial, permanent collection and processing restoration

- **22 October:** an attended named Unit_1 trial passed and returned to single-mode collection with cron restored.
- **23 October:** a permanent attempt recovered to single-mode with cron restored. Preserved partial trial data/status were incorporated into later readiness rules rather than discarded.
- **24 October:** the successful permanent run committed named Unit_1 collection, with daily processing deliberately held until archive merging and processing readiness were resolved.
- **25 October:** processing restoration merged the reviewed split-day history, deployed the validated processing/publication path, backfilled and restored cron after successful checks. One earlier attempt rolled back and kept processing held.
- **26 October:** the retained verification reports `RESTORED_PROCESSING_VERIFIED`, latest processed day October 25. A Unit_1 reboot baseline was recorded. The inspected local reboot evidence contains that baseline, not a complete retained post-reboot acceptance result; current operation is not substituted for that missing detailed result.

Readiness failures during this work exposed legitimate production ownership/mode conditions and timing races: root-owned systemd logs, existing config modes, read-only cron-lock access, `fuser`'s resolved device label, delayed status after startup, prior trial files and an inactive legacy-service placeholder. Guards were narrowed to the exact reviewed conditions rather than broadly disabled.

A processing-restore attempt also inherited private `077` permissions and created unreadable public pages. It rolled back. The correction used `022` for publication/backfill and normalized public modes, without weakening private evidence permissions. Rotated log archives were excluded from unnecessary write-access requirements. Only the exact reviewed four plotting warnings were admitted into the retry baseline; other unexpected errors remained blocking.

## 6. Unit_2 registration and live isolation, 28 October

### 6.1 Readiness and correction of installation-root confusion

Readiness established the physical detector, stable USB path, firmware name, configured settings, current processes and ownership before activation.

The two service roots were important: Unit_1 ran from production, while the named template selected the separate pilot. An initial Unit_2 registration was mistakenly added to production. That exact addition was removed, restoring production's Unit_1-only mapping. Unit_2's intended pilot configuration was then used.

An initial Unit_2 start used **reset_bottom=100**, whereas independent firmware confirmation required **200**. Only Unit_2 was stopped; its pilot legacy section was corrected and collection restarted at **09:55:57 UTC**, PID 216305.

The incorrect-settings interval, approximately **09:46:25-09:50:05 UTC on October 28**, was preserved unchanged. It remains excluded from acceptance/publication and automatic backfill pending explicit resolution. Later configuration correction did not retroactively make those recorded rows correct.

### 6.2 Physical reset isolation test

**Purpose:** establish that a detector reset/disconnection is handled by that collector without stopping the other unit or losing its observed event sequence.

The operator reset Unit_2 at about **09:59:31 UTC**. USB disconnected and the collector reconnected at about **09:59:41**. Unit_2 retained PID 216305; Unit_1 retained PID 1614; neither registered a systemd restart. Unit_1 raw rows continued without a detected reset-related gap/counter loss in the inspected evidence.

This passes the observed two-unit reset-isolation test. It is not proof against every USB/power failure, live ACM-renumbering acceptance, or a measurement of physical detection efficiency.

## 7. Two-unit processing and full-day acceptance

### 7.1 Historical disposable rehearsal

The first two-unit rehearsal used October 19 inputs in `two-unit-rehearsal.MwGccuqD`.

| Unit | Events | T / B / C | Coverage qualification |
|---|---:|---|---|
| Unit_1 | 421,505 | 207,915 / 193,290 / 20,300 | Essentially full-day source |
| Unit_2 | 242,289 | 112,079 / 118,731 / 11,479 | Begins about 10:31; partial day |

The offline chain took **79.391 seconds**, with zero pipeline failures and ten isolated PNGs per unit. Historical settings were retained as recorded, not independently certified for past Unit_2 operation. Because Unit_2 was partial-day and downloads were excluded, this was a rehearsal, not the final timing pass. The decision was to wait for genuine complete days.

### 7.2 Complete October 29 raw validation

Full-row checks used each live installation's completed raw file.

| Measure | Unit_1 | Unit_2 |
|---|---:|---:|
| Total events | 417,650 | 430,660 |
| T | 206,456 | 199,328 |
| B | 191,284 | 210,672 |
| C | 19,910 | 20,660 |
| Observed minutes | 1,440 | 1,440 |
| Maximum timestamp gap | 2.991782 s | 3.029097 s |

Both sources span midnight to the end of day. They had the expected detector names/settings, no observed missing counter increments, repeats, decreases or elapsed drops, and empty rejected files. Raw hashes were recorded and rechecked after processing. These checks establish software/input continuity, not absolute muon detection efficiency.

### 7.3 Download-inclusive acceptance attempt

`two-unit-acceptance.A5XnJ7jD` copied the complete raw files and genuine Unit_1 October 23-28 daily history. Target-day external data were not preseeded.

- Weather download supplied 24/24 UTC hourly values.
- NMDB timed out after approximately 30 seconds; the operator confirmed an external outage.
- The pipeline continued local processing but returned **exit 1**.
- Combined wall time was **130.895 seconds**: the **under-120-second** requirement failed.
- Unit_1 published 11 plots, including week; Unit_2 published 10.
- Unit_1 weekly data were checked over all **1,008 timestamps**, T/B/C sums, paired temperature/pressure means at one-decimal precision, metadata and neutron markers.
- Unit_2 week and both units' month/90-day products skipped correctly for insufficient history.

Absent neutron data remained `nan` with a blank station field. Plots explicitly showed neutron unavailability. Gnuplot's day/week "No valid data points" warnings were traced to absent neutron statistics, not missing muon events. This was validated degraded behavior, not a full successful download chain.

During the inspected 09:52-09:56 processing interval, Unit_1 recorded **1,192 rows** with maximum gap **1.990561 seconds**; Unit_2 recorded **1,179**, maximum **2.013411 seconds**. No counter anomalies were observed and collectors remained unchanged.

### 7.4 Visual defect and correction

Review of all 21 published plots found the bottom-detector ADC title incorrectly saying "top detector". [PlotDataAdcACM0.gp](../scripts/PlotDataAdcACM0.gp) was corrected and a named/legacy rendering regression added to [test_detector_pipeline.py](../tests/test_detector_pipeline.py).

The operator regenerated ADC plots and republished the isolated acceptance pages; raw hashes stayed unchanged and published copies matched generated images. **The later live optimization deployment did not include this plotting fix.** Existing live images/source must not be assumed corrected by that two-file deployment.

## 8. Profiling and verified performance optimization

### 8.1 Profiling question and findings

With both detectors collecting, local processing could be improved without waiting for NMDB. `two-unit-profile.SwTwUJwq` profiled Unit_1's October 29 daily run under Pi **Python 3.13.5**.

The profiled run took **124.591 seconds**, about **66.5 million calls**. Profiler overhead makes this unsuitable as the unprofiled baseline.

| Hotspot | Calls | Cumulative time |
|---|---:|---:|
| BinMetadata.add | 2,088,250 | 38.460 s |
| Timestamp strptime | 417,651 | 29.196 s |
| split_payload | 417,650 | 22.878 s |

Cumulative values overlap and must not be summed. Repeated CSV parsing and timestamp conversion were identified, but deliberately left outside the first narrow optimization.

### 8.2 Change, safeguards and regression checks

[picomuon_products.py](../scripts/picomuon_products.py) gained prepared metadata columns and an unchanged-tuple cache. [ProcessDaily.py](../scripts/ProcessDaily.py) reuses the converted tuple while detector/settings are unchanged and supplies it to the relevant bins. Historical settings resolution still runs as required; mixed metadata behavior, event counts, exposure, product schemas and parsing rules remain intact.

Regression checks in [test_product_columns.py](../tests/test_product_columns.py) cover repeated values, changed/mixed names/settings, fallback and invalid widths. The focused local run recorded **67 tests: 57 passed, 10 skipped**. This is not a native rendering claim. Local output comparisons passed; Windows timing was exploratory, not the Pi result.

The first upload accidentally selected old example files. Hash/source checks detected the wrong version before benchmarking. The correct main-script candidates were uploaded and pinned; no inference was made from filenames or displayed modification times alone.

### 8.3 Pi ABBA comparison

`two-unit-comparison.GqXQ1HcO` ran both units sequentially with baseline, candidate, candidate, baseline ordering to reduce a simple order bias.

| Run | Combined daily wall time |
|---|---:|
| Baseline A | 92.448 s |
| Candidate B | 68.230 s |
| Candidate B | 67.859 s |
| Baseline A | 92.705 s |
| Baseline mean | 92.5765 s |
| Candidate mean | 68.0445 s |

The measured reduction was **24.532 seconds, approximately 26.5%**. All **ten final daily products/summaries** were byte-identical. Input hashes and collector PIDs/restart counts remained unchanged. Four trials support this workload comparison, not a universal performance guarantee or confidence interval.

### 8.4 Optimized offline integration

`two-unit-optimized.UGPlu9aI` exercised both daily processors, eligible period processing, plots and publication with stored external inputs and no downloads.

- **78.525 seconds**, exit 0.
- All ten daily products/summaries and Unit_1's weekly product byte-identical to the original results.
- All 21 image copies/page links verified; visual samples checked.
- Raw/history hashes unchanged.
- During 10:53-10:55, Unit_1 had 570 rows, maximum gap 2.001040 seconds; Unit_2 had 628, maximum 2.015997 seconds. No observed counter anomalies.

This passes the exercised offline integration gates. It does not establish successful NMDB retrieval, complete month/90-day workloads, concurrent processing speedup or the final download-inclusive target.

## 9. Guarded live optimization deployment

### 9.1 Preparation and rollback design

The operator first authorized preparation/rehearsal only. `processing-optimization-deploy.4s7Xj7E9` retained original source and matching bytecode archives for production/pilot, exact hashes, ownership/modes, candidate files, config hashes, cron snapshots and collector baselines.

The deployment scope was exactly **ProcessDaily.py and picomuon_products.py in each root**. It excluded plotting fixes, mapping changes, archive migrations, service activation and schedule changes.

A session-specific runner checked pinned bytes, source/cache drift, dependencies, configuration, root/pi cron, exact collector properties and serial-port owners. It refused nearby scheduling windows and active processing. Existing lock inodes were retained; read-only descriptors could acquire Linux flock without changing root-owned permissions. Missing standard processing locks/directories could be created and retained.

Each source replacement was same-directory atomic with ownership/mode preservation, file flush and directory fsync. The four writes were **not one atomic transaction**. Processing locks, a journal and automatic recovery protected the sequence. Relevant bytecode was removed after installation to avoid stale imports; original bytecode was available for rollback.

The runner preserves original bytes and uid/gid/modes, not a promise to restore every filesystem timestamp. Advisory locks require cooperating operators. SIGKILL/power loss is not automatically recoverable by a running exception handler; retained evidence and guarded recovery remain necessary.

### 9.2 Rehearsal evidence

Eight local transaction tests covered normal apply/restore, failure after each replacement, interruption after rename, postcheck failure, source drift, failed pre-import and explicit recovery failure journaling. Linux ownership/flush hooks were substituted on Windows.

The operator then ran the **native Linux rehearsal on disposable roots**. It passed recovery after writes 1-4, failed-postcheck recovery, fresh import/metadata checks, real replacement/fsync, busy-lock refusal, unrelated-edit rollback refusal and explicit restoration of source/cache bytes and Linux ownership/modes. No live sources/caches/services were changed by rehearsal.

The first local test exposed a Windows-path separator mismatch in archive metadata lookup. Portable archive-relative lookup corrected it and all eight tests passed before native rehearsal.

### 9.3 Authorized apply and continuity verification

Only after native rehearsal did the operator explicitly authorize live deployment. The exact plan hash was supplied. The live journal reported **applied, writes=4** and both installations matched the verified candidate hashes.

Fresh import/metadata and protected-state checks passed. Collectors remained active at **1614 / 216305**, with zero restarts. No live processing was invoked by deployment.

A separate raw inspection covered **10:55-11:14 UTC on October 30**:

| Measure | Unit_1 | Unit_2 |
|---|---:|---:|
| Events | 5,551 | 5,812 |
| Maximum gap | 1.999056 s | 2.013657 s |
| Missing increments / repeated / decreased counters | 0 / 0 / 0 | 0 / 0 / 0 |
| Timestamp reversals / elapsed decreases | 0 / 0 | 0 / 0 |
| Empty complete minutes / malformed rows | 0 / 0 | 0 / 0 |

Names/settings were correct throughout. This supports no observed collection interruption in the inspected deployment window; it is stronger evidence than unchanged service status alone.

## 10. Unit_2 daily processing and weather correction

### 10.1 Scheduling gap discovered

The read-only inventory found Unit_1 daily products through October 29, but the live Unit_2 pilot had no October 29 daily product. Its validated outputs existed only in scratch trees. Root cron processed production's Unit_1-only mapping; no pi cron or relevant system/user timer provided Unit_2 processing.

**Finding:** raw history was accumulating, but waiting alone would not create the daily products needed by weekly processing.

### 10.2 Controlled October 29 seed

`unit2-daily-setup.wmnFkWVZ` backed up existing pilot products, shared external inputs, plots/pages, configuration hashes and schedules before a pi-owned, explicitly selected Unit_2 run.

The pilot's neutron downloader was older than the scratch version and lacked the 30-second timeout. The difference was inspected rather than silently copying another script. It remained unchanged in this work. The seed NMDB attempt took approximately **136 seconds**, failed with a connection timeout, and the complete pipeline returned **1**.

Nevertheless, detector processing completed with **430,660 events**, 24/24 valid hours and zero missing events, and published ten plots. All four daily products were byte-identical to accepted scratch outputs; the October 29 summary row also matched exactly. The summary retained the separate partial October 19 row. Raw hashes, configuration, root cron and collector identities were preserved.

The NMDB failure remained visible; the run was not reclassified as a full success. A zero from a later plots-only run does not erase it.

### 10.3 Incorrect modelled-weather coordinates

Seed logs revealed pilot latitude **-0.1**, longitude **51.0**, while production/accepted scratch used **51.6, -0.1**. The modelled outdoor-temperature overlay was therefore for the wrong location. This did not alter detector counts, measured detector temperature or the checked daily products.

After the operator confirmed the intended coordinates, a dedicated helper backed up config/weather/plots/pages and changed only the two pilot coordinate values. It refused unexpected configuration drift. It then downloaded corrected weather, with **24/24 hourly values**, and regenerated Unit_2 plots/pages without raw reprocessing or neutron download.

Verification checked request-coordinate provenance, unchanged four products/summary, all ten PNG signatures, generated/published byte equality and page links. It passed. Both collectors remained unchanged.

An initial check returned zero images because it searched for dates in PNG filenames; dates are directory names. The check was corrected to inspect the dated directory and actual page links. Publication itself had not failed.

**Rollback consequence:** this approved configuration change intentionally invalidates the optimization runner's old pilot-config baseline. Preserve both evidence sets. Any later optimization rollback must explicitly account for this change; do not overwrite old evidence or bypass the guard.

### 10.4 Installed daily arrangement

A new dedicated `/etc/cron.d/picomuon-unit2` file, **root:root 0644**, schedules:

- **01:30 host-local**, user **pi**.
- Explicit `--detector Unit_2`.
- Previous completed UTC day, determined at invocation; no fixed date.
- Explicit pilot root, UTC runtime and existing pilot cron lock.
- Pipeline output plus per-unit/shared logs, retaining nonzero failures.
- Pilot publication only; no `/var/www/html` publication.

Unit_1's existing root-crontab jobs remained unchanged: daily processing at **01:15 host-local** and weekly log rotation. No service restart or processing run occurred during schedule installation.

Cron was active, installed-file integrity passed, and a minimal cron-like environment correctly selected Unit_2, the previous UTC day and approved weather coordinates. After a 65-second observation there were no recent cron journal entries. **Silence is not proof of execution or schedule acceptance.**

The first actual run is expected **October 31 at 01:30 host-local**, processing October 30. Its execution/output checks are pending. It will not automatically backfill October 28 or other missed dates. The pilot's longer NMDB timeout and independent log-retention arrangements remain operational considerations.

## 11. Unit_3 read-only readiness, October 30

The final readiness review did not open a serial port, reset/unplug hardware, edit configuration or activate a service.

The stable by-id link resolved to `/dev/ttyACM2`. Udev reported serial **E66358986351AF2C**; no process held the port. The pilot mapping matched, and Unit_3's service was inactive/disabled. The operator confirmed physical Unit-3 identification and independently read firmware name/settings.

The old status file was dated **October 20**, with old raw files for October 19/20. These are historical evidence, not present collection. They were left untouched.

**Result:** ready for a separately approved activation plan, not currently collecting. Three simultaneously named live collectors, their scheduled throughput and their recovery behavior have not been accepted by this readiness check.

## 12. Defect and correction register

| Issue | What established it | Correction or disposition |
|---|---|---|
| USB enumeration difficulty | Hardware/hub investigation | Powered-hub testing resolved enumeration; do not confuse this with software identity validation. |
| Mixed T/B/C accounting | Real pilot data and independent exposure calculation | Per-type counters, shared elapsed accounting and UTC-boundary regression tests. |
| Missing intervals shown as zero; hard-coded annotations | Plot/page review | Preserve missing values, retain true zeros, use UTC generation time/configured location; reprocess/replot as appropriate. |
| October 13 historical timestamp reversal | Full interior-file validation | Reviewed hash-bound ordered copy; originals and event multiplicity preserved. |
| Cutover readiness/restore compatibility failures | Native trials and journaled failures | Narrow corrections for reviewed ownership/modes, lock access, status timing, prior data and placeholder state; later trial/commit succeeded. |
| Unreadable public pages | Restore acceptance failure | Rollback; correct publication umask/modes; later committed restore verified. |
| Unit_2 registered in wrong root | Service ExecStart/environment inspection | Remove exact production addition; operate Unit_2 in pilot. |
| Wrong Unit_2 reset_bottom | Independent firmware confirmation | Stop only Unit_2, set 200, restart; preserve/exclude incorrect interval. |
| NMDB outage / long wait | Failed download logs | Preserve nonzero failure and missing-data markers; final acceptance open. Timeout fix exists in repository but not the older pilot downloader. |
| Bottom ADC title says top | Visual inspection | Generator/regression fix, scratch replot verified; not part of live two-file deployment. |
| Old candidate files uploaded | Hash/source preflight | Refuse benchmark, upload correct files, verify exact hashes. |
| Excess metadata overhead | cProfile plus unprofiled ABBA runs | Prepared/cached metadata; exact output equality and native timing improvement. |
| Archive-relative separator bug in deployment tests | First local transaction run | Portable archive lookup; all eight tests subsequently passed. |
| Unit_2 lacks daily scheduling | Cron/timer and product inventory | Verified seed plus separate explicitly selected cron entry; first execution pending. |
| Incorrect pilot weather coordinates | Seed log and config comparison | Approved two-value correction, redownload/replot; products unchanged. |
| PNG count falsely zero | Filename-pattern check contradicted publication layout | Validate dated directory, image bytes and HTML links. |

## 13. Acceptance position at the cut-off

| Gate | Position |
|---|---|
| Named configuration, collector and processing isolation | Implemented; automated and selected live tests passed |
| Unit_1 named adoption and processing restoration | Recorded committed/verified; original data protected |
| Unit_1 detailed reboot acceptance | Passed 10 November: `REBOOT_ACCEPTED`, first post-boot event 6.5 s, collection gap 17.8 s (section 18.2) |
| Unit_1 + Unit_2 live capture and Unit_2 reset isolation | Passed for observed windows |
| Genuine two-unit completed-day input validation | Passed for October 29 |
| Daily and eligible weekly numeric parity | Passed |
| Separate plot/page validation | Passed for exercised outputs; separate live ADC-title deployment outstanding |
| Optimization output equivalence and offline timing | Passed for stated workload |
| Guarded live optimization installation | Applied and verified in both roots |
| Unit_2 seed and separate schedule installation | Verified; scheduled execution passed nightly since 31 October (sections 16-17) |
| Successful downloads plus combined runtime under 120 seconds | Met by live scheduled-run evidence on 10 November: fresh download-inclusive nightly runs of 45 s (Unit_1) plus 43 s (Unit_2), 88 s combined (section 17.4). The originally specified single isolated run was not separately performed |
| Unit_2 full-week / month / 90-day acceptance | Week passed 5 November (section 17.2); month pending history (expected about 26 November); 90-day pending for both units |
| Live swapped ACM enumeration / three active named collectors | Both passed: live renumbering on 10 November with a three-way ACM rotation and automatic dual recovery (section 18.3); three simultaneously active named collectors with scheduled three-unit acceptance on 12 November (section 19) |
| Consolidated all-unit production rollout/full installer | Not accepted; requires a separate plan and approval (now drafted: [consolidation-plan.md](consolidation-plan.md)) |

## 14. Next steps to complete deployment

### 14.1 First priority: October 31 scheduled-run review

After both jobs have finished, inspect scheduler evidence and logs, not just file presence:

1. Confirm Unit_1's 01:15 and Unit_2's 01:30 invocations actually occurred and selected October 30.
2. Inspect return status and shared/per-unit logs. Separate NMDB failure from local processing or publication failure.
3. Validate event totals, coverage, settings, separate summaries and dated page/image links.
4. Confirm collector port ownership, active state/restarts and raw continuity across processing.
5. Verify Unit_1 mapping/schedule and Unit_3 inactive status remain unchanged.

Do not treat cron's active state, a quiet journal or an old published status snapshot as proof of this gate.

**Result, 1 November:** this review was completed against operator-supplied evidence for both the 31 October and 1 November runs and passed; the only failure each night was the external NMDB download. See section 16.

### 14.2 Complete the network-inclusive performance gate

When NMDB is available, repeat a fresh isolated two-unit run with genuine full-day inputs and required history, without preseeded target external data.

Require successful weather/NMDB retrieval, correct data provenance, correct separate products/pages, unchanged source hashes and a measured combined runtime **strictly below 120 seconds**. Retain all logs and timing context.

If it fails, profile the actual failing workload. Do not subtract timeout duration, substitute cached data, lower history thresholds or infer success from the 78.525-second offline run. Review deployment of the existing timeout/error-reporting fix to the pilot separately, with backup and validation; that does not make an unavailable NMDB source available.

### 14.3 Accumulate and validate genuine history

Verify Unit_2 daily production on every completed day. If eligible October 29-November 4 data are complete, the earliest new seven-day window ends **November 4**, processed November 5. This is conditional, not a guaranteed calendar pass.

Validate week, month and 90-day numerics/plots when sufficient history exists. Keep the October 28 incorrect-settings interval and other partial days explicitly managed. Do not fabricate clean history or automatically reinterpret historical settings.

### 14.4 Finish controlled operational items

- Deploy/replot the bottom-ADC title correction separately if required; verify current live versions first.
- Plan Unit_2 shared/per-unit/scheduler log retention, disk-space monitoring and failure visibility. The new job does not itself establish a complete operational alerting/retention policy.
- Preserve off-Pi copies of backups/evidence, and reconcile rollback prerequisites with the approved coordinate and schedule changes before any rollback.
- Review longer-run stability, recovery and boot behavior with explicit criteria. Recover any missing Unit_1 reboot result or repeat an approved check; do not infer multi-unit reboot behavior from Unit_1 alone.
- Continue developing/tests/documentation from version-controlled sources; session-specific runners are evidence-bound operational helpers, not a general release installer.

### 14.5 Unit_3 and consolidated deployment

After the outstanding two-unit gates pass, seek separate authorization for Unit_3 activation using its confirmed identity/settings. Observe independent raw/status/log output, reset/reconnect isolation and a real complete UTC day with all three collectors active.

Measure the actual three-unit processing/download/publication workload against an explicitly agreed target; two-unit timings do not certify three-unit capacity. Exercise live renumbering and selected boot/service transitions without sharing ports.

For consolidation into one production root, define the final configured labels, historical source mapping, shared-download policy, schedules, web destinations and rollback boundary. Rehearse the full installer/service transition and real publication under that exact configuration. Do not run broad activation against a pilot listing three labels as a shortcut. (A draft plan meeting these requirements now exists: [consolidation-plan.md](consolidation-plan.md).)

**Release decision:** approve a broader production rollout only when the required gates are evidenced, known limitations accepted explicitly, and preservation/recovery verified. Two active collectors and passing offline tests alone are insufficient.

## 15. Evidence index and reproducibility

Paths below are evidence identifiers, not instructions to rerun old deployment commands. Many snapshots are outside tracked source. Keep originals and corresponding hashes together.

### 15.1 Principal retained evidence

Pi evidence lives under `/home/pi/`; available local copies use the same directory names under `examples/`.

| Evidence directory | Main content |
|---|---|
| `UKRAA_PicoMuon-pilot.arQgce` | Early Unit_2/Unit_3 pilot capture, processing and service evidence |
| `unit1-production-adoption.3HWI5R` | Live archive acceptance: 20 sources, 19 destinations |
| `unit1-collection-trial.rur107hp` | Passed attended trial and single-mode restoration |
| `unit1-permanent-collection.34qvz5jc` | Recovered October 23 permanent attempt |
| `unit1-permanent-collection.k_xuwdb1` | October 24 permanent named commit, processing held |
| `unit1-restore-processing.nofawly0` | Rolled-back processing restoration |
| `unit1-restore-processing.llg47v77` | Committed restore and October 26 verification |
| `unit1-reboot-check.3cti60sb` | Inspected pre-reboot baseline |
| `two-unit-rehearsal.MwGccuqD` | Historical/partial-day two-unit offline rehearsal |
| `two-unit-acceptance.A5XnJ7jD` | October 29 download-inclusive attempt, numeric/visual checks |
| `two-unit-profile.SwTwUJwq` | Pi cProfile and candidate preparation |
| `two-unit-comparison.GqXQ1HcO` | Unprofiled ABBA timings and output comparison |
| `two-unit-optimized.UGPlu9aI` | Optimized offline integration and pages |
| `processing-optimization-deploy.4s7Xj7E9` | Backups, candidate pins, rehearsal receipt, apply journal/logs |
| `unit2-daily-setup.wmnFkWVZ` | Seed/output backup, approved weather repair and dedicated schedule evidence |

Live deployment/scheduling conclusions additionally use the operator's pasted terminal results; a local copy made before the latest action may not contain the final receipt. No new Pi action was performed to prepare this report.

### 15.2 Important exact-byte SHA-256 pins

These are raw-byte hashes, not LF-normalized source hashes. Upload line-ending changes can alter hashes without changing displayed code.

**October 29 raw inputs**

```text
Unit_1
a7f7909d80dacc867a7223fcc54881740925c3c36d7f1f6959e626ddd2d06c21
Unit_2
6240ef2c7b2dd8ab5105bc6f8474fce0d06a74a8b202f9f1533f7763e26b8f2d
```

**Original live files before optimization, both roots**

```text
ProcessDaily.py
452d7c17bbf0394be45c4e902f5c3b7f1b3ce3bbf46b1b7c4aadebeb58c466a9
picomuon_products.py
17fc7e143996ec8acbc2b4f9bcd04cfa75cfc1141280d580ca2e4d35a4c5581d
```

**Verified and deployed candidates, both roots**

```text
ProcessDaily.py
4559508b5c8bed1d6e445d4dad91c7b1b6c1ade41d7c5aa0e088a73af0dd5193
picomuon_products.py
930c556f32334afcba32fd3f300ecda6d35fe5180a3d19c0006760c4eb7cdfe0
```

### 15.3 Related tracked records

- [Changelog](../CHANGELOG.md): implementation changes and correction history.
- [Implementation plan](implementation-plan.md): original architecture, dated test records and staged rollout rationale.
- [Detector configuration](../scripts/picomuon_detectors.py), [collector](../scripts/GetDataRaw.py) and [processing locks](../scripts/picomuon_processing.py).
- [Daily processor](../scripts/ProcessDaily.py), [period processor](../scripts/ProcessPeriod.py), [metadata helper](../scripts/picomuon_products.py) and [named orchestrator](../scripts/ProcessDetectors.py).
- [Web publisher](../scripts/picomuon_web.py), [cron wrapper](../scripts/runCronJob.sh), [weather downloader](../scripts/GetDataWeather.py) and [repository neutron downloader](../scripts/GetDataNeutron.py). Repository contents do not prove which version is live in each root.
- [Metadata/product regression tests](../tests/test_product_columns.py) and [pipeline/rendering tests](../tests/test_detector_pipeline.py).

The companion PDF is generated from this Markdown report and predates the addendum below. This report records the evidence position at its stated cut-offs; section 16 records the 31 October-1 November scheduled-run results. New history and external-service recovery require additional results.

## 16. Addendum: first scheduled runs and Sunday rotation, 31 October-1 November

Added 1 November 2026. Evidence: operator-pasted terminal output collected about 11:04-11:13 UTC on 1 November, comprising the cron journal from 31 October 01:00 to 1 November 02:30, the root crontab and `/etc/cron.d/picomuon-unit2` listing, rotated and live shared/per-detector logs from both roots, daily summaries, dated published-image listings, systemd service properties, raw-file listings, status snapshots and error-log extracts. No repository code changed, and no Pi action was performed to prepare this addendum.

### 16.1 Scheduled execution, both nights

- Unit_1's root-crontab job started at **01:15:01** on both 31 October and 1 November and its cron session closed at **01:16:13** each night. It selected the correct previous UTC day both times: 30 October completed with **417,560 events, 24/24 hours, missing_events=0**, and the 31 October summary row was recorded at 01:16 (its per-detector entries went to the freshly rotated live log).
- Unit_2's `/etc/cron.d/picomuon-unit2` job started at **01:30:01** both nights with the explicit `--detector Unit_2`, pilot root and UTC environment, closing at **01:32:57** and **01:32:56**. It processed 30 October (**427,849 events**) and 31 October (**429,106 events**), both 24/24 hours with missing_events=0, and published ten plots each night into the correctly dated `WWW/detectors/Unit_2` directories.
- The only failure recorded in either root on either night was the shared NMDB neutron download timing out; the nonzero exit was preserved and detector processing continued. Weather downloads completed 24/24 hours every night in both roots. This closes the section 14.1 gate. It does not pass the download-inclusive timing gate in section 14.2, which remains blocked on NMDB availability.
- Unit_2's run took about 2 minutes 56 seconds wall-clock, of which roughly 2 minutes 15 seconds was the pilot downloader's NMDB timeout; local daily processing took about 35 seconds for Unit_2 and about 33 seconds for Unit_1.

### 16.2 Collector continuity and isolation

Unit_1 kept PID **1614** (active since 26 October) and Unit_2 PID **216305** (since 28 October), both with **NRestarts=0**, through both processing runs and the log rotation. Both collectors rolled their raw files at exactly **00:00:00 UTC** into November; the completed 30 and 31 October raw files were last written at 23:59, and both status snapshots were current at about 11:06 UTC with the correct detector identities. Unit_3 remained inactive and disabled.

### 16.3 Sunday log rotation

The production root's weekly rotation ran at **00:00:01 UTC on 1 November**, wrote "Completed weekly log rotation" into both the shared and Unit_1 log directories, created the `-0` archive generation (`cp -p` preserves the pre-rotation timestamps observed on those files) and truncated the live logs, which then received the 01:15 run entries normally. **The pilot root has no rotation arrangement and did not rotate**; its logs, including `unit2-daily-cron.txt`, grow without bound. This confirms the open pilot log-retention item in section 14.4. (A pilot rotation arrangement was installed later on 1 November and first executed on 8 November; see section 17.5.)

### 16.4 Observations and position after the addendum

- Unit_2's week gate stood at **3/7 days** (29-31 October) after the 1 November run. If every day through 4 November remains complete, the first eligible weekly product is expected from the **5 November 01:30** run. This is conditional, not a calendar guarantee.
- The pilot's day plot logged `PlotDataDayACM0.gp ... No valid data points found in file` on every run while still rendering the image; with no neutron data present in either root, the empty neutron series is the most likely cause. Recheck after NMDB recovers; if the warning persists, investigate separately.
- Unchanged gates: the NMDB-inclusive sub-120-second timing test, Unit_2 month/90-day history, live ACM renumbering, three-unit acceptance and consolidation remain open exactly as stated in sections 13 and 14.

## 17. Addendum: second week of operation, 2-10 November

Added 10 November 2026. Evidence: operator-pasted terminal output collected about 11:07-11:40 UTC on 10 November, comprising the week's shared/per-detector logs (live and rotated generations) from both roots, Unit_2 week and Unit_1 month product listings, daily summaries, systemd service properties, raw-file listings, status snapshots, the 9-10 November cron journal, live-file SHA-256 hashes and the 8 November backfill output. The 2 November NMDB downloader change is a tracked repository change (changelog/README); this section records its live deployment and observed behaviour.

### 17.1 Authenticated NMDB downloader deployment and recovery timeline

With NMDB's public interface still failing, the operator obtained NMDB credentials and on **2 November** deployed the repository's updated [GetDataNeutron.py](../scripts/GetDataNeutron.py) and [nest.py](../scripts/nest.py) to **both** live roots (production 15:11, pilot 16:01 UTC), each with a private `config/NMDB.ini` (**0600, pi**, correctly absent from the repository). On 10 November both roots' live copies hashed byte-identical to the repository files:

```text
GetDataNeutron.py 192faaa9a82d61cb3f028391d2a0fe22b42b344ebbc4f4672f7839a0312901e5
nest.py           3e87c1a848bf0c57eedc5193c16e752bf0a3f8140a7a9e8f5834a611d7fd283b
```

(`GetDataNeutron.py` matches the repository's raw CRLF bytes; Python is indifferent to the line endings.) This supersedes the older pilot downloader and closes the section 12 register entry about the unbounded pilot NMDB wait.

Observed downloads, identical in both roots:

- **1-2 November:** public scraping still timed out; fail-closed one-line failures preserved.
- **3-8 November:** authenticated downloads succeeded nightly (1,440 rows each), before public access returned.
- **9 November:** both roots failed with "NMDB response does not cover the full requested day (… to 02:02)" - NMDB's own data was still backfilling after its repair. The validation correctly refused the partial day, preserved the nonzero exit and wrote no neutron file.
- **10 November:** nightly downloads succeeded. The operator reports public (unauthenticated) NMDB access returned about 9 November, observed from a separate system; the credentials are no longer strictly necessary but remain in use. The current downloader requires `NMDB.ini`; retiring the credentials needs a reviewed change, not just file deletion.

The recurring pilot day-plot warning (`No valid data points found`) appeared **only** on nights without neutron data (through 2 November, and again on 9 November) and vanished on every night with real neutron data. This confirms the section 16.4 hypothesis - the empty neutron overlay - and requires no code change.

### 17.2 First Unit_2 weekly and Unit_1 month products

- **Unit_2 week:** the 5 November 01:30 run completed the first weekly product, window 29 October-4 November, exactly as projected in section 14.3. Weekly products and published week plots have been produced nightly since.
- **Unit_1 month:** the 7 November 01:15 run crossed the 28/31 history gate (window 7 October-6 November) and produced the first month product; nightly since. The 90-day gate stood at 31/90 for Unit_1 and 4/90 for Unit_2 on 10 November.
- Unit_2's month gate requires 28/31 days; with complete days from 29 October its first month product is expected about **26 November**, conditional on continued complete days.
- Every completed day 1-9 November recorded 24/24 hours and 100% coverage for both units.

### 17.3 Deliberate 3 November reboot

The operator rebooted the Pi on **3 November at about 11:02 GMT** after a Raspberry Pi OS package upgrade. Both collectors auto-started at **11:02:13** (PIDs 1489 and 1490, NRestarts=0) and have run undisturbed since - the first live evidence that both named collectors' boot enablement works together. Unit_2 recorded **missing_events=174** on 3 November, correctly preserved as a genuine gap; Unit_1 recorded none. No `VerifyUnit1Reboot.py` baseline/verify evidence was captured, so the detailed reboot-acceptance gate remains open; this observation does not substitute for it.

### 17.4 Download-inclusive runtime

On 10 November, with fresh (non-preseeded) NMDB and weather downloads succeeding in both roots, the cron journal records Unit_1's complete nightly job at **45 seconds** (01:15:01-01:15:46) and Unit_2's at **43 seconds** (01:30:01-01:30:44): **88 seconds combined**, well under the 120-second target, with zero pipeline failures. Each run performed its own downloads of genuine full-day data. The originally specified single isolated acceptance run was not separately performed; these live scheduled results are recorded as the operative timing evidence. The pilot's former ~2 minute 15 second NMDB timeout is gone with the downloader replacement.

### 17.5 Second production and first pilot log rotation, 8 November

Production's rotation ran at 00:00:01 UTC and shifted generations correctly (`-0` 7 November, `-1` 31 October, `-2` 24 October). The pilot arrangement installed on 1 November (a second entry in `/etc/cron.d/picomuon-unit2`, Sunday **00:10 host-local**, user pi, using the pilot's own cron lock) executed for the first time at **00:10:01 UTC on 8 November**: "Completed weekly log rotation" was written in both the pilot shared and Unit_2 log directories, `-0` generations were created with preserved pre-rotation timestamps, and the re-seeded live logs received that night's runs normally. Neither collector was disturbed. The rotation preflight (script parity with production, ownership scan, scratch-tree rehearsal) and the sudoedit-unchanged first apply attempt on 1 November are retained in the operator's terminal records; `unit2-daily-cron.txt` remained zero bytes, confirming it needs no rotation.

### 17.6 8 November neutron gap backfill

On 10 November (11:31-11:39 UTC) the operator ran one manual `ProcessDetectors.py --date 2026-11-08` per root - production under sudo (matching the nightly job's root invocation; the pi user cannot open production's root-owned cron lock), the pilot as pi. Both downloaded the now-complete 8 November data (1,440 rows), reprocessed the day, regenerated the affected period products, replotted and republished with **0 failures**. The 8 November event totals were unchanged in both summaries (**208,042/192,457/20,654** for Unit_1; **200,217/213,219/20,806** for Unit_2) - only the neutron column and plots changed. Two benign artifacts: a bracketed-paste escape sequence caused one cleanly rejected argparse failure before the successful production run, and the production neutron file was created root-owned (0644) because the sudo run bypassed the nightly chain's owner drop; ownership normalization to pi was advised. Public `/var/www/html` pages refresh at the next nightly publication.

### 17.7 Position after this addendum

Open gates: Unit_2 month (about 26 November) and both units' 90-day history; the detailed reboot acceptance; live ACM-renumbering; three-unit acceptance; consolidation/full-installer acceptance; the separate live ADC-title deployment check; and a reviewed plan for retiring the NMDB credentials once public access is confirmed stable. (The reboot and ACM-renumbering gates were closed later the same day; see section 18.)

## 18. Addendum: reboot acceptance and live ACM renumbering, 10 November

Added 10 November 2026. One attended session, about 12:05-12:56 UTC, closed the two live gates that required operator presence: the detailed Unit_1 reboot acceptance and live swapped ACM enumeration. Evidence: operator-pasted preflight, verifier baseline/verify output (evidence directories `unit1-reboot-check.qt_5q7do` for the recorded defect and `unit1-reboot-check.gt4cyebx` for the accepted run), manual Unit_2 snapshots, and pre/post enumeration state with logs. No configuration, service, cron or data changes were made; the session's only data cost was two short, honestly recorded collection gaps.

### 18.1 Verifier defect found and fixed before the reboot

The first baseline attempt failed closed: `Unexpected collector processes: ['1489', '1490']`. [VerifyUnit1Reboot.py](../scripts/VerifyUnit1Reboot.py), written on 26 October under single-collector operation, required Unit_1's collector to be the only `GetDataRaw` process on the host - impossible under live two-unit operation. A reviewed repository fix now parses each collector's `--detector` label: exactly one Unit_1 collector matching the service MainPID is still required, unlabelled collector processes are still rejected, and other units' explicitly labelled collectors are permitted. [Regression tests](../tests/test_reboot_check.py) run every scenario with a concurrent Unit_2 collector present and add duplicate-collector and unlabelled-collector rejections. The updated file (SHA-256 `d2c43ea91e47bdfaf20003c600e3780c3ad8e87781348ad98dd457a91fd062f0`) was uploaded and hash-verified before reuse; the failed attempt's evidence directory was preserved.

### 18.2 Detailed reboot acceptance - passed

Preflight confirmed the verifier trio hash-matched the repository, the old service disabled, both collectors active with zero restarts, Unit_3 inactive and NTP synchronised. The baseline recorded PID 1489; after `sudo reboot`, verification returned **`REBOOT_ACCEPTED`**: new boot ID, collector PID 1489 to 1292, NRestarts=0, **first post-boot event 6.5 seconds after boot** (limit 180), **total collection gap 17.8 seconds**, 1,683 events since boot, pre-reboot raw bytes hash-verified append-only, no new rejected rows, no fatal errors, root crontab unchanged, and the collector started after the clock was set.

Manual Unit_2 equivalents also passed: new PID 1293 with NRestarts=0, connected through its by-id path one second after service start, correct `Unit-2` identity, raw file grown (21,038,899 to 21,279,932 bytes across the reboot), rejected file empty, fresh status. Unit_3 remained inactive/disabled throughout. This closes the reboot-acceptance gate left open since 26 October; together with the incidental 3 November reboot it is the second clean dual-collector boot recovery.

### 18.3 Live swapped ACM enumeration - passed

With both collectors running (PIDs 1292/1293), the operator unplugged both detectors' USB cables at about 12:41:50, waited, and replugged Unit_2 first, then Unit_1. The bus re-enumerated completely, producing a **three-way ACM rotation** - every device ended on a number previously held by a different unit:

| Device | Before | After | udev serial verified |
|---|---|---|---|
| Unit_2 | ttyACM1 | ttyACM0 | E660D4A0A7571639 |
| Unit_3 | ttyACM2 | ttyACM1 | E66358986351AF2C |
| Unit_1 | ttyACM0 | ttyACM2 | E660D4A0A7598522 |

Results against the pass criteria:

- Both collectors reconnected automatically through their stable by-id paths - Unit_2 at 12:42:51 (gap about 60 seconds), Unit_1 at 12:43:26 (gap about 95 seconds) - on unchanged PIDs with NRestarts=0, after the expected identity-check retry/backoff pattern during the unplugged window.
- No cross-capture: udev serials, status detector names and raw-row name/settings columns all stayed unit-correct; both rejected files remained empty; no `refusing possible cable swap` or tracebacks.
- Resilience bonus: at 12:43:19, the instant Unit_1 was replugged, Unit_2's open connection took a transient bus error and its collector recovered in 2 seconds on the same PID.
- Unit_3, untouched and inactive, renumbered with the bus; nothing attempted to open it.

The renumbering half of the section 13 enumeration gate is closed. The remaining half - three simultaneously active named collectors - belongs to Unit_3 activation.

### 18.4 Position after this addendum

Open gates: Unit_2 month (about 26 November) and both units' 90-day history; three active named collectors, Unit_3 activation and three-unit acceptance; consolidation/full-installer acceptance; the separate live ADC-title deployment check; and the reviewed NMDB credential retirement (repository change complete; live deployment pending). (Unit_3 was activated later the same day and the three-unit gates closed on 12 November; see section 19.)

## 19. Addendum: Unit_3 activation and first three-unit scheduled acceptance, 10-14 November

Added 14 November 2026. Evidence: operator-pasted output from the activation session (10 November, about 13:36-13:54 UTC) and the follow-up review (14 November, about 16:12 UTC), comprising the activation preflight, service startup and reset-test records, the installed `/etc/cron.d/picomuon-unit3` content, the 12 November cron journal, Unit_3's per-detector logs and daily summary, dated published-page listings, all three units' summaries and service properties, and the pilot error log.

### 19.1 Activation session, 10 November

The approved decisions were: schedule slot **01:45 host-local**; Unit_3's job uses `--skip-downloads`, relying on the pilot root's inputs fetched by Unit_2's 01:30 job (operator principle: one NMDB download per Pi per night, to be fully realised at consolidation); a combined **under-180-second** three-job timing target; and a physical Unit_3 reset test during activation.

Preflight verified the by-id path and udev serial (`E66358986351AF2C`), a free port, the pilot mapping keyed on the by-id path, `[legacy:Unit_3]` matching the operator-confirmed **200/100 top, 200/100 bottom** before any start (the 28 October Unit_2 lesson applied preventively), the rendered pilot-root ExecStart, ample disk, and the undisturbed Unit_1/Unit_2 baseline (PIDs 1292/1293).

`PicoMuon@Unit_3.service` was enabled and started explicitly (never the installer's general activation flag) at **13:38:59 UTC**: connected through its by-id path in one second, rolled `data/raw/Unit_3/.../2026-11-10.txt`, identified `Unit-3`, and recorded rows ending `...,Unit-3,200,100,200,100` with an empty rejected file. Unit_1/Unit_2 PIDs and restart counts were unchanged throughout.

**Reset isolation with three open ports:** the operator reset Unit_3 at about 13:48 UTC. Its collector logged the serial error at 13:48:03, backed off 2 seconds and reconnected at **13:48:10 on the same PID 8856** - a roughly 7-10 second gap - while Unit_1 and Unit_2 continued undisturbed. This extends the 28 October two-unit reset-isolation result to three simultaneously active collectors.

A new `/etc/cron.d/picomuon-unit3` (root:root 0644) was then installed and content-verified, mirroring the proven Unit_2 entry with explicit `--detector Unit_3 --skip-downloads` and its own scheduler sink. The Sunday pilot rotation covers `logfiles/detectors/Unit_3/` automatically. Unit_3's historical 19-20 October raw files remain historical and are not merged into the new stream.

### 19.2 First three-unit scheduled night, 12 November - passed

The 11 November 01:45 run was expected to process Unit_3's partial first day honestly; the acceptance evidence is the 12 November night, Unit_3's first complete-day run, with all three jobs firing:

| Job | Cron session | Duration |
|---|---|---|
| Unit_1, 01:15, download-inclusive | 01:15:01-01:15:46 | 45 s |
| Unit_2, 01:30, download-inclusive | 01:30:01-01:30:43 | 42 s |
| Unit_3, 01:45, stored inputs | 01:45:01-01:45:36 | 35 s |

**Combined: 122 seconds, within the agreed 180-second target**, with that night's NMDB/weather downloads succeeding. Unit_3's first complete day (11 November) recorded **181,274 T / 180,747 B / 21,383 C events, 24/24 hours, missing_events=0**, with ten plots published to the dated `WWW/detectors/Unit_3/2026-11-11` directory. Unit_3's distinct count signature (T approximately equal to B) incidentally corroborates stream separation from the other units.

### 19.3 Continued nightly operation, 13-14 November

Unit_3 produced complete daily products for 12 and 13 November (24/24 hours, zero missing events each day) with nightly publication; its week gate stood at 4/7 on the 14 November run. Unit_1 and Unit_2 summaries continued their established pattern, unaffected by the activation. All three collectors retained their PIDs (1292, 1293, 8856 - the last spanning its reset test) with NRestarts=0.

**14 November NMDB lag recurrence:** the 01:30 download for 13 November failed closed exactly as on 9 November - NMDB's archive covered only to 01:30 of the requested day, indicating roughly 24-hour archive latency at request time. No neutron file was written; Unit_3's stored-input run was consistently without neutron data. A manual backfill for 13 November (the section 17.6 procedure) is available once NMDB catches up. Two occurrences in two weeks were judged insufficient to justify schedule shifts or retry logic yet; recurrence should be monitored.

### 19.4 Position after this addendum

Closed: three simultaneously active named collectors, three-unit reset isolation, scheduled three-unit throughput within target, and Unit_3's independent raw/status/log/product/publication namespaces. Open: Unit_3 week (about 18 November) and month (about 9 December) history; Unit_2 month (about 26 November); all units' 90-day history; the 13 November neutron backfill; live deployment of the credential-optional NMDB downloader and credential retirement; the live ADC-title check; and consolidation into one production root with a single shared nightly download, which remains the final gate requiring its own plan and approval.

## 20. Addendum: three-week stability review, findings and corrections, 14 November-9 December

Added 9 December 2026. Evidence: operator-pasted output from the 8 December review and remediation session (about 12:56-15:35 UTC), independent endpoint probes from the development environment, and the 9 December first-clean-night confirmation. This section records a deliberately unattended three-week operating period and everything it exposed.

### 20.1 Three-week verdict

The platform ran every one of the period's scheduled jobs on time: four Sunday rotations in both roots (15, 22, 29 November, 6 December, covering all three detector log directories), nightly processing for all three units, and zero local processing or publication failures. All failures in the period were external or hardware, every one recorded honestly and failed closed. The operational weakness was visibility: two significant problems ran for days or weeks before this review noticed them, confirming the section 14.4 alerting gap with live evidence.

Explained events, closed with operator confirmation: a roughly one-hour whole-Pi gap on **17 November** (domestic power failure; all three units 23/24 hours, honestly recorded); a deliberate **28 November** workroom repositioning with Pi reboot, after which all three units' T/B singles run about 10% higher with coincidence rates unchanged - a position-dependent background change, recorded here so the 29 November step in every singles series is annotated, not anomalous.

### 20.2 NMDB host migration: 22 missing days, root cause and fix

Nightly neutron downloads failed from 13 November onward: NMDB archive lag (13-15 November, fail-closed exactly as designed), then **`Unauthorized` every night from 20 November to 8 December** in both roots. Root cause, established by independent probes: NMDB moved public NEST retrieval to `https://www.nmdb.eu/nest/` (their July 2025 notice) and the configured `nest.nmdb.eu` host now returns HTTP 401 for **all** anonymous access. The downloader had therefore only ever worked through the temporary account (3-19 November); when NMDB deactivated that account, nothing could succeed against the old host, with or without credentials. The 19-night failure streak sat fully recorded in the error logs with nobody looking - the clearest alerting-gap evidence yet.

Fixes, all verified live on 8 December: the repository downloader already made `NMDB.ini` optional (anonymous by default); [nest.py](../scripts/nest.py) and [GetDataNeutron.py](../scripts/GetDataNeutron.py) now target `www.nmdb.eu/nest/`; both roots were updated and hash-verified, both credential files deleted, and an anonymous test returned a complete day in about one second. The **22-day neutron gap** (13-15, 19-30 November, 1-7 December) was then backfilled: downloads into both roots, followed by per-day reprocessing of 22 Unit_1, 22 Unit_2 and 19 Unit_3 days (excluding Unit_3's three no-raw days). An initial rerun processed only one day because a shell variable did not survive between steps; verification counts caught it and the completed loops were confirmed at 23/23/38 daily completions (the Unit_3 block ran twice, idempotently). Backfilled day and period products carry genuine OULU values with event totals unchanged.

### 20.3 Silent collector stall: Unit_3 outage and the no-data watchdog

Unit_3 recorded nothing from about 16:00 on **24 November** until the operator's intervention and reboot on **28 November** (12:31/12:46 UTC) - about 3.5 days, wholly missing from raw data, while Units 1-2 ran normally. Forensics showed the defining defect: **no log entries at all** during the outage - no serial error, no identity retries - unlike every previous USB event. The collector's reconnect machinery only triggered on errors; an open port delivering endless empty reads looped silently forever. The 25-27 November days are permanently absent and correctly preserved as missing; Unit_3's month gate slipped accordingly (now expected about 11 December).

Repository fix with regression tests: [GetDataRaw.py](../scripts/GetDataRaw.py) now raises a logged serial error after **five minutes** of empty reads on an open port, re-entering the existing verified reconnect path; a slow-but-live stream does not trip it. Deployed to both roots and live on all three collectors since the 8 December reboot.

### 20.4 Power-supply fault and the Unit_3 sensor recovery

Nightly runtimes had tripled (combined 337 seconds on 8 December against the 180-second target), isolated by per-stage log timing to a uniform roughly threefold `ProcessDaily` slowdown on all three units beginning after the 28 November repositioning. The Pi then showed a live **low-power warning**; the operator replaced the power supply on 8 December. Post-change: `throttled=0x0`, 38.4 C, and the 9 December night back to **52+46+38 = 136 seconds combined**.

Unit_3's temperature/pressure readings had been an impossible 0.0/0.0 since partway through 17 November - a firmware sensor-initialisation failure caused by the power-cut brownout, as the operator suspected. A physical reset on 8 December restored real readings instantly (about 10 seconds' gap, same collector PID), and the values **survived the subsequent full power cycle**, so the failure is brownout-specific, not a cold-boot defect. The 18 November-8 December Unit_3 environmental values are permanently invalid zeros in the raw record; QC accepted them silently, which remains an open consideration (flagging physically impossible sensor values was reviewed and deferred).

### 20.5 Confirmation night, 9 December

All three jobs fired and completed with **zero failures in both roots - the first fully clean night since 19 November and the first ever with three units**: anonymous NMDB downloads of 1,440 rows in about one second in each root, Unit_1 52 seconds, Unit_2 46 seconds, Unit_3 38 seconds, combined 136 seconds within the 180-second target, on the new power supply with the watchdog collector code live.

### 20.6 Position and consolidation inputs

Open gates: Unit_3 month (about 11 December); Unit_1 90-day (59/90 on 8 December, eligible about 30 December); Unit_2 and Unit_3 90-day later; the live ADC-title check; consolidation. This review also fixed the consolidation plan's requirements from live evidence: **one shared nightly download per Pi** (operator decision, already partially realised through Unit_3's stored-input job); **failure alerting**, because two multi-week problems ran unnoticed despite perfect logging; **disk retention policy**, with the card at 67% and roughly two months' headroom at about 143 MB/day; and the deferred impossible-sensor-value QC flag. Disposal of the root-owned product files created by sudo-driven backfill runs was advised (ownership normalisation); the nightly root-driven production chain is unaffected either way.

These requirements, the section 14.5 definition work and the implementation-plan UTC-day boundary rule are now drawn together in a separate consolidation plan ([consolidation-plan.md](consolidation-plan.md), 9 December 2026). Its operator decisions D1-D8 were recorded the same day, authorising the plan's development phase (C0); every later phase's apply step still requires its own separate approval.
