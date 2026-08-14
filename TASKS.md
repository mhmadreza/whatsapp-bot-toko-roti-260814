# WhatsApp bot toko roti — Roadmap

<!-- jarvis:meta version=2 generated-by=career-assistant source=spec -->

MVP portfolio demo scaffold. Ship-first, minimal scope, deployable to Vercel dalam 6-10 jam kerja.

## Foundation

> Owns: project scaffolding, dev tooling, env config, dependency install
> Stack: Next.js 15 (app router), TypeScript strict, Tailwind CSS, pnpm
> Success: `pnpm dev` boots without errors and shows a default Next.js page on http://localhost:3000

<!-- src: spec:mvp-scope -->
- [ ] {P0} {id:SETUP-1} {impact:high} {agent:engineer} {files:package.json,tsconfig.json,next.config.mjs} {verify:pnpm install} {eta:10m} Install pnpm dependencies from generated package.json
  - Why: Nothing else runs without deps installed.
  - AC: (a) pnpm install exits 0, (b) node_modules populated, (c) no peer dep warnings block install.
- [ ] {P0} {id:SETUP-2} {impact:high} {agent:engineer} {deps:SETUP-1} {files:.env,.env.example} {verify:test -f .env} {eta:5m} Copy .env.example to .env and fill placeholder values
  - Why: Server side needs env vars at boot — otherwise Next crashes on first request.
  - AC: (a) .env exists, (b) all keys from .env.example present, (c) no hardcoded prod secrets.
- [ ] {P0} {id:SETUP-3} {impact:high} {agent:engineer} {deps:SETUP-2} {files:src/app/layout.tsx,src/app/globals.css} {verify:pnpm dev} {eta:20m} Scaffold Next.js app-router entrypoint + Tailwind setup
  - Why: Baseline layout must render before any feature work.
  - AC: (a) pnpm dev serves 200 on /, (b) Tailwind classes apply, (c) no console errors.
- [ ] {P2} {id:SETUP-4} {impact:low} {agent:devops} {deps:SETUP-3} {files:.gitignore,README.md} {verify:git status} {eta:5m} Verify .gitignore excludes node_modules/.next/.env before first commit
  - Why: Prevent leaking secrets or bloating repo on first push.
  - AC: (a) git status clean of node_modules, (b) .env not tracked, (c) README exists.

## Webhook

> Owns: WhatsApp verification handshake, incoming message parsing
> Stack: Next.js API routes, WhatsApp Cloud API v18
> Success: Meta webhook verify passes and incoming messages reach handler with valid shape

- [ ] {P0} {id:WEBHOOK-1} {impact:high} {agent:engineer} {deps:SETUP-3} {files:src/app/api/webhook/route.ts} {verify:curl "localhost:3000/api/webhook?hub.mode=subscribe&hub.verify_token=$WABA_VERIFY_TOKEN&hub.challenge=x"} {eta:15m} Implement GET webhook verify handshake with env token check
  - Why: Meta will not deliver messages until GET verify passes.
  - AC: (a) matches hub.verify_token env, (b) echoes hub.challenge with 200, (c) returns 403 on mismatch.
- [ ] {P0} {id:WEBHOOK-2} {impact:high} {agent:engineer} {deps:WEBHOOK-1} {files:src/app/api/webhook/route.ts,src/lib/waba-parse.ts} {eta:25m} Parse POST payload and extract text messages (skip media)
  - Why: Payload is deeply nested — need typed extraction with fallback.
  - AC: (a) returns 200 fast, (b) processes async, (c) skips non-text messages, (d) logs unknown types.

## Reply Engine

> Owns: LLM call, WhatsApp Cloud API send, takeover check
> Stack: OpenAI SDK, WhatsApp Cloud API v18, Prisma (Postgres)
> Success: incoming text → LLM reply sent back within 3 seconds (unless takeover flag set)

- [ ] {P0} {id:REPLY-1} {impact:high} {agent:engineer} {deps:WEBHOOK-2} {files:prisma/schema.prisma} {verify:pnpm prisma migrate dev} {eta:20m} Prisma schema: Conversation (phone, takeover, systemPrompt) + Message
  - Why: Cannot persist state without schema.
  - AC: (a) Conversation unique on phone, (b) takeover boolean default false, (c) Message FK to Conversation, (d) migration applied.
- [ ] {P0} {id:REPLY-2} {impact:high} {agent:engineer} {deps:REPLY-1} {files:src/lib/reply.ts,src/lib/waba.ts} {eta:30m} handleIncoming: check takeover, generate LLM reply, send via WA API
  - Why: Core business logic of the bot.
  - AC: (a) skips if conv.takeover=true, (b) uses systemPrompt from conv, (c) send via POST /messages, (d) logs errors without crashing webhook.

## Admin UI

> Owns: conversation list, takeover toggle, system prompt editor
> Stack: Next.js server components, Prisma, Tailwind
> Success: human operator can see all convos + flip takeover per contact in <2 clicks

- [ ] {P1} {id:ADMIN-1} {impact:high} {agent:engineer} {deps:REPLY-1} {files:src/app/admin/page.tsx} {eta:30m} Admin page: list conversations sorted by last message desc
  - Why: Operator needs situational awareness.
  - AC: (a) shows phone, last message time, takeover status, (b) links to detail, (c) pagination not needed for MVP.
- [ ] {P1} {id:ADMIN-2} {impact:high} {agent:engineer} {deps:ADMIN-1} {files:src/app/admin/[phone]/page.tsx,src/app/admin/actions.ts} {eta:25m} Conversation detail: message history + takeover toggle button
  - Why: Single most useful screen for the operator.
  - AC: (a) messages in chronological order, (b) toggle flips takeover via server action, (c) UI updates without full reload.

## QA

> Owns: smoke tests for critical paths, verification commands
> Stack: Vitest (unit), Playwright optional (only if UI critical)
> Success: every P0 flow has one green smoke test

<!-- src: spec:success-criteria -->
- [ ] {P1} {id:QA-1} {impact:med} {agent:qa} {verify:pnpm typecheck} {eta:5m} pnpm typecheck passes with 0 errors
  - Why: TS strict mode is our first line of defence.
  - AC: (a) tsc --noEmit exits 0, (b) no @ts-ignore added, (c) no any leaked to public API.
- [ ] {P1} {id:QA-2} {impact:high} {agent:qa} {verify:pnpm build} {eta:5m} pnpm build succeeds (Next production build)
  - Why: If build fails, Vercel deploy fails too.
  - AC: (a) next build exits 0, (b) no unused imports warnings blocking, (c) all routes compiled.
- [ ] {P2} {id:QA-3} {impact:med} {agent:qa} {eta:20m} Manual smoke test of the wa-bot primary flow
  - Why: Automated tests may miss UX regressions before deploy.
  - AC: (a) walk through happy path, (b) test one error path, (c) note any friction in README.
  - Note: This is a demo — do NOT write Playwright tests unless the flow is truly critical.

## Ship

> Owns: deployment, README polish, screenshot, live URL
> Stack: Vercel CLI (or dashboard), git, GitHub CLI (gh)
> Success: demo has a public URL clickable by client + README explains what/why/how

<!-- src: spec:mvp-scope -->
- [ ] {P1} {id:SHIP-1} {impact:high} {agent:engineer} {files:README.md,docs/screenshot.png} {eta:15m} Capture screenshot of main flow and reference from README
  - Why: Clients look at screenshots before code.
  - AC: (a) screenshot at docs/screenshot.png, (b) referenced in README hero section.
- [ ] {P1} {id:SHIP-2} {impact:high} {agent:devops} {verify:git log --oneline -1} {eta:5m} Commit all changes with conventional message and push to GitHub
  - Why: Vercel needs a repo to deploy from.
  - AC: (a) git tree clean, (b) remote origin set to github.com/<user>/<repo>, (c) main pushed.
- [ ] {P1} {id:SHIP-3} {impact:high} {agent:devops} {deps:SHIP-2} {verify:curl -sI $VERCEL_URL | grep -q "200 OK"} {eta:10m} Deploy to Vercel (import from GitHub) and capture live URL
  - Why: Live demo is the single most important portfolio artefact.
  - AC: (a) URL returns 200, (b) main flow works on live URL, (c) URL pasted into README.
- [ ] {P2} {id:SHIP-4} {impact:med} {agent:pm} {deps:SHIP-3} {eta:20m} Record 60-90 second Loom walking through the demo
  - Why: Async proof-of-life for clients across timezones.
  - AC: (a) Loom URL in README, (b) demo shows all P0 flows working end-to-end.

