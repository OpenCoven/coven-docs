# Runtime source review for #207

Compared the 127 watched paths at [the previous pin](https://github.com/OpenCoven/coven/tree/0050dc5a7a717d6759dc2807dd6e6b305858dbcf) with [the reviewed source](https://github.com/OpenCoven/coven/tree/1e058d4801d716a35c8e1163375d97be7e867748). Of these, 76 changed. The same nine documentation sections remain under review whenever their owners change. The installation guidance on aliases and removal is tracked separately in #211.

## Capture and scope

Two isolated `coven help --all --json` runs with `coven v0.5.3-146-g1e058d48 (engine not installed, pinned 0.9.3)` produced identical bytes with SHA-256 `75e3c478495eed6fd2ffff7a97c0ff74a4939395236d00e97f8b668d5b35582b`. The six groups contain 46 public commands. The catalog adds `mcp` and updates the `tui` summary. The capture provenance records the exact definition and serializer blobs.

Platform data comes from the wrapper, release script and engine lock. The compiled dependency snapshot and conformance inventory come from that same source revision. These records describe source behavior. Check the installed CLI help and daemon capabilities before relying on newer features. Provider, hardware and public release acceptance remain separate.

## Changed source paths

| Source | Review and documentation decision |
| --- | --- |
| `crates/coven-cli/src/main.rs` | Updated interactive entry, browser, familiar chat, Doctor, opt-in reply retention, Calls and operator guidance. Distinguished released CLI commands from later source changes. |
| `crates/coven-cli/src/ward_audit_census.rs` | The Ward census checks quarantined artifacts and restore history. Observation does not authorize restoring an untrusted proposal. |
| `crates/coven-cli/src/api.rs` | Reviewed local dispatch, durable registration, Calls, health, owner-only operations and session counts. Updated the socket reference and observation guide. No registration or latency promise follows from these internal changes. |
| `crates/coven-cli/src/harness.rs` | Updated adapter permission and streaming rules. A launch request still needs a harness capable of enforcing the selected access. |
| `crates/coven-cli/src/setup/mod.rs` | Incomplete consent cancels setup. Documented the older partial-answer hazard and how to check provider state before retrying. |
| `crates/coven-cli/src/setup/process.rs` | Child descriptor cleanup and process exit checks preserve the provider-owned login boundary. |
| `docs/API-CONTRACT.md` | Added capability discovery, reply attribution, reservation, adoption and receipt guidance. Linked the normative contract for finite check allowances. Kept internal actions outside the stable OpenAPI subset. |
| `docs/SAFETY-MODEL.md` | The relative link to the authentication contract changed. Same-user local access rules remain in force. |
| `npm/coven/bin/coven.js` | The wrapper diagnoses native package and executable failures. The installation page covers optional dependencies and same-version repair. |
| `crates/coven-cli/src/engine.rs` | Updated the engine probe and selection guidance. An incomplete probe cannot certify a working engine. |
| `crates/coven-cli/src/help.rs` | Captured the new mcp command and checked the interactive summary and command-map destinations. |
| `crates/coven-cli/src/install_conflict.rs` | Only confirmed aliases collapse in executable discovery. Separate installations remain visible. See #211 for the recovery instructions. |
| `crates/coven-cli/src/theme.rs` | Dead code annotations and test gating leave the public theme choices intact. |
| `crates/coven-cli/src/mobile_memory/device.rs` | Reviewed the migration to shared timestamps for device state, step-up, grant windows, attestation, passkey, recovery, enrollment and identity. Existing expiry and owner restrictions still apply. |
| `crates/coven-cli/src/control_plane.rs` | Compared the advertised catalog with all 48 general action rows and accounted separately for 13 Psyche actions. Added mission, recovery and schedule reads. |
| `crates/coven-cli/src/automations/definition.rs` | Updated the scheduling reference for bundled zone rules, previews and time conversion. Keep the submitted zone and inspect the actual planned slots. |
| `crates/coven-cli/src/automations/command_envelope.rs` | Updated command coverage for recovery and read-only previews. Preserved the distinction between adoption and inspection. |
| `crates/coven-cli/src/session_policy.rs` | Dispatch must apply the selected permission through the adapter. Documented refusal of incompatible interactive use. |
| `crates/coven-cli/src/api_health.rs` | Checked owner-local health capabilities and the example. Missing fields cannot authorize operations. |
| `crates/coven-cli/src/store.rs` | Reviewed store compatibility, durable Calls, session lookup, dispatch exclusion, registration and event persistence. Doctor inspection can run before initialization. No new public repair or downgrade mechanism. |
| `docs/architecture/coven-automations-v1.md` | Reconciled the action matrix and linked the reviewed mission contract for unavailable outcomes and stopping evidence. |
| `crates/coven-cli/src/automations/store.rs` | Reviewed shared clock conversion, expiry and precision at persistence, diagnostics, lease, retry, delivery, compaction and settlement boundaries. No additional public syntax change. |
| `crates/coven-cli/src/automations/occurrences.rs` | Reviewed planned slot eligibility, deadline-based scheduling, health and shutdown reconciliation. The scheduler reports observed work. A wake-up cannot establish completion. |
| `crates/coven-cli/src/automations/runs.rs` | Reviewed shared clock conversion, expiry and precision at persistence, diagnostics, lease, retry, delivery, compaction and settlement boundaries. No additional public syntax change. |
| `crates/coven-cli/src/automations/runner.rs` | Explained settlement and the recovery preview. Cancellation and unknown outcomes require evidence before releasing a held attempt. |
| `crates/coven-cli/src/automations/recovery.rs` | Explained settlement and the recovery preview. Cancellation and unknown outcomes require evidence before releasing a held attempt. |
| `crates/coven-cli/src/automations/command_matrix.rs` | Updated command coverage for recovery and read-only previews. Preserved the distinction between adoption and inspection. |
| `crates/coven-cli/src/automations/contract/migration.rs` | Reviewed shared clock conversion, expiry and precision at persistence, diagnostics, lease, retry, delivery, compaction and settlement boundaries. No additional public syntax change. |
| `crates/coven-cli/src/automations/schedule.rs` | Updated the scheduling reference for bundled zone rules, previews and time conversion. Keep the submitted zone and inspect the actual planned slots. |
| `crates/coven-cli/src/automations/daemon_tick.rs` | Reviewed planned slot eligibility, deadline-based scheduling, health and shutdown reconciliation. The scheduler reports observed work. A wake-up cannot establish completion. |
| `crates/coven-cli/src/automations/health.rs` | Reviewed planned slot eligibility, deadline-based scheduling, health and shutdown reconciliation. The scheduler reports observed work. A wake-up cannot establish completion. |
| `crates/coven-cli/tests/automations_conformance.rs` | Two scoped-read suites join the independent conformance inventory. Refresh the audit inventory snapshot and describe the tested boundary. |
| `conformance/automations/runner/inventory.json` | Two scoped-read suites join the independent conformance inventory. Refresh the audit inventory snapshot and describe the tested boundary. |
| `crates/coven-cli/Cargo.toml` | Regenerate the compiled dependency snapshot for Host, Threads, familiar contracts, workspace, terminal and time dependencies. The CLI release matrix is unchanged. |
| `crates/coven-cli/src/automations/command_adoption.rs` | Serial test output now isolates the adoption fingerprint. No production adoption change. |
| `crates/coven-cli/src/automations/doctor.rs` | Reviewed shared clock conversion, expiry and precision at persistence, diagnostics, lease, retry, delivery, compaction and settlement boundaries. No additional public syntax change. |
| `crates/coven-cli/src/automations/doctor_cli.rs` | Reviewed shared clock conversion, expiry and precision at persistence, diagnostics, lease, retry, delivery, compaction and settlement boundaries. No additional public syntax change. |
| `crates/coven-cli/src/automations/explain.rs` | Updated the scheduling reference for bundled zone rules, previews and time conversion. Keep the submitted zone and inspect the actual planned slots. |
| `crates/coven-cli/src/automations/leases.rs` | Reviewed shared clock conversion, expiry and precision at persistence, diagnostics, lease, retry, delivery, compaction and settlement boundaries. No additional public syntax change. |
| `crates/coven-cli/src/automations/lease_cli.rs` | Reviewed shared clock conversion, expiry and precision at persistence, diagnostics, lease, retry, delivery, compaction and settlement boundaries. No additional public syntax change. |
| `crates/coven-cli/src/automations/operator_cli.rs` | Documented committed event paging, cancellation and dry-run reconciliation. Kept the dry-run guard visible. |
| `crates/coven-cli/src/automations/retry_cli.rs` | Reviewed shared clock conversion, expiry and precision at persistence, diagnostics, lease, retry, delivery, compaction and settlement boundaries. No additional public syntax change. |
| `crates/coven-cli/src/automations/delivery.rs` | Reviewed shared clock conversion, expiry and precision at persistence, diagnostics, lease, retry, delivery, compaction and settlement boundaries. No additional public syntax change. |
| `crates/coven-cli/src/automations/missions.rs` | Documented principal checks, mission inspection and the stopped-attempt fence. A released slot cannot establish a successful mission. |
| `crates/coven-cli/src/missions_cli.rs` | Documented principal checks, mission inspection and the stopped-attempt fence. A released slot cannot establish a successful mission. |
| `crates/coven-cli/src/main_session.rs` | Conversation lookup and bound continuation now participate in attribution and root exclusion. Added guidance on verifying the bound conversation. |
| `crates/coven-cli/src/main_session_compaction.rs` | Reviewed shared clock conversion, expiry and precision at persistence, diagnostics, lease, retry, delivery, compaction and settlement boundaries. No additional public syntax change. |
| `crates/coven-cli/src/main_session_routes.rs` | Conversation lookup and bound continuation now participate in attribution and root exclusion. Added guidance on verifying the bound conversation. |
| `crates/coven-cli/src/mobile_memory/policy_cli.rs` | Reviewed the migration to shared timestamps for device state, step-up, grant windows, attestation, passkey, recovery, enrollment and identity. Existing expiry and owner restrictions still apply. |
| `docs/architecture/coven-automations-missions.md` | Reconciled the action matrix and linked the reviewed mission contract for unavailable outcomes and stopping evidence. |
| `crates/coven-cli/src/mobile_memory/introduction.rs` | Reviewed the migration to shared timestamps for device state, step-up, grant windows, attestation, passkey, recovery, enrollment and identity. Existing expiry and owner restrictions still apply. |
| `crates/coven-cli/src/mobile_memory/owner_policy.rs` | Reviewed the migration to shared timestamps for device state, step-up, grant windows, attestation, passkey, recovery, enrollment and identity. Existing expiry and owner restrictions still apply. |
| `crates/coven-cli/src/automations/trusted_authority.rs` | Reviewed pinned authority evidence, scoped reads, launch gating and admission. A policy refusal does not permit a fallback to a broader session. |
| `crates/coven-cli/src/automations/trusted_launch.rs` | Reviewed pinned authority evidence, scoped reads, launch gating and admission. A policy refusal does not permit a fallback to a broader session. |
| `crates/coven-cli/src/automations/scoped_read_settlement.rs` | Reviewed shared clock conversion, expiry and precision at persistence, diagnostics, lease, retry, delivery, compaction and settlement boundaries. No additional public syntax change. |
| `crates/coven-cli/src/automations/scoped_read/admission.rs` | Reviewed pinned authority evidence, scoped reads, launch gating and admission. A policy refusal does not permit a fallback to a broader session. |
| `crates/coven-cli/src/mobile_memory/attestation.rs` | Reviewed the migration to shared timestamps for device state, step-up, grant windows, attestation, passkey, recovery, enrollment and identity. Existing expiry and owner restrictions still apply. |
| `crates/coven-cli/src/mobile_memory/passkey.rs` | Reviewed the migration to shared timestamps for device state, step-up, grant windows, attestation, passkey, recovery, enrollment and identity. Existing expiry and owner restrictions still apply. |
| `crates/coven-cli/src/mobile_memory/recovery.rs` | Reviewed the migration to shared timestamps for device state, step-up, grant windows, attestation, passkey, recovery, enrollment and identity. Existing expiry and owner restrictions still apply. |
| `crates/coven-cli/src/mobile_memory/enrollment.rs` | Reviewed the migration to shared timestamps for device state, step-up, grant windows, attestation, passkey, recovery, enrollment and identity. Existing expiry and owner restrictions still apply. |
| `crates/coven-cli/src/mobile_memory/transport/storage.rs` | Documented change-aware relay scheduling, current policy checks and bounded retry. Shared connection deadlines and worker cancellation do not prove real-device or network reliability. |
| `crates/coven-cli/src/mobile_memory/transport/authority.rs` | Documented change-aware relay scheduling, current policy checks and bounded retry. Shared connection deadlines and worker cancellation do not prove real-device or network reliability. |
| `crates/coven-cli/src/mobile_memory/transport/README.md` | Documented change-aware relay scheduling, current policy checks and bounded retry. Shared connection deadlines and worker cancellation do not prove real-device or network reliability. |
| `crates/coven-cli/src/mobile_memory/gateway/relay_runtime.rs` | Documented change-aware relay scheduling, current policy checks and bounded retry. Shared connection deadlines and worker cancellation do not prove real-device or network reliability. |
| `crates/coven-cli/src/mobile_memory/identity.rs` | Reviewed the migration to shared timestamps for device state, step-up, grant windows, attestation, passkey, recovery, enrollment and identity. Existing expiry and owner restrictions still apply. |
| `crates/coven-cli/src/pty_runner.rs` | Reviewed guardian descriptor cleanup, final output capture, process exit and launch sequencing. Retained permission and terminal-state boundaries. |
| `crates/coven-cli/src/mobile_memory/mod.rs` | Documented change-aware relay scheduling, current policy checks and bounded retry. Shared connection deadlines and worker cancellation do not prove real-device or network reliability. |
| `crates/coven-cli/src/mobile_memory/gateway.rs` | Reviewed gateway clock handling, lock behavior and redacted errors. A failed request grants no access. |
| `crates/coven-cli/src/mobile_memory/transport/migration.rs` | Reviewed migration and v2 restore timestamp handling. Kept direct verification, protocol floors and rollback protection intact. |
| `crates/coven-cli/src/mobile_memory/transport/storage/v2.rs` | Reviewed migration and v2 restore timestamp handling. Kept direct verification, protocol floors and rollback protection intact. |
| `crates/coven-cli/src/mobile_memory/transport/storage/v2/restore.rs` | Reviewed migration and v2 restore timestamp handling. Kept direct verification, protocol floors and rollback protection intact. |
| `crates/coven-cli/src/mobile_memory/transport/storage/v2/restore/export.rs` | Reviewed migration and v2 restore timestamp handling. Kept direct verification, protocol floors and rollback protection intact. |
| `crates/coven-cli/src/mobile_memory/transport/storage/v2/restore/install.rs` | Reviewed migration and v2 restore timestamp handling. Kept direct verification, protocol floors and rollback protection intact. |
| `crates/coven-cli/src/mobile_memory/gateway/relay_runtime/counter.rs` | Documented change-aware relay scheduling, current policy checks and bounded retry. Shared connection deadlines and worker cancellation do not prove real-device or network reliability. |
| `crates/coven-client/src/discovery.rs` | Reviewed Windows named-pipe validation and discovery. Local endpoint checks do not establish remote access or universal Windows acceptance. |
| `crates/coven-client/src/http.rs` | Response attribution uses the bound authority. The API reference points to the owner contract without extending the stable REST surface. |
