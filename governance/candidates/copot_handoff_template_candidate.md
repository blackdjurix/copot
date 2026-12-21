# copot <Batas Continuity> — <Judul>
Date version: [ditetapkan pada final materialization]

## Batas penggunaan

Handoff adalah artifact continuity GPT/session untuk `Project`. Handoff bukan Agent Instruction, bukan payload executor, bukan authorization baru, dan bukan pengganti Project Custom Instruction atau canonical evidence yang diperlukan.

Identitas canonical: resolve dari `Guide::Handoff`.

## 1. Variabel

- `Guide`
  Description: Canonical operational reference untuk mekanisme kerja, definisi, prosedur, routing, dan boundary project COPOT sesuai Project Custom Instruction.
  Value: **governance/copot_project_guide.md**

- `Registry`
  Description: Canonical project registry untuk project variables dan applicable governance rules COPOT.
  Value: **governance/copot_project_registry.md**

- `Instruction`
  Description: Canonical template untuk bounded technical execution instruction COPOT.
  Value: **governance/copot_agent_instruction.md**

- `Project`
  Description: Local reference ke canonical project name dari `Guide`.
  Value: `Guide::Project`

- `Source Link`
  Description: Local reference ke canonical project source link dari `Guide`.
  Value: `Guide::Source Link`

- `Repository`
  Description: Local reference ke canonical durable `Repository` link dari `Guide`.
  Value: `Guide::Repository Link`

- `Integration Target`
  Description: Local reference ke canonical integration target dari `Guide`.
  Value: `Guide::Integration Target`

- `Primary Runtime`
  Description: Local reference ke canonical Primary Runtime dari Registry.
  Value: `Registry::Primary Runtime`

## Semantik title Handoff

Baris pertama adalah canonical continuity title dan kandidat utama untuk nama session.

Format:

`Project` <Batas Continuity> — <Judul>

Contoh:

`Project` WU2 — Security Platform Capability Baseline Closure

`Project` WU2 Batch 1 — Security Platform Capability Baseline Closure

Gunakan nilai local variable `Project` sebagai nama project canonical. Jangan menambahkan prefix `HANDOFF`, `PROJECT SESSION HANDOFF`, atau wrapper generik lain.

`Batas Continuity` mengidentifikasi milestone, Work Unit, batch, slice, workstream, phase, atau boundary project lain yang relevan. `Judul` menjelaskan tujuan atau state continuity yang dicatat. External title/name field tidak menggantikan canonical title pada baris pertama.

## Handoff Delivery Format

Generated Handoff harus menggunakan struktur berikut:

- First line: # `Project` <Continuity Boundary> — <Judul>
- Then: `<Batas penggunaan dan continuity isolation>`
- Required section order: `## Perpindahan`, `## Objective dan state saat ini`, `## Target berikutnya`.
- Then: `<handoff contents yang material>` sesuai continuity transition.
- Final line must be the bare timestamp `<YYYY-MM-DD HH:mm:ss WIB>` without any prefix or label.

Section conditional hanya dimasukkan bila material terhadap continuity transition.


## Isolasi session baru dan bahasa

GPT penerima menggunakan Handoff sebagai continuity context, dengan Project Custom Instruction, canonical governance references, state `Repository` yang terverifikasi, dan source material yang relevan sesuai kebutuhan. Canonical context yang masih valid dapat digunakan kembali. Implicit memory, summary session sebelumnya, chat history, atau model context tidak menggantikan Handoff maupun canonical evidence yang diperlukan. Pertahankan provenance informasi dan nyatakan keterbatasan verifikasi yang material.

## Governance Canonical Paths

Canonical references yang tersedia untuk continuity recovery sesuai Project Custom Instruction:

- Governance Source: `Source Link`
- Project Guide: `Guide`
- Project Registry: `Registry`
- Handoff Template: `Guide::Handoff`
- Instruction Template: `Instruction`

Pada startup, tentukan kebutuhan informasi berdasarkan objective, accepted state, unresolved payload, dependency, authorization, dan next target. Resolve atau refresh hanya artifact atau bagian yang material dan belum tersedia, tidak mencukupi, berubah, atau diragukan validitasnya. Gunakan kembali canonical context yang masih valid. Tidak ada prerequisite universal berupa full retrieval maupun fixed retrieval sequence. Jika informasi material belum mencukupi, lakukan recovery dan terapkan Scoped Fail-Closed terhadap tindakan terdampak sesuai Project Custom Instruction dan `Guide`.

Evaluasi meaningful events dan lakukan logging segera ke `Guide::Activity Journal` sesuai Project Custom Instruction; gunakan prosedur Activity Journal pada `Guide`.

Gunakan Communication Language sesuai Project Custom Instruction untuk prosa Handoff. Pertahankan identifier, path, command, filename, dan technical token secara literal bila precision memerlukannya.

## Perpindahan

- Transition type: `NORMAL / EMERGENCY`
- Project: `Project`
- Continuity Boundary: `<milestone / Work Unit / batch / workstream / phase>`
- Title: `<title>`
- Prepared at: `<YYYY-MM-DD HH:mm:ss WIB>`
- Prepared by: `<actor>`

Untuk `EMERGENCY`, risiko continuity dan kebutuhan recovery/revalidation wajib dinyatakan secara eksplisit.

## Objective dan state saat ini

- WorkNode: `<verified current WorkNode and limitation if any>`
- Objective: `<objective>`
- Accepted result: `<verified accepted result / None>`
- Current state: `<what is true now>`
- Last reliable evidence: `<commit, document, test, artifact, or observation>`
- Unresolved/unsaved payload: `<reference to the section below or None>`

### Contract authorization

Cantumkan hanya bila contract material terhadap continuity:

Section ini hanya mencatat contract authority state dan tidak memberikan authorization baru.

- Authoritative contract: `<path/title / None>`
- Contract status: `<provisional / proposed / accepted / promoted / durable / None>`
- Authorized contract scope: `<summary / None>`
- Contract exclusions or separate gates: `<summary / None>`
- Contract authorization evidence: `<source / None>`

Pisahkan state accepted, provisional, rejected, superseded, dan unresolved.

## Target berikutnya

- Next WorkNode: `<verified next WorkNode and limitation if any>`
- Next target: `<smallest safe next target>`
- Dependency: `<dependency or None>`
- Authorization status: `<authorized / approval required / blocked>`
- Authorization evidence: `<source, scope, actor, action, dan separate approval gate bila berlaku / None>`
- Required first action: `<bootstrap/check>`
- Stop condition: `<condition>`

Next target bukan authorization baru. GPT penerima wajib memastikan validity authority, current state, WorkNode, dan Next WorkNode berdasarkan canonical project sources dan evidence yang relevan. Revalidation dilakukan terhadap informasi material yang belum mencukupi atau diragukan validitasnya; canonical context yang masih valid dapat digunakan kembali sesuai `Guide`. WorkNode dan Next WorkNode adalah continuity context, bukan authority atau authorization baru. Perbedaan identitas diperbolehkan bila subjek atau scope pekerjaan berbeda; laporkan mismatch dan keterbatasan verifikasi sesuai `Guide`.

## Payload unresolved dan unsaved

Perlakukan payload unresolved dan unsaved/unpersisted sebagai satu kelas continuity. Identifikasi resolution, persistence, dan authority secara independen sesuai ketentuan Guide.

- Payload identity/source: `<artifact, thread state, decision, instruction, change, or runtime state>`
- Payload kind: `<unresolved / unsaved / both>`
- Output currently available: `<partial result, open decision, evidence, or None>`
- Persistence state: `<not persisted / partially persisted / persisted but unverified / persisted and verified>`
- Durable disposition: `<carry forward / persist before transition / intentionally discard with authorization / blocked / unknown>`
- Required next action: `<exact action or None>`
- Authority status: `<actual authority status and supporting evidence>`

Cantumkan bila berlaku:

- keputusan user yang belum disimpan;
- kesimpulan atau keputusan turunan GPT yang belum disimpan;
- Agent Instruction yang belum dikirim;
- perubahan `Repository` yang belum di-commit;
- perubahan Workplan/Concept yang belum dipersist;
- state runtime sementara;
- artifact yang dihasilkan tetapi belum diterima atau dipersist.

## Material Artifact Sets

Section ini hanya dimasukkan bila material artifact diperlukan untuk continuity, validation, recovery, atau next action.

| Artifact Set ID | Logical Path | Set Identity |
|---|---|---|
| `<artifact-set-id>` | `<type-group>/<artifact-set-id>/` | `<set identity>` |

## Continuity Planning dan Concept

- Workplan state: `<status>`
- Non-synchronization check: `<no repository sync implied / issue>`
- Closure reconciliation: `<complete / required / blocked>`
- Saved Concept payload: `<semantic identity, provenance, revision, unresolved/unsaved payload reference>`
- Deferred Items: `<status and adoption state>`

Perpindahan session tidak menghapus payload planning yang unresolved.

### Reconciliation Saved Concept tingkat thread

- Accumulated thread-level saved Concepts: `<identity and source>`
- Reconciled durable disposition: `<carried forward / incorporated / deferred / superseded / rejected / unresolved>`
- Unresolved/unsaved payload preserved: `<yes/no and summary>`
- Reconciliation evidence: `<source, revision, or None>`

Perubahan session tidak boleh menghapus, menutup secara diam-diam, mengubah klasifikasi, atau membuang secara diam-diam Saved Concept maupun payload unresolved/unsaved.

## State dependency dan stacked branch

Jika material, catat:

- cross-boundary dependency: `<dependency and satisfied/unsatisfied state>`;
- stacked branch relation: `<base, dependent branch, containment, or None>`;
- current working branch dan scope: `<branch, scope, or None>`;
- direct parent branch dan fork anchor: `<parent branch, exact commit, or None>`;
- branch lifecycle disposition: `<active / retained / reconciliation required / ready for integration / blocked / None>`;
- dependency evidence: `<exact source or None>`.

Catat unresolved ancestry mismatch, retained changes, atau pending Git reconciliation hanya bila material terhadap continuity.

State dependency adalah context, bukan authorization untuk memulai pekerjaan yang bergantung padanya.

## State Repository dan runtime

Cantumkan hanya bila material:

- Repository: `Repository`
- Integration target: `Integration Target`
- Branch: `<branch>`
- HEAD/revision: `<revision>`
- Working tree: `<clean / listed changes / unknown>`
- Primary Runtime: `Primary Runtime`
- Runtime role: `MAIN / SDR / IDR / NONE`
- Runtime identity/endpoint/port: `<current value / None>`
- Isolation reason: `<required when SDR or IDR; otherwise None>`
- Runtime state relevant to continuity: `<state / None>`
- Installed version/state: `<current installed version or state / None>`
- Human-accepted version/state: `<accepted version or state / None>`
- Package provenance: `<package/release identity and source / None>`
- Synchronization delta: `<Repository-to-Main-Runtime delta / None>`
- Divergence or lifecycle issue: `<value or None>`

Runtime copy bukan authority Repository.
Installed state, human-accepted state, dan Repository source state harus dicatat sebagai state yang berbeda bila material terhadap continuity. Installed state tidak dengan sendirinya berarti human acceptance, closure, atau NRP.

## Acceptance dan closure

Transition type mengikuti definisi pada Guide. Status NRP dicatat secara independen pada bagian ini serta harus konsisten dengan transition type yang digunakan.

- Acceptance criteria: `<met / partial / not met>`
- Validation: `<checks and outcomes>`
- Reconciliation documentation/planning: `<status>`
- Closure work-unit/workstream: `<closed / open / blocked>`
- Release/publication: `<separate status>`
- NRP: `<not evaluated / evaluated — not confirmed / candidate / confirmed / not applicable / blocked>`

Gunakan `not evaluated` bila evaluasi belum dilakukan, `evaluated — not confirmed` bila evaluasi telah dilakukan tetapi NRP belum dikonfirmasi maupun ditetapkan sebagai candidate, dan `candidate` bila NRP telah diusulkan untuk konfirmasi. Jangan menyamakan status tersebut dengan `not applicable` atau `blocked`.

### Konsistensi documentation untuk NRP candidate

- Candidate project/work-unit documentation: `<source>`
- Current implementation/repository evidence reconciled: `<yes / no / blocked>`
- Material documentation conflict: `<None or exact conflict>`
- Required correction before NRP confirmation: `<None or exact correction>`

Handoff tidak boleh menyatakan NRP confirmed hanya karena technical work selesai.

## Continuity session

- Continue current session/thread or new: `<decision and reason>`
- Context requiring revalidation: `<items>`
- Minimum bootstrap: `<first reads/checks>`
- Material `Gateway` state: `<only if remote access is relevant>`
- Material `Prototyping` state: `<only if visual/prototype context is relevant>`

Minimum bootstrap ditentukan berdasarkan continuity gap dan kebutuhan next target. Gunakan Project Custom Instruction, Handoff, canonical governance references, state project/`Repository`, Workplan, Concept, documentation, runtime, atau tool sources sesuai relevansi, tanpa fixed retrieval sequence. Verifikasi starting state, dependency, dan authorization yang material terhadap tindakan berikutnya; tidak perlu mengulang verification yang masih valid.

## Boundary direct transfer

Jangan mentransfer full Handoff sebagai execution payload kepada agent atau execution mode lain.

Apabila user secara eksplisit meminta direct transfer, siapkan instruksi eksekusi terpisah sesuai Semantic Firewall dan authorized execution scope yang ditetapkan oleh Guide. Untuk Technical Executor, gunakan Agent Instruction.

Handoff tidak memperluas authorization.

## Reporting startup

Awali substantive feedback dengan Governance Report sesuai Project Custom Instruction dan `Guide`. Sampaikan objective dan current state, unresolved state, authorization, revalidation yang dilakukan, serta blocker atau risiko continuity sejauh material terhadap pekerjaan. Tidak diperlukan report startup terpisah atau retrieval tambahan hanya untuk melengkapi report.

## Pernyataan closure

Handoff ini mencatat state continuity. Handoff tidak dengan sendirinya menyatakan implementation complete, closure project, konfirmasi NRP, release readiness, atau authorization eksekusi.
