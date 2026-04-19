# Kindred — Product Plan
**Repository:** git@github.com:hiad/Kindred.git
**Status:** Pre-MVP · Bootstrapped
**Last updated:** April 19, 2026

---

## Vision

A dating app inspired by Tinder and Bumble where AI acts as a **conversation co-pilot** — not a replacement for the user. The AI helps people show up as their best, most authentic selves. It never speaks for them.

---

## Target Demographic

| Segment | Age | Pain Point |
|---|---|---|
| Primary | 25–35 | Frustrated with shallow swipe culture, willing to pay for better |
| Secondary | 35+ | Re-entering dating, high anxiety, values coaching |

---

## Core AI Features

### 1. Smart Icebreakers
- Generated from both users' profiles and shared interests
- Sent as the first message attributed to **Kindred** (not either user) — neutral, removes awkwardness
- Kicks off every new match automatically

### 2. Conversation Boost
- Detects when a conversation is slowing down
- Floating Kindred icon pulses when a suggestion is ready
- Subtle banner appears above chat input ("Things are slowing — want a suggestion?") with tap to reveal
- User approves, edits, or ignores — **never auto-sends**

### 3. Tone Control
- User selects their preferred style before sending suggestions
- Options: **Funny · Romantic · Direct**

### 4. Profile Intelligence *(post-MVP)*
- AI summarizes personality and compatibility from profile data
- Used to silently reorder the match queue (users feel in control, AI improves quality)

### 5. Post-date Feedback Loop *(post-MVP)*
- User rates how a date/conversation went
- Short structured debrief questions
- AI learns what messaging styles and match types work for this specific user

---

## AI Principles

- **Opt-in per feature** — users explicitly allow AI to read conversation content
- **Always human-approved** — no message is ever sent without the user tapping send
- **Optional transparency badge** — users can display "AI-assisted" on their profile
- **No ghostwriting** — the co-pilot suggests, the human decides

---

## Matching

- Swipe-based (users feel in control)
- AI silently reorders the queue using Profile Intelligence
- Profile = free-text bio + structured interest tags (no external account linking)

### Interest & Compatibility Tags

| Category | Type | Examples |
|---|---|---|
| Lifestyle | Required | fitness, travel, food, nightlife, homebody |
| Hobbies | Required | music, gaming, art, reading, cooking, hiking |
| Values | Required | family-oriented, career-focused, adventurous, spiritual |
| Relationship goal | Required | casual, serious, open to either |
| Communication style | Required | texter, caller, fast responder, slow responder |
| Lifestyle alignment | Required | smoking, drinking, kids (have / want / don't want) |
| Love language | Optional | words of affirmation, quality time, physical touch, acts of service, gifts |

> Max 5–8 tags selected per category to keep onboarding short. All fields feed the AI icebreaker and matching algorithm.

---

## Monetization

| Tier | Price | What's Included |
|---|---|---|
| Free | €0 | Swiping, matching, basic chat |
| Paid | €14.99/month | All AI features (icebreakers, coaching, tone control, feedback loop) |

> Price increases to €19.99/month once Conversation Boost and Feedback Loop ship.

The AI co-pilot **is** the product. The paywall is clear and justified.

---

## Safety

- Photo verification at launch
- ID verification + AI harassment detection post-MVP
- Key trust signal for 25–35 women demographic

---

## MVP Scope

**In for launch:**
- [ ] Swipe / match
- [ ] Profile (bio + interest tags)
- [ ] Basic chat
- [ ] AI icebreaker on match
- [ ] Tone control
- [ ] Photo verification
- [ ] Freemium paywall

**Deferred post-MVP:**
- Conversation Boost (requires conversation pattern detection)
- Post-date Feedback Loop (requires accumulated data)
- Profile Intelligence summaries (UI-facing)
- ID verification

---

## Go-to-Market

1. **Waitlist** — invite-only to build buzz and seed initial users
2. **Berlin launch** — concentrate users for real match density; founder is based here
3. **Bogota** — second city once Berlin retention is validated
4. **Expand** — additional cities based on metrics

> Note: Berlin requires GDPR compliance from day one — data processing agreements and privacy policy needed before launch. The opt-in per feature AI model already aligns with GDPR requirements.

---

## Tech Stack

| Layer | Technology | Owner |
|---|---|---|
| Mobile | React Native (Expo), iOS first | Frontend co-founder |
| Backend | Python | Backend co-founder |
| AI | Anthropic Claude API (fine-tune later) | Backend co-founder |

**Long-term moat:** fine-tune on accumulated Post-date Feedback Loop data.

---

## Team

| Role | Background |
|---|---|
| Frontend co-founder | React / React Native |
| Backend co-founder | Python, LLM/AI APIs, ML |

---

