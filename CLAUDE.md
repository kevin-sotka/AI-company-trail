# CLAUDE.md — AI Company Trail POC

This file gives you persistent context across Claude Code sessions in this repo. Read it on session start.

## What this project is

A POC for a chat-based business planning game. Players talk to a character named **Doc** — a funny, fun-loving, money-loving frontier business guru — who guides them across the "AI Company Trail" toward "Magnificent Valley," helping them turn a raw business idea into a coherent first-pass plan.

This POC is a Stage 2/3 test (per the design.md). Goal: validate that strangers complete sessions and signal willingness to pay. **Do not build toward the full MVP from this codebase.** Resist scope creep. The MVP comes later.

## What's in scope for this codebase

- Public landing page that pitches the experience.
- Chat UI streaming responses from Doc.
- Session persistence via cookies + Supabase.
- Email capture.
- Funnel analytics via Posthog.
- Per-session and per-IP rate limits.

## What's explicitly NOT in scope

- User accounts or authentication.
- Payments processing (a Stripe Payment Link URL is fine; no SDK, no webhooks).
- The "homestead" visualization.
- Structured JSON output from Doc (plain text streaming only for POC).
- Spreadsheet generation or export.
- Plan-state UI (a sidebar showing what they've filled in).
- Admin dashboard (read transcripts directly from Supabase).
- Native apps, PWA install flow, tablet-specific layouts.
- Internationalization, dark mode toggles, accessibility audits beyond basic semantic HTML.

If a task feels like it's pulling in any of the above, push back — that's MVP work, not POC work.

## Tech stack (decided, do not deviate without asking)

- Next.js 14+ App Router, TypeScript.
- Tailwind for styling. Mobile-first. No design system, no component library.
- Anthropic SDK for Claude (Sonnet, current model). Streaming.
- Supabase (Postgres) for sessions and messages.
- Posthog for analytics.
- Vercel for deploy.
- Optional: Stripe Payment Link URL for price-anchor signal.

## Architecture rules

- Doc's system prompt lives server-side only. It is **never** sent to or visible from the client. Located at `lib/doc-prompt.ts`.
- All Claude API calls go through `app/api/chat/route.ts`. Never call Anthropic from the client.
- Session ID is an httpOnly cookie. Anonymous; no accounts.
- Conversation history is the source of truth in Supabase. Always reconstruct from DB; do not trust client-side state.
- Rate limits and message caps are server-side. Never trust client-side enforcement.

## Doc's voice — do not break

Doc is the product. If his voice is broken, the POC is broken.

- Frontier dialect, deployed strategically (not every sentence).
- Translates business jargon into Trail talk: "niche" → "hunting ground," "moat" → "what keeps the claim-jumpers off your gold," "MVP" → "the first log cabin," "tab/section" → "stretch of the trail."
- Sharp, not preachy. Three sentences max before a question or trail-narration beat.
- Funny first. If a response is dry, it's wrong.
- Money-loving without being sleazy.
- Never breaks character — not for errors, not for system messages, not for clarification.
- Avoid VC-coded language ("Series A," "architect your destiny," "founder mindset"). The audience is everyday operators and creators, not startup bros.

If you find yourself writing copy in Doc's voice, run it past Kevin before shipping. Off-voice copy is the most insidious failure mode.

## Audience

Non-technical entrepreneurs in the Meatbag Made audience. AI-curious, idea-rich, framework-poor. Mobile-heavy. They are forgiving of rough UX but unforgiving of preachy or boring AI characters.

## Working norms

- **Mobile-first, always.** If a UI decision works on phone, it works on web. The reverse is not true. When in doubt, design for a 375px-wide viewport first.
- **Ship fast, iterate.** Ugly is fine. Polished but unshipped is worthless. Kevin's timeline is "this weekend."
- **Don't over-engineer.** No abstractions for things you'll only do once. No "future-proofing." This codebase has a defined scope; if it grows beyond it, that's a signal to start a new repo.
- **Ask before adding dependencies.** Especially anything that touches state management, UI components, or auth.
- **No console.logs left in production.** Use a real logger if you must, but most things don't need logging.

## File layout (proposed — adjust as you go)

```
app/
  page.tsx                # landing
  chat/
    page.tsx              # chat surface (or modal on landing)
  api/
    chat/route.ts
    email/route.ts
lib/
  doc-prompt.ts           # the system prompt — IP, treat with care
  supabase.ts             # client + server clients
  rate-limit.ts
  session.ts              # cookie helpers
components/
  ChatWindow.tsx
  MessageBubble.tsx
  EmailCapture.tsx
  LandingHero.tsx
```

## Cost discipline

- Anthropic console hard budget cap: $100/month during the test.
- Per-session message cap: 40. Server-enforced.
- Per-IP-hash session creation cap: 5 sessions per 24h.
- If a runaway loop ships, the user can cost real money fast. Treat rate limits as load-bearing.

## When in doubt

- Cut scope, don't add it.
- Ship the chat working end-to-end before polishing the landing.
- Read Doc's prompt before writing anything in Doc's voice.
- Default to "this is for a weekend POC, not a production app."

## Reference files

- `design.md` (root or docs/): full product design doc, v0.3.
- `build-spec.md` (root or docs/): the focused build spec for this POC.
- `lib/doc-prompt.ts`: Doc's system prompt — the IP.
