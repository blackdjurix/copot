# Package Lifecycle Foundation Contract

**Status: PRE-CONTRACT — NON-NORMATIVE / WORKING DRAFT**

Baseline docs/28: blob `482470371f28f64164c4cc3cf44fdd7eff06f689`. Belum diterima atau dipromosikan.

## 1. Tujuan dan ruang lingkup

Package Lifecycle menyediakan mekanisme bersama untuk instalasi, perbaikan, pembaruan, dan peningkatan versi package pada instalasi COPOT.

Package Lifecycle Engine merupakan satu kapabilitas yang berkembang secara berkelanjutan. Arsitektur, pemilihan jalur eksekusi, dan pengoperasiannya tidak dibedakan berdasarkan generasi implementasi.

Ruang lingkup mencakup Webcore, Component, Module, serta jenis package lain yang secara eksplisit didukung melalui mekanisme admission yang berlaku.

Dukungan terhadap jenis package baru tidak secara otomatis memberikan otorisasi untuk mengimplementasikan jenis package tersebut.

Remote discovery/distribution, signing/trust, channels, marketplaces, automatic update, downgrade/reverse migration, Self-Update, Continuity Handoff dan Server-Empty Bootstrap tidak termasuk scope ini. Tidak ada implementation authorization dari Pre-Contract. Historical WU1–WU7 acceptance, limitations dan deferred items tidak dibuka kembali atau diperluas secara otomatis.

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

REMOVE/RENAME hanya dapat dilaksanakan berdasarkan explicit declaration, committed source ownership, verified actual size/hash dan root containment, immutable plan, canonical removal-set digest, typed operator confirmation dan durable verified original-byte recovery sebelum deletion. Missing target inventory entry tidak memberikan deletion authority. Rename menggunakan verified target addition sebelum verified source removal. Operation, plan, action ordinal dan recovery journal harus terikat secara immutable. Changed source/plan atau unmatched evidence gagal tertutup. Post-mutation inconsistency adalah INDETERMINATE dan recovery-required. Complete target fingerprint serta applicable migration/health gates wajib sebelum release advancement.

Historical manifest-v3 authority tetap terbatas pada scope aslinya; historical v1/v2 stale-file deletion tetap dilarang. Successor format tidak memperoleh authority sebelum coordinated promotion. Physical PUBLIC_ROOT/.htaccess tetap immutable.

Authority manifest-v3 tersebut hanya berlaku secara terkoordinasi dengan `docs/canonical_target_inventory_fingerprint_contract.md`, `docs/shared_destructive_plan_confirmation_operator_input_contract.md`, dan addendum terkait pada `docs/31_backup_recovery_foundation_contract.md`. Referensi ini mempertahankan authority baseline, bukan mempromosikan Pre-Contract atau memperluas otorisasi implementasi. Package evidence identity harus mempertahankan scheme version yang berlaku; tidak ada jaminan atomic restoration lintas domain.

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

Exact two-field storage/installed.lock dipertahankan. COMMITTED hanya dapat ditetapkan apabila rich committed state dan marker konsisten. Applicable target inventory, database/schema, migration ledger prefix, migration-state identity, runtime/bootstrap, module/theme, public dan Admin health/integrity harus diverifikasi sebelum commit. Kegagalan pre-commit mempertahankan prior committed state. Extra paths tidak membuktikan ownership.

Committed-state persistence mendahului operation completion. Cleanup-pending retry harus memverifikasi exact committed/package/operation/apply-plan/migration-plan/ledger identities yang berlaku tanpa mengulang apply, migration atau full health gates. Active-operation clearance dan Guard release mengikuti durable terminal evidence serta independent applicable settlement.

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

Existing-runtime adoption dan accepted legacy bootstrap amendment tetap authoritative sesuai scope sampai coordinated supersession. Tidak ada retrospective execution authorization.

Existing-runtime adoption merujuk `docs/30_existing_runtime_webcore_lifecycle_adoption_contract.md`; bounded legacy-to-v3 bootstrap merujuk `docs/legacy_to_v3_architecture_injection_contract.md`. Amendment bootstrap tidak menggantikan semantics v1/v2 atau companion authority manifest-v3, tidak membuktikan candidate readiness, dan tidak memberikan otorisasi destructive runtime injection.

## 14. Ketentuan terperinci

### A. Lifecycle classification

INSTALL, PATCH, UPDATE, UPGRADE, dan REPAIR merupakan klasifikasi operation dalam satu shared lifecycle pipeline.

PATCH merupakan klasifikasi atau tingkat kebijakan forward transition, bukan mekanisme eksekusi yang independen.

REPAIR merupakan rekonsiliasi terhadap target release yang sama atau kelanjutan forward operation yang memenuhi persyaratan retry.

REPAIR tidak memberikan kewenangan untuk melakukan reset, rollback, destructive cleanup, atau reverse migration.

Downgrade dan reverse migration tidak termasuk operation yang didukung oleh Contract ini.

### B. Package representation dan compatibility

Package representation harus memiliki format dan versi interpretasi yang dapat diidentifikasi secara deterministik.

Manifest reader harus menerapkan grammar, integrity verification, ownership validation, dan compatibility rules sesuai format yang secara eksplisit didukung.

Unsupported format, malformed declaration, duplicate declaration, ambiguous interpretation, dan integrity mismatch harus ditolak.

Package format version tidak digunakan sebagai dasar pemisahan Package Lifecycle Engine menjadi beberapa generasi.

Target requirements harus dibedakan dari hasil evaluasi aktual terhadap target installation. Mandatory requirements yang tidak terpenuhi harus menghalangi admission.

Ketentuan active package format dan historical compatibility mengikuti coordinated normative disposition yang berlaku.

Versi release harus memenuhi SemVer 2.0.0 secara ketat, termasuk aturan leading zero, precedence prerelease, dan pengecualian build metadata dari precedence. Source-tree identity merupakan provenance opsional dan bukan installed compatibility key. Version::CURRENT bukan representasi lengkap committed installed state.

Package harus mendeklarasikan jenis package, versi format, identitas package dan target release, kompatibilitas source, runtime requirements, applicable migration metadata, inventory, ukuran dan integrity identity setiap file, serta ownership dan exclusion rules. Mandatory target requirements harus dievaluasi terhadap kondisi aktual, termasuk database minimum version, schema exact identity dan capability presence apabila berlaku. Metadata manifest bukan bagian live payload.

Setelah coordinated promotion, satu writer aktif menggunakan format successor netral generasi. Reader dan verifier harus mendukung hanya format historis yang secara eksplisit diterima dan menggunakan grammar serta identity scheme asli masing-masing. Exact successor grammar, prefix dan hash domain menunggu technical design. Tidak ada perubahan identitas historis atau perluasan authority berdasarkan readability.

### C. Archive intake dan isolated staging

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

Archive sumber harus disalin ke private immutable staging namespace dan diperiksa sebelum ekstraksi. Validasi portable paths, external attributes, contradictory directory metadata, symbolic links dan special files wajib fail-closed. Pembuatan parent directory dilakukan component-wise; regular-file writes harus eksklusif. Archive dan file diverifikasi melalui streamed byte counting dan SHA-256. Staged regular-file set harus sesuai declared inventory; directory dan metadata package bukan inventory file payload.

Batas pada §14 C tetap berlaku. Staging harus quota-aware sejauh tersedia, dengan immediate failure cleanup dan bounded stale-staging reconciliation hanya apabila tidak terdapat unresolved obligation. Historical non-ASCII restriction tetap berlaku pada profil historis terkait; perubahan grammar memerlukan explicit format specification.

### D. Installed-state inspection dan transition planning

Package Lifecycle Engine harus membedakan kondisi fresh installation, existing installation tanpa committed authority yang memadai, committed installation, inconsistent installation, dan invalid installation.

Ketiadaan committed source authority tidak memberikan kewenangan untuk membentuk ownership melalui pemindaian filesystem semata.

Existing-runtime reconciliation harus mengikuti persyaratan admission, ownership, compatibility, dan evidence yang berlaku.

Transition planning harus membedakan installed release, target release, package evidence identity, source-tree provenance, schema state, migration state, serta capability state.

Source-tree provenance tidak dengan sendirinya merupakan installed-state compatibility key.

Committed installed state tidak boleh dimajukan hanya berdasarkan perubahan source version atau keberadaan payload target.

### E. Migration semantics

Core migration merupakan tanggung jawab Webcore.

Setiap migration harus memiliki identitas stabil, ordering, source applicability, target outcome, ownership, preconditions, postconditions, dan retry semantics yang dapat diverifikasi.

Migration harus bersifat forward-only dan memiliki durable applied-state evidence.

Fresh installation menggunakan canonical current schema dan tidak melakukan replay existing-install migration path.

Package Lifecycle Engine hanya mengoordinasikan migration apabila diperlukan oleh operation dan domain perubahan aktual.

Operation yang tidak membutuhkan migration tidak boleh memajukan migration ledger atau mengklaim migration success yang tidak terjadi.

Indeterminate migration outcome harus menghalangi successful finalization sampai kondisi aktual direkonsiliasi secara sah.

Core migration menggunakan immutable IDs, permanent monotonic sequence, explicit code-defined registry, checksum-protected descriptor dan executable identity, durable database-backed applied ledger, exact registry-prefix validation, dan deterministic migration-state identity. Filename discovery bukan registry atau ordering authority. Existing database/upgrades files hanya migration inputs.

Planning harus mengevaluasi evolving virtual Webcore/schema/migration state untuk unapplied suffix. TRANSACTIONAL dan NON_TRANSACTIONAL execution modes harus dibedakan, dengan deterministic preconditions, postconditions dan bounded retry. Legacy installation tanpa approved migration baseline diblokir. Ambiguous non-transactional outcome tidak boleh diselesaikan dengan fabricated ledger atau successful finalization. Fresh installation menggunakan canonical current schema dan ledger baseline tanpa historical replay.

### F. Apply boundary

Sebelum live mutation, Package Lifecycle Engine harus memperoleh installation exclusion, memverifikasi execution eligibility, serta memenuhi applicable protection, recovery, dan operator authorization requirements.

Seluruh applicable staged payload harus melalui preflight sebelum perubahan pertama dilakukan.

Resource yang akan digunakan dalam perubahan harus diverifikasi ulang terhadap trusted size dan integrity identity pada execution boundary yang relevan.

Filesystem mutation harus memenuhi containment, ancestor validation, ownership, dan platform-specific safe activation requirements.

Atomic replacement pada satu resource tidak membuktikan atomicity seluruh operation.

Kegagalan setelah effective mutation boundary harus menghasilkan durable interruption atau recovery disposition yang sesuai.

Committed state tidak boleh dimajukan selama applicable verification atau settlement requirements belum terpenuhi.

Package payload tidak boleh menimpa operator/runtime-owned .env, storage/, logs, caches, uploaded assets, media, backups atau resource lain di luar ownership. Lifecycle-owned committed-state mutation hanya melalui kewenangan dan applicable recovery boundary yang sah. Safe activation harus fail-closed apabila atomic replacement semantics tidak dapat dibuktikan. Complete staged-payload preflight, component-wise containment dan streamed revalidation wajib sebelum applicable mutation.

Durable operation record harus mengikat operation, applicable attempt, package, staging, apply-plan, migration-plan dan deterministic progress sebelum mutation. Installation exclusion, Maintenance Guard dan independent database consistency merupakan boundary berbeda. INDETERMINATE menghalangi successful finalization.

### G. Pre-capture abandonment

Pre-capture abandonment hanya berlaku terhadap operation yang memenuhi persyaratan pre-capture eligibility.

Package Lifecycle Engine harus memverifikasi originating operation, attempt apabila tersedia, execution progress, committed state, protection state, dan kondisi aktual terkait.

Backup & Recovery harus menyediakan authoritative negative proof terhadap recovery obligation yang relevan.

Ketiadaan recovery reference pada lifecycle-operation record tidak dengan sendirinya membuktikan bahwa recovery artifact atau obligation tidak tersedia.

Evidence historis tanpa attempt identity harus dipertahankan dalam bentuk aslinya. Synthetic historical attempt identity tidak diperbolehkan.

Immutable abandonment evidence harus dipublikasikan secara durable dan diverifikasi sebelum terminal disposition dan active-operation clearance diselesaikan.

Interruption dalam terminalization harus dapat direkonsiliasi tanpa membentuk operation atau evidence pengganti yang tidak sah.

### H. First capture dan recovery continuation

First capture terhadap persisted operation harus menggunakan originating operation dan execution attempt yang sama.

Eligibility harus membuktikan bahwa recovery capture belum dilakukan dan tidak terdapat recovery evidence yang ambigu atau belum terselesaikan.

First capture tidak boleh digunakan sebagai mekanisme recapture.

Operation dengan recovery READY harus menggunakan recovery identity, manifest, dan applicable immutable evidence yang telah terbentuk.

Continuation harus memverifikasi kembali identity binding, execution eligibility, protection, consistency, dan kondisi aktual sebelum perubahan dilanjutkan.

Recovery evidence yang tidak sesuai, parsial, atau ambigu harus direkonsiliasi melalui recovery authority yang berlaku.

### I. Captured pre-mutation settlement

Operation yang telah memiliki recovery capture tetapi belum melaksanakan effective mutation harus memiliki mekanisme settlement yang membedakan kondisi tersebut dari post-mutation recovery.

Settlement harus membuktikan originating operation, attempt, recovery identity, applicable mutation boundary, serta kondisi aktual resource dan committed state.

Tidak adanya effective mutation tidak boleh disimpulkan hanya dari cursor, phase, atau deklarasi operation.

Historical authorization uncertainty harus dipertahankan sebagai bagian provenance dan tidak boleh dihilangkan melalui settlement.

Settlement tidak boleh mengklaim physical restoration yang tidak terjadi atau successful package completion yang tidak terbukti.

Ketentuan ini tidak menggantikan Net-Zero Retirement.

### J. Restored-operation terminalization

RESTORED_NOT_COMMITTED tetap merupakan terminal non-success disposition untuk operation yang telah mengalami effective mutation dan kemudian menjalani verified canonical restoration tanpa berhasil melakukan committed target advancement.

Eligibility harus didasarkan pada exact originating operation dan attempt, immutable recovery-set identity, verified restoration terhadap seluruh applicable recovery domains, serta tidak adanya unresolved recovery atau installed-state inconsistency.

Terminal evidence harus mempertahankan originating package, execution plan, recovery identity, verified recovery result, relevant pre-operation state, mutation progress, disposition reason, dan disposition timestamp.

Terminal evidence harus immutable, durable, dan dapat diverifikasi melalui read-back sebelum active-operation clearance.

Retry terminalization harus menggunakan kembali matching durable evidence dan tidak mengulang physical restoration yang telah berhasil diverifikasi.

Maintenance Guard release tetap mengikuti applicable obligation settlement dan independent protection-release eligibility.

### K. Operator invocation

Operator surface tidak memiliki lifecycle semantics yang independen.

CLI, System Manager, dan operator surface lain yang didukung harus menggunakan application service dan authorization boundary yang berlaku.

Destructive operation harus menggunakan shared confirmation mechanism yang mengikat originating operation, immutable plan, removal-set identity, dan actor authorization evidence.

Perubahan terhadap kondisi yang menjadi dasar confirmation membatalkan confirmation tersebut.

Normal restore harus diakses melalui supported explicit invocation yang mengikat originating lifecycle operation dengan recovery evidence yang sesuai.

Physical restoration didelegasikan kepada Backup & Recovery. Lifecycle terminalization tetap menjadi tanggung jawab Package Lifecycle Engine.

Contract ini tidak memberikan kewenangan untuk melakukan generic destructive rollback, arbitrary offline source advancement, atau automatic recovery terhadap kondisi yang tidak dapat diverifikasi.

Restore dan terminalization tidak boleh bergantung pada reload mutable application source yang menginvalidasi recovery berjalan. Shared service memiliki lifecycle semantics; CLI dan supported operator surfaces mempertahankan human/JSON output dan deterministic exit-code boundary sesuai scope. Backup & Recovery merupakan independent capability, bukan Package Lifecycle Work Unit.

## 15. Integrasi lintas kapabilitas

### Package-to-Recovery Identity Binding — F-05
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

### Lifecycle obligation registration dan settlement — F-03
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

### Recovery-owned negative proof
Eligibility PRE_CAPTURE_ABANDONED harus membuktikan persisted PREPARING state, cursor zero, tidak adanya effective mutation atau migration outcome, serta kesesuaian applicable operation, attempt, package, plan, dan installation identities.
Exclusive installation ownership harus dipertahankan selama eligibility verification dan terminalization.
Package Lifecycle Engine wajib mengonsumsi authoritative negative-proof result dari Backup & Recovery yang mencakup complete applicable recovery boundary.
Recovery evidence harus diklasifikasikan oleh Backup & Recovery sebagai evidence atau obligation yang terikat pada originating operation, evidence asing yang secara independen terbukti tidak relevan, atau evidence ambigu yang belum dapat direkonsiliasi.
Relevant unresolved recovery evidence menghalangi PRE_CAPTURE_ABANDONED.
Package Lifecycle Engine tidak boleh mengambil alih recovery-store inspection authority untuk menghasilkan negative proof sendiri.
Terminal evidence harus dipersist dan diverifikasi sebelum active-operation clearance.
Apabila effective mutation tidak dapat disangkal secara deterministik, PRE_CAPTURE_ABANDONED tidak tersedia.

### Installation exclusion dan first capture
First-capture coordination harus mempertahankan satu InstallationLock yang telah diperoleh dan diadopsi secara eksplisit sepanjang applicable preflight, protection, dan recovery capture boundary.
Competing nested mutex tidak diperbolehkan.
Originating operation, execution attempt, package, plan, dan applicable installation/database scope harus dipersist dan diverifikasi sebelum first capture.
Installation-scoped write protection tidak menggantikan independent database identity, namespace, owned-tableset, dan consistency verification.
Recovery evidence harus berhasil dipublikasikan dan diverifikasi sebelum mutation authorization dapat digunakan.

### READY continuation dan finalization
Recovery READY membuktikan capture readiness, bukan mutation permission maupun successful committed state.
Continuation harus memverifikasi ulang seluruh applicable identity binding, protection ownership, installation exclusion, database consistency, operator confirmation, mutation permit, dan execution eligibility.
Recovery identity dan manifest yang telah terbentuk tidak boleh diganti untuk mengatasi evidence mismatch.
Successful finalization tetap menjadi kewenangan Package Lifecycle Engine.
Committed SourceInventoryReference hanya boleh dipublikasikan setelah applicable target fingerprint, migration settlement, health, integrity, installed-state, dan identity-binding requirements terpenuhi.
Recovery linkage diwajibkan apabila recovery evidence berlaku terhadap operation tersebut.
Synthetic recovery proof dan READY-to-commit shortcut tidak diperbolehkan.

### Deployment readiness consumption
Package Lifecycle Engine wajib mengonsumsi scope-bound deployment routing-readiness result yang ditetapkan oleh Deployment & Portability Contract sebelum applicable mutation-bearing operation.
Readiness result harus sesuai dengan target installation atau verified installation intent, applicable roots, entrypoint, base path, routing, dan observed deployment behavior.
Missing, stale, ambiguous, foreign, atau incompatible readiness evidence menghalangi applicable mutation admission.
Package Lifecycle Engine tidak memiliki kewenangan untuk memperbaiki server configuration atau memodifikasi physical PUBLIC_ROOT/.htaccess.
Deployment-readiness failure tidak secara otomatis merupakan package corruption maupun recovery failure.

## 16. Apply, maintenance, and commit boundary

Ketentuan admission, apply, recovery, settlement dan committed-state verification di atas berlaku secara terkoordinasi. Net-zero tidak menghapus kewajiban settlement atau independent Maintenance Guard release.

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

### Restored-operation terminal disposition

A normal Package Lifecycle operation whose physical mutations have been
canonically restored may reach a distinct terminal non-success disposition:
`RESTORED_NOT_COMMITTED`.

This disposition is separate from:

- successful package completion;
- retry or continuation;
- net-zero retirement;
- package repair;
- installed-state advancement.

`RESTORED_NOT_COMMITTED` records that the original operation entered mutation,
subsequently underwent verified canonical restoration, and did not successfully
commit its intended target package.

`RESTORED_NOT_COMMITTED` is a persisted terminal non-success Package Lifecycle
operation phase. It becomes eligible for active-operation clearance only after
the matching terminal-disposition evidence has been durably persisted, read
back, and verified against the original operation and recovery identities.

The terminal evidence is immutable for its originating operation. It must not
be rewritten, reassigned, or reused for a different operation, archive,
recovery set, or disposition.

Eligibility requires:

1. An exact originating Package Lifecycle operation identity and applicable execution attempt binding. Historical evidence without attempt identity remains subject to explicit bounded compatibility; no synthetic historical identity.
2. A valid immutable recovery-set identity and manifest linked to that
   operation.
3. Backup & Recovery confirmation that all required physical domains were
   successfully restored and verified.
4. Deterministic evidence of verified restoration of every applicable affected physical domain, including database and Core migration ledger, package-owned filesystem, committed lifecycle state and installed lock where applicable. Non-applicability must be established, not assumed.
5. No unresolved recovery, identity, verification, or installed-state
   inconsistency.
6. Durable terminal-disposition evidence persisted before clearing the active
   operation.

The terminal-disposition evidence must retain at least:

- original operation identity;
- original package/archive and relevant plan identities;
- recovery-set identity;
- verified recovery result;
- pre-operation committed-state and migration-ledger identities;
- original operation's last effective mutation/progress evidence;
- disposition reason;
- disposition timestamp.

The durable evidence must distinguish successful restoration from successful
package application. Historical mutation and recovery events must not be
erased or represented as if the original operation never occurred.

Maintenance may be cleared and the active operation released only after the
terminal disposition is durable and the canonical recovery authority reports a
valid restored state. Independent Maintenance Guard release eligibility and all applicable obligation settlement requirements must also be satisfied.

Failure to persist terminal evidence must leave the operation blocked from
replacement and preserve recoverable evidence. It must not silently clear
maintenance.

Terminalization must be idempotent across interruption boundaries:

1. If terminal evidence persistence fails, the active operation and maintenance
   remain in place.
2. If terminal evidence becomes durable but active-operation clearance fails,
   the evidence remains authoritative and a subsequent terminalization retry
   must verify and reuse that evidence without rewriting it or repeating
   physical restoration.
3. If matching terminal evidence is verified and the recovery set is already
   `RESTORED`, a terminalization retry must not repeat the physical restore.
4. Active-operation clearance is permitted only after successful read-back
   verification of matching durable terminal evidence.
5. An operation with mismatched terminal evidence, incomplete restoration, or
   unresolved recovery state must remain blocked.

The persistence and clearance sequence must fail closed. A crash between
terminal evidence persistence and active-operation clearance must not permit a
new package mutation until safe terminalization has been completed.

After terminalization and canonical maintenance clearance, a subsequent
package attempt must:

- use a new operation identity;
- pass normal compatibility and transition planning;
- satisfy ordinary package-integrity and pre-mutation recovery requirements;
- capture new applicable recovery evidence before its own mutation.

The restored operation's immutable package inventory and recovery manifest must
not be rewritten to match any subsequent corrected package.

The `RESTORED_NOT_COMMITTED` disposition does not itself establish
compatibility for a new package, authorize bootstrap of unsupported manifest
formats, or advance the installed Webcore version.

## 17. Evidence historis

Catatan historis berikut bukan workplan aktif atau perluasan authority.

### Historical Work Unit decomposition

#### WU1 — Webcore Package Contract & Release Identity

**Objective:** Lock the logical package, ownership, release identity, and
compatibility contract.

**Principal deliverables:** Contract fields, identity boundaries, ownership
rules, package-vs-source distinction, and compatibility decisions.

**Direct dependencies:** Existing package-builder and version evidence.

**Important exclusions:** Serialization implementation, signing, remote
discovery, Module package implementation.

**Acceptance evidence:** Reviewed contract examples, invalid-contract cases,
and consistency with distribution documentation.

**Runtime/browser/human validation:** Not materially required.

#### WU2 — ZIP Intake, Validation & Isolated Staging

**Status:** COMPLETE AND CLOSED.

**Objective:** Deliver safe receipt, inspection, extraction, bounds, and cleanup.

**Principal deliverables:** ZIP security rules, staging boundary, ownership
checks, manifest/payload consistency rules, and locked-limit disposition.

**Direct dependencies:** WU1.

**Important exclusions:** File application, remote download, signing.

**Acceptance evidence:** Focused archive threat, staging, inventory, and cleanup
cases passed. The ext-zip-disabled executor and Windows filesystem
symlink-cleanup limitations remain non-blocking evidence limitations.

**Runtime/browser/human validation:** Browser validation is not materially
required. Runtime capability evidence established the required local
`ZipArchive` boundary; a separate ext-zip-disabled executor is still required
to exercise the fail-closed capability branch.

#### WU3 — Installed-State Registry & Transition Planner

**Status:** COMPLETE AND CLOSED.

**Objective:** Deliver serialization-neutral installed-state inspection and one
shared forward transition planner without selecting a new persistence format.

**Principal deliverables:** Serialization-neutral installed-state
status/snapshot model; explicit existing-installation evidence inspection;
FRESH, LEGACY, COMMITTED, INCONSISTENT, and INVALID state handling; shared
INSTALL/PATCH/UPDATE/UPGRADE/REPAIR classification; canonical-current
fresh-install policy; source/runtime compatibility evaluation; strict
downgrade rejection; legacy bootstrap-required behavior; and opaque
schema/migration identity handoff toward WU4.

WU3 preserves the exact existing two-field `storage/installed.lock` format and
selects no new installed-state serialization or persistence format. Durable
interrupted-operation persistence, operation records, and recovery behavior are
outside WU3 and remain later WU5 concerns. WU3 does not apply package files,
execute migrations, or change Module package lifecycle or Backup & Recovery
boundaries.

**Direct dependencies:** WU1 and WU2.

**Important exclusions:** Persistence schema, apply execution, generic rollback.

**Acceptance evidence:** Focused state and transition tests covering absent
marker with and without existing-install evidence, valid legacy and malformed
markers, supported forward transitions, same-version repair, legacy bootstrap
rejection, incompatible runtime/source state, and downgrade rejection.

**Runtime/browser/human validation:** Not materially required.

#### WU4 — Core Migration Registry & Runner

**Status:** COMPLETE AND CLOSED.

**Objective:** Deliver ordered forward Core migration semantics and durable
applied-state requirements.

**Principal deliverables:** Explicit immutable Core migration IDs and permanent
monotonic sequence ordering; an explicit code-defined registry rather than
filename discovery or ordering; checksum-protected descriptor/executable
identity; a database-backed durable applied-migration ledger; deterministic
migration-state identity binding committed state to applied history; exact
registry-prefix validation; evolving virtual Webcore/schema/migration state for
unapplied forward migrations; TRANSACTIONAL and NON_TRANSACTIONAL execution
modes; deterministic preconditions/postconditions and bounded retry semantics;
canonical fresh-install ledger/schema baseline without historical migration
replay; and strict downgrade/reverse rejection.

Legacy installations without an approved migration baseline remain blocked.
Ambiguous non-transactional outcomes remain for later WU5 handling. WU4 does
not add durable interrupted-operation/job persistence, package-file application,
or maintenance behavior. The WU3 `storage/installed.lock` boundary remains
unchanged; Module migration lifecycle remains later, and Backup & Recovery
remains separate.

**Direct dependencies:** WU1 and WU3.

**Important exclusions:** Module migrations, downgrade/reverse migration,
execution of existing upgrade files during preparation.

**Acceptance evidence:** Focused migration lifecycle and failure/retry tests;
committed-state/applied-ledger consistency and identity cases; evolving virtual
suffix planning; canonical fresh-install baseline evidence; and existing
upgrade files explicitly classified as inputs, not a migration system.

**Runtime/browser/human validation:** Not materially required during
preparation.

#### WU5 — Webcore Apply, Maintenance & Interrupted-Operation Boundary

**Status:** COMPLETE AND CLOSED.

**Objective:** Deliver bounded package-owned file application, maintenance,
concurrency, interruption, and recovery-interface boundaries without advancing
committed installed state.

**Principal deliverables:** Guarded in-place apply; explicit activation
capability; complete staged-payload preflight; streamed file identity checks;
no stale-file deletion; `InstallationMutex` lifecycle exclusion; private
file-backed durable operation state; derived maintenance and interruption
classification; deterministic progress/apply-plan/package identity binding;
WU4 migration coordination including `INDETERMINATE` blocking; and WU6
handoff without installed-state advancement.

**Direct dependencies:** WU2, WU3, WU4, and the separately approved bounded
recovery interface decision.

**Important exclusions:** Backup & Recovery implementation, destructive
rollback/restore, stale package-owned deletion, generic job infrastructure,
Module package application, WU6 health gates, and installed-state commit.

**Acceptance evidence:** Focused apply, preflight, containment, activation,
operation-state, interruption, maintenance, migration-handoff, and WU6-boundary
tests passed. The WU2 regression was unavailable because the local XAMPP
ZipArchive API lacked the required capability, and the WU4 regression was
unavailable because PDO SQLite was unavailable; these are execution-environment
limitations, not observed regressions.

**Runtime/browser/human validation:** Focused runtime validation passed for the
WU5 boundary; browser validation was not required. The WU2 and WU4 regression
limitations are recorded above as execution-environment evidence limitations.

#### WU6 — Health, Integrity & Commit-State Closure

**Status:** COMPLETE AND CLOSED.

**Objective:** Deliver the mandatory health, integrity, and finalization gates before installed state advances.

**Principal deliverables:** Bounded rich committed lifecycle state under the
private lifecycle storage namespace; exact preservation of the two-field
`storage/installed.lock`; WU3 inspection integration producing COMMITTED only
when rich state and the legacy marker agree; target package-owned live-tree
integrity without stale ownership inference from arbitrary extra paths;
database/schema health; WU4 migration-ledger prefix and integrity verification;
final migration-state identity derivation; deterministic runtime/bootstrap,
module/theme, public, and Admin health gates; `InstallationMutex` finalization;
committed-state persistence before operation completion and maintenance
clearing; cleanup-pending state and exact identity reconciliation for idempotent
cleanup retry.

**Direct dependencies:** WU3, WU4, and WU5.

**Important exclusions:** Package application, migration execution, stale-file
deletion, rollback/restore, Backup & Recovery, Module package lifecycle, browser
automation, and release publication.

**Acceptance evidence:** Focused health/integrity/commit-state validation proves
that failed pre-commit gates preserve the prior committed target, and that
cleanup retry requires exact committed/package/operation/apply-plan/
migration-plan/ledger reconciliation without rerunning file application,
migrations, or full health gates. The WU4 PDO SQLite regression could not
execute because the available executor lacked the PDO SQLite driver; this is an
environment evidence limitation, not an observed regression.

**Runtime/browser/human validation:** Deterministic runtime/bootstrap and HTTP
health-gate boundaries were implemented; browser validation is not required for
WU6.

#### WU7 — CLI Operator Surface & End-to-End Non-Recovery Acceptance

**Status:** COMPLETE AND CLOSED.

**Objective:** Deliver the first operator surface over the shared lifecycle
service and its non-recovery acceptance boundary.

**Principal deliverables:** `bin/copot` with `package:plan`, `package:apply`,
`package:repair`, and `package:status`; human/JSON output; deterministic
exit-code mapping; strict `.copot/package.json` metadata; official
package-builder lifecycle manifest/inventory emission; staged metadata
exclusion from the live payload; shared `PackageLifecycleService` orchestration
over WU1–WU6; planner-derived PATCH/UPDATE/UPGRADE classifications; bounded
installed-state/operation/maintenance status reporting; materially real
runtime/bootstrap/module/theme/public/Admin health probes; and an external
project-isolated apply-temporary namespace.

**Direct dependencies:** WU1–WU6.

**Important exclusions:** Admin upload as lifecycle authority, automatic update,
remote source, production recovery closure.

**Acceptance evidence:** Linux Cloud runtime acceptance consumed the official
builder artifact through the actual WU7 CLI/shared lifecycle path, performed
real package-owned live-file replacement and database-backed lifecycle
behavior, reached WU6 committed target state, cleaned the lifecycle operation,
made maintenance inactive, and reported the committed result through
`package:status`. A tampered package/inventory was rejected safely through the
same CLI surface. Repository source remained unchanged during final E2E
acceptance.

**Runtime/browser/human validation:** Runtime validation passed in the Linux
Cloud acceptance environment; browser/human validation is not required.

The accepted Webcore package lifecycle first delivery slice is complete and
closed for local/operator-provided package operation over an existing Copot
runtime. It does not claim all possible Webcore installation or distribution
capability. Remote discovery/download, signing/trust, channels, automatic
updates, Admin upload, differential packages, downgrade/reverse migration,
Module Package Lifecycle, and destructive rollback/restore remain excluded;
Backup & Recovery remains separate, with implementation, acceptance, and
lifecycle closure complete. Existing-Runtime Webcore Lifecycle Adoption is a
separate prerequisite capability documented in
`docs/30_existing_runtime_webcore_lifecycle_adoption_contract.md`; it does not
reopen this completed WU1–WU7 foundation slice.

#### Deferred Item — DI-PACKAGE-LIFECYCLE-WU7-01

- **Title:** Server-Empty Bootstrap & Package Clean Install
- **Status:** Deferred
- **Detail:** Provide a standalone bootstrap path for a server where Copot
  source/runtime is not yet present, capable of acquiring/receiving a Webcore
  package, validating it, establishing the Copot runtime, and handing off into
  the canonical installation/lifecycle path.
- **Reason:** Official Copot package hosting/release source and a stable
  release-metadata/download contract do not yet exist.
- **Impact:** WU7 and the existing-runtime local-package Webcore lifecycle
  remain accepted. True server-empty package-driven installation is not
  delivered and must not be implied by current closure wording.
- **Revisit trigger:** An official Copot package hosting/release source exists
  with a stable package metadata and download contract.
- **Initial target disposition:** Unscheduled / KEEP DEFERRED


