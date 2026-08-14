# JARVIS TASKS.md — Portable Standard v2

> **Purpose**: Kontrak format `TASKS.md` yang bisa dikonsumsi oleh JARVIS Dev Assistant (VS Code extension + PWA companion) **tanpa hallucination, tanpa loss of context, dan bisa di-execute langsung oleh AI coding agent secara sequential**.
>
> **v2 (2026-08-14)** — Menambahkan **8 field kritis untuk context-preserving execution**: `{id:...}` inline (menggantikan HTML comment untuk task yang jadi target deps), `{files:...}` (file scope hint), `{agent:...}` (routing untuk Pipeline), `{verify:...}` (verification command), `{eta:...}` (effort estimate), sub-bullet `- AC:` (Acceptance Criteria), `- Why:` (Rationale), dan **Module Frontmatter** (`> Owns:`, `> Stack:`, `> Success:`). Backward-compatible dengan v1 — file v1 tetap valid, parser JARVIS auto-detect version dari `jarvis:meta version=1|2`.
>
> **Cara pakai**: Copy file ini ke root project apapun. Kasih ke AI lain (Cursor / Claude Code / Cline / Copilot Chat / ChatGPT / Gemini). Suruh dia baca file ini SEBELUM generate atau modify `TASKS.md`. Hasilnya akan 100% kompatibel dengan JARVIS.

---

## 0. TL;DR

1. Output HARUS file `TASKS.md` di root project.
2. Format WAJIB: markdown checkbox + metadata tags:
   ```
   - [ ] {P0} {id:AUTH-1} {impact:high} {agent:engineer} {files:src/auth/login.tsx} {verify:npm run typecheck} {eta:45m} Implement login page
     - Why: Login is entry-point.
     - AC: (a) form renders, (b) valid cred redirect, (c) invalid error, (d) session persists.
   ```
3. JANGAN: tabel, emoji status, nested checkbox >1 level, HTML input.
4. JANGAN halu — grounded to source.
5. Task dari doc lain WAJIB `<!-- src: FILE:LINE -->` comment.
6. Jangan overwrite `[x]` / `[~]`.
7. Module WAJIB frontmatter 3-baris (Owns/Stack/Success).

## 1. Struktur

### 1.1 Header
```markdown
# <Project Name> — Roadmap

<!-- jarvis:meta version=2 generated-by=<tool> source=<docs|spec|manual|hybrid> -->

<1-2 kalimat teknis, tanpa marketing-speak.>
```

### 1.2 Module (h2 + frontmatter)
```markdown
## Authentication

> Owns: signup, login, session, RBAC
> Stack: Supabase Auth, JWT middleware
> Success: user signup → verify email → login → /dashboard tanpa error
```
- 4-10 module per project, 4-12 task per module.
- Nama modul: kata benda kapital.
- Urutan: yang blok modul lain duluan.

### 1.3 Task Line
**Tag order**: `{P}` → `{id}` → `{impact}` → `{agent}` → `{deps}` → `{files}` → `{verify}` → `{eta}` → text.

**Status**: `[ ]` queued, `[~]` in-progress, `[x]` done, `[!]` blocked.

**Priority**: `{P0}` critical / `{P1}` high / `{P2}` medium / `{P3}` low.
**Impact**: `{impact:high|med|low}`.
**Deps**: `{deps:AUTH-1,DB-3}` — comma, no space.

**v2 optional**:
- `{id:PREFIX-N}` — canonical ID
- `{agent:pm|engineer|qa|devops}`
- `{files:path1,path2}` — max 5, no space
- `{verify:command}` — e.g. `npm run typecheck`
- `{eta:15m|2h|3d}`

### 1.3b Sub-bullets (indent 2, non-checkbox)
- `- Why:` rationale (1 kalimat)
- `- AC:` acceptance criteria
- `- Note:` hint (opsional)
- Max 3 sub-bullet per task.

### 1.4 Sort
P0 → P1 → P2 → P3. Priority sama: task tanpa deps duluan.

### 1.5 Traceability
```markdown
<!-- src: ROADMAP.md:42 -->
- [ ] {P1} {impact:high} Implement multi-tenant workspace

<!-- src: spec:user-message -->
- [ ] {P0} {impact:high} Setup Supabase project + env vars
```

Format: `FILE:LINE` / `github#N` / `jira:TICKET` / `spec:user-message` / `spec:<section>`.

## 2. Anti-Hallucination Rules

- **R1** Grounding wajib — `<!-- src: -->` ATAU justifikasi di module desc.
- **R2** Preserve `[x]` / `[~]` — jangan diubah tanpa user explicit.
- **R3** `{P0}` total ≤ 30%. Ragu → P1.
- **R4** Impact ≠ priority.
- **R5** Deps HARD constraint. `{deps:X}` → task target harus ada dengan `{id:X}`. Circular DILARANG.
- **R6** Jangan invent module ("Miscellaneous", "TODO", "Backlog" — DILARANG).
- **R7** Idempotent — deterministic prefix, no UUID.

## 3. Reader Contract

1. Parse regex: `^-\s\[([ x~!])\]\s(?:\{P([0-3])\}\s)?(?:\{impact:(high|med|low)\}\s)?(?:\{deps:([^}]+)\}\s)?(.+)$`
2. Group by h2 — task inherit module.
3. `<!-- src: -->` / `<!-- id: -->` di baris sebelumnya attach ke task berikutnya.
4. Execution order: topological sort by deps → priority → file order.
5. Update status: edit in-place, `[ ]` → `[x]`.
6. Blocked: `[!]` + `<!-- blocked: reason -->`.

## 4. Compatibility Checklist

- [ ] File di root project.
- [ ] Line 1 = `# <Name> — Roadmap`.
- [ ] `<!-- jarvis:meta version=2 ... -->` present.
- [ ] Semua h2 punya frontmatter 3-baris.
- [ ] Semua task punya `{P?}` dan `{impact:?}`.
- [ ] Tidak ada tabel, emoji status, nested checkbox.
- [ ] Semua `{deps:X}` → target `{id:X}` exists.
- [ ] Trailing newline.

**Author**: JARVIS Dev Assistant | **License**: Free to copy, modify, redistribute.
