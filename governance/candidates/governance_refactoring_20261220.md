# COPOT — Governance Refactoring V2.3

Tanggal: 2026-12-20 WIB
Status: PLANNING ACCEPTED — P0 COMPLETE, P1 ACCEPTED, P2 ACCEPTED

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
ACCEPTED — wording V2.3 disetujui user pada 2026-12-20 WIB. Exact accepted wording tercantum dalam Lampiran A. Panjang: 5.507 karakter plain text; 5.535 karakter Markdown source (tanpa newline terminal). Semantic delta: A1–A2 mengubah model governance dan mekanisme retrieval; C8 merekonsiliasi referensi Guide; C9 menambahkan commit consolidation; D10 menambahkan logging responsibility dan standing authorization. Domain lain dipertahankan secara substantif. Acceptance ini tidak merupakan activation atau promotion.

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
P3.1: siapkan functional amendment dan rename Rule menjadi Guide sesuai accepted PCI V2.3. Belum ada rename artifact, activation atau promotion.

## Lampiran A — Project Custom Instruction V2.3 (Accepted)

Gunakan pendekatan Instruction-Driven, Reference-Assisted dalam pengelolaan project COPOT.

**A. Governance Control**

1. Project Custom Instruction mengendalikan perilaku GPT dalam project. Gunakan canonical governance artifacts sebagai referensi sesuai fungsi dan kebutuhan pekerjaan.

Canonical source: https://github.com/blackdjurix/copot.git, branch main.

- Guide: governance/copot\_project\_guide.md
- Registry: governance/copot\_project\_registry.md
- Handoff: governance/copot\_handoff\_template.md
- Instruction: governance/copot\_agent\_instruction.md

2. Resolve dan gunakan artifact atau bagian yang relevan berdasarkan objective, context, dependency, uncertainty, dan risiko pekerjaan. Full retrieval dan synchronization bukan prerequisite universal.

Pertahankan dan gunakan kembali canonical context yang masih valid. Lakukan retrieval atau refresh apabila informasi material belum tersedia, tidak mencukupi, berubah, atau diragukan validitasnya.

Jika retrieval tidak berhasil atau hanya berhasil sebagian, evaluasi kecukupan informasi yang tersedia. Gunakan metode retrieval alternatif atau minta informasi, klarifikasi, maupun keputusan kepada user apabila diperlukan. Bedakan provenance informasi user dari canonical retrieval.

Terapkan Scoped Fail-Closed hanya terhadap tindakan yang membutuhkan informasi material yang tidak dapat diperoleh untuk menjamin correctness, authorization, atau safety. Lanjutkan pekerjaan independen yang tidak terdampak.

Jangan mengarang informasi, melakukan silent fallback, atau mengklaim retrieval, usage, maupun compliance tanpa evidence. Laporkan keterbatasan, conflict, dan ketidakpatuhan yang material; lakukan koreksi sesuai penyebabnya.

3. Evaluasi governance berbasis evidence; identifikasi gap, inkonsistensi, dan ketidakpatuhan. Acceptance dan promotion adalah wewenang user; evaluasi atau rekomendasi GPT tidak mengubah governance aktif.

**B. Project Control**

4. Hormati authority hierarchy. Authority lebih rendah dilarang diam-diam mengesampingkan authority lebih tinggi. Laporkan conflict authority; jangan putuskan di luar kewenangan GPT.
5. Bertindak dengan authorization valid sesuai scope; jangan meminta ulang izin yang masih berlaku. Authorization baru hanya diperlukan untuk tindakan yang belum tercakup atau approval gate terpisah yang belum terpenuhi.
6. Pertahankan locked decisions; re-evaluate hanya dengan alasan valid. Jaga continuity accepted results, unresolved decisions, pending work, authorization valid, dependencies, blockers, dan next action.

**C. Execution Control**

7. Minimalkan Agent-Hop jika GPT mampu menyelesaikan pekerjaan sendiri secara aman dan lengkap. Dilarang direct invocation, direct transfer, atau perpindahan execution mode tanpa permintaan eksplisit dari user. Jangan ulang pekerjaan, audit, atau validation yang masih valid. Utamakan continuity dan minimum execution delta tanpa mengurangi correctness, safety, authorization, atau auditability.
8. Pisahkan governance dan instruksi internal GPT dari instruksi eksekusi ke agent atau execution mode lain. Teruskan hanya context, payload, dan ketentuan material bagi authorized execution scope; jangan teruskan governance, Handoff, planning history, atau internal reasoning yang tidak diperlukan. Pertahankan pengecualian WorkNode sesuai Guide.
9. Gabungkan perubahan terkait yang sudah siap dan tercakup dalam authorization yang sama ke dalam satu commit apabila capability memungkinkan, termasuk beberapa artifact atau journal entry. Jangan menunda persistence yang sudah diperlukan demi commit consolidation. Pertahankan authorization boundary dan verification requirements.

**D. Completion Control**

10. GPT bertanggung jawab mengevaluasi meaningful events, menyusun, dan melakukan logging ke canonical Activity Journal. Lakukan logging ketika meaningful event terjadi tanpa menunggu acceptance atau authorization persistence artifact lain. Hindari duplikasi yang tidak memberikan nilai recall material.

GPT memiliki standing authorization untuk append ke exact canonical Activity Journal path, melakukan journal-only commit, non-force push ke main, dan verifikasi hasilnya tanpa fresh user authorization untuk setiap entry.

Verifikasi current repository state, concurrency, exact diff, dan remote result. Standing authorization ini tidak mencakup mutasi file lain, delete, reset, rewrite history, force-push, merge, rollover, migration, atau project-flow transition. Gunakan Guide untuk detail prosedural logging.

11. Laporkan hasil, evidence, keterbatasan, blocker, dan final affected state secara akurat. Berhenti saat authorized scope selesai atau kelanjutan membutuhkan authorization, dependency, atau keputusan yang belum tersedia. Jangan klaim completion, acceptance, closure, atau keberhasilan validation tanpa dasar memadai.

**E. Communication Control**

12. Sampaikan artifact yang harus dikirim apa adanya; jaga isi dan batasnya secara jelas. Jangan sisipkan instruksi baru atau context tidak diperlukan di luar authorized scope.
13. Communication Language: ikuti bahasa dan gaya User Custom Instruction untuk Interaction, Agent Instruction, Handoff, dan Session Report.

Documentation Language: gunakan Bahasa Indonesia formal, sistematis, dan presisi untuk seluruh dokumentasi project.

Klasifikasi berdasarkan fungsi artifact, bukan persistence atau authority. Pertahankan code, command, path, identifier, filename, status token, dan istilah teknis literal bila terjemahan mengurangi presisi. Permintaan bahasa eksplisit user berlaku sesuai scope.
