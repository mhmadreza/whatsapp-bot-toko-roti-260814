# WhatsApp bot toko roti — MVP Spec

<!-- jarvis:meta version=2 generated-by=career-assistant source=spec -->

WhatsApp Business bot with LLM auto-reply and admin dashboard for takeover.

## Metadata

- **Template family**: `wa-bot`
- **Platform source**: manual input
- **Budget indicator**: not specified
- **Estimated total effort**: 6–10 hours
- **Traceability root**: `spec:user-message`

## Original brief (verbatim)

> Klien butuh chatbot WA untuk auto-reply order + list menu + jam operasional.

## MVP scope — DO ship

1. Webhook receives WA messages and echoes an LLM reply
2. Admin page listing conversations
3. Takeover toggle to pause bot per contact

## Out of scope — DO NOT ship

- Media message handling (images, audio)
- Broadcast / template messages
- Multi-tenant support

## Success criteria

- [ ] Deployed to Vercel, public URL works
- [ ] All items in "DO ship" are clickable end-to-end
- [ ] README has 30-second quickstart that a fresh clone can run
- [ ] Screenshot / Loom link included in README
- [ ] All P0 tasks in `TASKS.md` closed

## Technical stack

- Next.js API routes for webhook
- Postgres via Prisma
- OpenAI for reply generation

## File plan

See `TASKS.md` — task order + acceptance criteria per file.

## Anti-hallucination note for the executing agent

- If a requirement in this SPEC contradicts a task in TASKS.md, **SPEC wins**.
- If the client brief above mentions something not in "DO ship", it's out of scope for this MVP.
- Add `// DECISION: <question>` when unsure. Do not silently pick.
