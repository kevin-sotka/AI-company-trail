# AI Company Trail — POC Build Spec

**Goal:** Ship a public URL this weekend that lets anyone play a chat-based business planning game with a character named Doc, captures emails, and signals willingness to pay.

**Time budget:** ~weekend. If it takes longer, scope is wrong, cut features.

**Not in scope (do not build, even if tempted):** accounts, payments processing logic, the homestead visualization, structured JSON output from Doc, spreadsheet generation, plan state UI, admin dashboard, message editing, dark mode toggle, native apps, PWA installation flow.

---

## What we're building

One Next.js app deployed to Vercel. Two surfaces sharing the same URL:

1. **Landing section** — pitches the experience, has a CTA to start the chat, and an email capture. Optionally a "reserve early access for $X" Stripe Checkout link.
2. **Chat surface** — full-screen conversation with Doc, mobile-first, plain text streaming. Doc's system prompt is loaded server-side and never exposed to the client.

The user lands on the page, reads the pitch, clicks "Saddle up," and drops into the chat. Their conversation persists across refreshes via a session cookie. When they finish (or wander off), they can drop an email at the campfire.

## Tech stack

- **Framework:** Next.js 14+ App Router, TypeScript.
- **Hosting:** Vercel.
- **LLM:** Anthropic Claude (Sonnet — current model). Streaming responses.
- **Database:** Supabase (Postgres). Two tables: `sessions`, `messages`. Optional: `email_signups`.
- **Styling:** Tailwind. Mobile-first. Don't over-design; Doc's voice carries the brand.
- **Analytics:** Posthog (free tier) for funnel events. Use the JS snippet.
- **Payments (optional):** Stripe Payment Link only. No webhook logic, no checkout SDK. A hosted link is enough to measure intent.

## Data model

```sql
-- sessions
id uuid primary key default gen_random_uuid()
created_at timestamptz default now()
last_active_at timestamptz default now()
message_count int default 0
reached_end boolean default false
email text -- nullable, captured later
user_agent text
ip_hash text -- for rate-limit + abuse, NOT stored as plaintext IP

-- messages
id uuid primary key default gen_random_uuid()
session_id uuid references sessions(id)
role text -- 'user' | 'assistant'
content text
created_at timestamptz default now()

-- email_signups (optional separate table)
id uuid primary key default gen_random_uuid()
session_id uuid references sessions(id)
email text not null
created_at timestamptz default now()
```

Session ID lives in an httpOnly cookie. No accounts.

## API routes

**`POST /api/chat`**
Body: `{ message: string }`. Reads session ID from cookie (creates new session if absent). Loads conversation history from Supabase. Calls Claude with Doc's system prompt + history + new user message. Streams response back to client. After completion, persists both user message and full assistant response to `messages`. Updates `sessions.last_active_at` and `message_count`.

**`POST /api/email`**
Body: `{ email: string }`. Reads session ID from cookie. Inserts into `email_signups` and updates `sessions.email`. Returns 200.

That's it. Two routes.

## Doc system prompt

Lives in `lib/doc-prompt.ts` as an exported constant. Loaded server-side on every chat call. Never sent to the client. The current v0.2 of the Doc prompt should be used as-is. (Kevin has it; paste it into the file.)

## Rate limits and abuse protection

- Per-session message cap: **40 messages**. After 40, Doc politely wraps the journey ("looks like we've hit the end of the trail, pardner — wagon's gettin' tired"). Server-side enforcement, not client-side.
- Per-IP-hash session creation cap: 5 sessions per 24 hours. Prevents one bad actor from racking up costs.
- Anthropic console hard budget cap: set to $100/month for the test. Increase only if data justifies it.
- Max input length per message: 2000 characters. Reject longer with a friendly client-side message.

## UI — landing section

Above the fold:

- **Headline** in Doc's voice. Something like: "The AI Company Trail — saddle up and turn that idea into a real Phase 1 plan, with help from Doc." (Kevin will tune.)
- **Two-line subhead** explaining what the player's about to do. ~20 minutes, conversational, ends with a real plan.
- **Primary CTA button:** "Saddle up — talk to Doc." Big, gold, unmissable.
- **Secondary visual:** a simple frontier illustration or an emoji-driven aesthetic. Don't over-invest. SVG line-drawing of a wagon is fine. No pixel art for POC.

Below the fold:

- **Brief explainer** — three short blocks: "What it is / What you'll get / What it costs." Final block honestly says "free to play, optional paid export later."
- **Email capture:** "Want updates from the homestead? Drop your email by the campfire." Single email field + button.
- **Optional price anchor:** "Reserve early access to the full export ($XX)" → Stripe Payment Link. Only include if Stripe is set up; don't block ship on this.

Mobile-first. Stack vertically. Don't use a side-by-side layout on phone.

## UI — chat surface

Triggered by the CTA. Either a separate route (`/chat`) or a state change on the same page. Either is fine.

- **Top bar:** "AI Company Trail" + small text "with Doc" + a back/close button to return to landing.
- **Message stream:** standard chat layout. Doc's messages aligned left, user's aligned right. Auto-scroll to bottom on new message.
- **Input:** single textarea pinned to bottom, send button. Enter sends. Shift+enter adds a newline. Show character counter when approaching 2000.
- **Streaming:** Doc's responses stream in token-by-token. Critical for the feel of a live conversation.
- **First load:** if the session has no messages, send an empty message to the API to let Doc kick off the conversation in character. (Or hardcode his greeting and stream subsequent turns. Either works.)
- **Loading states:** typing indicator while Doc is thinking. No skeleton screens.
- **End-of-session state:** when message count hits 40, or when Doc says something terminal-sounding, show a "Done? Save your spot" CTA that opens the email capture.

## Analytics events

Fire these from the client via Posthog:

- `landing_viewed`
- `cta_clicked`
- `chat_started` (first user message sent)
- `chat_milestone_5` (5 user messages)
- `chat_milestone_15` (15 user messages — proxy for completion)
- `chat_ended` (40 message cap hit OR user closed)
- `email_submitted`
- `price_anchor_clicked` (if Stripe link in place)

Pass session ID as a property so you can join with transcript data later.

## Environment variables

```
ANTHROPIC_API_KEY=
NEXT_PUBLIC_POSTHOG_KEY=
NEXT_PUBLIC_POSTHOG_HOST=https://us.posthog.com
SUPABASE_URL=
SUPABASE_ANON_KEY=
SUPABASE_SERVICE_KEY=  # server-side only, never exposed
STRIPE_PAYMENT_LINK_URL=  # optional, just a URL
```

## Build order — do these in sequence

1. **Spin up Next.js + Tailwind + Supabase project.** Get hello-world deployed to Vercel. Don't skip this — verify the deploy pipeline works before writing real code.
2. **Create Supabase tables.** Run the schema above as a migration.
3. **Wire up `/api/chat`** with Claude streaming. Use Anthropic SDK. Stub out Doc's prompt with a placeholder if needed; wire the full prompt last. Test from a curl or a temporary debug page.
4. **Build the chat UI.** Single page, vertical stack, ugly is fine. Get streaming working end-to-end. This is the hardest piece — get it solid before polishing.
5. **Add session persistence** — cookie-based session ID, message history loaded from Supabase on page load.
6. **Build the landing page.** Above-the-fold + below-the-fold. Email capture wired to `/api/email`.
7. **Add Posthog.** Fire the events.
8. **Add rate limits and message cap.** Don't skip — abuse can be real.
9. **Drop in the real Doc prompt.** Test a full session end-to-end yourself.
10. **Polish:** loading states, error handling, mobile spacing.
11. **Deploy, share with 3 people you trust, watch them play, fix the obvious stuff, then expand.**

## What "done for the weekend" looks like

A URL Kevin can DM to a friend and they can play through a full Doc conversation on their phone, refresh mid-session and pick up where they left off, and drop an email at the end. Funnel events flow into Posthog. Transcripts in Supabase queryable from the dashboard. No payments logic, no homestead, no spreadsheet. That's the POC.

If anything in scope above feels like it'll bust the timeline, cut from the bottom: Stripe link first, then Posthog (use Vercel Analytics if needed), then the email capture if truly desperate. Do not cut session persistence, rate limits, or transcript storage — those are load-bearing.
