# COPOT — Governance Refactoring V2.3

Tanggal: 2026-12-20 WIB
Status: PLANNING ACCEPTED — P0 COMPLETE, P1 ACCEPTED, P2 PENDING

## Tujuan
Mengubah model Governance-Driven menjadi Instruction-Driven, Reference-Assisted dengan mempertahankan kontrol, authority, authorization, dan continuity yang relevan.

## Batas pekerjaan
Branch: governance/worknode-amendment.
Baseline P0 terverifikasi: 32c240068efa2f6fbcc80f9a13aaf5f1bc742b00.
User mengizinkan override current governance compliance untuk proses amendment ini. Governance aktif pada main tidak berubah sampai promotion. Branch bekerja independen; tidak diperlukan synchronization berulang dengan main. Development tetap berjalan. workplan.md, docs/devlog.csv, implementation, historical journal dan schema journal berada di luar scope mutasi amendment. Rekonsiliasi terhadap main dilakukan sebelum promotion. Historical amendment dipertahankan.

## P0 — Branch Preparation
COMPLETE / VERIFIED. Branch telah di-fast-forward 11 commit tanpa force ke baseline tersebut; saat verifikasi identik dengan main. Historical amendment dan empat artifact dipertahankan.

## P1 — Functional Boundary
ACCEPTED.
1. Behavioral Control: Project Custom Instruction menjadi pengendali perilaku GPT di bawah explicit User Authority.
2. Operational Guidance: Project Guide menjadi panduan operasional canonical, bukan prerequisite retrieval universal.
3. Canonical Reference: Guide, Registry, Handoff dan Instruction tetap canonical sesuai fungsi.
4. Selective Application: retrieval dan penggunaan berdasarkan objective, context, dependency, uncertainty dan risiko.
5. Authority Preservation: pertahankan keputusan, authorization, accepted contract dan standing authorization yang berlaku.
6. Information Sufficiency & Recovery: partial retrieval cukup jika informasi material dan dependency terpenuhi; gunakan segmented retrieval, metode akses alternatif, atau context canonical terverifikasi yang masih valid. Jika perlu, minta informasi spesifik, klarifikasi atau keputusan kepada user. Bedakan provenance informasi user dari canonical retrieval. Lanjutkan pekerjaan independen. Scoped Fail-Closed hanya untuk tindakan terdampak apabila informasi material yang diperlukan untuk correctness, authorization atau safety tidak dapat diperoleh.
7. Activity Journal Control: pindahkan tanggung jawab evaluasi meaningful events, GPT sebagai journal author, dan standing authorization append, journal-only commit, non-force push ke main serta verification ke Project Custom Instruction. Jangan memperluas scope authorization. Guide mempertahankan kriteria meaningfulness, schema, format, concurrency, validation, historical retrieval, rollover dan migration. Logging dilakukan ketika meaningful event terjadi tanpa menunggu acceptance atau authorization persistence artifact lain.
8. Commit Consolidation without Artificial Delay: gabungkan perubahan terkait yang sudah siap dan tercakup authorization yang sama dalam satu commit jika capability memungkinkan. Termasuk beberapa governance artifact atau beberapa journal entry. Jangan menunda persistence yang sudah diperlukan demi batching. Pertahankan journal-only commit untuk standing authorization logging. PCI memuat prinsip; Guide memuat mekanisme batching, atomic commit, validation dan fallback.

### Locked nomenclature
Project Rule menjadi Project Guide; Variable Rule menjadi Guide; filename copot_project_rule.md menjadi copot_project_guide.md; canonical path governance/copot_project_guide.md. Folder governance dan nama tiga artifact lainnya dipertahankan. Rekonsiliasi active references; historical references tidak ditulis ulang.

## P2 — Project Custom Instruction V2.3
PENDING. Susun exact wording dan diff terhadap V2.2 dengan minimum delta. Pertahankan lima domain A–E. A: selective retrieval, sufficiency, recovery, conditional reporting. B: authority, authorization, continuity. C: commit consolidation tanpa artificial delay. D: logging responsibility dan standing authorization. E: pertahankan communication control. PCI harus cukup mandiri tanpa mandatory retrieval Guide. Review dan acceptance sebelum activation.

## P3 — Canonical Artifact Amendment
P3.1: rename Rule menjadi Guide; sesuaikan fungsi, authority boundary, retrieval, assessment, reporting dan recovery; pertahankan prosedur relevan.
P3.2: Registry; pertahankan variables, configuration dan conventions; rekonsiliasi Guide references.
P3.3: Handoff; relevance-based startup dan continuity recovery; pertahankan struktur dan substansi.
P3.4: Instruction; reference resolution; pertahankan semantic firewall, WorkNode, authorization dan minimum execution delta.
Gabungkan persistence artifact yang siap dan terotorisasi dalam satu commit jika memungkinkan.

## P4 — Consolidated Reconciliation
Rekonsiliasi PCI candidate dan empat artifact. Periksa circular dependency, mandatory retrieval terselubung, obsolete active Rule references, authority conflict, authorization loss atau expansion, journal standing authorization, NRP, acceptance, closure dan continuity. Pertahankan historical provenance.

## P5 — Scenario-Based Design Evaluation
Evaluasi konsistensi desain untuk normal development, new thread, partial/unavailable artifact, Handoff, Agent Instruction, journal logging, authority conflict dan drift. Evaluasi ini bukan klaim validasi perilaku GPT pada interaksi mendatang.

## P6 — Acceptance & Promotion
Review consolidated candidate, user acceptance dan explicit promotion authorization. Rekonsiliasi terhadap current main tanpa menghilangkan development atau journal changes. Rencanakan urutan activation PCI dan promotion branch untuk meminimalkan transient conflict. Verifikasi canonical state dan logging sesuai scope authorization.

## Definition of Done
Desain memungkinkan pekerjaan tanpa mandatory full governance retrieval, dengan authority, authorization, continuity dan akses prosedur canonical tetap terjaga. Promotion dan activation terverifikasi sebelum menyatakan completion.

## Next action
P2: susun candidate PCI V2.3 dan exact diff. Belum ada acceptance candidate, rename artifact, activation atau promotion.
