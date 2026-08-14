# WhatsApp bot toko roti

WhatsApp Business bot with LLM auto-reply and admin dashboard for takeover.

## What it does

- Webhook receives WA messages and echoes an LLM reply
- Admin page listing conversations
- Takeover toggle to pause bot per contact

## Live demo

_Coming soon — will be deployed to Vercel and linked here._

## Local run

```bash
pnpm install
cp .env.example .env
# fill in the values
pnpm dev
```

Then open http://localhost:3000

## Stack

- Next.js API routes for webhook
- Postgres via Prisma
- OpenAI for reply generation

## Screenshots

_(will be added once the flows are wired up)_

## License

MIT
