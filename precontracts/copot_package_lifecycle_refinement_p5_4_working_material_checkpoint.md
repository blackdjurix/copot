# COPOT — Package Lifecycle Refinement — P5.4 Working Material Checkpoint

Status: NON-NORMATIVE / INCOMPLETE — WORKING MATERIAL ONLY
WorkNode: Post-M3 / Package Lifecycle Refinement
Scope: P5.4-A–E, Final Consolidation preparation
Tanggal: 2026-12-22 WIB
Source anchor saat persiapan persistence: main 2054f19c72e985f100bab883267b839835b9f1af.
Authorization: user mengotorisasi persistence working material dan secara eksplisit menginstruksikan agar material yang belum lengkap dimasukkan dalam inventory.

## 1. Provenance dan batas penggunaan

Checkpoint ini mempertahankan material drafting yang tersedia dari transcript continuity yang disediakan user. Ini bukan complete replacement text, bukan hasil exact retrieval seluruh canonical baseline, bukan Contract Candidate, bukan acceptance, dan bukan authority implementasi. Bagian 2–6 merupakan catatan substantif terstruktur dari draft yang tersedia; kesesuaian verbatim dengan seluruh sesi sumber belum diverifikasi. Bagian yang tidak tersedia atau belum terverifikasi dicatat di inventory. Jangan mengisi kekosongan dengan inferensi atau memperlakukan checkpoint sebagai canonical normative evidence. Existing authoritative Contracts tetap berlaku sampai coordinated promotion.

Historical source identifiers di bawah berasal dari laporan sebelumnya dalam transcript, kecuali anchor main yang telah diverifikasi kembali pada persiapan persistence. Identity dan applicability masing-masing baseline harus diverifikasi saat Final Consolidation.

Accepted sequencing: P5.4-A → B → C → D → E → Final Consolidation → P5.5 Cross-Contract Consistency Assessment → P5.6 Consolidated Pre-Contract Proposal. Final Consolidation bukan WorkNode baru. Development ON HOLD; promotion NOT AUTHORIZED; technical review dan implementation acceptance belum selesai.

## 2. P5.4-A — Package Lifecycle Foundation

Disposition: consolidated successor terhadap docs/28; historical CR-1 Package Lifecycle candidate sebagai sumber refinement. Draft material complete with qualifications menurut laporan sebelumnya. Payload A.1 dan A.2 telah disediakan langsung oleh user dan dipertahankan dalam §8.12; A.3 tersedia melalui transcript. Exact retrieval dari thread sumber belum berhasil; preservation comparison terhadap canonical baseline tetap pending.

### 2.1 Preservation dan disposisi

- Net-Zero Retirement: pertahankan seluruh existing subsection verbatim dari docs/28, tanpa perubahan status, eligibility, atau placement.
- RESTORED_NOT_COMMITTED: pertahankan existing subsection dengan targeted amendment terhadap applicable recovery domains, attempt binding, dan Maintenance Guard release; durable terminal evidence, read-back, idempotency, dan larangan mengulang verified restore tetap berlaku.
- Installed-state persistence: existing two-field storage/installed.lock tetap dipertahankan. Rich committed lifecycle state tidak valid apabila bertentangan dengan applicable installed-state marker.
- Migration registry: immutable migration identity, permanent ordering, checksum-protected descriptors, durable ledger, registry-prefix verification, TRANSACTIONAL dan NON_TRANSACTIONAL execution semantics tetap berlaku.
- Cleanup retry: committed operation tidak mengulang apply atau migration hanya karena cleanup belum selesai.
- Historical WU1–WU7 tetap accepted historical baseline, bukan new decomposition.
- Existing-runtime adoption: retain with coordinated amendments. Ketiadaan committed source authority tidak otomatis membuat instalasi invalid maupun memberi ordinary update authority.
- Legacy-to-V3 Bootstrap: proposed supersession dengan semantic preservation terhadap existing-runtime admission, provisional inventory, collision handling, ownership verification, recovery, dan source-authority establishment.
- Explicit REMOVE dan RENAME membutuhkan committed source ownership, immutable plan, removal-set digest, typed operator authorization, verified original-byte recovery. Rename berupa verified target addition kemudian verified source removal. Implicit stale-file deletion dilarang. Historical format tidak memperoleh removal authority secara otomatis.
- Exact physical PUBLIC_ROOT/.htaccess keluar dari package-owned inventory dan fingerprint untuk package baru melalui verified canonical path mapping. Historical identities tetap immutable.
- Exclusions: Self-Update, Continuity Handoff, Server-Empty Bootstrap, remote distribution, automatic updates, generalized ownership refactoring, dan deferred capabilities lainnya tidak otomatis masuk scope.

### 2.2 A.3 — CR-1 integration (draft clauses tersedia dalam transcript)

#### Package-to-Recovery Identity Binding — F-05
Package Lifecycle Engine wajib membentuk atau memverifikasi immutable deterministic identity bridge antara canonical package evidence identity dan targetPackageIdentity yang digunakan oleh Backup & Recovery sebelum recovery capture atau mutasi yang bergantung pada identitas tersebut.
Identity bridge harus:
- Menggunakan canonical source inputs yang dapat diverifikasi.
- Menjelaskan transformation dan identity-domain distinction, atau menyediakan immutable cross-reference artifact yang ekuivalen.
- Mengikat originating operation, execution attempt, applicable archive, payload, execution plan, dan installation scope.
- Menggunakan hanya identitas yang telah tersedia sebelum recovery capture.
- Dipersist secara durable dan diverifikasi melalui independent read-back sebelum digunakan.
Setelah recovery identity dan manifest terbentuk, keterkaitannya dengan pre-capture identity bridge harus dipublikasikan melalui immutable verified extension.
Extension tidak boleh mengubah atau menggantikan immutable pre-capture evidence.
Identity bridge dan applicable extension harus diverifikasi pada capture completion, READY continuation, committed-state finalization, serta applicable terminal settlement.
Kesamaan nilai antara package evidence identity dan recovery target identity tidak diwajibkan. Hubungan keduanya harus dapat dibuktikan secara independen.
Circular identity formation, opaque unverifiable transformation, silent identity substitution, dan cross-attempt evidence borrowing tidak diperbolehkan.
Historical records mempertahankan identitas aslinya dan hanya dapat digunakan melalui bounded verified compatibility.

#### Lifecycle obligation registration dan settlement — F-03
Package Lifecycle Engine wajib menyediakan authoritative lifecycle obligation information sesuai operation, execution attempt, protection session, dan installation scope yang berlaku.
Applicable obligations harus diregistrasikan secara lengkap dan durable sesuai coordinated Maintenance Guard Contract sebelum protection-dependent mutation diizinkan.
Perubahan terhadap applicable obligation set harus mengikuti mekanisme yang sah, dapat diverifikasi, dan tidak menghilangkan unresolved obligations.
Untuk setiap terminal disposition, Package Lifecycle Engine wajib menyediakan domain-owned settlement result yang memuat atau mengikat:
- Canonical installation scope dan applicable database scope.
- Protection session identity.
- Originating operation dan execution attempt identity.
- Package evidence dan execution plan identity.
- Actual terminal disposition.
- Discharged dan outstanding lifecycle obligations.
- Applicable migration, committed-state, staging, dan cleanup obligations.
- Evidence integrity, provenance, dan freshness.
Successful committed operation harus memiliki applicable health, integrity, committed-state, dan committed source authority evidence.
Valid pre-mutation terminal disposition harus menggunakan authoritative terminal evidence yang sesuai tanpa fabricated successful finalization.
Applicable Recovery-owned settlement harus direferensikan tanpa mengalihkan recovery authority kepada Package Lifecycle Engine.
Ketiadaan obligation record tidak membuktikan tidak adanya obligation.
No-obligation disposition harus memiliki authoritative classification dan evidence yang sesuai.
Maintenance Guard menentukan protection-release eligibility secara independen berdasarkan seluruh applicable consumer obligations dan reconciled writer leases.

#### Recovery-owned negative proof
Eligibility PRE_CAPTURE_ABANDONED harus membuktikan persisted PREPARING state, cursor zero, tidak adanya effective mutation atau migration outcome, serta kesesuaian applicable operation, attempt, package, plan, dan installation identities.
Exclusive installation ownership harus dipertahankan selama eligibility verification dan terminalization.
Package Lifecycle Engine wajib mengonsumsi authoritative negative-proof result dari Backup & Recovery yang mencakup complete applicable recovery boundary.
Recovery evidence harus diklasifikasikan oleh Backup & Recovery sebagai evidence atau obligation yang terikat pada originating operation, evidence asing yang secara independen terbukti tidak relevan, atau evidence ambigu yang belum dapat direkonsiliasi.
Relevant unresolved recovery evidence menghalangi PRE_CAPTURE_ABANDONED.
Package Lifecycle Engine tidak boleh mengambil alih recovery-store inspection authority untuk menghasilkan negative proof sendiri.
Terminal evidence harus dipersist dan diverifikasi sebelum active-operation clearance.
Apabila effective mutation tidak dapat disangkal secara deterministik, PRE_CAPTURE_ABANDONED tidak tersedia.

#### Installation exclusion dan first capture
First-capture coordination harus mempertahankan satu InstallationLock yang telah diperoleh dan diadopsi secara eksplisit sepanjang applicable preflight, protection, dan recovery capture boundary.
Competing nested mutex tidak diperbolehkan.
Originating operation, execution attempt, package, plan, dan applicable installation/database scope harus dipersist dan diverifikasi sebelum first capture.
Installation-scoped write protection tidak menggantikan independent database identity, namespace, owned-tableset, dan consistency verification.
Recovery evidence harus berhasil dipublikasikan dan diverifikasi sebelum mutation authorization dapat digunakan.

#### READY continuation dan finalization
Recovery READY membuktikan capture readiness, bukan mutation permission maupun successful committed state.
Continuation harus memverifikasi ulang seluruh applicable identity binding, protection ownership, installation exclusion, database consistency, operator confirmation, mutation permit, dan execution eligibility.
Recovery identity dan manifest yang telah terbentuk tidak boleh diganti untuk mengatasi evidence mismatch.
Successful finalization tetap menjadi kewenangan Package Lifecycle Engine.
Committed SourceInventoryReference hanya boleh dipublikasikan setelah applicable target fingerprint, migration settlement, health, integrity, installed-state, dan identity-binding requirements terpenuhi.
Recovery linkage diwajibkan apabila recovery evidence berlaku terhadap operation tersebut.
Synthetic recovery proof dan READY-to-commit shortcut tidak diperbolehkan.

#### Deployment readiness consumption
Package Lifecycle Engine wajib mengonsumsi scope-bound deployment routing-readiness result yang ditetapkan oleh Deployment & Portability Contract sebelum applicable mutation-bearing operation.
Readiness result harus sesuai dengan target installation atau verified installation intent, applicable roots, entrypoint, base path, routing, dan observed deployment behavior.
Missing, stale, ambiguous, foreign, atau incompatible readiness evidence menghalangi applicable mutation admission.
Package Lifecycle Engine tidak memiliki kewenangan untuk memperbaiki server configuration atau memodifikasi physical PUBLIC_ROOT/.htaccess.
Deployment-readiness failure tidak secara otomatis merupakan package corruption maupun recovery failure.

### 2.3 Proposed document organization
Foundation dan capability boundaries; package contract, identity, compatibility, intake; admission, installed-state inspection, planning; resource ownership dan domain-aware execution; protection, recovery, deployment dependencies; operation identity, attempt, interruption, settlement; health, integrity, committed state, cleanup; operator invocation dan authorization; historical compatibility, supersession, exclusions; implementation acceptance boundaries.

## 3. P5.4-B — Installation-Scoped Maintenance Guard

Historical CR-1 candidate: commit f8019b6e1c70846289e420b057e406026eb06f4a; blob 293b83800a5ff95c2eaec1f2d868a2b4772d4a2d; NON-NORMATIVE / PROMOTION PENDING; 16 sections menurut laporan terdahulu.

Disposition: targeted refinement, bukan wholesale rewrite. Sections 1–8 retain dengan refinement; Section 9 refine material applicability; Sections 10–11 retain historical implementation evidence tanpa current readiness claim; Sections 12–15 refine generational terminology, exclusions, acceptance, normative-first promotion; Section 16 retain dengan F-03 interface alignment. MGF-R01 (writer coverage), MGF-R02 (crash-safe drain), MGF-R03 (safe release) tetap mandatory implementation acceptance obligations.

### Draft material

1. Capability ownership: satu kapabilitas Webcore independen untuk conflicting COPOT-controlled writes selama authorized operation. Package Lifecycle, BnR, existing-runtime reconciliation, dan consumer eksplisit lain menggunakan shared protection boundary. Guard tidak memberikan package application, DB mutation, restoration, finalization, destructive-operation atau release-publication authority; competing Guard dilarang.
2. Protection session terikat verified installation, originating operation, operation type, applicable immutable attempt, durable protection evidence; DB operation mengikat database identity, namespace, verified owned physical tableset. Independent scope verification; historical attempt tidak disintesis; shared DB/server bukan shared authority.
3. Guard bertanggung jawab writer admission, drain, exclusion, release eligibility; InstallationMutex atas execution exclusion; database consistency mechanisms atas independent consistency. Tidak saling menggantikan. Global database quiescence, server-wide read-only enforcement dan server-wide locking dilarang sebagai fallback Package Lifecycle. External/privileged writers di luar enforcement Guard, tanpa waiver consistency. Independent BnR di luar PL tetap mengikuti appropriate profile, authorization, isolation, blast radius. Missing protection/consistency evidence blocks mutation.
4. Complete applicable obligation set didapat lewat durable scope-bound registration dan verifiable transitions. Registrasi mengidentifikasi obligation, authoritative owner, operation, attempt, protection session, installation scope; sebelum protection-dependent mutation. Perubahan set berprovenance dan tidak menghilangkan unresolved obligations. Authoritative no-obligation classification diperlukan bila relevan; absence of record bukan bukti. Missing/stale/contradictory/foreign/unregistered evidence blocks release.
5. F-03: independently verifiable release-evidence envelope memuat atau mengikat installation dan DB scope, protection session, operation, attempt, consumer identity, obligation class, owner-authenticated terminal disposition dan settlement identity, reconciled durable writer leases, applicable recovery-settlement identity, provenance, integrity, freshness, decision time. Linked immutable records diperbolehkan, universal storage schema tidak wajib. Semua applicable obligations settled atau authoritative no-obligation, semua leases reconciled dan ambiguity resolved sebelum safe release. Guard tidak mengambil alih settlement authority.
6. Package Lifecycle memiliki apply, migration, health, integrity, committed-state, staging, cleanup settlement. BnR memiliki capture, restoration, verification, recovery cleanup settlement. Valid pre-mutation disposition tidak memerlukan fabricated successful finalization/restoration. READY/RESTORED/CLEANED atau lifecycle terminal state sendiri tidak membuktikan release; exit, manual unlock, counter normalization, ketiadaan active operation bukan pengganti evidence.
7. MGF-R01–03 memerlukan positive/negative, interruption, restart, identity-binding, cross-installation validation; obligation completeness, no-obligation classification, settlement verification, rejection missing/stale/contradictory/foreign evidence. Historical acceptance tetap bounded. Promotion tidak membuktikan operational readiness.
8. Standalone normative authority, coordinated adoption dengan PL, BnR, adoption. Review, acceptance, promotion, development reopen, implementation validation, historical deviation closure merupakan tahap terpisah. Guard tidak memiliki F-05 bridge authority.
Exclusions: full Maintenance Management UI, generalized job engine, scheduler, competing recovery coordinator.

## 4. P5.4-C — Backup & Recovery

Target: docs/31_backup_recovery_foundation_contract.md; reported blob 01d3a358a6b8ce73f6c7906edb587c7d185868a8. Historical CR-1 BnR candidate reported blob eae55d4fc2bdb47040c61116d1f064bcf54b66e9.
Disposition: targeted coordinated amendment; retain independent recovery authority, immutable artifacts, recovery state machine, Net-Zero Retirement ownership. Operation classification tidak menentukan recovery scope sendiri. DatabaseQuiescenceCapability applicability dibatasi, bukan global removal.

### Draft material

1. BnR memiliki recovery capture, identity, immutable manifest, artifact integrity, physical restoration, verification, cleanup. PL menentukan applicable execution/recovery requirements dan mengonsumsi results; Guard memiliki protection dan release. Consumer coordination bukan recovery authority.
2. Recovery domains berdasarkan seluruh actual physical dan persistent-state mutations: filesystem, database, migration ledger, committed lifecycle state, resource dalam authorized boundary. Tidak perlu capture domain yang tidak berubah, tetapi committed-state changes masuk scope. Pengurangan scope harus membuktikan tidak kehilangan recovery obligations.
3. Exact physical PUBLIC_ROOT/.htaccess deployment-owned/absolute immutable. Read-only inspection, fingerprinting, verification diperbolehkan. Creation, replacement, deletion, move, restoration, cleanup mutation dilarang dan harus ditolak sebelum side effects. Historical evidence tidak diubah dan bukan current mutation authority. Prohibited work tidak boleh diam-diam dilewati atau diklaim sukses.
4. Canonical scope mengikat recovery identity, immutable manifest, artifacts, mutable lifecycle, action journal, settlement; verified installation, operation, attempt, recovery identity, DB identity, namespace, owned physical tableset, scope fingerprint. Linked independently reconstructible evidence diperbolehkan. Opaque identity tidak cukup. Shared DB/server tidak memberikan foreign-resource authority.
5. Exact operation/attempt isolation. Tidak boleh mengganti evidence antar-attempt tanpa explicit verified compatibility dan authority. Missing/stale/duplicate/contradictory/foreign/ambiguous evidence blocks dependent action. Historical nullable attempt tetap asli; synthetic identity, silent reassignment, rewriting dilarang.
6. Guard, InstallationMutex, independent DB consistency terpisah. DB verification mencakup identity, namespace, physical tableset, schema stability, data integrity, migration-ledger integrity, external-writer boundary. Global quiescence/server-wide read-only/locking bukan fallback PL. Independent BnR di luar PL tetap tunduk applicable profile, authorization, isolation, ownership, blast radius. Missing consistency blocks applicable capture/mutation.
7. BnR-owned PRE_CAPTURE_ABANDONED negative proof dalam installation exclusion mencakup seluruh recovery-set namespaces, immutable manifests, artifacts/metadata, mutable lifecycle records, action journals, operation/attempt cross-references, orphan/manifestless/unreadable/stale/ambiguous residue. Buktikan completeness inspected boundary dan absence conflicting recovery obligation untuk originating operation/attempt. Klasifikasi target-bound, independently verified foreign/irrelevant, unresolved ambiguous. Foreign verified tidak otomatis menghalangi; relevant ambiguity menghalangi. Scope/operation/attempt/boundary/classification/provenance/integrity/creation time terikat; durable read-back sebelum terminalization. PL tidak menggantikan proof melalui inspeksi sendiri.
8. First capture: persisted operation, attempt, immutable plan, canonical scope, satu InstallationLock yang diadopsi, no competing mutex. DB consistency sebelum dan sesudah applicable evidence composition. Manifest/artifacts dipublikasikan durable dan verified sebelum mutation prerequisite. First capture tidak menggantikan irreconcilable evidence.
9. READY hanya verified capture readiness, bukan mutation permission, restoration, commit atau release. Continuation verifikasi recovery identity, manifest, artifacts, operation, attempt, plan, scope, current protection, exclusion, DB consistency, confirmation/permit. Jangan membentuk ulang evidence untuk mengatasi mismatch/uncertainty.
10. F-05: targetPackageIdentity dipertahankan. Current attempt-aware operation wajib memiliki immutable deterministic cross-reference ke canonical package evidence identity PL. Bridge verified pre-capture, separate immutable verified extension setelah recovery identity/manifests terbentuk, tidak mengubah pre-capture evidence. Equality tidak wajib; circular/missing/foreign/contradictory/cross-attempt linkage blocks dependent action. Historical no-bridge evidence hanya bounded compatibility.
11. F-03 recovery settlement mengikat installation/DB scope, protection session, originating operation/attempt, recovery identity/manifest bila ada, actual disposition, discharged/outstanding obligations, provenance/integrity/freshness. No-recovery-obligation berbeda dari settled capture dan bukan RESTORED/CLEANED. Captured but no effective mutation memerlukan verified canonical pre-mutation disposition tanpa unresolved recovery obligation. Actual restoration verified bila diperlukan. Guard mengonsumsi settlement, bukan mengambil authority.
12. Restore ordering, original-byte guarantees, integrity, interruption-safe continuation tetap berlaku pada permitted domains. RESTORED hanya setelah verified actual restoration; RESTORE_REQUIRED/RESTORE_INDETERMINATE terlihat dan block dependent action. CLEANUP_PENDING/CLEANED mempertahankan semantics; cleanup tidak menghapus provenance/evidence untuk unresolved obligations. Cleanup bukan lifecycle terminalization atau release proof.
13. Historical manifests, original bytes, artifacts, identity contracts dan accepted results immutable. Current use memerlukan verified scope/compatibility/integrity/authority; historical evidence yang tidak applicable tetap sah secara historis, tetapi tidak memberi current authority.
14. Coordinated adoption dengan PL, Guard, Deployment dan companion provisions; normative compatibility sebelum promotion. Acceptance mencakup domain completeness, scope, attempt isolation, protected resource, DB consistency, negative proof, first capture, READY continuation, settlement, interruption, historical compatibility. Promotion bukan readiness atau deviation closure. Net-Zero Retirement tidak diubah.

Consistency findings: no recovery obligation ≠ settled recovery obligation; recovery identity bukan universal operation identity; successful restoration ≠ successful lifecycle completion, RESTORED_NOT_COMMITTED tetap dibedakan.

## 5. P5.4-D — Deployment & Portability

Target: docs/32_webcore_deployment_portability_foundation_contract.md; reported blob 1ab8bfc62237424c60bb817df7d7596377de1ad8. Historical CR-1 candidate reported blob bbdcf3367880d9e044574c00e3137ac70fc6410a.
Disposition: targeted amendment; preserve WU1–WU6 historical acceptance; replace implementation-first promotion prerequisite dengan accepted normative-first sequencing (P4); CD-V3-HTACCESS-20261026-01 tetap OPEN.

### Draft material

1. Webcore mendeklarasikan dan memverifikasi deployment requirements. Environment memiliki physical provisioning/correction dan server configuration authority. Consumer hanya memakai readiness result, bukan universal server configuration engine.
2. Exact physical PUBLIC_ROOT/.htaccess absolute immutability atas seluruh COPOT-controlled paths, termasuk builder/installer/lifecycle/recovery/cleanup/finalization. Read-only inspection, fingerprint, verification, reporting diperbolehkan. Generation/creation/replacement/modification/rename/removal/restoration/rollback/cleanup mutation dilarang. Missing/unreadable/incompatible/changed adalah readiness evidence/blocker, bukan autocorrection authority. Package baru: exclude dari owned inventory/target fingerprint; deployment-specific fingerprint tetap bisa mencakup.
3. Canonical scope independently verifiable: existing installation atau verified target-installation binding, APP_ROOT, PUBLIC_ROOT, bootstrap entrypoint, BASE_PATH, operation/attempt, observed provider/server routing. Fresh intent binding konsisten dengan eventual committed installation. Opaque identity tidak cukup.
4. APP_ROOT private application/config/storage/DB/recovery/lifecycle boundaries, PUBLIC_ROOT directly served boundary. Same-root/split-root absolute roots, containment, non-exposure. BASE_PATH consistent pada routes, redirects, URLs, installer/Admin, forms, CSRF targets, static assets. Gunakan canonical deployment resolution; no competing resolver.
5. Applicable mutation-bearing installation/PL memerlukan authoritative provider-neutral routing-readiness evidence sebelum admission: public bootstrap reachability, actual route/base path resolution, expected redirect/status, Admin/login, public assets, private-resource non-exposure, responding deployment identity. HTTP 200 atau in-process route dispatch tidak cukup. Expected login redirect dapat menjadi bukti tanpa authentication. Read-only probes/provider-supplied proof/equivalent mechanism; tidak boleh form submit, mutation endpoint, installation write, state changes. Tidak mewajibkan Apache-specific directive/class/storage.
6. Evidence scope, provenance, observed behavior, validity basis, freshness boundary, configuration identity; timestamp saja tidak cukup. Material configuration/root/base path/responding scope change membatalkan eligibility; reject atau safe reverify sebelum execution. Missing/stale/contradictory/foreign/ambiguous blocks mutation. Tidak mewajibkan watcher/monitoring.
7. Fresh installation: sebelum FS/DB mutation verifikasi intent, roots, containment, routing, compatibility; berbeda dari package integrity, manifest, DB namespace, recovery readiness dan eventual identity; failure block, no autocorrection.
8. Existing-runtime mutation memerlukan current scope-bound readiness, terpisah dari package validation/inventory, plan eligibility, Guard, recovery. Successful root/logical dispatch tidak membuktikan provider behavior. Routing failure bukan package corruption/selection change; read-only diagnosis tetap dapat dilakukan sesuai authority.
9. BnR tetap memiliki recovery authority. Pre-mutation deployment failure bukan otomatis recovery failure. Routing issue saat recovery/cleanup dievaluasi menurut relevance. Unrelated routing failure tidak otomatis block CLEANED. Unresolved prohibited protected resource mutation tidak boleh diabaikan atau dilaporkan sukses. Tiap consumer menetapkan terminal sesuai authority sendiri.
10. Historical deployment acceptance, layouts, package identity, routing provenance tetap immutable. Historical installation tidak invalid otomatis karena tidak memiliki current representation; current admission memerlukan fresh compatible atau independently verified bounded-equivalent proof. Historical inventory protected-resource tidak dihitung ulang; reference bukan mutation authority.
11. Coordinated review/promotion dengan PL, BnR, Guard, companions; normative-first sebelum explicit reopen dan remaining implementation/operational validation. Deviation CD-V3-HTACCESS-20261026-01 tetap terbuka sampai applicable reconciliation, implementation, verification, acceptance terpenuhi.
12. Acceptance: scope, provider-neutral routing, containment, base path, freshness, stale/foreign rejection, protected-resource preservation pada installation/lifecycle/recovery/interruption/cleanup; same-root/split-root/subdirectory/hosting classes. Historical acceptance reusable bila applicable, bukan current verifier readiness.
13. Exclusions: universal configuration, automatic .htaccess correction, hosting-panel automation, full portability, Server-Empty Bootstrap, generalized deployment migration, competing lifecycle/recovery.

## 6. P5.4-E — Companion Contracts

### Module Package Lifecycle — docs/29_module_package_lifecycle_contract.md
Retain with targeted amendments. Module Handler memiliki identity, ownership, dependencies, conflict, compatibility, target-specific requirements. Shared Engine memiliki execution eligibility, planning, mutation coordination, verification, terminalization. Pertahankan module migration, provisioning, permission reconciliation, marker/state (enabled/disabled), activation requirements; registration bukan installation. No cross-module mutation, implicit stale deletion, unauthorized permission change. REMOVE/RENAME hanya setelah module-specific ownership, confirmation, recovery, acceptance ditetapkan; existing coordinator tetap hingga replacement/integration qualified, wholesale replacement deferred.

### Existing-Runtime Webcore Lifecycle Adoption — docs/30_existing_runtime_webcore_lifecycle_adoption_contract.md
Retain with coordinated amendments. Exact-match non-mutating adoption berbeda dari mutation-bearing reconciliation. Ketiadaan committed source tidak memberi ownership melalui inspection saja. Mutation-bearing reconciliation via shared Engine, immutable plan, operator confirmation, Guard, independent consistency, recovery readiness; no global quiescence fallback. Target-relative compatibility dan migration/health/integrity/committed-state/interruption tetap berlaku. No generational engine. Runtime Handoff berbeda dari deferred Package Lifecycle Continuity Handoff. Reconcile DatabaseQuiescenceCapability by applicability, bukan global replace.

### Canonical Target Inventory & Fingerprint — docs/canonical_target_inventory_fingerprint_contract.md
Retain with coordinated amendments. Canonical resulting owned resources; full package menyediakan seluruh resulting bytes; partial wajib verified committed source, source compatibility, retained ownership dan actual retained integrity. Exclude physical PUBLIC_ROOT/.htaccess dari inventory/fingerprint package baru, deployment verification tetap boleh. Existing inventory fingerprint serialization v1 dan removal-set serialization v1 dipertahankan kecuali separately approved replacement. Historical manifest bytes, identities, digests sesuai original interpretation. Format-identity change via explicit transition, no historical rehash/rewrite. Format identifier bukan generational engine. Committed source authority binds immutable verified SourceInventoryReference/inventory; RecoveryArtifactStore bukan source authority. Explicit REMOVE/RENAME membutuhkan ownership, actual integrity, immutable plan, exact removal-set digest, operator confirmation, verified original bytes; absent target entry bukan deletion authority.

### Legacy-to-V3 Architecture Injection — docs/legacy_to_v3_architecture_injection_contract.md
Proposed supersession with semantic preservation; existing contract remains authority until coordinated promotion. Existing installation tanpa committed source authority membutuhkan explicitly admitted reconciliation distinct from ordinary update; durable inspectable operation identity/classification. Provisional inventory bounded operation-specific, bukan committed authority atau ownership tak terbukti. Candidate verified payload, inventory, compatibility; full coverage seluruh resulting owned resources. Partial/removal/retained ownership memerlukan committed source. Collision classification: authorized addition, preservation, replacement, blocked, unresolved. Unknown ownership, ambiguous collision, unverifiable original state blocks mutation. Original-byte recovery, exclusion, scoped protection, independent DB consistency, operator authorization, finalization. Committed authority hanya setelah health, integrity, ownership, target-state, committed-state satisfied. Historical LEGACY_TO_V3_BOOTSTRAP immutable; no retrospective authorization. Replacement enum belum ditentukan.

### Shared Destructive Plan Confirmation — docs/shared_destructive_plan_confirmation_operator_input_contract.md
Retain with bounded interface refinement. Existing DestructivePlanConfirmation v1 fields: operation_identity, plan_identity, removal_set_digest, actor_authorization_evidence, confirmation_version. Shared application-service authority; exact operation/plan/digest/actor; execution-attempt binding verified before mutation. Cross-attempt use prohibited bila identity/auth/source/plan/removal set/eligibility tidak sesuai. Immutable cross-reference boleh bila memenuhi verification; schema change hanya via explicit format amendment bila representation tidak cukup. Historical confirmation_version/evidence tidak diubah. CLI/System Manager transport, bukan independent authorization. Replay-prevention implementation dan exact interface pending technical review; field keenam tidak otomatis diperlukan.

### Seven-Tab Site Settings — docs/58_seven_tab_site_settings_completion_hardening_contract.md
Retain product scope / dependency reconciliation. WU5 accepted bounded closure sesuai evidence. WU6 Cross-Capability Acceptance & Closure belum closed; hard dependency closure PLR selain WU1–WU5 acceptance. Promotion/partial PL implementation/historical bounded acceptance tidak cukup. Product/security/capability requirements tetap berlaku; no reopen accepted implementation tanpa material reason.

### Accepted package format identity disposition

Accepted oleh user; laporan terdahulu menyatakan persisted dan verified dalam docs/devlog.csv, commit 2054f19c72e985f100bab883267b839835b9f1af. Main anchor diverifikasi kembali saat checkpoint preparation; exact journal read-back dalam sesi ini belum dilakukan.

- Satu Package Lifecycle Engine tanpa generational distinction.
- Technical package/manifest/identity scheme versioning tetap diperlukan dan independen dari Engine.
- Active official production beralih ke generation-neutral successor identity scheme.
- Historical evidence immutable, bounded compatibility sesuai kebutuhan aktual.

Draft disposition:
Package Lifecycle Engine merupakan satu kapabilitas yang berkembang secara berkelanjutan tanpa pemisahan generasi execution architecture.
Package format version, manifest grammar version, dan evidence identity scheme merupakan technical interpretation boundaries yang independen dari Engine identity.
Official package production harus menggunakan current authoritative package format dan evidence identity scheme yang telah ditetapkan.
Active package format dan evidence identity scheme tidak menggunakan nomenklatur generasi Package Lifecycle Engine.
Historical package formats, manifests, fingerprints, dan evidence identities harus dipertahankan sesuai original interpretation contract.
Historical compatibility dapat disediakan melalui bounded format reader, verifier, atau compatibility adapter tanpa membentuk parallel lifecycle execution engine.
Keberhasilan interpretasi historical package tidak dengan sendirinya memberikan current execution eligibility atau mutation authority.
Transition menuju successor package format dan evidence identity scheme harus memenuhi deterministic identity derivation, explicit format identification, historical compatibility, canonical inventory integrity, committed source authority, serta applicable package-to-recovery identity binding.
Historical evidence tidak boleh dihitung ulang, ditimpa, atau diberi identitas pengganti untuk memenuhi successor scheme.
Exact successor grammar, serialization, identifier, dan compatibility implementation harus ditetapkan melalui technical design dan normative review sebelum implementation execution.

Single Engine, Multiple Evidence Formats: satu current writer; reader mengenali explicitly supported formats; verifier memakai original applicable scheme; eligible packages memakai shared pipeline. Historical v3-sha256: dan COPOT-V3-PACKAGE tetap original technical identifiers. Contoh package-sha256: dan COPOT-PACKAGE-EVIDENCE hanya proposal, bukan locked identifier. Scheme version identification wajib ditetapkan dalam technical design. WU1 package contract/identity/reader/builder/admission; WU2 F-05; WU3 shared pipeline; WU4 historical compatibility dan obsolete paths retirement; WU5 integrated acceptance/residual dependencies. Mapping dicatat dari transcript, bukan perubahan Workplan.

## 7. Consolidation manifest dan invariants

Sepuluh proposed normative surfaces: PL consolidated successor; Guard standalone refinement; BnR coordinated amendment; Deployment coordinated amendment; Module targeted amendment; Existing-Runtime Adoption coordinated amendment; Canonical Target Inventory & Fingerprint coordinated amendment; Legacy-to-V3 Injection proposed supersession; Shared Destructive Confirmation bounded interface; Seven-Tab dependency reconciliation. Artifact organization bukan sepuluh WU.

Invariants: generation-neutral single engine; immutable historic evidence; independent capability authorities; F-03 dan F-05; exact protected-resource immutability; Net-Zero Retirement verbatim; no global DB quiescence fallback PL; normative-first; historical acceptance dan exclusions preserved. PL owns execution and commit; Guard conflicting writers/release; BnR recovery and settlement; Deployment routing-readiness; tidak ada universal authority.

Consolidation sequence: (1) canonical baseline assembly dan integration accepted draft; (2) exact clause-preservation verification, accidental omission, unauthorized semantic change, conflicts; (3) complete Pre-Contract texts, amendment artifacts, supersession mapping. Baru P5.5 kemudian P5.6. Tidak ada physical replacement Contract pada checkpoint ini.

## 8. Inventory ketidaklengkapan dan pekerjaan tersisa

Inventory dikelompokkan menurut bagian drafting yang memiliki gap. ID G01–G12 tetap dipertahankan; subbagian G06 memecah cakupan companion Contracts, bukan temuan baru atau WorkNode tambahan.

### 8.1 P5.4-A — Package Lifecycle Foundation

| ID | Material | Status | Tindakan recovery / closure criterion |
|---|---|---|---|
| G01 | P5.4-A.1 dan A.2 exact drafting segments | RECOVERED FROM USER — §8.12 | Payload yang disediakan user dipertahankan tanpa perubahan wording; direct retrieval thread tidak terverifikasi. Bandingkan dengan canonical baseline dan A.3 pada G10. |
| G02 | P5.4-A.3 exact complete original segment dan CR-1 source anchor | PARTIAL — SOURCE RESOLVED | Verifikasi transcript-derived clauses terhadap original segment, resolve historical CR-1 candidate dan docs/28 exact path, commits, blobs. |
| G07 | Net-Zero Retirement dan other unaffected docs/28 clauses | PARTIAL — SOURCE MAP RESOLVED | Preserve exact existing subsection verbatim; verify diff. Confirm installed.lock, migration registry, cleanup retry, RESTORED_NOT_COMMITTED. |

#### Evidence recovery P5.4-A — 2026-12-22 WIB

- Canonical baseline: `docs/28_package_lifecycle_migration_foundation_contract.md` pada main `e0fbf63d5ff43801860dbf9d9a67c4f0b2a01045`, blob `482470371f28f64164c4cc3cf44fdd7eff06f689`; full text 716 lines diperoleh.
- Historical candidate: `precontracts/cr1_docs28_package_lifecycle_v3_amendment_candidate.md` pada commit `f8019b6e1c70846289e420b057e406026eb06f4a`, blob `4946d07d2f0964bec73cac0f475bea8bb4237a66`; exact tree entry diverifikasi dan full text (116 lines, 17 sections) diperoleh. Candidate tetap NON-NORMATIVE.
- G01: RECOVERED FROM USER; payload A.1/A.2 tersedia pada §8.12. Source recovery tidak merupakan acceptance atau clause preservation verification.
- G02: PARTIAL — canonical dan CR-1 source provenance RESOLVED; exact original A.3 segment dan comparison masih pending.
- G07: PARTIAL — source preservation map RESOLVED; comparison terhadap consolidated replacement text masih pending.

**Preservation map terhadap exact baseline docs/28:**

- Lines 3–20, 89–113, 155–185, 438–666: historical WU1–WU7 closure, implementation boundaries dan evidence limitations; preserve original historical interpretation.
- Lines 49–87: shared forward pipeline, ownership, identity distinctions; preserve semantics.
- Lines 114–154: manifest and Target Requirements historical format semantics; reconcile active format secara eksplisit, tidak mengubah historical interpretation.
- Lines 213–242: Core migration dan ZIP intake/staging; preserve ordering, safety limits, path rejection, private staging dan cleanup; hard limits 64 MiB archive, 5,000 entries, 256 MiB total extracted, 64 MiB per file, 100:1 ratio, 240 canonical relative-path bytes, 32 segments. Tidak ada keputusan mengubah limits.
- Lines 243–269: preflight, safe activation, apply/commit; replace hanya conflicting derived-maintenance semantics dengan coordinated Guard boundary; retain owner separation dan committed-state gate.
- Lines 270–306: Net-zero retirement; preserve subsection verbatim (exact source available pada anchor di atas).
- Lines 307–405: RESTORED_NOT_COMMITTED; preserve durable read-back, immutable evidence, idempotency, no repeat restore, new operation identity; refine applicable recovery domains, attempt dan independent Guard release tanpa menghilangkan safeguards.
- Lines 406–435: operator invocation, interruption-safe restore, BnR ownership; preserve.
- Lines 495–500, 520–536, 591–615: exact two-field installed.lock, migration registry/ledger, finalization, cleanup retry tanpa apply/migration ulang.
- Lines 667–703: deferred Server-Empty Bootstrap dan exclusions; preserve historical scope dan reconcile stale current-state wording tanpa perluasan authority.
- Lines 704–715: prospective explicit owned-file removal dan legacy bootstrap amendment; coordinated supersession only, retain no implicit deletion/ownership/confirmation/recovery safeguards.

**Reconciliation finding (open, not a new accepted decision):** CR-1 §5 allows RENAME implementation with equivalent verified safety/postconditions without prescribing low-level ordering; authoritative docs/28 line 710 and available A.3 drafting material state verified target addition followed by verified source removal. Preserve existing authoritative rule pending exact semantic reconciliation with A.1/A.2 and accepted Concept; no automatic relaxation. CR-1 §15 retains implementation-first promotion prerequisite; transcript records accepted normative-first P4 disposition, verify G09 before replacing wording. CR-1 §§16–17 provide F-05/F-03 source clauses; check all rejection conditions, WU6 linkage and applicable settlement during G02/G11. CR-1 technical format identifiers must be distinguished from locked generation-neutral successor production. No claim of complete exact clause-preservation until a consolidated replacement exists.

### 8.2 P5.4-B — Installation-Scoped Maintenance Guard

| ID | Material | Status | Tindakan recovery / closure criterion |
|---|---|---|---|
| G03 | P5.4-B Guard candidate dan original exact draft | PARTIAL — SOURCE RESOLVED | Retrieve 16-section historical candidate pada reported commit/blob, restore exact drafting wording dari sumber; verify all unaffected clauses. |

#### Evidence recovery P5.4-B — 2026-12-22 WIB

- Historical Guard candidate: `precontracts/copot_webcore_installation_scoped_maintenance_guard_foundation_contract_candidate.md` pada commit `f8019b6e1c70846289e420b057e406026eb06f4a`, exact blob `293b83800a5ff95c2eaec1f2d868a2b4772d4a2d`. Historical Git tree dan full file (78 lines, 16 sections) diperoleh; status REFINED REVIEWED CANDIDATE / NON-NORMATIVE / PROMOTION PENDING. Koreksi provenance: SHA dalam Section 3 checkpoint sebelumnya terpotong; nilai lengkap diperoleh dari tree, bukan hasil inferensi.
- Existing authority: `docs/31_backup_recovery_foundation_contract.md` pada main `14a95318d7f2e5e2ab1716d4af0507150a4f3206`, blob `01d3a358a6b8ce73f6c7906edb587c7d185868a8`, khususnya lines 551–632. Existing scope/progressive policy dan Guard authority clarification tetap berlaku sampai coordinated promotion.
- G03: PARTIAL — SOURCE RESOLVED; exact original P5.4-B drafting wording dan clause-preservation comparison belum selesai.

**Preservation map berdasarkan historical candidate:**

- §§1–2: independent shared Webcore ownership; canonical installation/DB scope, operation/type/attempt/session, reconstructible identity, cross-installation isolation dan admission/resume/settlement/release revalidation.
- §3: backend writer admission coverage HTTP/Admin/API/installer/CLI/scheduled/background/worker; auditable coverage proof, implemented versus absent/deferred paths, fail closed unknown/unregistered/bypassed conflicting paths. UI disablement atau method existence bukan coverage.
- §§4–5: distinguishable semantic states NORMAL, REQUESTED, DRAINING, READY, ACTIVE, RECOVERY_REQUIRED (bukan mandatory storage enum); queued/executing/in-flight accounting, durable independently reconcilable identity-bound replay-safe leases, no counter normalization without independent safe terminal no-write proof. MGF-R01 dan MGF-R02 tetap mandatory acceptance obligations.
- §§6–8: scoped executor exceptions with independent authorization/bindings, no bypass invariants; durable interruption/resumption, lock ownership/adoption, no supersession of ambiguous protections; consumer-neutral safe release, MGF-R03, owner-authenticated domain settlement dan lease reconciliation. Tidak menuntut settlement dari unrelated consumer.
- §9: Guard, InstallationMutex dan database consistency berbeda. Refine transitional server-level mechanism applicability: tidak boleh menjadi fallback Package Lifecycle; independent BnR di luar PL tetap tunduk valid profile, authorization, isolation, blast-radius dan consistency. Existing authority docs/31 belum diubah.
- §§10–11: read-only observation bukan mutation authority; E4 source observations hanya historical non-normative evidence, tidak membuktikan implementation readiness.
- §§12–15: preserve acceptance obligations, exclusions, separate approval, standalone authority, coordinated integration dengan consumer Contracts, no retroactive invalidation of acceptance. Refine generational terminology dan normative-first sequencing hanya sesuai verified disposition.
- §16: F-03 independently reconstructible, replay-safe release envelope; complete obligation registration, owner, authoritative no-obligation classification, exact outstanding set, all applicable settlement/leases, freshness dan scope cross-reference; missing consumer record bukan no obligation; tidak menuntut fabricated WU6/restore. Guard tidak memiliki domain settlement authority.

**Finding/pending reconciliation:** Existing docs/31 lines 559–575 dan 590–627 masih mengakui explicitly authorized transitional server/database quiescence profile, dan historical Guard §9 mengizinkan transitional mechanisms dengan separate blast-radius validation. Refined PL prohibition merupakan pembatasan applicability, bukan penghapusan global DatabaseQuiescenceCapability untuk independent BnR. Pertahankan existing authority sampai coordinated amendment; mapping exact terhadap consumer paths merupakan pekerjaan P5.4-C/P5.5. MGF-R01–03 tetap OPEN sebagai implementation acceptance obligations; candidate atau source observation tidak menutupnya. Tidak ada new architecture decision.

### 8.3 P5.4-C — Backup & Recovery

| ID | Material | Status | Tindakan recovery / closure criterion |
|---|---|---|---|
| G04 | P5.4-C BnR baseline, candidate, original exact draft | PARTIAL — SOURCE RESOLVED | Retrieve both exact sources; verify applicability mapping DatabaseQuiescenceCapability, preserved recovery semantics, F-03/F-05. |

#### Evidence recovery P5.4-C — 2026-12-22 WIB

- Canonical baseline: `docs/31_backup_recovery_foundation_contract.md` pada main `b90caf34536bab1202e03acb25e32da7c95191e3`, blob `01d3a358a6b8ce73f6c7906edb587c7d185868a8`; full text 633 lines diperoleh.
- Historical CR-1 candidate: `precontracts/cr1_docs31_backup_recovery_amendment_candidate.md` pada commit `f8019b6e1c70846289e420b057e406026eb06f4a`, blob `eae55d4fc2bdb47040c61116d1f064bcf54b66e9`; exact historical tree entry dan full text (87 lines, 12 sections) verified. Status REFINED CANDIDATE / NON-NORMATIVE / NOT PROMOTED.
- G04: PARTIAL — SOURCE RESOLVED. Exact original P5.4-C wording dan comparison consolidated amendment belum selesai.

**Preservation map berdasarkan canonical baseline docs/31:**
- Lines 3–55, 484–537: historical WU1–WU7 completion/acceptance, narrow reusable capability, IU2/product boundary, production reconciliation separate; jangan rewrite acceptance. Net-zero retirement tetap Package Lifecycle-owned.
- Lines 57–70, 128–164: four initial physical recovery domains (DB, package-owned FS, committed lifecycle state, installed.lock), independent domain ownership; core_migration_history belongs to DB physical domain, restored once. Committed-state PRESENT_COMMITTED_STATE dan ABSENT_BEFORE_OPERATION explicit, no empty/null ambiguity; remove operation-created state only with exact expected identity, marker consistency without merging ownership.
- Lines 72–126, 165–189: immutable recovery identity/manifest, completeness, integrity, existing bounded canonical JSON serialization, private durable containment; independent mutable recovery lifecycle. Preserve all 13 states/statuses and their original semantics; current attempt binding cannot rewrite historical immutable evidence.
- Lines 190–229: original-byte/absence/created-path recovery, ownership/containment, objective DB/schema/rows/indexes/constraints/metadata/auto-increment/ledger/migration-induced fidelity; provider selection remains flexible, no unapproved external executable.
- Lines 230–265, 551–632: scoped protection + independently evidenced database consistency; existing optional transitional profile only under explicit authorized blast-radius/ownership. Refined PL no-global-quiescence-fallback is applicability restriction, not blanket removal from BnR. Do not equate Guard with DB consistency; reject missing/ambiguous evidence. No cross-domain atomic rollback claim.
- Lines 266–390: immutable manifest, explicit failure/recovery states; canonical restore ordering, verify underlying DB/FS before authoritative committed-state restoration; ledger restored once; READY not restore authorization; exact operation/recovery/plan, actual mutation, non-success/restore-required reason, explicit operator authorization; use already-loaded recovery orchestration or equivalent immutable execution boundary, no unsafe application source reload. Actual successful restoration only RESTORED; no independent PL terminalization. Deterministic applicable-domain and WU6-compatible health/integrity verification.
- Lines 391–462: retain net-zero exception as PL-owned, no synthetic recapture or new recovery point over uncertain mutation, exact restore attempt lineage, same connection for DB restore locks, idempotency, no rerunning apply/migration. CLEANUP_PENDING preserves verified state; CLEANED only operation cleanup, immutable manifests/artifacts and durable lifecycle record retained until separately authorized retention/deletion. Preserve durable mutation-may-begin permit (fsync/read-back before return), conservative mutation_started=true and ambiguous boundary handling. Exact target/recovery binding of confirmation and authorized cleanup.
- Lines 463–483: all original first-slice exclusions remain; no full-site backup, scheduler, retention product, media/Module contribution, cloud or UI expansion.
- Lines 539–550: prospective removed-file/rename-source original-byte recovery and immutable evidence before deletion; exact root/path/size/hash, operation/plan/action ordinal/kind, package/source/target/removal-set/recovery identities; durable intent and completion journal, cross-reference reconciliation, no blind replay, evidence retention and verified non-reference before later deletion.

**CR-1 candidate preservation/refinement:** §§1–3 protected-resource absolute immutability, independently reconstructible canonical scope and attempt isolation; §4 Recovery-owned negative proof over complete boundary with foreign/ambiguous residue distinction and durable read-back; §§5–6 same held/adopted lock, independent DB consistency, READY rehydration and no-mutation settlement without fabricated restoration; §7 truthful owning lifecycle states and protected-resource blockers; §§8–11 immutable historical interpretation, bounded compatibility, implementation acceptance and coordinated promotion; §12 F-03 recovery settlement envelope and F-05 package identity cross-reference. Existing original-byte guarantees remain effective on permitted domains.

**Cross-contract reconciliation notes (not new accepted decisions):**
1. The actual-domain principle must not convert the migration ledger into an additional physical restore domain or accidentally omit committed lifecycle state/installed.lock. Preserve current four initial physical domain boundaries and restore DB ledger exactly once; applicable capture must be justified by actual mutations. New domain adoption requires separate authorization.
2. PRE_CAPTURE_ABANDONED/no-obligation/capture-withdrawal must not bypass the conservative persisted mutation permit and ambiguous mutation-boundary handling in docs/31 lines 451–457. A cursor zero or absence of a known physical outcome alone does not establish safe abandonment; retain fail-closed semantics and reconcile exact eligibility with P5.4-A and Guard F-03. No new disposition invented.
3. Preserve distinction no recovery obligation (never formed), settled verified pre-mutation capture, verified actual restoration, and cleanup. Successful cleanup never proves successful lifecycle finalization or Guard release; immutable artifacts and durable history are retained per existing Contract.
4. F-05 bridge pre-capture, subsequent immutable extension, and historical compatibility must be aligned with PL; identity equality not required. Candidate §11 controlled-deviation prerequisite remains subject to G09 accepted normative-first provenance verification.

### 8.4 P5.4-D — Deployment & Portability

| ID | Material | Status | Tindakan recovery / closure criterion |
|---|---|---|---|
| G05 | P5.4-D Deployment baseline, candidate, original exact draft | PARTIAL — SOURCE RESOLVED | Retrieve both exact sources; verify P4 normative-first provenance dan deviation prerequisites. |

#### Evidence recovery P5.4-D — 2026-12-22 WIB

- Canonical baseline: `docs/32_webcore_deployment_portability_foundation_contract.md` pada main `842fe8f20d4a9d645c7cdf445e5b0d687d0903e0`, blob `1ab8bfc62237424c60bb817df7d7596377de1ad8`; full text 424 lines diperoleh.
- Historical CR-1 candidate: `precontracts/cr1_docs32_deployment_portability_amendment_candidate.md` pada commit `f8019b6e1c70846289e420b057e406026eb06f4a`, blob `bbdcf3367880d9e044574c00e3137ac70fc6410a`; exact historical tree entry dan full text (75 lines, 10 sections) verified. Status REFINED CANDIDATE / NON-NORMATIVE / NOT PROMOTED.
- G05: PARTIAL — SOURCE RESOLVED. Baseline/candidate dan normative-first provenance diperoleh; exact original P5.4-D wording dan final comparison masih pending.

**Preservation map berdasarkan docs/32:**
- Lines 3–78: historical WU1–WU6 adopted/closed, M2.4 closed, hosting-panel agnosticism, separation of private application/public filesystem roots; no release/tag/publication authority.
- Lines 79–138: preserve canonical APP_ROOT/PUBLIC_ROOT/BASE_PATH distinctions, private resources not directly served, only explicitly public assets, subdirectory-safe routes/redirects/URLs/forms/CSRF/assets. Hosting path names not fixed.
- Lines 139–166: preserve Class A configurable document root and Class B fixed public root with readable private area. Class C public-only remains unsupported unless separately proven secure; no reliance on .htaccess alone for private protection.
- Lines 167–190: generic XAMPP representative acceptance remains historical evidence; no required COPOT-specific hosts entry/VirtualHost/global DocumentRoot change or special DB privileges; actual provider behavior verification delta does not reopen all portability acceptance.
- Lines 191–284: preserve independent PL/BnR/adoption ownership; M2.4 and Module WU7 closed; Multi-Installation SOFT dependency and distinct cross-install authority, no competing root/base-path implementation; System Health independent; Server-Empty Bootstrap deferred.
- Lines 285–350: preserve WU1 audit surfaces and six-unit historical acceptance; WU2 authoritative deployment context, WU3 base-path-aware URLs without prefixing logical route definitions, WU4 public tree, WU5 consumer integration, WU6 generic XAMPP/shared-host-like acceptance. WU4 listing of .htaccess as public-root resource establishes placement, not new COPOT mutation authority. Reconcile only conflicting ownership assumptions.
- Lines 351–423: preserve acceptance criteria and non-goals, unsupported environments fail closed, no unrelated portability, hosting-panel automation, System Health or Multi-Installation scope expansion.

**CR-1 preservation/refinement:** §§1–2 physical PUBLIC_ROOT/.htaccess deployment-owned, absolute COPOT mutation immutability, allowed read-only verification, provider-specific path resolution, independently reconstructible existing/target-installation scope; §3 actual deployed-provider route behavior, read-only probes, expected redirect/login without mutation, HTTP 200 insufficient, freshness/configuration binding and TOCTOU rejection/reverify; §§4–5 independently verified pre-mutation fresh/existing admission, separate from package/DB/recovery/Guard authority; §§6–7 historical scope/provenance retained, no normalization, unrelated routing failure does not automatically block CLEANED, relevant unresolved protected mutation cannot be treated as completed; §§8–9 normative requirements and delta implementation validation separate, no universal configuration engine; §10 reconcile historical implementation-first prerequisite to accepted normative-first disposition.

**Verified sequencing provenance — G09 partial recovery:** current `workplan.md` blob `b890c19336c9a91da17f693dc03c32773219a170` lines 1323–1351 explicitly records P3 user acceptance and P4 planning consolidation; line 1332 sets normative-first sequencing. Lines 2033–2059 specifically preserve deviation ID CD-V3-HTACCESS-20261026-01, mark historical implementation-first sequencing superseded, require coordinated normative reconciliation/review/promotion then explicit reopen and remaining implementation/operational validation, and retain individual historical deviation closure conditions. The current `docs/devlog.csv` entries dated 2026-12-21 at 07:17:28 and 11:21:58 WIB corroborate accepted P3/P4 persistence; P5.2-D entry 23:17:16 records bounded deployment amendment disposition. Thus sequencing provenance is resolved for G05/G09, without closing G09 other provenance requirements. Deviation remains OPEN; E4 remains BLOCKED and SourceInventoryReference=null preserved per Workplan. No waiver of safety/verification/SDR/acceptance, no promotion, no implementation authority. Historical DI-PACKAGE-LIFECYCLE-HTACCESS-01 edit/merge wording is superseded for current scope and is not deferred mutation permission.

**Reconciliation note:** Actual provider routing proof prior to fresh mutation must remain read-only and bind verified installation intent rather than require an already committed identity. Existing root/layout acceptance is reusable only for original verified scope; new routing-readiness implementation remains pending. Preserve Class C fail-closed boundary and separate cross-install isolation authority. No new architecture decision.

### 8.5 P5.4-E — Companion Contracts dan Package Format Identity

| ID | Material | Status | Tindakan recovery / closure criterion |
|---|---|---|---|
| G06 | P5.4-E six companion baseline texts dan original exact amendments | PARTIAL — ALL SIX SOURCES RESOLVED | Retrieve each path, compare blob anchors to P5.2 baseline, verify clause mapping; recover exact proposed wording. |
| G08 | Active package successor grammar, serialization, prefix/hash domain, compatibility/replay mechanisms | DEFERRED TECHNICAL DESIGN | No guessed identifiers or schema. Review design before implementation. |

Rincian cakupan G06 per companion Contract (seluruhnya PARTIAL — SOURCE RESOLVED; original exact amendment wording dan final comparison masih dibutuhkan):
- G06.1 — Module Package Lifecycle (docs/29): verifikasi shared Engine/Handler boundaries, preservation Module-specific requirements, batas REMOVE/RENAME.
- G06.2 — Existing-Runtime Adoption (docs/30): verifikasi exact-match versus mutation-bearing reconciliation, applicability DatabaseQuiescenceCapability, dan Runtime Handoff distinction.
- G06.3 — Canonical Target Inventory & Fingerprint: verifikasi original serialization, historical identity, protected-resource exclusion, source authority, dan successor-format transition.
- G06.4 — Legacy-to-V3 Architecture Injection: verifikasi seluruh applicable clauses dan exact replacement provisions, provenance serta proposed supersession; replacement enum belum ditetapkan.
- G06.5 — Shared Destructive Plan Confirmation: verifikasi existing v1 schema, attempt binding, cross-attempt replay prevention, dan interface qualification.
- G06.6 — Seven-Tab Site Settings (docs/58): verifikasi WU5 bounded acceptance dan WU6 hard dependency terhadap closure PLR, tanpa perubahan product scope.

#### Evidence recovery P5.4-E — 2026-12-22 WIB

Canonical main anchor `13a8366fd433aa6ac50a93e35cb3809be5f514c7`. Keenam full texts diperoleh. Blob masing-masing diverifikasi identik terhadap exact historical P5.2 assessment anchors: docs/29 dan docs/30 pada `dc1fec1a3e1663a0b85b14540a40db2db21ce729`; empat companion lainnya pada `39613b8fb130bc40916d1f2bd2698f63f76ce28f` (prior paths/SHAs independently retrieved). Tidak ada baseline drift terhadap P5.2. G06.1–G06.6: PARTIAL — SOURCE RESOLVED; original exact amendment wording dan final comparison masih pending.

**Source dan preservation map per companion:**
- **G06.1** `docs/29_module_package_lifecycle_contract.md`, blob `a14e394fa328ca5927248b63da24d95319c8cf09`, 720 lines. Lines 3–65 preserve WU1–WU7 accepted historical state, one package/one technical module and operator/engine separation; 66–219 preserve distinct identities, committed Webcore compatibility, deterministic dependencies/conflicts and no automatic cross-module mutation; 220–377 preserve one Module-owned directory, explicit additional paths, no implied stale deletion, per-Module committed registry, immutable ordered migration ledger, metadata-only permission reconciliation without silent role grants/revokes, fresh INSTALL disabled and forward operations preserve enabled state, health/integrity and retry. Lines 377–719 preserve historical delivery and explicit Add Module registration versus runtime execution; separate candidate library, temporary quiescing not persistent Disable, unresolved legacy Module adoption blocked/deferred. Shared Engine integration through target-specific Handler must not imply removal authority or accepted wholesale replacement.
- **G06.2** `docs/30_existing_runtime_webcore_lifecycle_adoption_contract.md`, blob `3f67f929df8ae8ca2797d8628f3faee098772f21`, 296 lines. Lines 31–69 preserve explicit exact-match Adopt Existing Installation vs Reconcile Legacy Installation, distinct generalized target-relative compatibility authority docs/37 and compatible extra state; exact-match no package/database convergence mutation does not preclude authorized durable lifecycle-state establishment. Lines 71–123 preserve distinct Runtime Handoff and trusted proof (not version equality); 124–172 preserve objective legacy classification, supported bounded canonical baselines, immutable plan and no stale deletion. Lines 173–226 preserve exact recovery/confirmation and forward migration, mandatory existing DatabaseQuiescenceCapability applicability reconciled with docs/31 scoped consistency (no PL global fallback), original four domains, installed marker, committed finalization last, no recapture uncertain state or fabricated migration ledger. Preserve historical IU1/IU2 accepted bounds and production gate.
- **G06.3** `docs/canonical_target_inventory_fingerprint_contract.md`, blob `c0c271fa7a9e700dce8429e1cb7e2bde61ae24cc`, 60 lines. §§1–3 preserve original manifest grammar, strict duplicate-aware ordered field/shape/UTF-8 NFC/path/integer/hash rejection, distinguish delivered and resulting inventories, full/partial and source proofs. §§4–7 preserve target fingerprint and removal-set serialization v1, exact fixtures, original manifest raw-byte digest and historical v3-sha256:/COPOT-V3-PACKAGE identity, atomic verified artifact/reference publication, non-authoritative orphan and separate recovery/source stores. §§8–9 preserve add-then-remove rename, exact consent/recovery, post-mutation indeterminate, evidence retention through both closure and separately accepted cleanup policy, public status vocabulary and separate authorization. Generation-neutral successor identity applies only to active production, not historical rekeying. SHA-256 consistency not publisher authenticity. Exact successor format still G08 deferred technical design; not determined by this checkpoint.
- **G06.4** `docs/legacy_to_v3_architecture_injection_contract.md`, blob `de168173ef8ccc7087f7b0f9ef0673c98c0c1382`, 130 lines. §§1–3 preserve explicit named bootstrap distinct from ordinary update, bounded testbed/authority, operation-specific immutable provisional pre-state (not committed ownership), deterministic baseline and collision classifications ADD/PRESERVE/REPLACE/BLOCK/UNVERIFIED, full coverage, source-relative partial/removal only with committed authority. §§4–7 retain historical rehearsal/limited observed login-history drift acceptance strictly scoped to disposable testbed; manual fallback evidence not canonical recovery or permission; protected .htaccess immutability supersedes any historical COPOT mutation inference, external deployment action distinct; immutable original evidence, canonical capture, truthful interruption/WU6 gates and separate acceptance/readiness/operational validation. §§8–9 preserve scoped Guard/independent DB consistency, no automatic global mechanism; reconcile PL prohibition and preserve external-writer limitation without waiver. Proposed supersession only after semantic replacement verified/promoted; original normative source still authoritative; no retrospective bootstrap authorization.
- **G06.5** `docs/shared_destructive_plan_confirmation_operator_input_contract.md`, blob `d139b0167c54947ac39034515977dec4b11d9a81`, 28 lines. §§1–5 preserve all five typed v1 fields, exact plan/removal digest/operation/actor binding, rejection missing/unknown/duplicate/type/stale/mismatched/replayed proof, current effective actor authority and plan/removal set verification both before acceptance and immediately before deletion; durable consent without credentials, invalidate on source/plan change; CLI/System Manager transport all five, no boolean-only input, existing public statuses/no public reason leakage; restoration BnR-owned. Attempt binding must not weaken existing replay rejection or imply sixth field without explicit format amendment.
- **G06.6** `docs/58_seven_tab_site_settings_completion_hardening_contract.md`, blob `5bc4fa8441ffbbbb6aa6a20f36b7aed1da66ba71`, 615 lines. Current-state lines 17–50 still say downstream WU5 dependencies satisfied without WU5 acceptance; lines 538–561 list WU6 HARD dependency WU1–WU5 only. Current Workplan blob `b890c19336c9a91da17f693dc03c32773219a170` lines 468, 1291, 2639–2641, 2661–2663 verify WU5 accepted bounded closure and WU6 blocked hard dependency on PLR closure; amend stale current state/dependency only. Preserve §§1–21 product/security/email/permissions/redirects/site settings requirements and existing acceptance, especially lines 418–430 database lifecycle target requirement, no parallel migration framework, coherent schema/ownership/namespace/installer/health/adoption/ledger authorities. No expansion or reopening of accepted WU1–WU5.

**Cross-contract reconciliation notes:** (a) docs/28 and Canonical Inventory authority both specify verified add then verified remove; CR-1 equivalent ordering proposal remains unresolved; no relaxation. (b) docs/30 retains exact-match lineage separately from generalized adoption and Runtime Handoff; no automatic authority by filesystem inspection. (c) historical Legacy Injection testbed drift/rehearsal is bounded, not general recovery permission. (d) destructive v1 confirmation already rejects replay and requires re-verification immediately before deletion; attempt-bound proof must supplement this. (e) docs/58 stale state/dependency confirmed, but accepted scope not reopened.

**G09 additional provenance recovery:** Activity Journal 2026-12-21 23:08:28 and 23:18:21 WIB record P5.2 companion dispositions and anchors; 23:23:31 and 23:29:47 record P5.3 source provenance and acceptance with qualifications; 2026-12-22 07:04:02 WIB records accepted locked format identity disposition. Current Workplan verifies WU5/WU6 dependency and P3/P4 normative-first sequencing. These record-level references are verified, not exact full original P5.2/P5.3 conversation payload. Historical revisions/BR2-B evidence/exhaustiveness and remaining exact semantic reconciliation remain open. G08 intentionally deferred (not a missing draft recovery task); G10–G12 remain gated.

### 8.6 Lintas bagian — provenance, Final Consolidation, dan tahapan berikutnya

| ID | Material | Status | Tindakan recovery / closure criterion |
|---|---|---|---|
| G09 | P5.2–P5.3 dispositions, P4 accepted sequencing, journal entry provenance | PARTIAL — SEQUENCING AND DECISION RECORD PROVENANCE RESOLVED | Verify exact references from Workplan, Concept, journal and relevant decision records. Anchor main observed; content verification separate. |
| G10 | Exact clause-preservation verification and physical consolidation | PENDING | Assemble exact complete replacement/amendment texts plus supersession mapping; reconcile omissions/conflicts; no authoritative mutation. |
| G11 | P5.5 cross-contract consistency | PENDING | Verify F-03, F-05, negative proof/first lock/READY, settlements, protected resources, scope/freshness, identity compatibility and companion dependencies. |
| G12 | P5.6 proposal, technical review, acceptance, promotion, development reopen | PENDING / SEPARATE GATES | Only after complete verified payload; separate approval and role boundaries remain. |

Inventory merupakan daftar gap saat checkpoint disusun, bukan bukti bahwa gap lainnya tidak ada. Setiap segment B–E tersedia secara substantif di transcript; checkpoint mempertahankan catatan terstruktur, bukan klaim exact complete transcription. Original writing blocks dan exact canonical baseline tetap dibutuhkan untuk consolidation. Jangan melakukan silent substitution.

### 8.7 Klasifikasi pekerjaan tersisa berdasarkan dependency recovery

Status ini merupakan hasil triase setelah recovery seluruh sepuluh normative surfaces dan applicable historical CR-1 candidates. Seluruh ID inventory tetap dipertahankan; klasifikasi ini tidak menutup gap atau mengubah Workplan, scope, maupun authority.

| Kategori | ID | Disposisi dan next action |
|---|---|---|
| Recovery percakapan | G01 | User telah menyuplai kedua payload A.1/A.2; §8.12 mempertahankan keduanya. Direct source thread belum berhasil diverifikasi. |
| Material percakapan tersedia secara substantif; exactness belum terverifikasi | G02, G03, G04, G05, G06.1–G06.6 | Transkrip yang tersedia memuat draft A.3, B, C, D, dan enam companion amendment E, termasuk format identity disposition. Checkpoint bukan transkripsi verbatim yang telah diverifikasi terhadap original writing blocks. Gunakan material yang tersedia dengan provenance eksplisit, bandingkan exact wording jika original dapat diperoleh, dan inventarisasi hanya perbedaan/omission aktual. Tidak perlu meminta pengguna mencari ulang seluruh segmen secara blanket. |
| Pekerjaan independen berbasis repository | G07, G09 (remaining applicable provenance) | Source preservation map dan decision record sudah tersedia; verifikasi exact Net-Zero Retirement, unaffected clauses, applicable Workplan/Concept/journal/historical decision evidence serta reconciliation material. Pembedaan record-level provenance dari original conversation tetap berlaku. RENAME tetap verified addition sebelum verified removal berdasarkan authority existing; perbedaan CR-1 belum diselesaikan. |
| Technical design yang sengaja ditunda | G08 | Keputusan generation-neutral successor format sudah accepted/persisted. Exact grammar, identifier, serialization dan compatibility/replay mechanism menunggu applicable technical design dan normative review; bukan material percakapan hilang dan bukan otorisasi implementasi. |
| Pekerjaan dan gate berikutnya | G10, G11, G12 | G10: assembly lengkap dan exact clause-preservation verification; G11: P5.5 cross-contract consistency; G12: P5.6 proposal, technical review, acceptance, promotion dan explicit development reopen sebagai gate terpisah. Tidak dapat dinyatakan selesai hanya karena source recovery selesai. |

Prioritas minimum bantuan pengguna sebelumnya adalah dua drafting segments A.1 dan A.2 (G01), bukan dua belas gap; kedua payload kini tersedia pada §8.12. Permintaan original writing blocks lainnya hanya bila verification menunjukkan ketidaklengkapan atau exactness tidak dapat dibuktikan dari material yang tersedia. Sementara itu, pekerjaan independen berbasis repository dapat dilanjutkan tanpa menunggu pengguna berpindah perangkat. Jumlah inventory tetap 12 ID utama / 17 item granular termasuk enam sub-gap G06; angka tersebut mencakup pekerjaan dan gate, bukan jumlah dokumen hilang. Final Consolidation tetap belum selesai; development ON HOLD.

### 8.8 G09 — Rekonsiliasi provenance historis lanjutan

Anchor current main `982ddfa463d3c15c7990c1d1347d00d7cfebc688`. Workplan blob `b890c19336c9a91da17f693dc03c32773219a170`, lines 1323–1351, mengonfirmasi status P3/P4 planning-only, BR1–BR6, placement keempat CR-1, F-03/F-05 subject to reconciliation, normative-first dan kewajiban bukti historis terbuka. Immutable accepted P3 Workplan pada `2bf0a2c5b180f7115821ade4c5cb43876379755b` blob `1ff32333dad597c4ed47ee719120aa020142a3a7` mengonfirmasi disposition BR2-B. Concept `concepts/copot_package_lifecycle_refinement_concept.md` blob `b3cc2c2294b26cbf10113fe1904aef8260b38bb6` §§9–10 (lines 431–465) mempertahankan authority existing Contracts, normative-first, explicit reopen, individual historical deviation disposition, historical lineage dan exact commit journal provenance. Concept tidak menuntut universal historical provenance reconstruction. Journal P5.3 acceptance 2026-12-21 23:29:47 WIB secara eksplisit memisahkan rekonsiliasi normatif siap untuk P5.4 dari rekonsiliasi historis yang tetap terbuka; keputusan format identity 2026-12-22 07:04:02 WIB tetap applicable. Tidak ada perubahan accepted sequencing.

**BR2-B — evidence disposition per advancement (historical record, bukan operational revalidation):** historical `docs/devlog.md` pada `167f4f02c5565409d59dc6b9679f61411d32e64d` lines 435–468 berhasil diperoleh kembali.
- Correction C: line 444 mencatat bounded instruction 11 REPLACE + 1 ADD dan secara eksplisit tidak membuktikan execution; line 445 mencatat subsequent advancement berdasarkan retrospective executor report. Source commit `98ac7288696e18fe31cb6a6fdf8aa113a17a13bd` vs parent `4ddb06ae8401cc553404b2d6b65f9d4ab6aed03d` diverifikasi GitHub tepat dua repository files. Ini bukti source publication, bukan bukti authorization mutasi SDR atau verifikasi independen 12 file deployment. Exact separate operational authorization dan original evidence masih belum terverifikasi.
- D2: line 457 mencatat explicit authorization 16 REPLACE + 4 ADD; lines 458–465 mencatat safe failures/rollback dan bounded retry authorizations; line 467 mencatat explicit authorization retry PowerShell 5.1 compatible pada 2026-10-29 23:25:42 WIB; line 468 mencatat successful advancement terlapor 23:29:04 WIB, evidence set `offline-advancement-473e8df9-20261029-232746-66712295aaea`, manifest VERIFIED, 20/20 hash match, DB/Guard/public preservation. Source commit `927471ccfe93a0f6a54c6d76c2fdc47570c52440` vs parent `425ad677bb2162c30e44a8e42f6cef349bd5897c` independently verified tepat 21 repository files (16 modified dan 5 added; satu added test harness tidak deployable). 20 deployable file count konsisten dengan journal. Authorization dan execution report provenance D2 resolved pada level journal; raw SDR evidence belum diperoleh atau diverifikasi ulang. D2 authorization tidak berlaku retrospektif terhadap Correction C, tidak membuktikan historical deviation closure atau E4 successful finalization.

**Historical source-anchored Contract revisions:** pada kedua source commits Correction C dan D2 tersebut, exact file retrieval menunjukkan blob identik masing-masing:
- `docs/28_package_lifecycle_migration_foundation_contract.md`: `6fffbd247f660d916778085e849077a1412ba8c6`.
- `docs/30_existing_runtime_webcore_lifecycle_adoption_contract.md`: `7c0b8d45594450acae1284da6c97df894ef44bbd`.
- `docs/31_backup_recovery_foundation_contract.md`: `a4806ba1f7760f46edb236e72505285ad6de3b76`.
- `docs/32_webcore_deployment_portability_foundation_contract.md`: `1ab8bfc62237424c60bb817df7d7596377de1ad8`.

Source-branch Contract snapshots ini bukan bukti bahwa seluruh normative revisions yang berlaku saat setiap historical action telah diverifikasi. Historical authority comparison pada canonical revisions, other historical event mapping, Correction C authorization/original execution evidence dan exhaustiveness register masih terbuka. Pekerjaan ini tidak mengubah authoritative baseline yang digunakan untuk Final Consolidation.

**G09 disposition: PARTIAL — NORMATIVE DECISION PROVENANCE SUFFICIENT FOR BOUNDED CONSOLIDATION; HISTORICAL EVIDENCE REMAINS OPEN.** P5.3 accepted separation mendukung kelanjutan G07/G10 yang independen dari unresolved historical evidence, tanpa waiver, tanpa closure, dan tanpa mengubah G01. G10 full completion tetap membutuhkan complete verified drafting payload dan exact preservation. Development ON HOLD; E4 BLOCKED; controlled breach/deviations tetap OPEN sesuai applicable authority. Tidak ada keputusan arsitektur baru.

### 8.9 G07 — Exact source preservation packet

Status: PARTIAL — EXACT NET-ZERO SOURCE EXCERPT MATERIALIZED; FINAL SUCCESSOR COMPARISON PENDING.

Canonical source: `docs/28_package_lifecycle_migration_foundation_contract.md`, commit `482f458522a36aea838ef98f7fa3747a5e125d6a`, blob `482470371f28f64164c4cc3cf44fdd7eff06f689`, lines 270–306 inclusive. Exact baseline blob matches previously verified G07 source. The subsection below is copied directly from the canonical source without translation, rewriting, or whitespace normalization. Marker comments are checkpoint delimiters, not Contract content. Placement remains under Apply, maintenance, and commit boundary, immediately before Restored-operation terminal disposition; final successor must retain the subsection verbatim and preserve its eligibility, terminal non-success semantics, provenance, ordering and safety. No new normative authority is established by this copy.

<!-- G07-NET-ZERO-SOURCE-BEGIN -->
### Net-zero retirement

A lifecycle operation that has crossed the package-owned application boundary
may be retired through a distinct terminal non-success disposition when its
applied result is deterministically proven to have produced no effective state
change. This is **net-zero retirement**. It is not `COMPLETED`, rollback,
restore, retry, successful package application, migration success, or installed
state advancement.

Eligibility is fail-closed and requires exact verification of the operation,
archive, staging, payload, apply-plan, and migration-plan identities; coherent
persisted progress and authoritative apply ordering; exact reconstruction of
the applied package-owned prefix; and byte identity between every applied path,
the retained trusted package target, and the authoritative accepted live
target. No applied path may be missing, unresolved, or divergent. Core
migration must not have started or completed, `core_migration_history` must not
have advanced, target schema or capability provisioning must not have occurred,
committed installed state must not have advanced, and persistent application,
operator-owned, and runtime-owned state must remain unchanged.

Net-zero retirement preserves the original operation identity and forensic
provenance. It must not fabricate recovery identity, manifest, or recovery
state evidence, and it must not claim successful migration, provisioning,
reconciliation, or package completion. Durable retirement evidence must be
persisted before the active lifecycle-operation record is removed from
maintenance. At minimum, that evidence binds the original operation, package /
archive, payload, apply-plan, migration-plan, persisted cursor/progress,
forensic verification identity (or equivalent deterministic evidence identity),
retirement reason, and retirement timestamp. Clearing the active operation
before that evidence is durable is not permitted.

After valid net-zero retirement and canonical maintenance clearance, any later
lifecycle attempt is a new lifecycle operation and must satisfy ordinary
pre-mutation recovery requirements before its first mutation. This amendment is
prospective and does not rewrite historical WU1–WU7 completion wording or
imply that the original implementation already provided this disposition.

<!-- G07-NET-ZERO-SOURCE-END -->

#### Preservation register — unaffected obligations and targeted interfaces

| Source range (docs/28 baseline) | Disposition | Preserved obligation or reconciliation boundary |
|---|---|---|
| 3–48, 89–185, 438–683 | Historical preservation | WU1–WU7 accepted scope, historical delivery/validation limits and deferred Server-Empty Bootstrap. Historical manifest-v1/v2 builder/reader observations remain historical and must not be represented as current production format policy. No automatic reopening of WU1–WU7. |
| 49–88, 101–105, 480–511, 585–619 | Retain / targeted alignment | Distinct release, source-tree, installed-state, migration and format identities; no source-tree identity as installed compatibility key. Exact two-field installed.lock, rich state/marker agreement, blocked ambiguity, committed-state-last, ordinary compatibility and forward-only transition. Existing-runtime adoption must not silently grant update authority. |
| 114–153, 155–185, 228–242 | Retain applicable safeguards / format refinement | Target metadata/runtime requirements; local private isolated ZIP intake, exclusive regular-file extraction, exact archive/payload identity and integrity, archive/entry/file/ratio/path-depth limits (64 MiB archive, 5,000 entries, 256 MiB extracted, 64 MiB file, 100:1 ratio, 240 relative-path bytes, 32 segments); retain baseline limits absent explicit approved amendment. Preserve historical scope of non-ASCII and legacy grammar restrictions; reconcile applicability against canonical inventory/format Contract, not indiscriminate format expansion. |
| 186–227, 513–550 | Retain | Shared forward pipeline; downgrade/reverse rejection; REPAIR not rollback; stable immutable migration IDs, permanent monotonic sequence, code-defined registry, checksum-protected descriptors, durable database ledger, exact registry prefix, evolving virtual state, distinct TRANSACTIONAL/NON_TRANSACTIONAL modes, deterministic pre/postconditions and retry, no fresh-install historical replay; block unresolved non-transactional outcome. |
| 243–269, 551–584 | Retain safeguards / coordinated interface refinement | Complete preflight, containment and ancestor validation, fail-closed atomic activation, streamed checks, durable operation identity and progress, no implicit deletion, no operator/runtime ownership mutation, blocked INDETERMINATE, WU6 commit last. Maintenance derivation to be reconciled explicitly with independent Guard; InstallationMutex exclusion distinct from writer protection and database consistency. |
| 270–306 | Verbatim preservation | Entire Net-zero retirement subsection above, unmodified; no substitution by PRE_CAPTURE_ABANDONED or RESTORED_NOT_COMMITTED. Applicable shared protection-release/gate requirements must be aligned separately without altering this source subsection or granting bypass. |
| 307–405 | Retain with targeted amendment | RESTORED_NOT_COMMITTED remains distinct terminal non-success; verified actual restoration, immutable operation/archive/recovery evidence, durable read-back before clearance, fail-closed persistence, idempotent retry without repeated verified restore, no historical evidence rewriting, ordinary admission for subsequent operation. Applicable physical domains, exact attempt binding and independent Guard release must be integrated explicitly; no fabricated restoration or broad weakening. |
| 406–437, 684–691 | Retain with coordinated interfaces / historical status | Supported explicit operator entrypoint; physical restoration BnR-owned, lifecycle terminal disposition PL-owned; interruption-safe operation independent of mutable application reload. BnR separate capability. Historical IU2 status not a current readiness claim. |
| 585–619 | Retain | Health/integrity, ledger prefix and migration-state verification, committed source/installed marker consistency, deterministic health gates, committed-state persistence before completion, cleanup-pending path with exact identity reconciliation; verified committed cleanup retry must not repeat apply, migrations, or full health gates. |
| 621–683, 692–703 | Historical preservation / current exclusions alignment | CLI/shared service boundary, human/JSON output, deterministic status, historical E2E and acceptance limits; no release publication or automatic future scope. Preserve Server-Empty Bootstrap deferred; no implication of remote distribution, automatic update, Self-Update, Continuity Handoff or generic downgrade support from this drafting. |
| 704–711 | Retain with targeted coordinated refinement | Historical no-stale-deletion wording remains historically true; no implicit deletion, no retrospective expansion of legacy manifest authority. Explicit authorized owned REMOVE/RENAME requires committed source proof, immutable plan, exact removal-set and typed confirmation, verified original-byte recovery before deletion. Verified target addition then verified source removal remains authoritative; CR-1 alternative not silently adopted. |
| 712–715 | Proposed supersession with semantic preservation | Existing accepted bootstrap amendment remains authoritative until coordinated promotion; preserve admission, collision, source evidence, recovery, protection and finalization applicable semantics. No retrospective execution authority. |

**Boundary of this packet:** register is source-backed preservation mapping, not an exact clause-by-clause successor comparison. G01 was missing A.1/A.2 at the time this packet was prepared; see §8.12 for subsequent user-supplied recovery. Complete successor assembly remains pending. G02–G06 original wording verification and exact diff across all normative surfaces remain required at G10. The excerpt is ready for verbatim assembly; G07 remains open until the actual successor is independently compared. No change to existing normative Contract, Concept, Workplan, development state or runtime.

### 8.10 G10 — P5.4-B bounded physical assembly (Maintenance Guard)

Status: WORKING ASSEMBLY MATERIALIZED / NON-NORMATIVE / ORIGINAL DRAFT EXACTNESS AND CROSS-CONTRACT COMPARISON PENDING.

Source anchor main `11715dad0108571f184399e84d951e3051dd125a`; historical CR-1 candidate commit `f8019b6e1c70846289e420b057e406026eb06f4a`, blob `293b83800a5ff95c2eaec1f2d868a2b4772d4a2d`. This full 16-section working text integrates the checkpoint §3 transcript-derived eight amendment groups into the candidate structure. This is a proposed targeted assembly based on available material, not a recovered original writing block. Historical English clauses retained as source text; coordinated additions use formal Indonesian. Final editorial language consistency remains a review task.

Sections 3, 4, 5, 6, 7, 10 and 13 preserved exactly from source (including section delimiters). Sections 1, 2, 8, 9, 11, 12, 14, 15, 16 targeted modifications; header scoped to working status. MGF-R01/R02/R03 and six protection semantic states preserved. Section 9 replaces historical transitional server-level applicability as required for PL without removing independent BnR mechanisms outside PL. Section 8 references complete applicable obligation set under §16. Historical E4 evidence remains non-normative; no current readiness assertion. F-03 and F-05 coherence pending G11.

The assembly is stored inline in the authorized non-normative checkpoint only; it is not standalone promoted Contract or final accepted wording. G03 remains PARTIAL pending original-draft fidelity and final review; G10 remains PARTIAL. No change to baseline source, Workplan or implementation.

<!-- G10-B-ASSEMBLY-BEGIN -->
```markdown
# COPOT — Webcore Installation-Scoped Maintenance Guard Foundation Contract — Working Pre-Contract

Status: BOUNDED WORKING ASSEMBLY / NON-NORMATIVE / INCOMPLETE CROSS-CONTRACT VERIFICATION / PROMOTION NOT AUTHORIZED
Workstream: Post-M3 / Package Lifecycle Refinement — P5.4-B / G10
Source provenance: historical CR-1 candidate at f8019b6e1c70846289e420b057e406026eb06f4a, blob 293b83800a5ff95c2eaec1f2d868a2b4772d4a2d; P5.4-B transcript-derived amendment material in checkpoint §3. Historical candidate status and source provenance remain intact at original revision.
Authority boundary: working text only; no change to existing authoritative Contracts, implementation acceptance, repository/runtime mutation authority, release, or Alternative C closure. Original draft wording and final interface checks pending.

## 1. Purpose and capability ownership

Maintenance Guard Foundation is one reusable Webcore-owned capability protecting a verified COPOT installation against conflicting COPOT-controlled writes during separately authorized operations. Package Lifecycle, Backup & Recovery, existing-runtime lifecycle reconciliation and future authorized consumers reuse this boundary. Guard ownership does not confer package apply, restoration, lifecycle finalization, operator approval, or release authority; no independently competing Guard may be established.

Maintenance Guard tidak memberikan kewenangan database mutation, destructive operation, atau release publication. Consumer menggunakan shared protection boundary tanpa mengambil alih authority domain lain.

## 2. Canonical identity and isolation

Protection binds verified installation identity, operation identity/type, execution-attempt identity when applicable, durable protection-session and current evidence identities. Database-affecting operations also bind canonical database identity, namespace, and verified owned physical tableset. A derived opaque identity is acceptable only when the canonical scope can be independently reconstructed and verified. Admission, resume, consumer settlement and release must revalidate the same applicable scope. Shared MariaDB instance or database does not imply shared maintenance ownership; ambiguous, stale or cross-installation binding blocks mutation and release. Other installations remain unaffected.

Historical evidence yang tidak memiliki execution-attempt identity dipertahankan tanpa synthetic identity dan hanya digunakan melalui bounded verified compatibility. Exact canonical installation/database scope, operation, applicable immutable attempt dan protection session wajib dapat diverifikasi secara independen.

## 3. Writer registration and admission

All relevant COPOT-controlled conflicting write entrypoints, including HTTP, Admin, API, installer, CLI, scheduled, background, and worker surfaces, must participate in one backend-enforced admission boundary. An auditable inventory, registry, generated map or technically equivalent completeness proof must map implemented entrypoints to classification, admission mechanism, target installation, operation and applicable attempt. Absent or deferred surfaces must be explicitly distinguished from implemented ones. Unknown, unregistered, stale or bypassed conflicting writer paths fail closed. UI disablement, declared writer-class strings and method existence alone are not coverage proof.

## 4. Semantic protection states

Required distinguishable semantic conditions: NORMAL (no obligation), REQUESTED, DRAINING, READY (verified current exclusion and drain), ACTIVE (authorized protected operation), and RECOVERY_REQUIRED (unresolved protection/recovery obligation). They are not mandatory storage enums. Persisted flags are insufficient proof of READY. Guard condition differs from Package Lifecycle phase, Recovery Lifecycle state, process-local mutex ownership, and independently verified database consistency.

## 5. Drain, accounting and evidence

Admission and drain transitions are synchronized through one installation-scoped exclusion mechanism. Evidence accounts for queued, executing, and in-flight COPOT conflicting writers; an empty queue or zero aggregate counter cannot alone prove drain. Each COPOT-controlled writer admitted into the protected conflicting-write domain must carry durable, independently reconcilable in-flight lease evidence, including its writer identity/class, canonical installation, relevant operation/attempt and protection session, acquisition and settlement. Abnormal termination does not silently discharge a lease; independently verified reconciliation must establish a safe terminal no-write condition before READY. Counter reset or decrement without such proof is prohibited. Read-only and non-conflicting activities do not automatically require these leases. Evidence must be fresh, identity-bound, and replay-safe. Unknown or stale evidence fails closed.

**MGF-R01 — Writer coverage.** Maintain an auditable complete entrypoint or equivalent coverage proof, installation/operation binding, and positive/negative admission and bypass-rejection tests.

**MGF-R02 — Crash-safe drain.** Abnormal termination must not silently discharge outstanding leases. Durable lease identity, ownership and settlement are reconciled with independent execution evidence before READY or release; no unsafe counter normalization. Storage format and process-tracking mechanism remain implementation choices.

## 6. Scoped executor exceptions

A consumer exception requires separately authorized installation, actor/execution identity, operation, protection session, and relevant plan, package, recovery, and database bindings. Its permission is bounded to that operation. It never bypasses resource immutability, destructive confirmation, consistency proofs, or recovery requirements. Guard does not independently authorize mutation.

## 7. Durable interruption and resumption

Durable protection obligations remain verifiable across crashes and restarts. Resume and READY readmission revalidate canonical installation/database scope, operation and attempt, durable protection session, current evidence/freshness, unsettled leases, exclusive lock ownership or explicit adoption, and applicable consumer recovery linkage. New sessions cannot silently supersede stale or foreign protection. Unknown, missing, ambiguous or contradictory evidence blocks unsafe continuation; recovered process-local ownership never fabricates a recovery lifecycle record.

## 8. Recovery-bound release

**MGF-R03 — Safe release.** Guard owns a shared, consumer-neutral release eligibility policy, not consumer-specific settlement authority. Release requires matching canonical scope/session/evidence, reconciled applicable writer leases, fresh protection evidence, and settlement evidence from the verified complete applicable obligation set for the protected operation as specified in §16, never unrelated consumers. Applicable mutation, lifecycle, recovery, verification and cleanup ambiguity blocks release. Each consumer owns its relevant terminal proof: Package Lifecycle retains apply/migration/health/integrity/committed-state/staging/cleanup settlement; Backup & Recovery retains capture/restore/verification/recovery-cleanup settlement; existing-runtime reconciliation consumes established authorities. Release decisions must be independently verifiable. RecoveryLifecycleCoordinator is not the universal Guard release owner. Ordinary session closure, maintenance leave, process exit, manual unlock or zero counter cannot prove safe release. Failed/interrupted mutation cannot be disguised as safe NORMAL state.

Valid pre-mutation terminal disposition tidak mewajibkan fabricated successful package finalization atau physical restoration yang tidak pernah menjadi applicable obligation. Recovery READY, RESTORED, CLEANED maupun terminal disposition Package Lifecycle tidak secara individual membuktikan safe release. Ketiadaan active-operation record tidak menggantikan authoritative settlement.

## 9. Independent protection mechanisms

Maintenance Guard mencegah conflicting COPOT-controlled writes melalui admission, drain, exclusion dan protection-release eligibility. InstallationMutex menyediakan installation-scoped execution exclusion. Independent database consistency mechanisms membuktikan konsistensi database sesuai applicable operation dan recovery requirements. Ketiga mekanisme memiliki fungsi berbeda dan keberhasilan satu mekanisme tidak membuktikan terpenuhinya persyaratan mekanisme lainnya.

Package Lifecycle tidak boleh menggunakan global database quiescence, server-wide read-only enforcement, atau server-wide locking sebagai fallback terhadap ketidaktersediaan installation-scoped protection ataupun independent scoped database consistency. External dan privileged database writers berada di luar enforcement Maintenance Guard; ini keterbatasan, bukan waiver consistency gates. Independent Backup & Recovery operations di luar Package Lifecycle tetap tunduk pada applicable authorized database consistency profile, isolation, ownership dan separate blast-radius validation. Ketidaktersediaan required protection atau consistency evidence menghalangi applicable mutation admission.

## 10. Consumer integration and observation

Consumers reuse the shared boundary without competing lifecycle/recovery ownership. Read-only observers may report installation, operation, protection condition, blockers, evidence freshness and safe-release eligibility, without conferring state transition or mutation authority.

## 11. Historical source-based implementation observations (non-normative)

Observed in E4 source: InstallationScopedMaintenanceGuard scoped state and admission methods; installer HTTP POST and selected CLI command admission; application write lease; scoped evidence revalidation; RecoveryLifecycleCoordinator resume/readmission; PackageLifecycleFactory composition; separate InstallationMutex and DatabaseQuiescenceCapability. This does **not** prove complete coverage, crash-safe in-flight reconciliation, recovery-bound safe release, cross-installation isolation or end-to-end interruption acceptance. S3 findings MGF-R01/R02/R03 remain implementation verification gaps, not exceptions to required behavior.

Catatan E4 merepresentasikan historical source observations dalam original scope, bukan current implementation-readiness evidence. MGF-R01, MGF-R02 dan MGF-R03 tetap outstanding implementation acceptance obligations.

## 12. Acceptance criteria

Contract compatibility review must establish consistent authority, interfaces and invariants across Guard, Package Lifecycle, Backup & Recovery and existing-runtime lifecycle reconciliation. Subsequent implementation acceptance must separately prove writer coverage/bypass denial, scoped drain and exceptions, durable lease crash/restart reconciliation, canonical-scope isolation, consumer-relevant release proofs, independent applicable database consistency, truthful status, and preservation of applicable historical compatibility and recovery invariants. Outstanding tests remain implementation validation obligations, not assumed successes. Presence of methods or source-only review is not operational acceptance.

Acceptance wajib membuktikan complete obligation registration, authoritative no-obligation classification, consumer-owned settlement verification, rejection terhadap missing, stale, contradictory, foreign atau unregistered evidence, serta cross-installation isolation dan applicable positive-path, negative-path, interruption, restart, identity-binding dan replay-rejection cases. Promosi Contract tidak membuktikan operational readiness.

## 13. Explicit exclusions

No full Maintenance Management UI, delegated permission/role product, scheduler/retention, installation portability backup ZIP, global DB locking as a Package Lifecycle fallback (without excluding separately authorized independent Backup & Recovery consistency profiles under Section 9), generic job engine, new recovery coordinator, or independent mutation authority. Deferred capabilities require independent gates.

## 14. Promotion and continuity

Promotion requires distinct GPT/user review and approval and normative interface/invariant compatibility across the Package Lifecycle, Backup & Recovery, Existing-Runtime Adoption and applicable retained/replacement companion provisions. End-to-end runtime acceptance remains a separate implementation gate and is not represented as already passed. Promotion does not authorize deployment or advance Alternative C.

Sequencing mengikuti accepted normative-first disposition: coordinated normative review dan promotion, explicit development reopen, remaining implementation/operational validation, kemudian applicable individual historical deviation closure. Technical review, user acceptance, Contract promotion, development reopen, implementation validation dan historical deviation closure adalah gate terpisah.

## 15. Coordinated authority adoption (pre-promotion clarification)

This candidate is the proposed **standalone Webcore-owned Guard foundation authority**, not a replacement for existing Backup & Recovery or Existing-Runtime Webcore Lifecycle Adoption contracts. Existing docs/31 Guard and database-quiescence clarifications remain in force until an accepted coordinated amendment explicitly reconciles them. The Guard does not inherit Recovery-owned terminal proof, Package Lifecycle WU6 authority, or deployment routing ownership. docs/28 and docs/31 consume its shared interfaces only once these interfaces are adopted together through a separately approved coordinated normative set. An earlier historical acceptance is not retroactively void merely because new lease/release requirements are proposed. Do not promote a unilateral Guard contract that leaves consumer release/admission interfaces unspecified or contradictory.

Maintenance Guard memverifikasi applicable operation, attempt, protection dan recovery linkage, tetapi bukan pemilik package-to-recovery identity bridge F-05 dan tidak membentuk canonical package identity. Existing-runtime adoption dan applicable retained legacy provisions tetap dikelola melalui coordinated adoption; proposed supersession bukan current authority.

## 16. Shared release-evidence semantic interface (F-03)

Each Guard release decision consumes an independently verifiable **release-evidence envelope**. The canonical minimum comprises: verified installation and applicable database scope identity; protection-session identity; operation identity and immutable execution-attempt identity when applicable; consumer identifier and declared obligation class; consumer-owned terminal disposition and settlement-result identity; reconciled durable writer-lease set/result; applicable recovery-settlement identity; evidence provenance, integrity, observation/freshness boundary and decision time. Fields can be represented by linked immutable records rather than a universal storage schema, but their complete binding must be independently reconstructable, consistent and replay-safe.

The Guard must derive and verify the complete applicable consumer-obligation set from durable, scope-bound operation/protection-session obligation registration and independently verifiable lifecycle transitions; it must not infer completeness from whichever consumer records happen to be present. Registration must identify each applicable consumer obligation and its owner, and record authoritative no-obligation classification where a consumer domain was evaluated but never acquired an obligation (including valid pre-capture paths). Missing, stale, contradictory or unregistered obligation evidence fails closed. The Guard must derive the exact outstanding-consumer obligation set from that verified complete registration. It may release only when **every applicable obligation** has an owner-authenticated terminal settlement (including explicit authoritative no-obligation classification when applicable), all relevant leases are independently reconciled, scope/session/attempt cross-references match, and no stale, contradictory or ambiguous evidence remains. A missing consumer record is not equivalent to a settled obligation. The Guard validates envelopes and decides generic eligibility; it does not fabricate, reinterpret or override a consumer's domain-specific settlement. No WU6 or restore proof is demanded for operations where those obligations never applied. Source implementation and negative-path acceptance remain separate.

Applicable obligations wajib diregistrasikan secara lengkap dan durable sebelum protection-dependent mutation. Perubahan applicable obligation set harus memiliki authoritative provenance, dapat diverifikasi dan tidak menghilangkan unresolved obligations. Registration mengikat authoritative owner, obligation, originating operation, applicable immutable execution attempt, protection session dan installation scope. Valid no-obligation classification tidak boleh disajikan sebagai successful restoration atau lifecycle finalization.
```
<!-- G10-B-ASSEMBLY-END -->

### 8.11 G10 — P5.4-C bounded physical assembly (Backup & Recovery)

Status: WORKING COORDINATED AMENDMENT MATERIALIZED / NON-NORMATIVE / EXACT ORIGINAL DRAFT AND CROSS-CONTRACT VERIFICATION PENDING.

Target baseline `docs/31_backup_recovery_foundation_contract.md` blob `01d3a358a6b8ce73f6c7906edb587c7d185868a8` at `6a399e4c23b70e071ff8e6b8942e2a79a2bbd7f3`; historical CR-1 candidate blob `eae55d4fc2bdb47040c61116d1f064bcf54b66e9` at `f8019b6e1c70846289e420b057e406026eb06f4a`. Fourteen-section targeted amendment assembled from checkpoint §4 draft material, original authoritative baseline and historical CR-1 candidate; not a recovered verbatim original writing block. Amendment form intentionally preserves the entire baseline by reference instead of rewriting 633 lines. Clause precedence proposed only within this bounded amendment and subject to coordinated review.

| Baseline lines | Working disposition |
|---|---|
| 3–71, 128–164, 463–538 | Historical acceptance / independent ownership / exactly four physical domains and ledger single restoration preserved; applicable domain completeness refined §§1–2,14. |
| 72–127, 165–229 | Immutable manifest/state separation, storage containment, original bytes and provider fidelity retained; binding/isolation/protected resources §§3–5. |
| 230–265, 340–341, 551–632 | Targeted applicability override §6: no PL global fallback; independent BnR profile retained subject to applicable existing requirements; no consistency waiver. |
| 266–292, 316–374, 391–433, 451–461 | Existing state machine, permit, restore eligibility and retry preserved; negative proof/first capture/READY §§7–9 supplement rather than replace. |
| 293–315, 376–390, 434–449, 539–549 | Ordering, verification, cleanup, original evidence retention and independent authority retained; §§10–13 strengthen F-03/F-05, settlement and compatibility. |
| 398–418 | Net-zero retirement text and semantics unchanged. No BnR state addition. |

The amendment is materialized inline within the authorized checkpoint only. G04 and G10 remain PARTIAL; actual cross-contract consistency, exact original wording, and final preservation comparison pending. No Contract promotion or implementation authorization.

<!-- G10-C-ASSEMBLY-BEGIN -->
```markdown
# Backup & Recovery Foundation Contract — Coordinated Amendment

Status: BOUNDED WORKING ASSEMBLY / NON-NORMATIVE / PROMOTION NOT AUTHORIZED
Target authority: docs/31_backup_recovery_foundation_contract.md
Baseline: commit 6a399e4c23b70e071ff8e6b8942e2a79a2bbd7f3; blob 01d3a358a6b8ce73f6c7906edb587c7d185868a8
Historical CR-1 source: f8019b6e1c70846289e420b057e406026eb06f4a; blob eae55d4fc2bdb47040c61116d1f064bcf54b66e9

Amendment ini merupakan targeted overlay terhadap baseline yang disebutkan, bukan penggantian seluruh Contract. Seluruh klausul baseline yang tidak secara eksplisit direkonsiliasi tetap dipertahankan, termasuk accepted historical scope dan batas bukti. Adopsi hanya melalui coordinated normative promotion. Working text tidak mengubah authority, implementation, runtime atau status acceptance.

## 1. Capability ownership dan applicability

Backup & Recovery memiliki recovery capture, recovery identity, immutable recovery manifest, recovery artifact integrity, physical restoration, recovery verification, interruption/retry dan authorized recovery cleanup. Package Lifecycle Engine menentukan applicable execution dan recovery requirements berdasarkan perubahan aktual dan mengonsumsi authoritative recovery results; Maintenance Guard menentukan conflicting-writer protection dan protection-release eligibility. Tidak ada consumer yang memperoleh recovery authority hanya karena mengoordinasikan operation. Net-zero retirement dan lifecycle terminalization tetap Package Lifecycle-owned; tidak menambah atau mengubah recovery-state machine. IU2 dan existing-runtime reconciliation tetap memiliki applicable target selection, confirmation dan convergence policy sendiri tanpa membentuk recovery subsystem.

## 2. Applicable recovery domains

Empat existing physical recovery domains tetap: configured Webcore database/schema/data, package-owned filesystem affected by authoritative plan, committed Webcore lifecycle state, dan storage/installed.lock. Core migration ledger merupakan bagian database domain, bukan domain restorasi fisik tambahan. Applicable capture dan restoration ditentukan oleh seluruh actual physical dan persistent-state mutation domains, bukan semata-mata operation type. Perubahan committed-state/marker tetap diperhitungkan meskipun package payload hanya filesystem. Pengurangan applicable capture scope memerlukan bukti bahwa tidak ada required recoverability yang hilang; tambahan domain tidak diotorisasi oleh amendment ini. Preserve PRESENT_COMMITTED_STATE dan ABSENT_BEFORE_OPERATION semantics, including exact expected mutated identity sebelum operation-created state dihapus.

## 3. Protected deployment resource

Exact physical PUBLIC_ROOT/.htaccess adalah deployment-owned dan absolutely immutable terhadap COPOT-controlled mutation. Read-only inspection, fingerprinting dan applicable verification diperbolehkan. Recovery tidak boleh membuat, mengganti, menghapus, memindahkan, memulihkan, melakukan rollback atau cleanup mutation terhadap resource tersebut. Applicable recovery mutation paths wajib menolak prohibited mutation sebelum side effects. Historical reference tetap immutable dan bukan current mutation authority. Prohibited work tidak boleh diam-diam dilewati atau dinyatakan selesai; relevant unresolved blocker menghalangi success pada owning lifecycle. Original-byte guarantees tetap berlaku untuk permitted domains.

## 4. Canonical recovery scope

Recovery identity, immutable manifest, artifacts, mutable lifecycle, action journal dan settlement evidence mengikat verified installation, originating operation, applicable immutable attempt, recovery identity, applicable database identity, namespace, verified owned physical tableset/fingerprint, exact plan, dan derived scope fingerprint. Linked authoritative records diperbolehkan bila entire binding independently reconstructible dan verifiable; opaque unverifiable identity tidak cukup. Shared database maupun server tidak memberikan authority atas foreign resources. Existing canonical serialization dan immutable publication guarantees tetap berlaku sesuai format masing-masing; amendment tidak menentukan schema baru.

## 5. Operation dan attempt isolation

Current attempt-aware capture, manifest, artifacts, mutable recovery record, action journal dan settlement mengikat exact persisted operation dan applicable immutable execution attempt. Same-operation different-attempt evidence tetap distinct. Missing, stale, duplicate, contradictory, foreign, cross-attempt atau ambiguous evidence menghalangi dependent capture, READY, mutation, restore, cleanup dan release. Historical null-attempt evidence tetap asli; current authority hanya melalui explicit independently verified compatibility binding, tanpa synthetic identity, reassignment atau rewriting.

## 6. Independent database consistency dan applicability

Maintenance Guard mengendalikan conflicting COPOT-controlled writers; InstallationMutex menyediakan installation-scoped execution exclusion; independent database consistency membuktikan applicable database identity, namespace, owned physical tableset, schema stability, data integrity, migration-ledger integrity dan external-writer boundary. Tidak satu pun menggantikan mekanisme lainnya. External/privileged writers berada di luar Guard enforcement, tanpa waiver consistency.

Untuk Package Lifecycle operations, termasuk mutation-bearing existing-runtime lifecycle reconciliation, global database quiescence, server-wide read-only enforcement dan server-wide locking tidak menjadi fallback terhadap ketidaktersediaan scoped protection atau scoped consistency. Applicable consistency harus terbukti sebelum required capture/mutation. Independent BnR operations di luar Package Lifecycle tetap tunduk pada existing applicable authorized consistency profile, ownership, isolation, blast-radius validation dan provider fidelity. Existing optional MariaDbReadOnlyQuiescence profile bukan universal guarantee dan tidak memberi PL fallback authority. Tidak ada penghapusan global DatabaseQuiescenceCapability, no cross-domain atomicity promise. Missing, stale, ambiguous atau incompatible required evidence fail closed. Ini merekonsiliasi applicability pada baseline lines 236–264, 340–341, 559–596 dan 618–627 tanpa waiver existing consistency/fidelity requirements.

## 7. Authoritative pre-capture negative proof

BnR memiliki authoritative negative-proof result untuk Package Lifecycle PRE_CAPTURE_ABANDONED assessment. Di bawah applicable exclusive/adopted installation lock, periksa complete relevant recovery-set namespaces, manifests, artifacts/metadata, mutable records, action journals, operation/attempt cross-references serta orphan, manifestless, unreadable, stale dan ambiguous residue. Proof harus membuktikan inspected boundary lengkap dan applicable serta tidak terdapat conflicting recovery obligation untuk exact operation/attempt.

Klasifikasikan evidence: target-bound (harus memenuhi no-obligation condition); foreign/irrelevant yang independently proven (tidak otomatis menghalangi); dan unclassified, contradictory atau relevant ambiguous (fail closed). Matching-manifest miss, cursor zero, caller freshness atau local lifecycle fields saja tidak cukup. Persist immutable proof yang mengikat scope, operation/attempt, inspected boundary identity, classification, provenance, integrity/result dan creation time; independent read-back sebelum Package Lifecycle terminalization. Package Lifecycle tidak mengambil alih recovery-store enumeration atau classification. Persisted mutation-may-begin permit dan actual mutation uncertainty tetap dievaluasi melalui authoritative boundaries; negative proof tidak mengabaikan durable permit, tidak membuktikan no mutation hanya karena capture record tidak ditemukan, dan tidak memperluas PRE_CAPTURE_ABANDONED eligibility. Preserve baseline lines 451–457: durable fsync/read-back sebelum permit returned, valid pre-mutation record versus conservative restore-required/indeterminate classification.

## 8. First capture

First capture menggunakan persisted authoritative originating operation, applicable immutable attempt, exact immutable plan, verified scope dan independent pre/post-composition database consistency evidence ketika applicable. Satu held InstallationLock dapat diadopsi secara eksplisit sepanjang preflight/handoff/capture; tidak boleh nested competing mutex atau silent lock replacement. Manifest/artifacts wajib complete, durable, independently readable dan integrity-verified sebelum mutation prerequisite/permit. Pre-mutation mismatch fail closed; uncertainty beyond mutation boundary tetap recovery-required. First capture tidak menggantikan existing irreconcilable evidence dan tidak melakukan recapture atas uncertain mutated state.

## 9. READY continuation

READY membuktikan verified capture readiness, bukan mutation permission, restoration, committed-state advancement atau protection release. Continuation memverifikasi exact recovery identity/manifest/artifacts, operation/attempt, plan/target, canonical scope, fresh protection evidence, exclusive/adopted lock dan independent applicable consistency. Existing operator confirmation dan durable permit prerequisites tetap berlaku. Tidak boleh fabricate, recapture atau substitute evidence untuk mengatasi mismatch atau uncertainty. READY alone tidak mengotorisasi restoration: preserve baseline normal post-mutation restore eligibility, exact original set, mutation crossing, not committed, authoritative restore-required reason/bounded non-success dan explicit operator authorization, dengan applicable consistency profile §6.

## 10. Package identity cross-reference — F-05

BnR mempertahankan targetPackageIdentity sesuai original record. New current attempt-aware operations menggunakan independently verifiable immutable deterministic cross-reference ke canonical package evidence identity Package Lifecycle Engine. Pre-capture bridge mengikat canonical source inputs dan derivation atau verified immutable mapping, originating operation/attempt, package/archive/payload, plan dan scope; tersedia dan terverifikasi sebelum identity-dependent capture. Setelah recovery identity dan immutable manifest terbentuk, separate immutable verified extension mengikat keduanya ke pre-capture bridge tanpa mengubah existing evidence. Identity equality tidak wajib; circular, missing, contradictory, unresolved, foreign atau cross-attempt linkage menghalangi dependent authority. Historical no-bridge evidence dipertahankan melalui bounded verified compatibility tanpa rekeying. F-05 tidak memilih successor manifest grammar atau identity scheme.

## 11. Recovery-specific settlement — F-03

BnR supplies owner-authenticated recovery settlement result yang bind canonical installation/applicable database scope, exact protection session, originating operation/applicable attempt, recovery identity dan manifest bila terbentuk, actual recovery disposition, discharged/outstanding applicable recovery obligations, provenance, integrity dan freshness. Guard hanya memverifikasi shared envelope/eligibility, tidak mengambil alih recovery-domain settlement.

Authoritative no-recovery-obligation classification berbeda dari captured-but-no-mutation settlement. No-obligation tidak boleh direpresentasikan sebagai RESTORED/CLEANED; legitimate pre-mutation capture withdrawal/closure hanya bila canonical owning lifecycle mengizinkan dan tidak meninggalkan unresolved recovery obligation. Actual restoration wajib dibuktikan jika required. No fabricated successful finalization/restoration; consumer record absence tidak membuktikan no obligation. Guard menyelesaikan release eligibility berdasarkan seluruh applicable consumer obligations dan reconciled writer leases; RecoveryLifecycleCoordinator bukan universal release authority.

## 12. Restore, interruption dan cleanup

Original-byte restoration dan existing ordering dipertahankan untuk applicable permitted domains: underlying database (termasuk ledger sekali), filesystem, kemudian committed lifecycle state dan marker, dengan applicable verification/health gates. Restore tidak rerun apply, migration atau planning, dan post-restore verification menggunakan already-loaded orchestration atau equivalently immutable boundary. RESTORED hanya setelah actual required restoration diverifikasi; RESTORE_REQUIRED, RESTORE_INDETERMINATE, VERIFICATION_FAILED dan unresolved capture/protected-resource blocker tetap enforceable. Retry hanya same originating recovery identity/manifest dan applicable verified attempt lineage; no force restore/recapture over uncertainty. CLEANUP_PENDING/CLEANED tetap cleanup-specific, bukan lifecycle finalization atau Guard release. Preserve baseline cleanup confirmation, immutable history/provenance dan removed-file evidence retention through both applicable lifecycle finalization and recovery closure; separately accepted retention policy/verified non-reference required before deletion. No automatic scavenging or generic cross-domain atomic rollback.

## 13. Historical compatibility

Historical manifests, original-byte evidence, artifacts, lifecycle/action records, identity contract dan accepted results dipertahankan immutable sesuai original provenance. Historical format reader/verifier atau bounded compatibility tidak membentuk parallel recovery engine. Current use memerlukan independently verified scope, original integrity, compatibility dan authority; unresolved records tetap preserved, tidak dinormalisasi, dihapus, ditimpa, diberi identitas baru atau dianggap empty safe store. Historical incompatibility tidak membatalkan historical evidence, tetapi blok dependent current action. Historical v1/v2 and manifest-v3 recovery/explicit removal limitations retain original scope; no automatic authority expansion.

## 14. Coordinated adoption, acceptance dan exclusions

Coordinated normative adoption bersama Package Lifecycle Foundation, Installation-Scoped Maintenance Guard, Deployment & Portability dan applicable companion provisions mensyaratkan consistent authority/invariants before promotion. Accepted normative-first sequencing berlaku; applicable controlled-deviation implementation/operational validation dan individual closure tetap separate gates, tanpa historical acceptance waiver. Implementation acceptance membuktikan domain completeness, canonical scope, foreign/cross-attempt rejection, historical compatibility, complete negative proof/orphan/manifestless handling, interruption/retry, first-capture consistency, READY resume, F-03/F-05, independent DB consistency, protected-resource immutability, original-byte fidelity dan per-authority truthful outcomes. Source inspection bukan operational acceptance. No parallel recovery engine, second Guard, mandatory new serialization, full-site/scheduled/cloud backup, retention product, Admin backup UI, Server-Empty Bootstrap, Module legacy adoption atau operational reconciliation authorization. Existing Net-Zero Retirement tidak diubah.

End of bounded working amendment.
```
<!-- G10-C-ASSEMBLY-END -->

### 8.12 G01 — P5.4-A.1 dan A.2 source recovery

Status: RECOVERED FROM USER / NON-NORMATIVE / SUCCESSOR PRESERVATION COMPARISON PENDING.

Provenance: user mengidentifikasi dua pesan pada thread Retrieval Project Rule, tanggal 21 Desember 2026, A.1 pukul 23.33 WIB dan A.2 pukul 23.35 WIB, kemudian menyalin kedua payload ke interaction ini setelah direct retrieval terhambat autentikasi. URL sumber yang diberikan user:
- A.1: https://chatgpt.com/c/6b266e61-0ed8-83ec-bc61-5fda6b905a80?messageId=14f81550-51d9-4478-870c-f016c9de4b36
- A.2: https://chatgpt.com/c/6b266e61-0ed8-83ec-bc61-5fda6b905a80?messageId=0ea27795-0acb-4670-9036-6161862e7e0d

Payload di bawah dipertahankan sesuai teks yang disuplai user, bukan hasil regenerasi atau direct read-back terhadap thread sumber. Delimiter dan code fence hanya untuk pemisahan source payload. Tidak menyatakan acceptance, closure P5.4-A, normative promotion, atau implementasi. G01 source availability terpenuhi; comparison terhadap docs/28, A.3, Net-Zero Retirement source packet dan seluruh applicable preservation requirements tetap dalam G07/G10.

<!-- G01-A1-BEGIN -->
```markdown
# Package Lifecycle Foundation Contract

**Status: PRE-CONTRACT — NON-NORMATIVE**

## 1. Tujuan dan ruang lingkup

Package Lifecycle menyediakan mekanisme bersama untuk instalasi, perbaikan, pembaruan, dan peningkatan versi package pada instalasi COPOT.

Package Lifecycle Engine merupakan satu kapabilitas yang berkembang secara berkelanjutan. Arsitektur, pemilihan jalur eksekusi, dan pengoperasiannya tidak dibedakan berdasarkan generasi implementasi.

Ruang lingkup mencakup Webcore, Component, Module, serta jenis package lain yang secara eksplisit didukung melalui mekanisme admission yang berlaku.

Dukungan terhadap jenis package baru tidak secara otomatis memberikan otorisasi untuk mengimplementasikan jenis package tersebut.

## 2. Pembagian tanggung jawab

Package Lifecycle Engine bertanggung jawab atas perencanaan, evaluasi kelayakan, koordinasi eksekusi, verifikasi hasil, dan penyelesaian lifecycle operation.

Package Handler bertanggung jawab atas admission sesuai jenis package, identitas target, batas kepemilikan, dependensi, kompatibilitas, dan persyaratan khusus yang berlaku.

Deklarasi package maupun hasil admission Package Handler tidak menggantikan evaluasi kelayakan aktual oleh Package Lifecycle Engine.

Maintenance Guard, Backup & Recovery, serta Deployment & Portability mempertahankan tanggung jawab dan kewenangan masing-masing berdasarkan Contract yang berlaku.

Package Lifecycle Engine tidak mengambil alih kewenangan kapabilitas tersebut.

## 3. Identitas dan integritas package

Package harus memiliki identitas, deklarasi kompatibilitas, payload, persyaratan eksekusi, dan representasi target yang dapat diverifikasi.

Package identity, release identity, target installation identity, dan committed installed-state identity merupakan identitas dengan fungsi yang berbeda.

Integritas package tidak dengan sendirinya membuktikan autentisitas penerbit maupun otorisasi eksekusi.

Representasi package historis hanya dapat digunakan melalui mekanisme kompatibilitas yang eksplisit dan dapat diverifikasi.

Perbedaan versi format, skema, atau serialisasi tidak membentuk generasi Package Lifecycle Engine yang terpisah.

## 4. Admission dan perencanaan

Setiap lifecycle operation harus memiliki target installation yang teridentifikasi secara tepat.

Perencanaan harus mempertimbangkan kondisi aktual instalasi, committed source authority, deklarasi package, kepemilikan resource, kompatibilitas, dependensi, serta persyaratan perlindungan dan pemulihan.

Full package dan partial package merupakan klasifikasi cakupan package, bukan klasifikasi generasi engine.

Partial package yang mempertahankan resource dari instalasi sebelumnya harus memiliki committed source authority yang dapat diverifikasi sesuai Contract terkait.

Execution plan harus mengidentifikasi perubahan yang diperlukan, resource yang dipertahankan, persyaratan eksekusi, serta kondisi hasil yang harus dipenuhi.

Perubahan material terhadap package, target, source authority, atau execution plan membatalkan kelayakan eksekusi yang bergantung pada kondisi sebelumnya.

## 5. Eksekusi berbasis kapabilitas

Persyaratan eksekusi ditentukan berdasarkan domain perubahan aktual dan kondisi yang diperlukan untuk menghasilkan state akhir yang sah.

Lifecycle operation dapat melibatkan filesystem, component, database, atau kombinasi domain tersebut.

Operation yang tidak memerlukan perubahan database tidak secara otomatis diwajibkan menjalankan migration, database capture, maupun perubahan migration ledger.

Pemeriksaan kompatibilitas database yang relevan tetap dapat diwajibkan tanpa memberikan otorisasi perubahan database.

Setiap domain perubahan harus memenuhi persyaratan keselamatan, integritas, konsistensi, pemulihan, dan verifikasi yang berlaku.

Keberhasilan pada satu domain tidak membuktikan keberhasilan domain lainnya.

## 6. Kepemilikan dan perubahan resource

Perubahan resource hanya dapat dilakukan terhadap resource yang berada dalam batas kepemilikan dan kewenangan operation.

ADD, REPLACE, REMOVE, dan RENAME harus direpresentasikan secara eksplisit sesuai kebutuhan execution plan.

Perbedaan inventory tidak dengan sendirinya memberikan otorisasi penghapusan atau pemindahan resource.

Perubahan destruktif harus memenuhi persyaratan source authority, konfirmasi operator, preservation, dan recovery yang berlaku.

Physical PUBLIC_ROOT/.htaccess merupakan deployment-owned resource dengan ketentuan absolute immutability terhadap Package Lifecycle.

Resource tersebut tidak boleh dibuat, diganti, dihapus, dipindahkan, dipulihkan, atau diubah melalui Package Lifecycle operation maupun recovery yang terkait dengannya.

Pemeriksaan dan verifikasi deployment compatibility secara read-only tetap diperbolehkan.

## 7. Perlindungan operasional

Package Lifecycle Engine harus memperoleh perlindungan installation-scoped yang diperlukan sebelum melaksanakan perubahan.

Maintenance Guard bertanggung jawab atas admission, drain, exclusion, dan release sesuai Contract-nya.

Package Lifecycle Engine tidak boleh menggunakan mekanisme global database quiescence sebagai fallback terhadap ketidaktersediaan installation-scoped protection.

Maintenance Guard tidak menggantikan pembuktian konsistensi database maupun pengendalian external writer.

Apabila perlindungan atau konsistensi yang diperlukan tidak dapat dibuktikan, execution admission harus ditolak.

## 8. Recovery dependency

Persyaratan recovery ditentukan berdasarkan domain perubahan aktual, termasuk perubahan committed state yang menjadi bagian operation.

Backup & Recovery bertanggung jawab atas recovery identity, capture, manifest, penyimpanan evidence, restore, dan verifikasi recovery.

Package Lifecycle Engine harus menggunakan recovery evidence yang terikat pada operation dan attempt yang sesuai.

Recovery READY tidak dengan sendirinya memberikan otorisasi mutasi.

Recovery capture tidak boleh diulang untuk menggantikan evidence yang ambigu, tidak lengkap, atau tidak sesuai dengan identity binding.

Tidak ada asumsi atomicity lintas filesystem, database, dan recovery storage tanpa mekanisme yang secara eksplisit membuktikannya.

## 9. Operation dan execution attempt

Operation identity, execution attempt identity, execution plan identity, package evidence identity, dan target installation identity harus memiliki hubungan yang dapat diverifikasi.

Execution attempt identity dibentuk pada execution boundary dan dipertahankan secara immutable.

Recovery identity dan protection session identity, apabila berlaku, harus terikat pada operation dan attempt yang sesuai.

Identity binding harus deterministik, immutable, dapat diverifikasi secara independen, dan tidak bergantung pada hubungan sirkular.

Evidence historis tidak boleh dimodifikasi untuk membentuk identitas yang sebelumnya tidak tersedia.

Penggunaan kembali evidence lintas attempt hanya diperbolehkan apabila secara eksplisit memenuhi persyaratan kompatibilitas dan kewenangan yang berlaku.

## 10. Interruption dan settlement

Operation yang terinterupsi harus direkonsiliasi berdasarkan durable evidence dan kondisi aktual yang dapat diverifikasi.

Ketidakpastian mengenai mutasi, capture, protection, atau committed state tidak boleh diperlakukan sebagai keberhasilan maupun sebagai bukti tidak adanya perubahan.

Pre-capture abandonment, first capture continuation, recovery READY continuation, captured pre-mutation settlement, post-mutation recovery, dan successful finalization harus memiliki eligibility dan settlement requirements yang sesuai.

PRE_CAPTURE_ABANDONED hanya dapat ditetapkan melalui pembuktian yang sah atas kondisi pre-capture dan tidak adanya recovery obligation yang belum terselesaikan.

Ketentuan Net-Zero Retirement yang berlaku dipertahankan tanpa perubahan status maupun penempatan normatif pada tahap rekonsiliasi ini.

## 11. Verifikasi dan committed state

Keberhasilan lifecycle operation harus dibuktikan melalui verifikasi seluruh applicable target conditions.

Committed state hanya boleh dipublikasikan setelah seluruh persyaratan verifikasi dan finalisasi yang berlaku terpenuhi.

Committed source authority harus memiliki referensi yang sah terhadap immutable source inventory evidence.

Keberhasilan penyalinan payload, migration, recovery, maupun HTTP response secara individual tidak cukup untuk membuktikan keberhasilan lifecycle operation secara keseluruhan.

## 12. Obligation settlement dan protection release

Package Lifecycle Engine bertanggung jawab atas lifecycle-specific settlement evidence.

Backup & Recovery bertanggung jawab atas recovery-specific settlement evidence.

Maintenance Guard menentukan protection-release eligibility berdasarkan applicable obligation settlement yang dapat diverifikasi.

Ketiadaan obligation record tidak dengan sendirinya membuktikan bahwa tidak terdapat kewajiban yang harus diselesaikan.

No-obligation disposition harus memiliki dasar yang sah dan tidak boleh direpresentasikan sebagai keberhasilan restore atau cleanup yang tidak pernah dilakukan.

## 13. Kompatibilitas dan evidence historis

Implementasi dan evidence historis dievaluasi berdasarkan fungsi, relevansi, integritas, kompatibilitas, serta batas penerimaan yang berlaku.

Penghapusan klasifikasi generasi tidak membatalkan evidence historis yang sah.

Historical execution exception tidak secara otomatis menjadi mekanisme eksekusi yang diperbolehkan secara permanen.

Promosi Contract ini tidak memberikan legitimasi retrospektif terhadap tindakan historis yang otorisasi atau kepatuhannya belum dapat dibuktikan.
```
<!-- G01-A1-END -->

<!-- G01-A2-BEGIN -->
```markdown
# Package Lifecycle Foundation Contract — Detailed Normative Provisions

**Status: PRE-CONTRACT — NON-NORMATIVE**

## A. Lifecycle classification

INSTALL, PATCH, UPDATE, UPGRADE, dan REPAIR merupakan klasifikasi operation dalam satu shared lifecycle pipeline.

PATCH merupakan klasifikasi atau tingkat kebijakan forward transition, bukan mekanisme eksekusi yang independen.

REPAIR merupakan rekonsiliasi terhadap target release yang sama atau kelanjutan forward operation yang memenuhi persyaratan retry.

REPAIR tidak memberikan kewenangan untuk melakukan reset, rollback, destructive cleanup, atau reverse migration.

Downgrade dan reverse migration tidak termasuk operation yang didukung oleh Contract ini.

## B. Package representation dan compatibility

Package representation harus memiliki format dan versi interpretasi yang dapat diidentifikasi secara deterministik.

Manifest reader harus menerapkan grammar, integrity verification, ownership validation, dan compatibility rules sesuai format yang secara eksplisit didukung.

Unsupported format, malformed declaration, duplicate declaration, ambiguous interpretation, dan integrity mismatch harus ditolak.

Package format version tidak digunakan sebagai dasar pemisahan Package Lifecycle Engine menjadi beberapa generasi.

Target requirements harus dibedakan dari hasil evaluasi aktual terhadap target installation. Mandatory requirements yang tidak terpenuhi harus menghalangi admission.

Ketentuan active package format dan historical compatibility mengikuti coordinated normative disposition yang berlaku.

## C. Archive intake dan isolated staging

ZIP merupakan archive format yang wajib didukung dalam ruang lingkup foundation.

Archive harus diperiksa melalui private isolated staging sebelum payload digunakan untuk perubahan terhadap live installation.

Archive intake harus menolak path traversal, absolute path, escaping path, device name, control character, duplicate entry, case collision, type conflict, symbolic link, special file, ownership violation, serta manifest dan payload mismatch.

Path normalization dan containment harus diverifikasi tanpa memberikan kewenangan kepemilikan berdasarkan keberadaan resource semata.

Batas keselamatan intake yang berlaku adalah:

- Archive bytes: maksimum 64 MiB.
- Archive entries: maksimum 5.000.
- Total extracted bytes: maksimum 256 MiB.
- Individual regular file: maksimum 64 MiB.
- Individual dan aggregate compression ratio: maksimum 100:1.
- Canonical relative path: maksimum 240 bytes.
- Path depth: maksimum 32 segments.

Pengujian dapat menggunakan batas yang lebih rendah untuk fixture deterministik.

Archive identity dan staged regular-file identity harus diverifikasi melalui byte counting dan SHA-256.

Staging harus memiliki identitas tersendiri, terisolasi dari live installation, dan dipertahankan selama masih diperlukan untuk execution, recovery, atau interruption reconciliation.

Cleanup tidak boleh menghapus staging maupun evidence yang masih memiliki unresolved obligation.

## D. Installed-state inspection dan transition planning

Package Lifecycle Engine harus membedakan kondisi fresh installation, existing installation tanpa committed authority yang memadai, committed installation, inconsistent installation, dan invalid installation.

Ketiadaan committed source authority tidak memberikan kewenangan untuk membentuk ownership melalui pemindaian filesystem semata.

Existing-runtime reconciliation harus mengikuti persyaratan admission, ownership, compatibility, dan evidence yang berlaku.

Transition planning harus membedakan installed release, target release, package evidence identity, source-tree provenance, schema state, migration state, serta capability state.

Source-tree provenance tidak dengan sendirinya merupakan installed-state compatibility key.

Committed installed state tidak boleh dimajukan hanya berdasarkan perubahan source version atau keberadaan payload target.

## E. Migration semantics

Core migration merupakan tanggung jawab Webcore.

Setiap migration harus memiliki identitas stabil, ordering, source applicability, target outcome, ownership, preconditions, postconditions, dan retry semantics yang dapat diverifikasi.

Migration harus bersifat forward-only dan memiliki durable applied-state evidence.

Fresh installation menggunakan canonical current schema dan tidak melakukan replay existing-install migration path.

Package Lifecycle Engine hanya mengoordinasikan migration apabila diperlukan oleh operation dan domain perubahan aktual.

Operation yang tidak membutuhkan migration tidak boleh memajukan migration ledger atau mengklaim migration success yang tidak terjadi.

Indeterminate migration outcome harus menghalangi successful finalization sampai kondisi aktual direkonsiliasi secara sah.

## F. Apply boundary

Sebelum live mutation, Package Lifecycle Engine harus memperoleh installation exclusion, memverifikasi execution eligibility, serta memenuhi applicable protection, recovery, dan operator authorization requirements.

Seluruh applicable staged payload harus melalui preflight sebelum perubahan pertama dilakukan.

Resource yang akan digunakan dalam perubahan harus diverifikasi ulang terhadap trusted size dan integrity identity pada execution boundary yang relevan.

Filesystem mutation harus memenuhi containment, ancestor validation, ownership, dan platform-specific safe activation requirements.

Atomic replacement pada satu resource tidak membuktikan atomicity seluruh operation.

Kegagalan setelah effective mutation boundary harus menghasilkan durable interruption atau recovery disposition yang sesuai.

Committed state tidak boleh dimajukan selama applicable verification atau settlement requirements belum terpenuhi.

## G. Pre-capture abandonment

Pre-capture abandonment hanya berlaku terhadap operation yang memenuhi persyaratan pre-capture eligibility.

Package Lifecycle Engine harus memverifikasi originating operation, attempt apabila tersedia, execution progress, committed state, protection state, dan kondisi aktual terkait.

Backup & Recovery harus menyediakan authoritative negative proof terhadap recovery obligation yang relevan.

Ketiadaan recovery reference pada lifecycle-operation record tidak dengan sendirinya membuktikan bahwa recovery artifact atau obligation tidak tersedia.

Evidence historis tanpa attempt identity harus dipertahankan dalam bentuk aslinya. Synthetic historical attempt identity tidak diperbolehkan.

Immutable abandonment evidence harus dipublikasikan secara durable dan diverifikasi sebelum terminal disposition dan active-operation clearance diselesaikan.

Interruption dalam terminalization harus dapat direkonsiliasi tanpa membentuk operation atau evidence pengganti yang tidak sah.

## H. First capture dan recovery continuation

First capture terhadap persisted operation harus menggunakan originating operation dan execution attempt yang sama.

Eligibility harus membuktikan bahwa recovery capture belum dilakukan dan tidak terdapat recovery evidence yang ambigu atau belum terselesaikan.

First capture tidak boleh digunakan sebagai mekanisme recapture.

Operation dengan recovery READY harus menggunakan recovery identity, manifest, dan applicable immutable evidence yang telah terbentuk.

Continuation harus memverifikasi kembali identity binding, execution eligibility, protection, consistency, dan kondisi aktual sebelum perubahan dilanjutkan.

Recovery evidence yang tidak sesuai, parsial, atau ambigu harus direkonsiliasi melalui recovery authority yang berlaku.

## I. Captured pre-mutation settlement

Operation yang telah memiliki recovery capture tetapi belum melaksanakan effective mutation harus memiliki mekanisme settlement yang membedakan kondisi tersebut dari post-mutation recovery.

Settlement harus membuktikan originating operation, attempt, recovery identity, applicable mutation boundary, serta kondisi aktual resource dan committed state.

Tidak adanya effective mutation tidak boleh disimpulkan hanya dari cursor, phase, atau deklarasi operation.

Historical authorization uncertainty harus dipertahankan sebagai bagian provenance dan tidak boleh dihilangkan melalui settlement.

Settlement tidak boleh mengklaim physical restoration yang tidak terjadi atau successful package completion yang tidak terbukti.

Ketentuan ini tidak menggantikan Net-Zero Retirement.

## J. Restored-operation terminalization

RESTORED_NOT_COMMITTED tetap merupakan terminal non-success disposition untuk operation yang telah mengalami effective mutation dan kemudian menjalani verified canonical restoration tanpa berhasil melakukan committed target advancement.

Eligibility harus didasarkan pada exact originating operation dan attempt, immutable recovery-set identity, verified restoration terhadap seluruh applicable recovery domains, serta tidak adanya unresolved recovery atau installed-state inconsistency.

Terminal evidence harus mempertahankan originating package, execution plan, recovery identity, verified recovery result, relevant pre-operation state, mutation progress, disposition reason, dan disposition timestamp.

Terminal evidence harus immutable, durable, dan dapat diverifikasi melalui read-back sebelum active-operation clearance.

Retry terminalization harus menggunakan kembali matching durable evidence dan tidak mengulang physical restoration yang telah berhasil diverifikasi.

Maintenance Guard release tetap mengikuti applicable obligation settlement dan independent protection-release eligibility.

## K. Operator invocation

Operator surface tidak memiliki lifecycle semantics yang independen.

CLI, System Manager, dan operator surface lain yang didukung harus menggunakan application service dan authorization boundary yang berlaku.

Destructive operation harus menggunakan shared confirmation mechanism yang mengikat originating operation, immutable plan, removal-set identity, dan actor authorization evidence.

Perubahan terhadap kondisi yang menjadi dasar confirmation membatalkan confirmation tersebut.

Normal restore harus diakses melalui supported explicit invocation yang mengikat originating lifecycle operation dengan recovery evidence yang sesuai.

Physical restoration didelegasikan kepada Backup & Recovery. Lifecycle terminalization tetap menjadi tanggung jawab Package Lifecycle Engine.

Contract ini tidak memberikan kewenangan untuk melakukan generic destructive rollback, arbitrary offline source advancement, atau automatic recovery terhadap kondisi yang tidak dapat diverifikasi.
```
<!-- G01-A2-END -->

### 8.13 G10 — P5.4-D bounded physical assembly (Deployment & Portability)

Status: ASSEMBLED / NON-NORMATIVE / FINAL CROSS-CONTRACT AND EXACT ORIGINAL DRAFT COMPARISON PENDING.

Baseline and CR-1 source retrieved again: respective blobs 1ab8bfc62237424c60bb817df7d7596377de1ad8 and bbdcf3367880d9e044574c00e3137ac70fc6410a. Working amendment retains candidate clauses with bounded changes for generation-neutral package inventory, operation applicability, separate DB consistency and accepted P3/P4 normative-first sequencing. Baseline retained; historical candidate §10 implementation-first prerequisite superseded only in proposed normative text. No historical deviation closure or amendment to docs/32 itself. G05/G10 remain PARTIAL.

<!-- G10-D-ASSEMBLY-BEGIN -->
```markdown
# Webcore Deployment & Portability Foundation Contract — Coordinated Working Amendment

Status: PRE-CONTRACT — NON-NORMATIVE / BOUNDED WORKING ASSEMBLY

Target: docs/32_webcore_deployment_portability_foundation_contract.md.
Baseline blob: 1ab8bfc62237424c60bb817df7d7596377de1ad8.
Historical candidate: f8019b6e1c70846289e420b057e406026eb06f4a / bbdcf3367880d9e044574c00e3137ac70fc6410a.

Ketentuan berikut merupakan targeted coordinated amendment. Seluruh bagian baseline yang tidak secara eksplisit terdampak tetap berlaku; historical WU1–WU6 acceptance, M2.4, Module WU7, Multi-Installation ownership, supported hosting classes, canonical deployment resolution, generic XAMPP acceptance, deferred scope dan exclusions dipertahankan tanpa perubahan historical evidence. Klausul lama yang menyangkut protected resource, mutation admission, applicability quiescence, dan promotion prerequisite diselaraskan hanya pada batas amendment ini; authority existing belum berubah.

## 1. Deployment ownership and absolute immutability

Webcore owns the declaration and verification of application routing requirements. The deployment environment exclusively owns physical provisioning and correction of deployment-owned resources, including exact physical `PUBLIC_ROOT/.htaccess`.

COPOT may read, inspect, fingerprint, verify and report that resource, but must never generate, create, edit, replace, rename, remove, restore, rollback, or cleanup-mutate it, including through package building, installation, lifecycle, recovery, cleanup or finalization. Missing, unreadable, incompatible or changed deployment resources are readiness/blocker evidence, never authorization for COPOT autocorrection. The protected file is neither runtime-generated nor package-owned, nor part of package-owned inventory or target fingerprint for new packages. Historical inventory and fingerprint identities retain their original interpretation and must not be rewritten; a deployment-specific read-only fingerprint may independently include the protected resource.

## 2. Canonical deployment scope

Routing evidence binds independently verifiable applicable deployment scope: verified installation identity for an existing runtime, or **verified target-installation binding based on installation intent** for fresh installation; canonical `APP_ROOT`, `PUBLIC_ROOT`, public bootstrap entrypoint, `BASE_PATH`, applicable operation/attempt where relevant, and observed provider/server routing context.

Fresh installation does not require a committed installation identity before installation. At commitment, final installation identity must be consistent with the previously verified target-installation binding. Opaque scope hashes cannot replace independently reconstructable verification.

`APP_ROOT` retains private application/configuration/storage/database/recovery/lifecycle boundaries; `PUBLIC_ROOT` is the directly served boundary. Same-root and split-root configurations preserve canonical, verified absolute roots and private-root non-exposure. `BASE_PATH` consistently governs applicable routes, redirects, generated URLs, installer/Admin paths, forms/CSRF targets, and assets.

## 3. Provider-neutral, read-only routing compatibility evidence

Before applicable mutation-bearing fresh-install or Package Lifecycle admission, authoritative scoped evidence must establish actual deployed-provider behavior, not just existence of a routing file or successful in-process route dispatch. Applicable checks cover public bootstrap reachability, application route resolution at configured base path, required redirect destinations and status behavior, Admin/login routing, required public static assets, private `APP_ROOT` non-exposure, and identity of the responding route/deployment scope.

Verification must be **read-only and non-mutating**: no form submission, mutation endpoint execution, installation write, or other application-state modification. HTTP 200 alone is not proof of correct routing. Correct expected redirects, including an Admin endpoint redirecting to its proper login path, may be accepted as route evidence without authenticating or mutating Admin state.

A provider-specific read-only probe, deployment-supplied proof, or equivalent verified mechanism may supply evidence. No particular server directive, file format, class, storage layout or universal configuration language is mandated. Apache `.htaccess` is provider-specific and cannot define routing identity universally.

Evidence must provide verifiable scope/provenance, observed behavior, validity/freshness basis, and relevant deployment-configuration identity. A timestamp alone is insufficient. Admission must reject or reverify when relevant deployment configuration changes between verification and the mutation boundary, preventing stale evidence or time-of-check/time-of-use acceptance. This does not mandate a watcher, monitoring service or specific implementation technique. Missing, stale, contradictory, foreign-scope or ambiguous routing evidence fails closed.

## 4. Fresh-install admission

Before filesystem or database mutation, fresh-install admission independently verifies target-installation intent/binding, deployment roots and public/private containment, applicable read-only routing compatibility evidence, base path, required public/Admin routes, assets and relevant provider behavior.

Fresh-install readiness is distinct from database namespace intent, package integrity, manifest correctness, recovery readiness and eventual committed installation identity. A failed routing proof blocks deployment readiness; it does not declare package/database corruption or permit COPOT to repair deployment-owned resources.

## 5. Existing-runtime package-update admission

Before mutation, an applicable existing-runtime Package Lifecycle operation must independently verify current installation/deployment scope and routing evidence. This admission remains separate from package archive/manifest validation, package-owned inventory/fingerprint, Package Lifecycle operation admission, Maintenance Guard protection and Backup & Recovery readiness.

Missing, stale, changed, incompatible or cross-installation routing proof blocks update before mutation or requires safe re-verification. Lifecycle cannot infer deployed-server compatibility from root resolution or logical route dispatch alone. Routing failure cannot silently change package selection or integrity classification, mutate `.htaccess`, or be misreported as completed recovery.

## 6. Historical deployment compatibility

Previously accepted WU1–WU6 layout and portability outcomes are preserved. An older installation is not automatically invalid solely for lacking the newest routing-evidence representation. Historic proof remains meaningful for its original scope and behavior, not a different installation, provider, base path or current operation.

Current mutation admission still requires fresh compatible evidence or an explicitly verified bounded-equivalent proof. Without it, the deployment may remain readable or diagnosable while mutation-bearing admission fails closed. Historical evidence is not silently normalized or rewritten.

## 7. Recovery and protected-resource coordination

Package Lifecycle (docs/28) owns package inventory, operation admission and mutation disposition; exact protected physical `.htaccess` is excluded from package-owned mutation and fingerprints. Backup & Recovery (docs/31) retains recovery evidence, protected-resource mutation blockers and recovery-specific settlement. Maintenance Guard, InstallationMutex and independent database consistency remain separate from deployment routing authority. Global database quiescence is not a fallback for Package Lifecycle. This applicability restriction does not remove separately authorized independent Backup & Recovery consistency profiles.

A routing incompatibility discovered **before mutation** is a deployment-readiness failure, not automatically a recovery failure. During recovery or cleanup, only a routing blocker relevant to that operation's applicable recovery/settlement obligation may prevent its owning lifecycle from reporting terminal success. Unrelated routing failures do not automatically prohibit recovery `CLEANED`. Unresolved prohibited mutation of protected `.htaccess` is never silently skipped or presented as successful completion.

## 8. Acceptance and validation boundaries

Normative requirements before promotion: physical deployment ownership and absolute protected-resource immutability; canonical existing/target-installation scope; provider-neutral non-mutating behavioral proof; freshness and configuration binding including TOCTOU rejection/reverification; fail-closed pre-mutation install/update admission; distinct deployment, package and recovery classifications; historical compatibility; no automatic server correction.

Implementation validation remains outstanding for provider-specific verifier/probe, installer/update admission wiring, actual redirects and Admin login routing, static assets and private-root non-exposure, Apache/subdirectory and split-root cases plus applicable other providers, negative stale/foreign/ambiguous evidence, historical fixtures, and exact `.htaccess` preservation across failed lifecycle and recovery paths. No runtime test result is implied by this candidate.

## 9. Explicit exclusions

No universal web-server configuration engine, automatic `.htaccess` generation/repair, COPOT-owned server configuration, new migration/portability framework, parallel recovery or lifecycle authority, Server-Empty Bootstrap, hosting-panel automation, or byte-identical provider directives. Contract promotion and implementation/deployment remain separate approval gates.

## 10. Coordinated normative adoption dan historical deviation

CD-V3-HTACCESS-20261026-01 tetap OPEN. Accepted P3/P4 normative-first sequencing menggantikan implementation-first promotion prerequisite pada historical CR-1 §10: rekonsiliasi normatif, review dan coordinated promotion, explicit development reopening, remaining implementation dan operational validation, kemudian applicable individual historical deviation closure.

Seluruh safety, implementation qualification, SDR validation dan acceptance requirements tetap berlaku. Promotion tidak membuktikan operational readiness, tidak memberikan historical authorization retrospektif, dan tidak menutup deviation. Kelengkapan exact historical revisions, authorization/execution evidence dan register tetap ditangani secara terpisah sesuai accepted disposition.

## 11. Baseline preservation dan applicability

Canonical deployment resolution digunakan tanpa competing resolver. Existing same-root/split-root, supported Class A/B dan fail-closed Class C, root containment, provider neutrality, base-path semantics dan independent capability ownership tetap dipertahankan. Baseline docs/32 §6 tentang quiescence tidak memberi Package Lifecycle global quiescence fallback; independent database consistency dan applicable authorized independent BnR profiles tetap diwajibkan sesuai coordinated Contracts.

Historical WU4/WU5 statements regarding public-root layout and logical route probes retain historical meaning, not authority for protected-resource mutation or proof of current provider routing readiness. Acceptance of WU1–WU6 does not qualify the new admission verifier. Final validation includes applicable same-root/split-root/subdirectory/hosting-class behavior, interruption, cleanup, stale/foreign evidence and byte-preserving protection of PUBLIC_ROOT/.htaccess. No promotion or development authorization is conferred by this working text.

End of bounded working amendment.
```
<!-- G10-D-ASSEMBLY-END -->


### 8.14 G10 — P5.4-E bounded physical assembly (Companion Contracts)

Status: ASSEMBLED / NON-NORMATIVE / FINAL CLAUSE PRESERVATION AND CROSS-CONTRACT VERIFICATION PENDING.

Source: enam baseline exact pada §8.5 dan source recovery P5.2, working draft §6, accepted package-format disposition serta P3/P4. Assembly ini adalah rekonsiliasi baru berdasarkan sumber tersebut, bukan pengakuan bahwa original writing blocks telah diperoleh verbatim. Setiap amendment di bawah bersifat delta terhadap baseline pada blob yang disebut; seluruh klausul yang tidak secara eksplisit diubah tetap dipertahankan, termasuk historical acceptance, evidence, restrictions, deferred scope dan separate approval gates. Existing Contracts tetap authoritative sampai coordinated promotion. Tidak ada perubahan pada docs/ maupun implementasi.

<!-- G10-E-ASSEMBLY-BEGIN -->
# Package Lifecycle Refinement — Companion Contract Coordinated Working Amendments

Status: PRE-CONTRACT — NON-NORMATIVE / BOUNDED WORKING ASSEMBLY

## E.1 Module Package Lifecycle

Target: docs/29_module_package_lifecycle_contract.md; blob a14e394fa328ca5927248b63da24d95319c8cf09.

1. Module Package Lifecycle tetap merupakan lifecycle target dengan satu package untuk satu technical Module. Module Handler menyediakan contract interpretation, target identity, ownership, dependency/conflict evaluation, compatibility, target-specific planning requirements, migration/provisioning/permission requirements dan target verification sesuai kewenangan existing. Shared Package Lifecycle Engine mengoordinasikan execution eligibility, immutable plan, applicable protection dan recovery, mutation, verification, terminalization serta committed-state finalization. Handler tidak mempunyai competing execution engine; Module Manager tetap operator consumer.
2. Shared lifecycle reuse table dan forward pipeline dibaca secara prospektif dengan batas Engine/Handler tersebut. Shared admission, installation exclusion, Maintenance Guard, independent database consistency, Backup & Recovery dan deployment readiness berlaku sesuai domain aktual dan coordinated Contracts. Tidak ada global database quiescence fallback untuk Package Lifecycle. Module-specific runtime suspension tidak menggantikan protection dan tidak mengubah persistent enabled/disabled state. Fresh INSTALL tetap disabled; forward operation mempertahankan state sebelumnya dan indeterminate operation tidak otomatis melanjutkan runtime execution.
3. Package dan technical Module identities tetap berbeda; committed Webcore compatibility, one-root ownership, deterministic dependency/conflict outcomes, separate per-Module state, immutable ordered migrations, fresh baseline, permission metadata tanpa silent role grant/revoke dan seluruh pre-commit gates tetap berlaku. Add Module registration tetap terpisah dari runtime execution. Tidak ada implicit stale deletion, cross-Module mutation, silent ownership inference, legacy Module adoption maupun extension dari Webcore removal authority. Explicit REMOVE/RENAME untuk Module tetap tidak tersedia sampai ownership, plan, consent, recovery dan target-specific acceptance ditetapkan secara sah.
4. WU1–WU7 tetap accepted historical delivery. Existing coordinator dipertahankan sampai replacement/integration secara eksplisit qualified; amendment bukan wholesale replacement authorization atau WU8. Applicable new admission, interruption, same-target retry, cleanup tanpa reapply, enabled-state dan no-cross-Module mutation memerlukan targeted implementation qualification; historical acceptance bukan bukti qualification refinement.

## E.2 Existing-Runtime Webcore Lifecycle Adoption

Target: docs/30_existing_runtime_webcore_lifecycle_adoption_contract.md; blob 3f67f929df8ae8ca2797d8628f3faee098772f21.

1. Pertahankan Adopt Existing Installation (exact-match, tanpa package/database convergence mutation, dengan authorized durable committed-state establishment) dan Reconcile Legacy Installation sebagai explicit operator actions yang berbeda. Target-relative generalized database Adoption tetap mengikuti docs/37; compatible extra database state tidak otomatis memerlukan Legacy Reconciliation. Runtime Handoff tetap capability terpisah; tidak ada perluasan scope kepada deferred Package Lifecycle Continuity Handoff.
2. Mutation-bearing reconciliation menggunakan shared Engine dengan explicit admission, trusted target, deterministic source/schema/migration classification, scoped immutable plan dan approved resource ownership. Unknown/unprovable state fail closed; filesystem inspection tidak membentuk committed ownership. Existing bounded CREATE/REPLACE/UNCHANGED policy tetap berlaku; tidak ada implicit deletion atau perluasan destructive authority.
3. Pada bagian Recovery, confirmation, and quiescence, kewajiban mekanisme DatabaseQuiescenceCapability sebagai prerequisite universal digantikan secara prospektif untuk jalur Package Lifecycle oleh installation exclusion, installation-scoped Maintenance Guard untuk conflicting COPOT-controlled writes, serta independent database identity/namespace/owned physical tableset dan consistency verification. Missing/ambiguous protection atau consistency menghalangi mutation; global DB quiescence bukan fallback PL. Separate authorized independent BnR profile tidak dihapus. Recovery scope mencakup seluruh perubahan aktual dan mempertahankan perlindungan empat domain existing: database termasuk migration history, affected owned filesystem, committed state dan installed.lock. BnR READY tidak memberi mutation permission; operation, attempt, package, plan, recovery linkage dan applicable consent diverifikasi sebelum mutasi. Material change membatalkan consent; historical attempt tidak disintesis.
4. Pertahankan canonical baseline/known prefix classifier, fail-closed unknown state, forward migration tanpa fabricated ledger, health/integrity, installed.lock dan committed-state-last, same immutable recovery set, retry tanpa recapture uncertain state, dan no bypass unresolved recovery. IU1/IU2 historical acceptance dan production reconciliation gate tidak berubah; exact-match adoption tidak mengklaim historical provenance.

## E.3 Canonical Target Inventory & Fingerprint

Target: docs/canonical_target_inventory_fingerprint_contract.md; blob c0c271fa7a9e700dce8429e1cb7e2bde61ae24cc.

1. §§1–5: satu shared Engine; technical package format, manifest grammar, evidence identity scheme dan inventory serialization version bukan generasi Engine. Official production menggunakan generation-neutral successor format/identity yang ditetapkan lewat technical design dan normative review. Historical manifest-v1/v2/v3 grammar, raw manifest bytes, digests dan original interpretation termasuk v3-sha256: dan COPOT-V3-PACKAGE tetap immutable. Reader/verifier historical hanya untuk explicitly supported formats dan tidak memberi execution authority tanpa current admission. Tidak ada silent rehash/rekey. SHA-256 tetap consistency evidence, bukan publisher authenticity.
2. Delivered payload berbeda dari resulting target inventory. Full coverage menyediakan seluruh resulting owned bytes; partial memerlukan complete verified committed source inventory, allowlisted fingerprint, source compatibility, proven retained ownership dan actual retained-file rehash. Unknown files tidak menjadi owned resource melalui scan. Untuk package baru exact physical PUBLIC_ROOT/.htaccess dikecualikan dari delivered dan resulting package-owned inventory/fingerprint melalui canonical physical path mapping, termasuk same-root aliases; read-only deployment evidence terpisah. Historical fingerprints tidak ditulis ulang.
3. §§4, 6, 7: pertahankan target-inventory serialization v1 dan removal-set serialization v1 beserta exact fixture dan rejection rules; format baru hanya lewat separate approved technical design. Immutable SourceInventoryArtifactStore dan durable CommittedLifecycleStateStore reference harus dipublikasikan dan diverifikasi dengan atomicity/durability yang berlaku; orphan tidak authoritative, RecoveryArtifactStore bukan source authority. Finalization memerlukan target fingerprint, health, migration dan applicable recovery identity bridge F-05; tidak ada circular identity derivation.
4. §§8–9: explicit REMOVE/RENAME membutuhkan committed source ownership, verified actual source identity, immutable plan, removal-set digest, typed actor consent dan positively verified original-byte recovery sebelum deletion. Rename tetap verified target addition diikuti verified source removal; tidak ada penghapusan implisit dari absennya target entry. Preserve evidence sampai lifecycle finalization dan recovery closure, cleanup hanya melalui accepted policy. Post-mutation proof failure tetap indeterminate/recovery-required; RESTORED hanya actual verified restore. Tidak ada status baru atau public reason field baru. Exact successor grammar, prefix, digest domain dan compatibility implementation tetap G08; tidak ditetapkan melalui amendment ini.

## E.4 Existing-installation source-authority establishment — proposed supersession

Target: docs/legacy_to_v3_architecture_injection_contract.md; blob de168173ef8ccc7087f7b0f9ef0673c98c0c1382. Heading di atas deskriptif, bukan locked title atau persisted enum baru.

1. Existing installation tanpa committed source authority hanya dapat memasuki explicit, durably inspectable reconciliation yang distinct dari ordinary UPDATE. Operation type, installation, attempt, trusted target package, schema/migration baseline, installed marker dan pre-state dibuktikan sebelum mutation. Historical LEGACY_TO_V3_BOOTSTRAP identity dan original evidence tetap immutable; exact replacement naming menunggu technical design. Tidak ada generational execution engine atau retrospective authorization.
2. Pertahankan complete pre-mutation live-tree inventory sebagai immutable operation-bound provisional artifact, dengan provenance dan linkage ke operation/attempt, installation, plan, target dan applicable recovery; scan/legacy metadata tidak membuktikan ownership atau Git provenance. Full target coverage wajib untuk pembentukan initial source authority; partial, retained ownership berbasis source dan explicit removal membutuhkan committed source proof. Collision classifications ADD/PRESERVE/REPLACE/BLOCK/UNVERIFIED tetap berlaku. Unknown atau ambiguous collision memblokir mutation dan unrelated files tetap untouched; replacement hanya terhadap proven ownership dengan original-byte capture.
3. Canonical operation-specific BnR capture, immutable recovery manifest, original bytes dan applicable action journal binding wajib sebelum mutation sesuai coordinated recovery contract. Historical snapshot bukan canonical RecoveryManifest; tidak boleh rebrand, synthetic completion atau competing restore path. Historical manual fallback, 592/592 APP_ROOT, 127/128 PUBLIC_ROOT, absent Apache smoke serta bounded users.last_login_at drift acceptance tetap historical evidence dari original testbed, bukan general authority. Historical routing adjustment tidak mengotorisasi COPOT memodifikasi exact physical PUBLIC_ROOT/.htaccess; provisioning/correction milik deployment environment. Direct physical MariaDB data-directory copy tetap tidak diotorisasi.
4. InstallationMutex, Maintenance Guard dengan verified writer admission/drain, independent namespace-scoped DB consistency (identity, tableset, schema, data, ledger, external-writer boundary), applicable routing readiness, operator confirmation dan recovery prerequisites harus dipenuhi. PL tidak menggunakan global/server-wide quiescence sebagai fallback. Guard tidak mengendalikan external writers; known limitation bukan waiver consistency dan tidak mengubah separately authorized independent BnR profiles. Missing scope/protection/consistency blocks mutation.
5. Interruption harus merekonsiliasi immutable pre-state, live bytes, recovery, operation/attempt/plan dan action journal; tidak ada retrospective recapture, blind replay removal atau fabricated restore. Historical status semantics BLOCKED, INDETERMINATE, recovery-required dan AWAITING_WU6 tetap dipertahankan dalam original context. Applicable target inventory, runtime, filesystem, DB/migrations, module/theme/public/Admin health, integrity serta recovery linkage diverifikasi sebelum immutable source artifact dan committed SourceInventoryReference dipublikasikan. Published orphan tidak authoritative; independent protection release mengikuti settlement.
6. Pisahkan contract acceptance, pre-mutation readiness dan operational acceptance. Original §§1–9, testbed, scoped exclusions, historical promotion dan rehearsal provenance dipertahankan sebagai historical source; proposed supersession hanya efektif setelah coordinated promotion dan verified semantic preservation. Tidak ada operational readiness atau historical deviation closure yang diinferensikan dari supersession.

## E.5 Shared Destructive Plan Confirmation

Target: docs/shared_destructive_plan_confirmation_operator_input_contract.md; blob d139b0167c54947ac39034515977dec4b11d9a81.

1. Shared application service tetap satu-satunya lifecycle destructive-consent validator. DestructivePlanConfirmation v1 tetap mengikat kelima typed fields yang sudah ditetapkan: operation_identity, plan_identity, removal_set_digest, actor_authorization_evidence, confirmation_version. CLI/System Manager harus mengirim seluruh proof sesuai contract; boolean-only confirmation tidak sah untuk REMOVE/RENAME. Historical input semantics dan public statuses tetap berlaku.
2. Existing reject rules untuk missing, unknown, duplicate, malformed, stale, mismatched, replayed atau wrongly typed proof tetap berlaku. Execution attempt wajib terikat dan independently verifiable melalui immutable plan atau verified immutable cross-reference sebelum acceptance dan segera sebelum deletion; tidak ada cross-attempt reuse bila identity, plan, source, removal set, actor authority atau execution eligibility tidak sesuai. Upaya replay yang tidak sah ditolak. Perubahan material membatalkan consent. Durable consent evidence tidak merekam credential. Attempt binding tidak otomatis memerlukan field keenam; format amendment eksplisit diperlukan jika existing representation tidak dapat memberikan proof. Exact replay/transport implementation tetap technical review obligation. BnR memiliki physical restore authority; no new result vocabulary atau disclosure internal reason.

## E.6 Seven-Tab Site Settings

Target: docs/58_seven_tab_site_settings_completion_hardening_contract.md; blob 5bc4fa8441ffbbbb6aa6a20f36b7aed1da66ba71.

1. Rekonsiliasi Current implementation state, §1 dan §22 terhadap verified Workplan evidence yang tercatat pada §8.5: WU5 accepted bounded closure; WU6 Cross-Capability Acceptance & Closure belum closed, memiliki HARD dependency terhadap closure PLR selain WU1–WU5. Contract promotion, partial implementation PLR atau historical bounded acceptance tidak menggantikan hard dependency ini.
2. §§2–21, product/security/email/permissions/redirects behavior, lifecycle and compatibility acceptance, target-relative adoption, canonical schema/migration/ownership/namespace/installer/health/ledger authorities dan explicit exclusions tetap berlaku tanpa perubahan product scope, ownership, requirements atau acceptance evidence. Tidak ada reopen WU1–WU5 tanpa material reason. Tidak ada parallel migration authority atau tab kedelapan. WU6 tidak diotorisasi oleh working text ini.

## Coordinated preservation / pending decisions

Rujuk §8.5 untuk source map per companion. Perubahan prospektif tidak menghapus existing historical acceptance, evidence atau restrictions. Preserve RENAME add-then-remove pending reconciliation CR-1; tidak memilih successor format identifiers, replacement enum atau confirmation field baru. Exact original drafting comparison G06.1–G06.6 masih PARTIAL, G08 deferred technical design, G10 final consolidated clause comparison masih pending. P5.5 cross-contract consistency assessment dan P5.6 proposal belum dimulai. Development ON HOLD; promotion NOT AUTHORIZED.

<!-- G10-E-ASSEMBLY-END -->


### 8.15 G10 — P5.4-A bounded successor working assembly

Status: ASSEMBLED / NON-NORMATIVE / FINAL CLAUSE COMPARISON PENDING.

Bentuk assembly: ketentuan pengganti A.1, ketentuan terperinci A.2, integrasi A.3, serta ketentuan baseline yang dipertahankan melalui referensi immutable. Bentuk ini merupakan working assembly berlapis, bukan naskah successor mandiri siap promosi. Sumber docs/28: commit 2200b0e594ddf92d82bbe1574553d852c734e761, blob 482470371f28f64164c4cc3cf44fdd7eff06f689. Payload A.1/A.2 berasal dari user; A.3 berasal dari checkpoint transcript-derived.

#### Disposisi ketentuan baseline

- Preparation status, WU1/WU2 historical boundaries, Work Unit decomposition WU1–WU7 dan Deferred Item: dipertahankan sebagai evidence historis, bukan scope atau status WU aktif.
- Foundation scope, adopted lifecycle decisions, shared lifecycle boundaries: diperbarui oleh A.1 §§1–5 dan A.2 A/D; dukungan partial package tidak mengotorisasi remote distribution, downgrade, atau server-empty bootstrap.
- Release and installed-state identity, minimum package contract: pertahankan pemisahan identitas, SemVer, strict manifest interpretation, target requirements dan metadata exclusion. Deskripsi writer v2 merupakan baseline historis; writer aktif menggunakan satu format successor netral generasi setelah technical design dan promotion. Historical v1/v2/v3 evidence tidak diubah. Grammar dan hash domain successor belum ditetapkan.
- Core migration contract: A.2 E melengkapi, tidak menghapus immutable migration ID, permanent monotonic ordering, explicit registry, checksum, durable ledger, exact prefix, TRANSACTIONAL/NON_TRANSACTIONAL, virtual state dan retry safeguards pada WU4.
- ZIP intake: A.2 C mempertahankan seluruh hard limits. Ketentuan baseline mengenai portable paths, non-ASCII pada profil historis, external attributes, contradictory directory metadata, exclusive writes, quota dan bounded stale-staging reconciliation tetap dipertahankan sesuai format yang berlaku; cleanup tidak boleh menghapus unresolved evidence.
- Apply, maintenance and commit: A.1 §§5–12, A.2 F–J dan A.3 memperbarui applicability protection/recovery. Pertahankan safe activation fail-closed, runtime/operator ownership exclusions (.env, storage/, logs, caches, uploads, media, backups), durable progress, commit last, exact two-field storage/installed.lock dan rich-state agreement. Tidak ada implicit stale deletion. Cleanup retry menggunakan matching committed/package/operation/plan/ledger evidence tanpa mengulang apply atau migration.
- Net-zero retirement: subsection baseline dipertahankan verbatim di bawah; tidak ada perubahan eligibility, status atau placement pada successor.
- Restored-operation terminal disposition: baseline dipertahankan dengan refinement A.2 J dan A.3 terhadap applicable recovery domains, originating attempt, dan independent Guard release. Seluruh safeguards immutable terminal evidence, fail-closed persistence/clearance, idempotent retry, no repeated verified restore, new operation identity dan fresh applicable recovery untuk subsequent mutation tetap berlaku. Tidak ada automatic compatibility.
- Operator invocation: A.2 K melengkapi baseline; restore dan terminalization tidak boleh bergantung pada reload mutable application source yang menginvalidasi recovery berjalan. CLI/service semantics, human/JSON dan deterministic exit-code boundary historis dipertahankan.
- Backup & Recovery dependency: independent capability, bukan WU Package Lifecycle; applicable domain capture dan recovery authority mengikuti coordinated amendment C.
- Explicit exclusions: historical scope exclusions tidak dianggap larangan terhadap accepted PLR scope; remote distribution, signing/trust, automatic update, downgrade/reverse migration, Self-Update dan Continuity Handoff tetap di luar scope ini. Tidak ada implementation authorization dari assembly.
- Prospective manifest-v3 removal authority: historical applicability v3 tetap immutable; successor hanya mengizinkan explicit REMOVE/RENAME dengan committed ownership, verified roots/size/hash, immutable plan/removal-set digest, typed confirmation, durable original-byte recovery sebelum deletion, verified target addition sebelum source removal, matching action ordinal/recovery journal, INDETERMINATE pada post-mutation inconsistency, complete target fingerprint dan applicable migration/health sebelum commit. Tidak ada perluasan otomatis terhadap historical formats.
- Accepted Legacy-to-V3 Bootstrap Amendment: proposed supersession mengikuti E.4, dengan semantic preservation; existing normative authority tetap berlaku sampai coordinated promotion.

#### Working successor payload — A.1

# Package Lifecycle Foundation Contract

**Status: PRE-CONTRACT — NON-NORMATIVE**

## 1. Tujuan dan ruang lingkup

Package Lifecycle menyediakan mekanisme bersama untuk instalasi, perbaikan, pembaruan, dan peningkatan versi package pada instalasi COPOT.

Package Lifecycle Engine merupakan satu kapabilitas yang berkembang secara berkelanjutan. Arsitektur, pemilihan jalur eksekusi, dan pengoperasiannya tidak dibedakan berdasarkan generasi implementasi.

Ruang lingkup mencakup Webcore, Component, Module, serta jenis package lain yang secara eksplisit didukung melalui mekanisme admission yang berlaku.

Dukungan terhadap jenis package baru tidak secara otomatis memberikan otorisasi untuk mengimplementasikan jenis package tersebut.

## 2. Pembagian tanggung jawab

Package Lifecycle Engine bertanggung jawab atas perencanaan, evaluasi kelayakan, koordinasi eksekusi, verifikasi hasil, dan penyelesaian lifecycle operation.

Package Handler bertanggung jawab atas admission sesuai jenis package, identitas target, batas kepemilikan, dependensi, kompatibilitas, dan persyaratan khusus yang berlaku.

Deklarasi package maupun hasil admission Package Handler tidak menggantikan evaluasi kelayakan aktual oleh Package Lifecycle Engine.

Maintenance Guard, Backup & Recovery, serta Deployment & Portability mempertahankan tanggung jawab dan kewenangan masing-masing berdasarkan Contract yang berlaku.

Package Lifecycle Engine tidak mengambil alih kewenangan kapabilitas tersebut.

## 3. Identitas dan integritas package

Package harus memiliki identitas, deklarasi kompatibilitas, payload, persyaratan eksekusi, dan representasi target yang dapat diverifikasi.

Package identity, release identity, target installation identity, dan committed installed-state identity merupakan identitas dengan fungsi yang berbeda.

Integritas package tidak dengan sendirinya membuktikan autentisitas penerbit maupun otorisasi eksekusi.

Representasi package historis hanya dapat digunakan melalui mekanisme kompatibilitas yang eksplisit dan dapat diverifikasi.

Perbedaan versi format, skema, atau serialisasi tidak membentuk generasi Package Lifecycle Engine yang terpisah.

## 4. Admission dan perencanaan

Setiap lifecycle operation harus memiliki target installation yang teridentifikasi secara tepat.

Perencanaan harus mempertimbangkan kondisi aktual instalasi, committed source authority, deklarasi package, kepemilikan resource, kompatibilitas, dependensi, serta persyaratan perlindungan dan pemulihan.

Full package dan partial package merupakan klasifikasi cakupan package, bukan klasifikasi generasi engine.

Partial package yang mempertahankan resource dari instalasi sebelumnya harus memiliki committed source authority yang dapat diverifikasi sesuai Contract terkait.

Execution plan harus mengidentifikasi perubahan yang diperlukan, resource yang dipertahankan, persyaratan eksekusi, serta kondisi hasil yang harus dipenuhi.

Perubahan material terhadap package, target, source authority, atau execution plan membatalkan kelayakan eksekusi yang bergantung pada kondisi sebelumnya.

## 5. Eksekusi berbasis kapabilitas

Persyaratan eksekusi ditentukan berdasarkan domain perubahan aktual dan kondisi yang diperlukan untuk menghasilkan state akhir yang sah.

Lifecycle operation dapat melibatkan filesystem, component, database, atau kombinasi domain tersebut.

Operation yang tidak memerlukan perubahan database tidak secara otomatis diwajibkan menjalankan migration, database capture, maupun perubahan migration ledger.

Pemeriksaan kompatibilitas database yang relevan tetap dapat diwajibkan tanpa memberikan otorisasi perubahan database.

Setiap domain perubahan harus memenuhi persyaratan keselamatan, integritas, konsistensi, pemulihan, dan verifikasi yang berlaku.

Keberhasilan pada satu domain tidak membuktikan keberhasilan domain lainnya.

## 6. Kepemilikan dan perubahan resource

Perubahan resource hanya dapat dilakukan terhadap resource yang berada dalam batas kepemilikan dan kewenangan operation.

ADD, REPLACE, REMOVE, dan RENAME harus direpresentasikan secara eksplisit sesuai kebutuhan execution plan.

Perbedaan inventory tidak dengan sendirinya memberikan otorisasi penghapusan atau pemindahan resource.

Perubahan destruktif harus memenuhi persyaratan source authority, konfirmasi operator, preservation, dan recovery yang berlaku.

Physical PUBLIC_ROOT/.htaccess merupakan deployment-owned resource dengan ketentuan absolute immutability terhadap Package Lifecycle.

Resource tersebut tidak boleh dibuat, diganti, dihapus, dipindahkan, dipulihkan, atau diubah melalui Package Lifecycle operation maupun recovery yang terkait dengannya.

Pemeriksaan dan verifikasi deployment compatibility secara read-only tetap diperbolehkan.

## 7. Perlindungan operasional

Package Lifecycle Engine harus memperoleh perlindungan installation-scoped yang diperlukan sebelum melaksanakan perubahan.

Maintenance Guard bertanggung jawab atas admission, drain, exclusion, dan release sesuai Contract-nya.

Package Lifecycle Engine tidak boleh menggunakan mekanisme global database quiescence sebagai fallback terhadap ketidaktersediaan installation-scoped protection.

Maintenance Guard tidak menggantikan pembuktian konsistensi database maupun pengendalian external writer.

Apabila perlindungan atau konsistensi yang diperlukan tidak dapat dibuktikan, execution admission harus ditolak.

## 8. Recovery dependency

Persyaratan recovery ditentukan berdasarkan domain perubahan aktual, termasuk perubahan committed state yang menjadi bagian operation.

Backup & Recovery bertanggung jawab atas recovery identity, capture, manifest, penyimpanan evidence, restore, dan verifikasi recovery.

Package Lifecycle Engine harus menggunakan recovery evidence yang terikat pada operation dan attempt yang sesuai.

Recovery READY tidak dengan sendirinya memberikan otorisasi mutasi.

Recovery capture tidak boleh diulang untuk menggantikan evidence yang ambigu, tidak lengkap, atau tidak sesuai dengan identity binding.

Tidak ada asumsi atomicity lintas filesystem, database, dan recovery storage tanpa mekanisme yang secara eksplisit membuktikannya.

## 9. Operation dan execution attempt

Operation identity, execution attempt identity, execution plan identity, package evidence identity, dan target installation identity harus memiliki hubungan yang dapat diverifikasi.

Execution attempt identity dibentuk pada execution boundary dan dipertahankan secara immutable.

Recovery identity dan protection session identity, apabila berlaku, harus terikat pada operation dan attempt yang sesuai.

Identity binding harus deterministik, immutable, dapat diverifikasi secara independen, dan tidak bergantung pada hubungan sirkular.

Evidence historis tidak boleh dimodifikasi untuk membentuk identitas yang sebelumnya tidak tersedia.

Penggunaan kembali evidence lintas attempt hanya diperbolehkan apabila secara eksplisit memenuhi persyaratan kompatibilitas dan kewenangan yang berlaku.

## 10. Interruption dan settlement

Operation yang terinterupsi harus direkonsiliasi berdasarkan durable evidence dan kondisi aktual yang dapat diverifikasi.

Ketidakpastian mengenai mutasi, capture, protection, atau committed state tidak boleh diperlakukan sebagai keberhasilan maupun sebagai bukti tidak adanya perubahan.

Pre-capture abandonment, first capture continuation, recovery READY continuation, captured pre-mutation settlement, post-mutation recovery, dan successful finalization harus memiliki eligibility dan settlement requirements yang sesuai.

PRE_CAPTURE_ABANDONED hanya dapat ditetapkan melalui pembuktian yang sah atas kondisi pre-capture dan tidak adanya recovery obligation yang belum terselesaikan.

Ketentuan Net-Zero Retirement yang berlaku dipertahankan tanpa perubahan status maupun penempatan normatif pada tahap rekonsiliasi ini.

## 11. Verifikasi dan committed state

Keberhasilan lifecycle operation harus dibuktikan melalui verifikasi seluruh applicable target conditions.

Committed state hanya boleh dipublikasikan setelah seluruh persyaratan verifikasi dan finalisasi yang berlaku terpenuhi.

Committed source authority harus memiliki referensi yang sah terhadap immutable source inventory evidence.

Keberhasilan penyalinan payload, migration, recovery, maupun HTTP response secara individual tidak cukup untuk membuktikan keberhasilan lifecycle operation secara keseluruhan.

## 12. Obligation settlement dan protection release

Package Lifecycle Engine bertanggung jawab atas lifecycle-specific settlement evidence.

Backup & Recovery bertanggung jawab atas recovery-specific settlement evidence.

Maintenance Guard menentukan protection-release eligibility berdasarkan applicable obligation settlement yang dapat diverifikasi.

Ketiadaan obligation record tidak dengan sendirinya membuktikan bahwa tidak terdapat kewajiban yang harus diselesaikan.

No-obligation disposition harus memiliki dasar yang sah dan tidak boleh direpresentasikan sebagai keberhasilan restore atau cleanup yang tidak pernah dilakukan.

## 13. Kompatibilitas dan evidence historis

Implementasi dan evidence historis dievaluasi berdasarkan fungsi, relevansi, integritas, kompatibilitas, serta batas penerimaan yang berlaku.

Penghapusan klasifikasi generasi tidak membatalkan evidence historis yang sah.

Historical execution exception tidak secara otomatis menjadi mekanisme eksekusi yang diperbolehkan secara permanen.

Promosi Contract ini tidak memberikan legitimasi retrospektif terhadap tindakan historis yang otorisasi atau kepatuhannya belum dapat dibuktikan.

#### Working successor payload — A.2

# Package Lifecycle Foundation Contract — Detailed Normative Provisions

**Status: PRE-CONTRACT — NON-NORMATIVE**

## A. Lifecycle classification

INSTALL, PATCH, UPDATE, UPGRADE, dan REPAIR merupakan klasifikasi operation dalam satu shared lifecycle pipeline.

PATCH merupakan klasifikasi atau tingkat kebijakan forward transition, bukan mekanisme eksekusi yang independen.

REPAIR merupakan rekonsiliasi terhadap target release yang sama atau kelanjutan forward operation yang memenuhi persyaratan retry.

REPAIR tidak memberikan kewenangan untuk melakukan reset, rollback, destructive cleanup, atau reverse migration.

Downgrade dan reverse migration tidak termasuk operation yang didukung oleh Contract ini.

## B. Package representation dan compatibility

Package representation harus memiliki format dan versi interpretasi yang dapat diidentifikasi secara deterministik.

Manifest reader harus menerapkan grammar, integrity verification, ownership validation, dan compatibility rules sesuai format yang secara eksplisit didukung.

Unsupported format, malformed declaration, duplicate declaration, ambiguous interpretation, dan integrity mismatch harus ditolak.

Package format version tidak digunakan sebagai dasar pemisahan Package Lifecycle Engine menjadi beberapa generasi.

Target requirements harus dibedakan dari hasil evaluasi aktual terhadap target installation. Mandatory requirements yang tidak terpenuhi harus menghalangi admission.

Ketentuan active package format dan historical compatibility mengikuti coordinated normative disposition yang berlaku.

## C. Archive intake dan isolated staging

ZIP merupakan archive format yang wajib didukung dalam ruang lingkup foundation.

Archive harus diperiksa melalui private isolated staging sebelum payload digunakan untuk perubahan terhadap live installation.

Archive intake harus menolak path traversal, absolute path, escaping path, device name, control character, duplicate entry, case collision, type conflict, symbolic link, special file, ownership violation, serta manifest dan payload mismatch.

Path normalization dan containment harus diverifikasi tanpa memberikan kewenangan kepemilikan berdasarkan keberadaan resource semata.

Batas keselamatan intake yang berlaku adalah:

- Archive bytes: maksimum 64 MiB.
- Archive entries: maksimum 5.000.
- Total extracted bytes: maksimum 256 MiB.
- Individual regular file: maksimum 64 MiB.
- Individual dan aggregate compression ratio: maksimum 100:1.
- Canonical relative path: maksimum 240 bytes.
- Path depth: maksimum 32 segments.

Pengujian dapat menggunakan batas yang lebih rendah untuk fixture deterministik.

Archive identity dan staged regular-file identity harus diverifikasi melalui byte counting dan SHA-256.

Staging harus memiliki identitas tersendiri, terisolasi dari live installation, dan dipertahankan selama masih diperlukan untuk execution, recovery, atau interruption reconciliation.

Cleanup tidak boleh menghapus staging maupun evidence yang masih memiliki unresolved obligation.

## D. Installed-state inspection dan transition planning

Package Lifecycle Engine harus membedakan kondisi fresh installation, existing installation tanpa committed authority yang memadai, committed installation, inconsistent installation, dan invalid installation.

Ketiadaan committed source authority tidak memberikan kewenangan untuk membentuk ownership melalui pemindaian filesystem semata.

Existing-runtime reconciliation harus mengikuti persyaratan admission, ownership, compatibility, dan evidence yang berlaku.

Transition planning harus membedakan installed release, target release, package evidence identity, source-tree provenance, schema state, migration state, serta capability state.

Source-tree provenance tidak dengan sendirinya merupakan installed-state compatibility key.

Committed installed state tidak boleh dimajukan hanya berdasarkan perubahan source version atau keberadaan payload target.

## E. Migration semantics

Core migration merupakan tanggung jawab Webcore.

Setiap migration harus memiliki identitas stabil, ordering, source applicability, target outcome, ownership, preconditions, postconditions, dan retry semantics yang dapat diverifikasi.

Migration harus bersifat forward-only dan memiliki durable applied-state evidence.

Fresh installation menggunakan canonical current schema dan tidak melakukan replay existing-install migration path.

Package Lifecycle Engine hanya mengoordinasikan migration apabila diperlukan oleh operation dan domain perubahan aktual.

Operation yang tidak membutuhkan migration tidak boleh memajukan migration ledger atau mengklaim migration success yang tidak terjadi.

Indeterminate migration outcome harus menghalangi successful finalization sampai kondisi aktual direkonsiliasi secara sah.

## F. Apply boundary

Sebelum live mutation, Package Lifecycle Engine harus memperoleh installation exclusion, memverifikasi execution eligibility, serta memenuhi applicable protection, recovery, dan operator authorization requirements.

Seluruh applicable staged payload harus melalui preflight sebelum perubahan pertama dilakukan.

Resource yang akan digunakan dalam perubahan harus diverifikasi ulang terhadap trusted size dan integrity identity pada execution boundary yang relevan.

Filesystem mutation harus memenuhi containment, ancestor validation, ownership, dan platform-specific safe activation requirements.

Atomic replacement pada satu resource tidak membuktikan atomicity seluruh operation.

Kegagalan setelah effective mutation boundary harus menghasilkan durable interruption atau recovery disposition yang sesuai.

Committed state tidak boleh dimajukan selama applicable verification atau settlement requirements belum terpenuhi.

## G. Pre-capture abandonment

Pre-capture abandonment hanya berlaku terhadap operation yang memenuhi persyaratan pre-capture eligibility.

Package Lifecycle Engine harus memverifikasi originating operation, attempt apabila tersedia, execution progress, committed state, protection state, dan kondisi aktual terkait.

Backup & Recovery harus menyediakan authoritative negative proof terhadap recovery obligation yang relevan.

Ketiadaan recovery reference pada lifecycle-operation record tidak dengan sendirinya membuktikan bahwa recovery artifact atau obligation tidak tersedia.

Evidence historis tanpa attempt identity harus dipertahankan dalam bentuk aslinya. Synthetic historical attempt identity tidak diperbolehkan.

Immutable abandonment evidence harus dipublikasikan secara durable dan diverifikasi sebelum terminal disposition dan active-operation clearance diselesaikan.

Interruption dalam terminalization harus dapat direkonsiliasi tanpa membentuk operation atau evidence pengganti yang tidak sah.

## H. First capture dan recovery continuation

First capture terhadap persisted operation harus menggunakan originating operation dan execution attempt yang sama.

Eligibility harus membuktikan bahwa recovery capture belum dilakukan dan tidak terdapat recovery evidence yang ambigu atau belum terselesaikan.

First capture tidak boleh digunakan sebagai mekanisme recapture.

Operation dengan recovery READY harus menggunakan recovery identity, manifest, dan applicable immutable evidence yang telah terbentuk.

Continuation harus memverifikasi kembali identity binding, execution eligibility, protection, consistency, dan kondisi aktual sebelum perubahan dilanjutkan.

Recovery evidence yang tidak sesuai, parsial, atau ambigu harus direkonsiliasi melalui recovery authority yang berlaku.

## I. Captured pre-mutation settlement

Operation yang telah memiliki recovery capture tetapi belum melaksanakan effective mutation harus memiliki mekanisme settlement yang membedakan kondisi tersebut dari post-mutation recovery.

Settlement harus membuktikan originating operation, attempt, recovery identity, applicable mutation boundary, serta kondisi aktual resource dan committed state.

Tidak adanya effective mutation tidak boleh disimpulkan hanya dari cursor, phase, atau deklarasi operation.

Historical authorization uncertainty harus dipertahankan sebagai bagian provenance dan tidak boleh dihilangkan melalui settlement.

Settlement tidak boleh mengklaim physical restoration yang tidak terjadi atau successful package completion yang tidak terbukti.

Ketentuan ini tidak menggantikan Net-Zero Retirement.

## J. Restored-operation terminalization

RESTORED_NOT_COMMITTED tetap merupakan terminal non-success disposition untuk operation yang telah mengalami effective mutation dan kemudian menjalani verified canonical restoration tanpa berhasil melakukan committed target advancement.

Eligibility harus didasarkan pada exact originating operation dan attempt, immutable recovery-set identity, verified restoration terhadap seluruh applicable recovery domains, serta tidak adanya unresolved recovery atau installed-state inconsistency.

Terminal evidence harus mempertahankan originating package, execution plan, recovery identity, verified recovery result, relevant pre-operation state, mutation progress, disposition reason, dan disposition timestamp.

Terminal evidence harus immutable, durable, dan dapat diverifikasi melalui read-back sebelum active-operation clearance.

Retry terminalization harus menggunakan kembali matching durable evidence dan tidak mengulang physical restoration yang telah berhasil diverifikasi.

Maintenance Guard release tetap mengikuti applicable obligation settlement dan independent protection-release eligibility.

## K. Operator invocation

Operator surface tidak memiliki lifecycle semantics yang independen.

CLI, System Manager, dan operator surface lain yang didukung harus menggunakan application service dan authorization boundary yang berlaku.

Destructive operation harus menggunakan shared confirmation mechanism yang mengikat originating operation, immutable plan, removal-set identity, dan actor authorization evidence.

Perubahan terhadap kondisi yang menjadi dasar confirmation membatalkan confirmation tersebut.

Normal restore harus diakses melalui supported explicit invocation yang mengikat originating lifecycle operation dengan recovery evidence yang sesuai.

Physical restoration didelegasikan kepada Backup & Recovery. Lifecycle terminalization tetap menjadi tanggung jawab Package Lifecycle Engine.

Contract ini tidak memberikan kewenangan untuk melakukan generic destructive rollback, arbitrary offline source advancement, atau automatic recovery terhadap kondisi yang tidak dapat diverifikasi.

#### Working successor payload — A.3

#### Package-to-Recovery Identity Binding — F-05
Package Lifecycle Engine wajib membentuk atau memverifikasi immutable deterministic identity bridge antara canonical package evidence identity dan targetPackageIdentity yang digunakan oleh Backup & Recovery sebelum recovery capture atau mutasi yang bergantung pada identitas tersebut.
Identity bridge harus:
- Menggunakan canonical source inputs yang dapat diverifikasi.
- Menjelaskan transformation dan identity-domain distinction, atau menyediakan immutable cross-reference artifact yang ekuivalen.
- Mengikat originating operation, execution attempt, applicable archive, payload, execution plan, dan installation scope.
- Menggunakan hanya identitas yang telah tersedia sebelum recovery capture.
- Dipersist secara durable dan diverifikasi melalui independent read-back sebelum digunakan.
Setelah recovery identity dan manifest terbentuk, keterkaitannya dengan pre-capture identity bridge harus dipublikasikan melalui immutable verified extension.
Extension tidak boleh mengubah atau menggantikan immutable pre-capture evidence.
Identity bridge dan applicable extension harus diverifikasi pada capture completion, READY continuation, committed-state finalization, serta applicable terminal settlement.
Kesamaan nilai antara package evidence identity dan recovery target identity tidak diwajibkan. Hubungan keduanya harus dapat dibuktikan secara independen.
Circular identity formation, opaque unverifiable transformation, silent identity substitution, dan cross-attempt evidence borrowing tidak diperbolehkan.
Historical records mempertahankan identitas aslinya dan hanya dapat digunakan melalui bounded verified compatibility.

#### Lifecycle obligation registration dan settlement — F-03
Package Lifecycle Engine wajib menyediakan authoritative lifecycle obligation information sesuai operation, execution attempt, protection session, dan installation scope yang berlaku.
Applicable obligations harus diregistrasikan secara lengkap dan durable sesuai coordinated Maintenance Guard Contract sebelum protection-dependent mutation diizinkan.
Perubahan terhadap applicable obligation set harus mengikuti mekanisme yang sah, dapat diverifikasi, dan tidak menghilangkan unresolved obligations.
Untuk setiap terminal disposition, Package Lifecycle Engine wajib menyediakan domain-owned settlement result yang memuat atau mengikat:
- Canonical installation scope dan applicable database scope.
- Protection session identity.
- Originating operation dan execution attempt identity.
- Package evidence dan execution plan identity.
- Actual terminal disposition.
- Discharged dan outstanding lifecycle obligations.
- Applicable migration, committed-state, staging, dan cleanup obligations.
- Evidence integrity, provenance, dan freshness.
Successful committed operation harus memiliki applicable health, integrity, committed-state, dan committed source authority evidence.
Valid pre-mutation terminal disposition harus menggunakan authoritative terminal evidence yang sesuai tanpa fabricated successful finalization.
Applicable Recovery-owned settlement harus direferensikan tanpa mengalihkan recovery authority kepada Package Lifecycle Engine.
Ketiadaan obligation record tidak membuktikan tidak adanya obligation.
No-obligation disposition harus memiliki authoritative classification dan evidence yang sesuai.
Maintenance Guard menentukan protection-release eligibility secara independen berdasarkan seluruh applicable consumer obligations dan reconciled writer leases.

#### Recovery-owned negative proof
Eligibility PRE_CAPTURE_ABANDONED harus membuktikan persisted PREPARING state, cursor zero, tidak adanya effective mutation atau migration outcome, serta kesesuaian applicable operation, attempt, package, plan, dan installation identities.
Exclusive installation ownership harus dipertahankan selama eligibility verification dan terminalization.
Package Lifecycle Engine wajib mengonsumsi authoritative negative-proof result dari Backup & Recovery yang mencakup complete applicable recovery boundary.
Recovery evidence harus diklasifikasikan oleh Backup & Recovery sebagai evidence atau obligation yang terikat pada originating operation, evidence asing yang secara independen terbukti tidak relevan, atau evidence ambigu yang belum dapat direkonsiliasi.
Relevant unresolved recovery evidence menghalangi PRE_CAPTURE_ABANDONED.
Package Lifecycle Engine tidak boleh mengambil alih recovery-store inspection authority untuk menghasilkan negative proof sendiri.
Terminal evidence harus dipersist dan diverifikasi sebelum active-operation clearance.
Apabila effective mutation tidak dapat disangkal secara deterministik, PRE_CAPTURE_ABANDONED tidak tersedia.

#### Installation exclusion dan first capture
First-capture coordination harus mempertahankan satu InstallationLock yang telah diperoleh dan diadopsi secara eksplisit sepanjang applicable preflight, protection, dan recovery capture boundary.
Competing nested mutex tidak diperbolehkan.
Originating operation, execution attempt, package, plan, dan applicable installation/database scope harus dipersist dan diverifikasi sebelum first capture.
Installation-scoped write protection tidak menggantikan independent database identity, namespace, owned-tableset, dan consistency verification.
Recovery evidence harus berhasil dipublikasikan dan diverifikasi sebelum mutation authorization dapat digunakan.

#### READY continuation dan finalization
Recovery READY membuktikan capture readiness, bukan mutation permission maupun successful committed state.
Continuation harus memverifikasi ulang seluruh applicable identity binding, protection ownership, installation exclusion, database consistency, operator confirmation, mutation permit, dan execution eligibility.
Recovery identity dan manifest yang telah terbentuk tidak boleh diganti untuk mengatasi evidence mismatch.
Successful finalization tetap menjadi kewenangan Package Lifecycle Engine.
Committed SourceInventoryReference hanya boleh dipublikasikan setelah applicable target fingerprint, migration settlement, health, integrity, installed-state, dan identity-binding requirements terpenuhi.
Recovery linkage diwajibkan apabila recovery evidence berlaku terhadap operation tersebut.
Synthetic recovery proof dan READY-to-commit shortcut tidak diperbolehkan.

#### Deployment readiness consumption
Package Lifecycle Engine wajib mengonsumsi scope-bound deployment routing-readiness result yang ditetapkan oleh Deployment & Portability Contract sebelum applicable mutation-bearing operation.
Readiness result harus sesuai dengan target installation atau verified installation intent, applicable roots, entrypoint, base path, routing, dan observed deployment behavior.
Missing, stale, ambiguous, foreign, atau incompatible readiness evidence menghalangi applicable mutation admission.
Package Lifecycle Engine tidak memiliki kewenangan untuk memperbaiki server configuration atau memodifikasi physical PUBLIC_ROOT/.htaccess.
Deployment-readiness failure tidak secara otomatis merupakan package corruption maupun recovery failure.

#### Exact retained baseline subsection — placement: Apply, maintenance, and commit boundary

### Net-zero retirement

A lifecycle operation that has crossed the package-owned application boundary
may be retired through a distinct terminal non-success disposition when its
applied result is deterministically proven to have produced no effective state
change. This is **net-zero retirement**. It is not `COMPLETED`, rollback,
restore, retry, successful package application, migration success, or installed
state advancement.

Eligibility is fail-closed and requires exact verification of the operation,
archive, staging, payload, apply-plan, and migration-plan identities; coherent
persisted progress and authoritative apply ordering; exact reconstruction of
the applied package-owned prefix; and byte identity between every applied path,
the retained trusted package target, and the authoritative accepted live
target. No applied path may be missing, unresolved, or divergent. Core
migration must not have started or completed, `core_migration_history` must not
have advanced, target schema or capability provisioning must not have occurred,
committed installed state must not have advanced, and persistent application,
operator-owned, and runtime-owned state must remain unchanged.

Net-zero retirement preserves the original operation identity and forensic
provenance. It must not fabricate recovery identity, manifest, or recovery
state evidence, and it must not claim successful migration, provisioning,
reconciliation, or package completion. Durable retirement evidence must be
persisted before the active lifecycle-operation record is removed from
maintenance. At minimum, that evidence binds the original operation, package /
archive, payload, apply-plan, migration-plan, persisted cursor/progress,
forensic verification identity (or equivalent deterministic evidence identity),
retirement reason, and retirement timestamp. Clearing the active operation
before that evidence is durable is not permitted.

After valid net-zero retirement and canonical maintenance clearance, any later
lifecycle attempt is a new lifecycle operation and must satisfy ordinary
pre-mutation recovery requirements before its first mutation. This amendment is
prospective and does not rewrite historical WU1–WU7 completion wording or
imply that the original implementation already provided this disposition.

#### Assembly qualification

Baseline yang tidak secara eksplisit terdampak tetap dipertahankan melalui referensi immutable di atas. Final successor mandiri, exact clause-level comparison, editorial reconciliation, dan cross-contract consistency belum selesai. Tidak ada perubahan authority atau acceptance. G07/G10 PARTIAL; G01 source availability resolved.

### 8.16 — Verifikasi terfokus G07 dan rekonsiliasi continuity

Baseline docs/28 blob 482470371f28f64164c4cc3cf44fdd7eff06f689 pada 3e4e1f2a01afb24435175cc6af85fa63d7e2c87f: subsection Net-zero retirement dibandingkan secara literal (selain whitespace pemisah akhir) dengan §8.15; PASS. Posisi dalam baseline tepat sebelum Restored-operation terminal disposition. Posisi tersebut wajib dipertahankan dalam successor mandiri; posisi aktual successor belum dapat diverifikasi karena naskah tersebut belum terbentuk. G07 tetap PARTIAL. Tidak ada perubahan wording, status, eligibility, atau authority Net-zero.

## 9. Continuity checkpoint

P5.4-A–E bounded working assemblies tersedia pada §8.10–8.11 dan §8.13–8.15. G01 source availability resolved berdasarkan payload user; original thread verification tidak tersedia. G02–G07 dan G10 tetap PARTIAL; G08 deferred technical design; G09 normative provenance sufficient untuk bounded consolidation, historical reconciliation OPEN. Package format identity decision ACCEPTED. P5.4 Final Consolidation IN PROGRESS. Next action: final clause-preservation comparison A–E, materialisasi successor mandiri dengan placement Net-zero tepat sebelum Restored-operation terminal disposition, dan editorial reconciliation; kemudian evaluasi readiness P5.5. P5.5 belum dimulai. NRP belum dikonfirmasi. Development ON HOLD; Contract promotion NOT AUTHORIZED; tidak ada implementation/runtime mutation. Checkpoint bukan pengganti authoritative source atau bukti closure.


## 10. Continuity update — 2026-12-24 WIB — G07

G07 semantic preservation verification: PASS berdasarkan comparison bertahap baseline docs/28 dan Pre-Contract A aktual pada commit `be4b867be11b0b1791ac39b3e0da8dc0e7f4f6d3`. Disposisi ini memperbarui status G07 pada checkpoint sebelumnya tanpa mengubah historical evidence. Identity separation, archive safety, operational safeguards, historical compatibility, operator interface, dependency authority, Net-zero Retirement, installed.lock, migration registry, cleanup retry dan RESTORED_NOT_COMMITTED telah diperiksa. Section 14.E mempertahankan registry dan ledger safeguards; subsection Restored-operation terminal disposition mempertahankan immutable evidence, idempotence, fail-closed sequence dan new-operation requirements. Perubahan applicability database/restoration dan attempt/Guard release memiliki dasar supersession terdokumentasi menurut verification sesi. Tidak ada gap tambahan yang teridentifikasi. Activity Journal commit `bcc7ebe729394c6fb37fe5647b1745181793e9d0` telah diverifikasi exact read-back. G07 verification selesai; administrative closure tunduk pada verifikasi persistence checkpoint ini. G10 tetap PARTIAL; editorial heading dan cross-Contract consolidation tetap pending. Tidak ada acceptance Pre-Contract, normative promotion, implementation atau runtime mutation. Development ON HOLD. NRP belum dikonfirmasi.

## 11. Continuity update — 2026-12-25 WIB — G10

Baseline comparison A–E selesai dengan kualifikasi. G07 CLOSED; NRP dikonfirmasi untuk kelanjutan sesi yang sama. Koreksi editorial Section 16 Pre-Contract A tidak mengubah substansi. Section 13 assembly B diselaraskan dengan applicability Section 9: larangan global DB locking sebagai fallback Package Lifecycle tidak mencabut profil consistency independent Backup & Recovery yang memiliki authorization tersendiri. C mempertahankan empat physical recovery domains; temuan omission B dan defect recovery domain C sebelumnya ditarik setelah pemeriksaan assembly aktual. D dan enam companion amendments telah diperiksa terhadap baseline dan historical candidate yang berlaku; proposed supersession E.4 tetap bersyarat. Exact original drafting B–E belum terverifikasi; G03–G06 tetap PARTIAL untuk fidelity tersebut. G10 tetap PARTIAL sampai consolidated artifact readiness dan disposition fidelity dievaluasi. G08 deferred; G09 historical reconciliation OPEN. P5.5 formal cross-contract assessment belum dimulai. Development ON HOLD; tidak ada normative promotion atau implementation authorization.

## 12. Materialisasi artifact mandiri G10 — 2026-12-26 WIB

Sumber immutable: checkpoint pada commit 9f3f01334f8a08fe3658d5a7367775299bec7371, blob d7655e6fbd65701b0f7169959a13c1925baf5dbf. Payload B–E diekstrak dari delimiter G10 masing-masing tanpa perubahan semantik; hanya wrapper Markdown dan whitespace pemisah luar dilepas. Artifact mandiri:

- B: `precontracts/copot_maintenance_guard_foundation_precontract.md`
- C: `precontracts/copot_backup_recovery_foundation_precontract_amendment.md`
- D: `precontracts/copot_deployment_portability_foundation_precontract_amendment.md`
- E: `precontracts/copot_package_lifecycle_companion_contract_amendments.md`

A tetap pada `precontracts/copot_package_lifecycle_foundation_precontract.md`. Semua artifact NON-NORMATIVE. Exact original drafting B–E belum terverifikasi; qualification G03–G06 tetap berlaku. Physical consolidation selesai setelah exact remote read-back; G10 closure belum dinyatakan. G11/P5.5 belum dimulai; development ON HOLD. Tidak ada perubahan Contract authoritative atau implementasi.

## 13. Formal closure G10 — 2026-12-26 00:08:10 WIB

G10 CLOSED WITH QUALIFICATIONS — ACCEPTED oleh user secara eksplisit. Physical consolidation A–E dan exact remote read-back 6/6 PASS pada ce43cabbfda9481565d4ec550079c27a781ba423; baseline preservation dan discrepancy reconciliation selesai dengan kualifikasi. Exact original drafting fidelity B–E tetap PARTIAL (G03–G06), tidak waived dan tidak diklaim terverifikasi. G07 CLOSED; G08 deferred technical design; G09 historical reconciliation OPEN. P5.5/G11 READY WITH QUALIFICATIONS, belum dimulai. Acceptance perpindahan sesi NORMAL telah diberikan terpisah oleh user; Handoff sebelumnya premature dan digantikan setelah verifikasi persistence closure ini. Development ON HOLD; Contract promotion dan implementation tidak diotorisasi. Disposisi ini memperbarui status G10 pada bagian terdahulu tanpa mengubah historical evidence.
