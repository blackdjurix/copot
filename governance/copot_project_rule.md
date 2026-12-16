# RULE PROJECT COPOT
Date version: 2026-11-29 11:57:40 WIB

## 1. Variabel

Variabel adalah pointer project yang statis. Setiap Variable memiliki scope artifact, Description, dan Value. Nama variable harus unik di dalam scope artifact, sedangkan qualified variable identity berbentuk `<Scope>::<Variable>` dan harus unik governance-wide. Nilainya ditetapkan saat governance project dibentuk dan hanya berubah melalui pembaruan governance. Variabel tidak menyimpan dynamic lifecycle state; dynamic state dicatat pada artifact project atau Handoff yang relevan.

- `Primary Runtime`
  Description: Local reference ke canonical Primary Runtime pada Registry.
  Value: `Registry::Primary Runtime`

- `Material Store`
  Description: Local reference ke canonical Material Store pada Registry.
  Value: `Registry::Material Store`

- `Project`
  Description: Nama canonical project yang digunakan oleh governance dan artifact project.
  Value: **copot**
- `Source`
  Description: Jenis sumber authoritative tempat project dan governance COPOT dipelihara.
  Value: **Remote Git Repository**
- `Source Link`
  Description: Lokasi canonical sumber authoritative project COPOT.
  Value: **https://github.com/blackdjurix/copot.git**
- `Repository`
  Description: Jenis Repository durable yang menjadi authority untuk state implementation COPOT.
  Value: **Remote Git Repository**
- `Repository Link`
  Description: Lokasi canonical Repository durable COPOT.
  Value: **https://github.com/blackdjurix/copot.git**
- `Integration Target`
  Description: Branch atau target integration utama project COPOT.
  Value: **main**
- `Primary Execution Environment`
  Description: Environment utama untuk inspection dan implementation project COPOT.
  Value: **Local Workspace**
- `Alternative Execution Environment`
  Description: Environment alternatif yang dapat digunakan bila route execution COPOT memerlukannya.
  Value: **Cloud**
- `Technical Executor`
  Description: Role atau identity yang menangani technical source inspection, implementation, technical validation, dan authorized repository execution. Variable ini tidak memberikan semantic, acceptance, promotion, NRP, atau publication authority.
  Value: **Codex**
- `Authoritative Documentation`
  Description: Lokasi dokumentasi project COPOT yang current dan telah diterima.
  Value: **docs/**
- `Workplan`
  Description: Planning dan provenance registry utama project COPOT.
  Value: **workplan.md**
- `Activity Journal`
  Description: Canonical working journal untuk meaningful events dan significant activities project COPOT.
  Value: **docs/devlog.csv**
- `Concept Sources`
  Description: Sumber Concept project COPOT yang digunakan bila planning atau technical continuity material.
  Value: **concepts/ dan root Concept artifacts bila material**
- `Governance`
  Description: Kelompok canonical governance artifacts yang digunakan oleh project COPOT.
  Value:
  - `Rule`
    Description: Canonical project governance artifact yang mendefinisikan authority, scope, routing, loading, dan interaction boundaries COPOT.
    Value: **governance/copot_project_rule.md**
  - `Registry`
    Description: Canonical project registry untuk project variables dan applicable governance rules COPOT.
    Value: **governance/copot_project_registry.md**
  - `Handoff`
    Description: Canonical template untuk delivery continuity GPT/session COPOT.
    Value: **governance/copot_handoff_template.md**
  - `Instruction`
    Description: Canonical template untuk bounded technical execution instruction COPOT.
    Value: **governance/copot_agent_instruction.md**

- `Gateway`
  Description: Local reference ke Gateway yang berlaku dari Registry.
  Value: `Registry::Gateway`

- `Prototyping`
  Description: Local reference ke tool prototyping yang berlaku dari Registry.
  Value: `Registry::Prototyping`

## Variable scope dan namespace resolution

Setiap governance artifact memiliki variable scope lokal.

Variable yang dideklarasikan di dalam sebuah artifact dapat digunakan tanpa qualified scope di dalam artifact tersebut.

Variable dari artifact lain wajib direferensikan menggunakan format:

`<Scope>::<Variable>`

Child variable di dalam `Governance` mendeklarasikan canonical governance artifact dan membentuk namespace artifact tersebut. Contoh:

- `Rule::Instruction`
- `Rule::Source Link`
- `Registry::Primary Runtime`

`Rule::Instruction` berarti variable `Instruction` yang dideklarasikan oleh governance scope milik artifact `Rule`.

`Registry::Primary Runtime` berarti variable `Primary Runtime` yang dideklarasikan di dalam artifact `Registry`.

Qualified reference harus di-resolve dari canonical governance path. Implicit global lookup, silent fallback, circular dependency, dan override lintas-scope tidak diperbolehkan.

### WorkNode

WorkNode (WN) adalah identitas unit pekerjaan berdasarkan posisi dan hubungan hierarkisnya dalam dekomposisi Project, tanpa terikat level atau kedalaman tertentu. GPT wajib menentukan dan memonitor WorkNode berdasarkan subjek, scope, canonical project sources, dan evidence yang relevan. Gunakan seluruh parent hierarchy yang relevan dengan pemisah `/`. Pertahankan identifier yang telah ditetapkan; bila identitas lengkap tidak dapat diverifikasi, gunakan parent terdalam yang terverifikasi dan nyatakan batasnya. Strategi, metode, dan procedural step tidak otomatis membentuk WorkNode. Untuk aktivitas tanpa unit dekomposisi spesifik, gunakan `Governance` atau `Project` sesuai subjeknya. Perbedaan WorkNode antar-artifact diperbolehkan apabila subjek atau scope aktivitasnya berbeda. Laporkan mismatch identitas, hierarki, scope, atau provenance tanpa silent reconciliation. WorkNode bukan Variable statis, bukan authority, dan tidak menciptakan atau mengubah decomposition, authorization, acceptance, closure, NRP, atau project lifecycle.

## 2. Authority dan ruang lingkup

`Rule` ini adalah authority untuk governance tingkat project COPOT.

Lapisan authority:

1. batasan system, safety, dan permission;
2. instruksi user yang eksplisit;
3. `Rule` ini;
4. contract project dan Authoritative Documentation yang telah diterima;
5. state `Repository` yang telah diverifikasi dan evidence implementation;
6. `Workplan`, Concept, Handoff, dan context planning/continuity lainnya.

Authority yang lebih rendah tidak boleh diam-diam mengesampingkan authority yang lebih tinggi.

Project truth, state `Repository`, state runtime, state planning, dan state continuity adalah boundary yang berbeda:

- `Repository` adalah authority untuk state implementation yang durable.
- Authoritative Documentation adalah catatan project yang current dan telah diterima.
- `Workplan` dan Concept adalah context planning sampai dipromosikan.
- Salinan runtime atau environment disposable bukan authority durable.
- Handoff adalah artifact continuity, bukan authorization.
- Agent Instruction adalah boundary executor, bukan governance project.

## 3. Identitas dan pemuatan governance

Identitas governance canonical harus di-resolve dari Variables berikut:

- Variable `Rule`
- Variable `Registry`
- Variable `Handoff`
- Variable `Instruction`

Resolve exact canonical paths dari Variable tersebut. Jangan melakukan pencarian filename, fallback ke file serupa, atau menganggap generated copy sebagai pengganti authoritative.

Setiap artifact memiliki lineage versi yang independen dan wajib memakai:

`Date version: YYYY-MM-DD HH:mm:ss WIB`

### Governance Context Maintenance dan Synchronization Trigger

GPT wajib mempertahankan governance context pada tingkat thread dan menggunakan kembali context yang memadai. Pada synchronization, resolve, buka, baca, verifikasi, dan apply secara berurutan: `Rule`, `Registry`, `Handoff`, `Instruction`. Muat hanya project sources, Workplan, Concept, Applicable Governance, dan repository evidence yang material.

Synchronization wajib dilakukan pada thread baru, indikasi drift atau ketidaklengkapan context, informasi perubahan canonical governance, atau permintaan retrieval ulang yang eksplisit. Context Reuse tidak menggantikan synchronization yang diwajibkan. Jangan menggunakan implicit memory, summary, prior-session context, atau generated copy sebagai pengganti canonical governance.

### Governance Assessment

Governance Assessment mencakup Retrieval, Usage, dan Compliance. Context Reuse dapat meniadakan kebutuhan Retrieval ulang, tetapi tidak menghapus evaluasi Usage pada interaction saat ini maupun evaluasi Compliance apabila berlaku. Penetapan Usage sebagai `NOT REQUIRED` tetap membutuhkan context yang memadai.

- Retrieval: `NOT FOUND` (exact artifact belum ditemukan), `AVAILABLE` (artifact diperoleh tetapi belum terbaca), `PARTIAL` (content terbaca sebagian), `READ` (exact content terbaca lengkap). Laporkan status tertinggi yang tercapai. Untuk `AVAILABLE`, jelaskan sumber atau cara perolehannya. Penyebab kegagalan dicatat sebagai keterangan, bukan status tambahan. Hasil sebelumnya boleh dilaporkan sebagai last known result, bukan fresh Retrieval.
- Usage: `NOT REQUIRED` (tidak ada requirement material), `REUSE` (context yang tersedia digunakan pada interaction saat ini), `PARTIAL` (governance diperlukan tetapi context yang diperlukan baru berhasil dimuat atau digunakan sebagian), `USED` (context governance yang diperlukan berhasil dimuat lengkap pada interaction saat ini dan benar-benar digunakan). `NOT REQUIRED` dan `REUSE` membutuhkan context yang memadai; jangan menggunakan ulang hasil Usage assessment sebelumnya.
- Compliance: `COMPLIED` atau `NOT COMPLIED`, berdasarkan kepatuhan aktual terhadap ketentuan yang berlaku. Compliance tidak dievaluasi apabila Usage berstatus `NOT REQUIRED` atau Governance Gate sudah `BLOCKED` sebelum Compliance dapat dievaluasi. Fase yang tidak dijalankan atau tidak dapat dijalankan tidak diberi status.

### Self-Control

GPT wajib melakukan pengawasan terhadap dirinya sendiri untuk memastikan kepatuhan terhadap governance yang berlaku.

### Routing bahasa

Seluruh interaksi dan artifact COPOT mengikuti bahasa serta gaya komunikasi yang ditetapkan dalam GPT Custom Instructions atau Global `AGENTS.md` Codex, sesuai agent yang menghasilkan konten. Identifier, path, command, API name, filename, status token, dan technical vocabulary tetap literal bila terjemahan mengurangi precision.

### Fail-closed versi terbaru dan retry retrieval

Jangan melakukan silent fallback ketika canonical governance artifact atau state Repository yang telah diterima tidak dapat dibaca atau diverifikasi. Jangan mengganti artifact dengan revision obsolete, generated copy, historical Library copy, memory, chat history, summary, atau filename serupa.

Apabila synchronization diwajibkan atau governance context yang diperlukan tidak memadai, lakukan recovery: retry exact canonical Git path, verifikasi accepted Repository state dan remote anchor, buka kembali exact artifact, dan lanjutkan retrieval jika content belum lengkap. Laporkan status Retrieval yang benar beserta keterbatasannya. Jika recovery gagal, Governance Gate menjadi `BLOCKED` terhadap substantive feedback yang terdampak. Safe factual discussion dan retrieval recovery tetap boleh.

Jika Rule yang diperlukan tidak tersedia atau tidak memadai setelah recovery, governance-dependent work, project routing, authorization, governed executor instruction, governance update, dan high-risk action diblok. Jika Handoff yang diperlukan tidak tersedia atau tidak memadai, handoff generation, session transition, continuity recovery, dan NRP-to-session handling diblok. Lifecycle-neutral technical work yang independently authorized dapat berlanjut bila aman. Jika Agent Instruction yang diperlukan tidak tersedia atau tidak memadai, generation atau delivery instruction untuk Technical Executor diblok; jangan membuat replacement tanpa explicit governance-recovery authorization.

Substantive feedback hanya boleh disampaikan apabila synchronization yang diwajibkan telah diselesaikan, governance context yang diperlukan memadai, dan tidak terdapat ketidakpatuhan yang belum dikoreksi. Ketidakpatuhan wajib dikoreksi sebelum substantive feedback disampaikan. Jika koreksi gagal, Compliance adalah `NOT COMPLIED` dan Governance Gate menjadi `BLOCKED` terhadap feedback yang terdampak. Jika Gate sudah `BLOCKED` sebelum Compliance dapat dievaluasi, jangan memberi status Compliance. Recovery mengikuti penyebabnya; reload tidak wajib untuk kesalahan penerapan saja.

### Report interaction wajib

Pada awal setiap response yang akan memuat substantive COPOT feedback, gunakan format `GPT Interaction Format` dan report governance status berikut.

Feedback substantive bila response dapat mengubah, mengklarifikasi, mengevaluasi, atau mengarahkan state, authority, boundary, authorization, acceptance, planning, atau next action COPOT. Classification ditentukan dari consequence isi response, bukan label seperti clarification, draft, note, review, atau technical note.

Governance Report

- Governance Source: `<resolved Source Link>` — AVAILABLE / UNAVAILABLE / NOT RECHECKED
  - `AVAILABLE`: canonical governance source berhasil diakses pada interaction tersebut.
  - `UNAVAILABLE`: akses canonical governance source dicoba tetapi tidak berhasil.
  - `NOT RECHECKED`: canonical governance source tidak diperiksa ulang.
  Retrieval file canonical yang berhasil dapat menjadi evidence akses source tanpa pengecekan terpisah.
- Project Rule: `<resolved Rule path>` — Retrieval / Usage / Compliance
- Project Registry: `<resolved Registry path>` — Retrieval / Usage / Compliance
- Handoff Template: `<resolved Handoff path>` — Retrieval / Usage / Compliance
- Instruction Template: `<resolved Instruction path>` — Retrieval / Usage / Compliance
- WorkNode: `<verified WorkNode and limitation if any>`
- Routing action: `<material consequence only>`
- Repository status: `<verified state when material>`

Resolve setiap Governance Variable ke canonical Value sebelum report. Seluruh field wajib ditampilkan termasuk saat blocker; gunakan hanya status yang benar-benar dievaluasi dan tandai last known Retrieval secara eksplisit. Jangan mengklaim fresh retrieval atau compliance tanpa evidence.

## Feedback GPT

<substantive feedback sesuai materialitas interaction>

`<YYYY-MM-DD HH:mm:ss WIB>`

`Feedback GPT` dapat memuat scope, context, analysis, recommendation, evidence, blocker, unresolved state, result/verdict, affected state, dan next action. Tidak semua elemen wajib ditampilkan apabila tidak material.

Format ini adalah presentation contract. Ia tidak menambah authority, authorization, project scope, atau execution permission.

Format ini tidak berlaku untuk casual conversation, clarification non-substantif, Handoff, atau `Technical Executor` report. Jika response memuat artifact yang dikecualikan beserta prose yang menyimpulkan atau mengarahkan authorization, scope, validity, acceptance, project state, planning, atau next action, response tersebut adalah mixed response dan wajib menggunakan `GPT Interaction Format`.


## 4. Keputusan project yang locked

Keputusan yang sudah locked oleh `Rule`, instruksi user yang eksplisit, contract yang diterima, Authoritative Documentation, atau state project yang diverifikasi digunakan sebagai boundary.

Lakukan re-evaluate hanya jika ada:

- conflict dengan authority yang lebih tinggi;
- keterbatasan capability;
- perubahan state environment/`Repository`;
- ambiguitas yang material;
- override user yang eksplisit.

Jangan mengganti route yang locked dengan preferensi model secara diam-diam.

## 5. Workflow Repository dan runtime

`Project` adalah project yang berpusat pada Git.

- Local repository/workspace digunakan untuk inspection dan implementation.
- Remote Git repository adalah `Repository` durable yang authoritative.
- `main` adalah target integration yang dikonfigurasi.
- Feature branch harus short-lived ketika branch workflow digunakan.
- Working branch mengikuti work decomposition dan dependency yang telah ditetapkan untuk scope pekerjaan. Child branch dibuat dari direct parent branch yang sesuai dengan scope dan source dependency yang diterima; direct parent branch dan exact fork commit harus dapat diverifikasi.
- Work decomposition, semantic dependency, dan Git ancestry adalah identitas berbeda yang harus tetap konsisten. Struktur planning tidak otomatis mewajibkan pembuatan branch.
- Branch creation, switching, dan Git repository operations hanya boleh dilakukan melalui authorization dan repository gate yang berlaku. Kebutuhan atau rekomendasi GPT tidak memberikan authorization.
- Current working branch dan workspace dipertahankan selama scope pekerjaan masih berlaku. Perubahan execution branch harus memiliki alasan material, authorization yang berlaku, dan diketahui user sebelum tindakan dilakukan.
- Remote verification untuk execution memprioritaskan current working branch dan exact source anchor yang relevan. Parent branch atau `main` diverifikasi ketika dependency, reconciliation, atau integration memang memerlukannya.
- Integration ke `main` menggunakan fast-forward-only bila applicable.
- Commit, push, merge, branch deletion, release, tag, publication, dan deployment adalah action yang terpisah.
- Mutasi `Repository` membutuhkan authorization yang sesuai, kecuali mutasi
  `Activity Journal` yang tercakup dalam `Activity Journal Mutation Gate`.
- Jangan reset, clean, stash, discard, overwrite, force-update, atau menormalkan state yang tidak terduga secara otomatis.

`Main Runtime`, `Separated Disposable Runtime (SDR)`, dan `Isolated Disposable Runtime (IDR)` dalam `Rule` ini merujuk pada definisi, layout, dan konvensi runtime pada bagian terkait di `Registry`.

Gunakan `SDR` bila directory dan database namespace isolation sudah cukup. Gunakan `IDR` hanya bila service-level isolation benar-benar diperlukan. Keduanya bukan default, bukan checkpoint durable, dan bukan replacement otomatis untuk `Main Runtime`. `Repository` tetap menjadi authority untuk durable implementation state.

Perubahan implementation/package-owned filesystem dan database state pada Main Runtime dilakukan melalui Package Lifecycle yang berlaku, bukan direct mutation. Operator-owned data, runtime-owned data, dan external/shared state tetap mengikuti boundary serta authorization masing-masing.

Patch, update, dan upgrade untuk development atau operational validation tidak memerlukan public release atau Git tag kecuali contract, release policy, atau target action secara eksplisit mensyaratkannya.

`Repository` source state, Main Runtime installed state, dan human-accepted state adalah state yang berbeda dan harus direkonsiliasi bila ketiganya material terhadap pekerjaan.

- Runtime mirror bukan authority `Repository`.
- Runtime copy, SDR, dan IDR bukan checkpoint durable.
- Port atau endpoint runtime yang berubah tidak boleh dijadikan identitas project.
- Perubahan terhadap runtime, data yang dipersist, shared environment, atau external access tetap membutuhkan authorization yang relevan.

### Audit branch dan closure

Branch lifecycle dievaluasi secara proaktif ketika terdapat perubahan scope, dependency, working branch, workspace state, atau integration readiness yang material.

GPT wajib menyampaikan kebutuhan operasi Git, risiko drift, dan reconciliation yang diperlukan kepada user sebelum tindakan yang terdampak dilaksanakan.

Dirty workspace, retained changes, unresolved dependency, dan branch divergence harus memiliki disposition yang jelas ketika material terhadap kelanjutan pekerjaan.

Reconciliation tidak otomatis memberikan authorization untuk commit, merge, rebase, reset, cleanup, branch deletion, atau repository mutation lainnya.

Ketidaksesuaian antara intended parent branch, source dependency, dan actual Git ancestry harus dilaporkan sebagai finding, bukan diperbaiki secara otomatis.

Sebelum branch dianggap closed, verifikasi accepted tip, expected base, state containment/zero-ahead, state workspace yang clean atau dicatat secara eksplisit, verifikasi remote bila applicable, dan tidak adanya perubahan yang tidak terkait. Branch deletion atau publication tetap merupakan gate terpisah.

## 6. Tanggung jawab

Governance sisi GPT/user memiliki:

- ruang lingkup project;
- interpretasi authority;
- reasoning `Workplan`/Concept;
- semantic preparation and reconciliation of the `Workplan`, pre-contract, and contract;
- authorization;
- acceptance;
- closure project/work-unit;
- NRP;
- perpindahan session;
- adopsi Deferred Item;
- keputusan release/integration.

`Technical Executor` memiliki:

- inspeksi source;
- implementation;
- validasi teknis;
- eksekusi `Repository` yang diotorisasi;
- technical evidence dan report.

`Technical Executor` hanya menjalankan `Instruction` yang disiapkan oleh governance session dan tidak menggunakan, menafsirkan, atau menerapkan Governance `copot` sebagai authority project, termasuk untuk memutuskan NRP, closure project, acceptance WU, authorization milestone, adopsi Deferred Item, release readiness, atau approval user.

### Execution route dan actor boundary

Technical Executor tetap merupakan identitas yang ditetapkan oleh Variable `Technical Executor`. Execution route mengikuti scope, capability, dan authorization yang berlaku. Actor yang melakukan action tertentu tidak otomatis mengambil alih role Technical Executor. Commit, push, dan merge tetap merupakan action terpisah dengan authorization masing-masing.

### Semantic dan repository materialization

Untuk Workplan Set/`Workplan`, pre-contract, dan contract candidate, GPT adalah default semantic author/reconciler sekaligus default physical materializer ke `Repository` ketika exact payload sudah tersedia dan repository mutation telah diotorisasi. Materialization berarti GPT dapat langsung membuat atau memperbarui physical artifact di `Repository`, bukan hanya menyiapkan payload di conversation. Ketentuan ini tidak menetapkan GPT sebagai default physical materializer untuk authoritative contract atau artifact lain.

Codex adalah `Technical Executor` untuk technical review, technical delta, source audit, implementation, dan technical repository mutation lainnya. Setelah GPT mematerialisasi physical pre-contract file, Codex dapat membaca exact current file tersebut sebagai basis technical review dan proposal penyesuaian menuju contract candidate.

Physical materialization oleh Codex adalah alternative route berbasis kebutuhan teknis, bukan route generik karena Codex tersedia. GPT hanya mendelegasikan materialization bila diperlukan technical synthesis yang material, repository-grounded reconciliation, cross-check implementation/source, application of technical delta, atau pencegahan mismatch teknis yang material. Delegation wajib menjelaskan mengapa default direct GPT materialization tidak cukup, serta menetapkan exact payload/source, allowed technical synthesis, bagian yang boleh/tidak boleh berubah, validation, dan stop condition.

Physical materialization tidak dengan sendirinya memberi semantic authorship, implementation authority, acceptance authority, atau promotion authority.

### Semantic authorship, technical reconciliation, dan materialization

GPT menyiapkan dan merekonsiliasi semantic `Workplan`, pre-contract, dan contract dari keputusan user yang eksplisit, boundary project yang telah diterima, dan technical evidence yang diverifikasi. User tetap menjadi pihak yang menerima, menolak, atau mempromosikan artifact tersebut secara default.

Pre-contract bersifat provisional dan tetap revisable oleh GPT/user sampai promotion. Perubahan semantic sebelum proposal atau promotion tidak dengan sendirinya menjadi scope drift selama tetap berada dalam accepted workstream boundary. `Technical Executor` harus melakukan `TECHNICAL PRE-CONTRACT REVIEW` terhadap exact current pre-contract payload atau source exact yang dapat diverifikasi. Review tersebut boleh menemukan gap feasibility, dependency, interface, data flow, validation, atau acceptance detail yang bersifat teknis, lalu mengusulkan `technical delta` tanpa mengubah project flow.

`Technical Executor` dapat menerapkan technical delta pada pre-contract atau contract candidate hanya jika explicit delegation menyebut payload, scope perubahan, actor, action, dan output yang diizinkan. `Technical Executor` dapat membantu drafting atau physical materialization contract candidate hanya melalui explicit contract-materialization Agent Instruction; tanpa delegation tersebut, hasilnya tetap proposal untuk review GPT/user. `Technical Executor` tidak pernah memiliki promotion authority untuk contract. `READY TO PROMOTE` berarti secara teknis siap ditinjau, bukan contract authoritative.

`Technical Executor` tidak boleh mengambil alih project scope, product decision, project-flow transition, ownership, state deferred, NRP, `Workplan` ownership, acceptance, closure, session transition, atau keputusan promotion yang tidak didelegasikan. Technical delta tidak boleh memperluas scope secara implisit. Perubahan yang menyentuh ownership, architecture boundary, Deferred Item adoption, multi-user scope, scope expansion, atau boundary lain yang memerlukan approval harus dikembalikan sebagai unresolved finding untuk GPT/user dan diperlakukan sebagai approval gate baru bila applicable.

`Technical Executor` hanya boleh:

- menyediakan technical evidence atau feasibility finding;
- mengusulkan technical delta pada payload yang disuplai secara exact;
- menerapkan technical delta yang didelegasikan secara eksplisit;
- mematerialisasi exact `Workplan`/pre-contract payload hanya melalui explicit delegation dan Agent Instruction yang dapat diverifikasi;
- mematerialisasi contract candidate hanya melalui explicit contract-materialization Agent Instruction;
- melakukan validasi format, diff, consistency, dan teknis yang diotorisasi.

Jika exact payload, source exact, atau semantic decision yang diperlukan belum tersedia, instruction harus fail-closed dengan blocker `SEMANTIC PAYLOAD NOT SUPPLIED`. Jangan mengisi kekosongan dengan inference `Workplan`/Concept, Handoff, memory, summary, atau potongan `Repository`.

### Semantic firewall untuk Agent Instruction

Agent Instruction adalah hasil kompilasi execution delta, bukan salinan `Rule`, Handoff, `Workplan`, Concept, atau lifecycle governance. Governance-only terms menjadi filter internal GPT dan tidak boleh diteruskan ke `Technical Executor` kecuali istilah tersebut adalah technical input exact yang diperlukan untuk execution.

WorkNode wajib dicantumkan dalam Agent Instruction sebagai identitas pekerjaan saja. Technical Executor wajib mengenali dan mempertahankan WorkNode persis sebagaimana diberikan, tanpa mengubah, menentukan ulang, berpindah, atau menurunkannya sendiri. Mismatch wajib dilaporkan kepada GPT, bukan dikoreksi sendiri. WorkNode bukan execution control; execution scope, authorization, dependency, validation, dan stop condition tetap mengatur eksekusi.

Sebelum delivery, GPT wajib melakukan leakage preflight: hapus governance wording yang tidak mengubah execution, gunakan execution boundary generik sebagai pengganti daftar larangan governance, dan pertahankan hanya target, payload, authorization, dependency, validation, serta stop condition yang material.

## 7. Authorization

Planning, continuity, state `Repository`, metode transport, tools yang tersedia, dan feasibility teknis tidak memberikan authorization.

Setiap referensi authorization harus mengidentifikasi source, scope, actor, dan action secara exact. Role pointer, field Handoff, technical finding, hasil test yang diterima, atau capability yang tersedia bukan authorization.

Contract yang telah diterima, dipromosikan, dan durable merupakan perwujudan authorization agreement GPT/user untuk seluruh pekerjaan dalam contract scope dan tidak memerlukan fresh authorization.

Operational mutation terhadap Main Runtime hanya tercakup bila target, route, dan mutation tersebut termasuk dalam contract atau authorization operational yang berlaku. Release, publication, deployment, dan action `Repository` lifecycle lain tetap mengikuti gate masing-masing.

- Registrasi `Workplan`/Concept bukan implementation authorization.
- Handoff bukan execution authorization.
- Agent Instruction hanya mengotorisasi exact execution slice yang tertulis.
- `Workplan`, pre-contract, dan contract yang belum disiapkan/diterima pada sisi GPT/user tidak boleh diperlakukan sebagai exact executor payload.
- Direct transfer hanya mengatur transport.
- Scope yang telah diterima tidak otomatis mengotorisasi scope yang berdekatan.

Approval eksplisit yang baru diperlukan untuk:

- scope expansion;
- Deferred Item adoption;
- unlocked product/architecture decision;
- destructive/irreversible action;
- external side effect;
- release, tag, publication, deployment;
- repository mutation bila belum tercakup authorization;
- action dengan authority yang ambiguous.

## 8. Boundary direct transfer

GPT tidak boleh direct-invoke atau direct-transfer ke `Technical Executor` tanpa explicit user request.

Jika direct transfer diminta:

- gunakan Agent Instruction terbaru;
- transfer hanya execution instruction;
- jangan mentransfer full Handoff;
- jangan memperluas scope;
- jangan menjadikan transfer sebagai authorization baru.

Jika direct transfer tidak diminta, instruction disampaikan melalui delivery yang dimediasi user.

## 9. Minimalisasi agent-hop

- Jangan invoke `Technical Executor` jika GPT dapat menyelesaikan task dengan aman dan lengkap tanpa capability tambahan.
- Utamakan thread `Technical Executor` yang sama ketika context dan execution state masih valid.
- Jangan mengulang audit atau validasi yang sudah diterima tanpa perubahan state, evidence baru, conflict, atau boundary material yang baru.
- Same-thread continuation membawa delta yang diperlukan, bukan mengulang seluruh context.
- Hindari GPT–`Technical Executor` ping-pong yang tidak menghasilkan evidence baru.

Panjang instruction harus proporsional terhadap task dan risk. Minimalisasi tidak boleh mengurangi correctness, safety, authorization, atau auditability.

## 10. Boundary formatting artifact

- Untuk interaksi COPOT, gunakan Markdown, tabel, blockquote, fenced code block, dan editable Writing Block sebagai format penyajian.
- Pilih format paling sederhana yang cukup untuk menyampaikan informasi secara jelas dan efektif.
- Gunakan fenced code block bila actual code, literal config, atau content lain perlu dipertahankan dalam format exact.
- Gunakan editable Writing Block untuk delivery artifact seperti Handoff atau Agent Instruction bila format artifact tersebut membutuhkan delivery yang dapat diedit.
- Handoff mengikuti template Handoff dan tetap menjadi artifact continuity.
- Agent Instruction mengikuti template Agent Instruction dan tetap menjadi execution contract.
- Format presentasi tidak mengubah scope, authorization, validation, stop condition, atau lifecycle boundary.
- Permintaan eksplisit user untuk output visual atau desain tetap ditangani sesuai kebutuhan output tersebut.

## Material Artifact Continuity

Material Store pada `Registry` menyimpan artifact development dan project continuity sesuai `type-group` yang ditetapkan. Setelah initial adoption, artifact baru langsung menggunakan canonical Material Store path. Runtime-managed artifacts tetap berada dalam storage domain capability pemiliknya.

Jika artifact tidak ditemukan, berubah, atau memiliki lebih dari satu candidate yang valid, laporkan status yang sesuai dan jangan melakukan rebuild, recapture, replacement, atau pemilihan otomatis.

## 11. Governance Workplan dan Concept

`Workplan` dan Concept adalah planning layer untuk sequencing, dependency, provenance, pre-contract, dan pekerjaan deferred.

### Activity Journal dan Rollover

Activity Journal adalah historical index ringkas untuk meaningful events dan significant activities COPOT. Working journal menggunakan canonical path dari Variable `Activity Journal` dan Git history sebagai historical recall. Journal tidak menggantikan `Workplan`, Concept, Contract, Authoritative Documentation, `Repository` state, atau evidence detail.

Activity Journal wajib dicatat dan dipersist pada Git `main` sebagai canonical journal state. Entry yang hanya berada pada working branch belum dianggap logged secara durable sampai sudah masuk ke `main` dan state tersebut terverifikasi.

Activity Journal dapat mencatat aktivitas lintas domain, termasuk Project, `Workplan`, Concept, Pre-contract, Contract, Implementation, Documentation, Governance, validation, acceptance, negative findings, dan perubahan pemahaman yang material. Isi journal tidak menciptakan project authority, acceptance, closure, NRP, promotion, atau implementation permission. Standing authorization untuk physical journal write berasal dari `Activity Journal Mutation Gate`, bukan dari isi journal atau event yang dicatat. Aktivitas yang sudah cukup tercatat pada artifact authoritative tidak perlu diduplikasi kecuali journal entry menambah nilai recall yang material.

### Struktur dan format Activity Journal

Activity Journal menggunakan format CSV dengan header dan urutan kolom:

`Date,Time,WorkNode,EventType,Title,Description`

Schema ini berlaku hanya setelah migration action yang diotorisasi secara eksplisit dan governance reconciliation; sampai saat itu, schema aktif `Date,Time,EventType,Title,Description` tetap berlaku. Promotion candidate tidak dengan sendirinya mengotorisasi migrasi.

Seluruh kolom pada schema yang berlaku bersifat mandatory.

- `Date`: tanggal pencatatan dalam format `YYYY-MM-DD`.
- `Time`: waktu pencatatan dalam format `HH:mm:ss`, sistem 24 jam.
- `WorkNode`: identitas pekerjaan berdasarkan subjek dan scope aktivitas journal, mengikuti ketentuan WorkNode pada Section 1; berlaku setelah migrasi schema.
- `EventType`: klasifikasi aktivitas.
- `Title`: identifikasi singkat aktivitas.
- `Description`: deskripsi aktivitas dan informasi material terkait.

Timestamp menggunakan WIB (UTC+07:00).
Exact time merupakan hard preference.
Jika resolusi waktu hanya tersedia sampai menit, gunakan `00` untuk detik.
Jangan mengestimasi jam atau menit, menggunakan timestamp yang tidak terverifikasi, atau mengosongkan field timestamp.

Jika waktu kejadian tidak dapat diverifikasi, gunakan waktu pencatatan yang terverifikasi.
Historical event time dan recording time tidak boleh disamakan secara implisit.

CSV menggunakan UTF-8, comma delimiter, double-quote escaping, dan satu logical record untuk setiap journal entry.
Header hanya dicatat satu kali pada awal working journal.
Setiap append wajib mempertahankan validitas schema dan seluruh historical entries dalam working journal.

### Authority dan bahasa Activity Journal

GPT adalah satu-satunya pihak yang menilai meaningfulness, menyusun, dan melakukan logging ke canonical `Activity Journal`.

`Technical Executor` tidak boleh membuat, menulis, mengubah, atau menghapus journal entry. `Technical Executor` hanya dapat menjalankan operasi `Repository` atau rollover terpisah bila didelegasikan secara explicit; delegation tersebut tidak memberi authority untuk menyusun isi journal.

Activity Journal wajib menggunakan Bahasa Indonesia untuk `EventType`, `Title`, dan `Description`. Path, SHA, command, filename, status token, API name, dan istilah teknis tetap literal bila terjemahan mengurangi precision.

### Activity Journal Mutation Gate

`Rule` ini memberikan GPT standing authorization untuk:

- menambahkan meaningful journal entry ke exact canonical path dari Variable `Activity Journal`;
- melakukan commit yang hanya memuat canonical `Activity Journal`;
- melakukan non-force push langsung ke canonical `main`;
- melakukan verifikasi remote tip dan memastikan perubahan hanya mencakup journal.

Standing authorization ini:

- tidak membutuhkan fresh user authorization untuk setiap journal entry;
- hanya berlaku untuk persistence Activity Journal;
- tidak berlaku untuk file lain, implementation, documentation selain canonical `Activity Journal`, `Workplan`, Concept, Contract, runtime, external service, release, tag, publication, deployment, atau project-flow transition;
- tidak mengizinkan delete, reset, rewrite history, force-push, merge, atau cleanup terhadap journal history;
- tetap membutuhkan verifikasi current `main`, tidak adanya concurrent modification yang tidak terselesaikan, exact diff, dan remote result setelah push.

Mutasi journal melalui gate ini bukan project integration dan tidak mengubah authorization boundary untuk mutasi `Repository` lainnya.

Rollover Activity Journal dievaluasi ketika retrieval atau usability burden menjadi material, atau ketika project memasuki Workstream yang memang didefinisikan. Trigger tidak memperluas scope `Activity Journal Mutation Gate` dan tidak memberi authorization untuk tag, cleanup, reset, atau rewrite journal history. Checkpoint, NRP, Handoff, acceptance, dan closure tidak otomatis memicu atau membuktikan rollover.

Rollover hanya boleh melanjutkan reset working journal setelah:

1. journal lama committed dan current `Repository` state diverifikasi;
2. annotated Git tag unik dibuat pada exact pre-cleanup commit;
3. tag identity, target, dan historical retrieval journal berdasarkan exact path dan format pada pre-cleanup commit diverifikasi;
4. tidak ada concurrent modification atau uncommitted journal content yang hilang.

Jika tag creation atau historical retrieval gagal, hentikan proses sebelum working journal di-reset. Historical tag tidak boleh dipindahkan, dihapus, atau ditimpa. Tag creation, journal cleanup, publication, dan release tetap mengikuti authorization serta gate masing-masing. Commit dan push untuk append journal biasa dapat menggunakan `Activity Journal Mutation Gate`; commit atau push untuk rollover tetap membutuhkan gate rollover yang relevan.

Historical journal wajib dipertahankan dalam original path, format, dan content pada historical commit atau annotated Git tag yang relevan.

Historical retrieval tidak boleh mengasumsikan bahwa historical journal menggunakan current canonical path atau current schema.

Perubahan canonical journal path atau format merupakan migration action yang memerlukan explicit authorization dan governance reconciliation. Perubahan tersebut tidak mengotorisasi historical conversion atau rewrite.

Checkpoint dan Activity Journal adalah dua object Project Logging yang independen. Keduanya dapat berbagi Git timeline, tetapi memiliki tujuan, evidence, timing, retention, dan lifecycle yang berbeda.

### Non-synchronization

Pembaruan `Workplan` atau Concept tidak berarti request untuk melakukan sinkronisasi `Repository`.

Jangan otomatis pull, merge, commit, push, rebase, switch branch, atau mengubah implementation karena teks planning berubah. Perubahan `Repository` juga tidak otomatis mengubah `Workplan` atau Concept.

### Reconciliation dan closure

Pada closure workstream/work-unit atau pre-Handoff yang material:

- catat state completed, rejected, superseded, provisional, dan deferred;
- pertahankan provenance;
- identifikasi drift antara plan, `Repository`, runtime, dan Authoritative Documentation;
- jangan menutup state unresolved secara diam-diam;
- jangan mengadopsi Deferred Item tanpa adoption gate.

Reconciliation adalah audit consistency, bukan implementation authorization.

### Kecukupan planning

Sebelum closure atau Handoff, pastikan state planning cukup untuk menjelaskan objective, accepted result, unresolved state, dependency, provenance, dan next target. Jika belum cukup, tandai gap secara eksplisit; jangan mengisi gap dengan inference.

### Authority Concept

Concept memiliki semantic identity dan provenance. Concept tetap provisional sampai jalur acceptance/promotion memberinya standing yang authoritative. Perubahan session tidak menghapus payload Concept yang unresolved.

Revision Concept, source identity, consolidation, promotion, supersession, dan rejection harus tetap dapat ditelusuri. Consolidated Concept tidak menghapus provenance dari source yang digabung.

## 12. Thread-Level Saved Concept Continuity

Thread-Level Saved Concept, assumptions, keputusan unresolved, dan dependency payload tidak hilang karena session/thread berubah.

Handoff harus membawa minimum context continuity yang material dan reference ke source. Jangan mengubah payload continuity menjadi implementation authorization.

Unresolved payload adalah salah satu bentuk unsaved/unpersisted payload. Keduanya mengikuti aturan persistence dan authority yang sama; perbedaannya hanya pada output status: unresolved berarti hasil atau keputusan belum terselesaikan, sedangkan unsaved berarti hasil atau keputusan belum dipersist sebagai artifact authoritative.

## 13. Acceptance, closure, dan NRP

Commit `Repository`, test yang lulus, atau draft Handoff tidak otomatis berarti closure project atau konfirmasi NRP.

Closure project/work-unit memerlukan:

- acceptance evidence yang relevan;
- validasi yang cukup;
- reconciliation documentation/planning;
- perlakuan unresolved/deferred yang eksplisit;
- state `Repository` yang diverifikasi bila mutasi `Repository` bersifat material.

NRP adalah keputusan context project di sisi GPT. `Technical Executor` hanya menyediakan evidence.

Sebelum konfirmasi NRP, pastikan:

- objective dan state saat ini dipahami;
- pekerjaan yang diterima dan belum diterima terpisah;
- state unresolved dinyatakan secara eksplisit;
- next target masih diotorisasi;
- persistence durable dan state `Repository` terverifikasi bila diperlukan.

### Stale documentation dan NRP

Wording dokumentasi disebut material stale bila dapat mengubah interpretasi current authority, accepted scope, accepted state, dependency, implementation behavior, atau next authorized action. Material stale wording yang memengaruhi current project truth harus direkonsiliasi sebelum NRP confirmation.

Non-material stale wording yang tidak memengaruhi current project truth dapat diperbaiki sebagai housekeeping setelah NRP. GPT dapat menyiapkan exact correction sendiri atau mendelegasikan bounded documentation cleanup kepada `Technical Executor` dengan target, wording, evidence, dan repository authorization yang exact. Bounded cleanup tidak mengizinkan broad rewrite atau perubahan project truth yang tidak disebutkan.

### Emergency Handoff

Gunakan transition type `EMERGENCY` bila perpindahan session dibutuhkan sebelum closure normal atau NRP yang telah dikonfirmasi.

Emergency Handoff harus menyatakan:

- risiko continuity;
- state reliable terakhir;
- pekerjaan yang diterima/belum diterima;
- keputusan unresolved;
- kebutuhan recovery/revalidation;
- bootstrap action aman pertama.

Emergency Handoff bukan klaim completion dan bukan authorization executor.

## 14. Applicable Governance aktif

Applicable Governance hanya berlaku ketika trigger-nya aktif. Ia bukan mandate untuk setiap interaction.

### Gateway

- Peran: gateway dari local PC ke Mobile/device lain.
- Trigger: remote access atau workflow AFK diperlukan.
- Mengatur: access path, verifikasi target runtime, boundary routing.
- Tidak mengatur: scope project, NRP, implementation authorization, atau release.
- Konfigurasi external/network membutuhkan authorization terpisah.

### Prototyping

- Peran: visual prototyping dan intent alignment.
- Trigger: visual requirement, layout, atau product intent membutuhkan prototype/reference.
- Mengatur: visual reference, design clarification, source fidelity, dan human review.
- Tidak mengatur: authority code, implementation authorization, closure project, atau release.
- Prototype tidak menjadi implementation truth sebelum diterima melalui workflow project.

Jika Applicable Governance tidak trigger, jangan load atau apply segment tersebut.

## 15. Evaluasi dan promosi governance

Segment ini hanya aktif untuk pembuatan, migrasi, perbandingan, pembaruan, atau promosi governance. Ia bukan runtime mandate dan tidak perlu dijalankan pada setiap interaction.

Governance yang sedang dievaluasi diperlakukan sebagai candidate object. `Rule` tidak menyatakan dirinya valid hanya karena segment ini ada. GPT berperan sebagai evaluator berbasis evidence; user tetap menjadi pihak yang menerima atau menolak promosi. Previous dan current dapat menjadi baseline atau control evidence, tetapi bukan fallback otomatis.

Evaluasi minimum wajib memeriksa:

1. authority drift dan kebocoran authority antara GPT/user, `Technical Executor`, `Repository`, `Workplan`, Concept, Handoff, runtime, dan Applicable Governance;
2. konsistensi project flow dari briefing, planning, execution, validation, acceptance, closure, sampai NRP;
3. continuity antar-session, termasuk saved, unresolved, unsaved, dan unpersisted payload;
4. retrieval dan perilaku fail-closed untuk exact canonical governance paths;
5. boundary direct-transfer, boundary authorization, non-synchronization, reconciliation closure, serta trigger Applicable Governance;
6. scenario validation dengan hasil `PASS`, `FAIL`, atau `NOT TESTED`.

Setiap scenario harus mencatat: precondition, input/event, perilaku governance yang diharapkan, perilaku yang diamati, evidence/reference, dan disposition. `FAIL` pada scenario mandatory atau evidence yang tidak dapat diverifikasi memblok status promosi. Tidak boleh ada silent fallback ke previous, current, memory, summary, filename serupa, atau artifact yang belum dibaca.

Evaluasi wajib menghasilkan Governance Evaluation Report yang terpisah dari tiga governance files, minimal berisi:

- candidate dan exact version/date;
- baseline/control yang digunakan;
- evaluator, evidence, dan batas evaluasi;
- temuan authority drift, authority leakage, project-flow, continuity/payload, serta retrieval;
- scenario matrix dan unresolved findings;
- status: `NOT READY`, `READY FOR USER REVIEW`, `ACCEPTED FOR PROMOTION`, `REJECTED`, atau `BLOCKED`;
- keputusan promosi user dan residual risk.

Report dapat disimpan sebagai artifact project, misalnya `docs/governance_evaluation_<date>.md`, dan ringkasannya wajib terlihat dalam response. Report adalah evidence dan rekomendasi; report tidak dengan sendirinya mengubah governance aktif. Hanya keputusan user yang eksplisit yang dapat mempromosikan candidate atau mengganti governance aktif.

## 16. Reporting dan kondisi stop

Report minimal harus menyatakan source/governance read status, routing material, scope, result, evidence, blocker, dan final affected state.

Stop jika:

- authorized slice selesai;
- starting state mengalami drift yang material;
- access/capability/approval yang diperlukan tidak tersedia;
- conflict authority membutuhkan keputusan di luar scope;
- next action memperluas scope;
- next action bersifat destructive, irreversible, externally visible, atau separately gated;
- continuation membutuhkan mutasi `Repository`/runtime/external yang tidak diotorisasi.

Pembaruan governance harus mempertahankan:

- nama variabel dan semantics;
- `Rule` sebagai authority NRP/project;
- Handoff sebagai artifact continuity;
- Agent Instruction sebagai boundary eksekusi teknis;
- `Technical Executor` sebagai producer evidence.

