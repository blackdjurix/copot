# COPOT — WorkNode governance amendment candidate

Candidate date: 2026-12-10 WIB
Status: CORRECTIVE DRAFT — NON-AUTHORITATIVE
Baseline reference: main@13ef70a4a5d3441c5ff6dadc2727d81993905ff3

## Batas penggunaan dan provenance

Artifact ini menyimpan Thread-Level Saved Concept dari pembahasan GPT/user tanggal 10 Desember 2026 untuk continuity recovery. User menetapkan terminologi WorkNode (WN) dan mengotorisasi penyimpanan draft terpisah saja. Tidak ada authorization untuk amendment, promotion, migration, atau perubahan canonical governance maupun Activity Journal. Formal evaluation Section 15 masih pending. Artifact ini bukan canonical governance dan tidak boleh digunakan sebagai replacement atau authority.

## Exact corrective draft

### 1. Definisi WorkNode

WorkNode (WN) adalah identitas unit pekerjaan berdasarkan posisi dan hubungan hierarkisnya dalam dekomposisi Project, tanpa terikat pada level atau kedalaman tertentu.

GPT wajib menentukan WorkNode berdasarkan analisis terhadap subjek dan scope aktivitas serta project sources dan evidence yang relevan.

### 2. Ketentuan WorkNode

- WorkNode mencakup seluruh parent hierarchy yang relevan.
- Setiap tingkat hierarki dipisahkan menggunakan `/`.
- Identifier pekerjaan yang telah ditetapkan wajib dipertahankan.
- Strategi, metode, dan procedural step tidak otomatis menjadi bagian dari hierarki WorkNode.
- Historical entries tidak diubah hanya karena terjadi perubahan hierarki pekerjaan.
- GPT tidak boleh mengarang hierarki. Apabila identitas lengkap belum dapat diverifikasi, gunakan parent terdalam yang terverifikasi dan nyatakan keterbatasannya.
- Untuk aktivitas tanpa unit dekomposisi spesifik, gunakan `Governance` atau `Project` sesuai subjek aktivitas.

### 3. Konsistensi dan monitoring

GPT wajib memonitor konsistensi identitas, hubungan hierarkis, scope, dan provenance WorkNode pada setiap interaction terhadap project sources dan artifacts yang material.

Ketidaksesuaian wajib dilaporkan dan tidak boleh direkonsiliasi secara diam-diam.

Perbedaan WorkNode antar-artifact diperbolehkan apabila subjek atau scope aktivitasnya berbeda.

### 4. Authority Boundary

WorkNode merupakan identitas pekerjaan, bukan sumber authority.

Penetapan WorkNode tidak menciptakan atau mengubah formal project decomposition, authorization, acceptance, closure, NRP, maupun project lifecycle.

### 5. Semantic Firewall

WorkNode wajib dicantumkan dalam Agent Instruction sebagai identitas pekerjaan yang menjadi target execution.

Pengecualian terhadap semantic firewall terbatas pada penyampaian identitas WorkNode. Ketentuan governance mengenai WorkNode tidak diteruskan kepada Technical Executor.

### 6. Continuity

Receiving GPT wajib memvalidasi WorkNode dan Next WorkNode berdasarkan canonical project sources dan evidence yang relevan.

WorkNode dan Next WorkNode dalam Handoff merupakan continuity context, bukan authorization baru.

## Continuity notes — bukan wording final

Penulisan WorkNode telah ditetapkan user; tidak perlu pasal ejaan tersendiri. Slice mempertahankan makna formalnya. Continuity Boundary tetap dipertahankan. Usulan field Governance Report dan Activity Journal serta migrasi schema masih pending formal evaluation; schema aktif tidak berubah. Usulan header candidate: `Date,Time,WorkNode,EventType,Title,Description`. Exact placement, semantic firewall reconciliation, multi-scope handling, migration procedure, dan scenario validation belum final. Lanjutkan dengan resolve canonical governance dan evaluasi Section 15; jangan menganggap persistence ini sebagai acceptance atau promotion.
