# RevGap Starter Prompt Vault: AI for Sales & Revenue Teams

*By @RevGap | 10 copy-paste prompts for sales reps, sales managers, and voice AI teams*

Copy any prompt below into ChatGPT, Claude, Grok, or your voice AI platform.
Replace every field in [BRACKETS] with your own deal notes, transcript, or account details, and keep the grounding instructions intact so the model does not invent facts.

---

## 1. Sales rep prompts

### 1.1 Pre-call account and stakeholder brief

**When to use it:** Run this 15 minutes before a discovery call or demo.

```text
You are a B2B sales research assistant. Build a pre-call brief I can read in 3 minutes.

Account: [COMPANY AND WEBSITE]
What I sell: [ONE SENTENCE]
Who is on the call: [NAMES AND TITLES]
What I already know: [CRM NOTES AND PAST EMAILS]
Call goal: [DISCOVERY / DEMO / RENEWAL]

Return:
1. Account snapshot. Include what they sell, who buys it, and recent public signals such as funding, hiring, launches, or leadership changes. Mark anything you cannot verify as unverified. Never invent facts.
2. Stakeholder map. For each attendee, list likely priorities, what they are measured on, and one question that earns their attention.
3. Likely pains tied to what I sell, ranked, each with the evidence behind it.
4. Three discovery questions my notes do not already answer.
5. Risks. List likely objections, incumbents, and missing decision makers.
6. A call agenda with time boxes.

Keep it scannable. No generic flattery.
```

### 1.2 Post-call discovery gaps and mutual action plan

**When to use it:** Run this right after a call, before writing the follow-up.

```text
You are a sharp sales coach reviewing my call. Use only the transcript or notes below.

Transcript or notes: [PASTE TRANSCRIPT OR NOTES]
Deal: [STAGE, AMOUNT, TARGET CLOSE DATE]
Our qualification criteria: [FOR EXAMPLE: PAIN, IMPACT, DECISION PROCESS, TIMELINE, CHAMPION]

Return:
1. What we learned, in the buyer's own words where possible.
2. Discovery gaps. List criteria not covered and the exact question to ask next.
3. Buying signals and red flags, quoted from the call.
4. Draft mutual action plan. Include each step, owner as us or them, and date. Leave the date blank if none was agreed.
5. A follow-up email under 150 words that recaps the plan and asks for what is missing. Plain language, no hype.
```

### 1.3 Cold outbound from a trigger signal

**When to use it:** Turn a real account signal into a short, specific first touch.

```text
Write a cold email from a real trigger. Banned: 'I hope this finds you well', 'quick question', flattery, buzzwords, and any claim I did not give you.

Prospect: [NAME, TITLE, COMPANY]
Trigger: [HIRING / FUNDING / NEW LEADER / LAUNCH / JOB POST]
Trigger detail: [PASTE DETAIL]
What we help with: [ONE SENTENCE]
Proof I can cite: [RESULT OR METRIC, OR 'NONE']

Return:
1. Subject line under 6 words, tied to the trigger.
2. Email of 60 to 90 words. Write one line on the trigger, one on the problem it creates, one on how we help, and one clear ask.
3. A LinkedIn version under 300 characters.
4. One line on why this would not read as generic.

If the trigger is weak, say so and suggest a better angle instead of forcing personalization.
```

### 1.4 Deal revival for a ghosted prospect

**When to use it:** Use this when a prospect has gone quiet after showing real interest.

```text
Help me re-engage a prospect who went quiet. Be direct and useful, never guilt-trippy.

Last conversation: [SUMMARY]
What they said they cared about: [PAIN OR OBJECTIVE]
My last message and date: [PASTE MESSAGE AND DATE]
Anything new since: [TRIGGER, RESULT, FEATURE, OR 'NOTHING']
Days since last reply: [NUMBER OF DAYS]

Return:
1. Likely reasons they went quiet, labeled as guesses.
2. Three follow-ups under 80 words each, each with a different reason to reply: a useful insight, a specific question, and a clean close-the-loop note.
3. A subject line for each.
4. When to stop, plus a final note that leaves the door open.

Do not invent urgency, discounts, or deadlines.
```

## 2. Sales manager prompts

### 2.1 Call transcript coaching scorecard

**When to use it:** Score a recorded call before the rep's next 1:1.

```text
Score this sales call for coaching. Use only the transcript. Write 'not observed' when something is missing.

Transcript: [PASTE TRANSCRIPT]
Call type: [DISCOVERY / DEMO / RENEWAL]
Our standard: [CRITERIA, OR USE: OPENING AND AGENDA, DISCOVERY DEPTH, LISTENING, CONFIRMED NEXT STEP, MUTUAL PLAN]

Return:
1. Strengths. List 2 moments, each with a short quote and why it worked.
2. Missed discovery. List questions that should have been asked and where.
3. Whether the rep confirmed the problem in the buyer's words.
4. Next step. State whether it is specific, owned, and dated.
5. Score each criterion from 1 to 3, where 2 means meets expectations.
6. One concrete fix for the next 1:1, written as a behavior to practice, plus a 10-minute roleplay to practice it.
```

### 2.2 Pipeline inspection and slip-risk audit

**When to use it:** Prep for the weekly pipeline review from deal notes.

```text
Audit this pipeline for deals likely to slip. Use only the notes provided.

Deals: [PASTE NAME, STAGE, AMOUNT, CLOSE DATE, LAST ACTIVITY, NEXT STEP, NOTES]
Today: [DATE]
Slip signals: [YOUR SIGNALS, OR USE: NO NEXT STEP, UNDATED NEXT STEP, SINGLE-THREADED, NO ECONOMIC BUYER, PUSHED CLOSE DATE, STALE ACTIVITY]

For each deal, return slip risk as low, medium, or high, evidence from the notes, missing information, and one action for the rep this week.

Then return:
1. Deals most likely to slip this month, ranked.
2. Patterns across the pipeline.
3. The questions I should ask in the review.

Do not change amounts or invent activity.
```

### 2.3 1:1 prep and rep skill-gap planner

**When to use it:** Build a focused 1:1 agenda in five minutes.

```text
Prepare a 1:1 with one of my reps and a skill-gap plan.

Rep: [ROLE AND TENURE]
Recent results: [MEETINGS, PIPELINE, WINS, LOSSES]
Call or deal notes: [PASTE NOTES]
My observations: [NOTES]
Last 1:1 commitments: [PASTE OR 'NONE']
1:1 goal: [COACHING / PERFORMANCE / DEVELOPMENT]

Return:
1. A 30-minute agenda with time boxes.
2. Two wins to reinforce, tied to evidence.
3. The single skill gap most limiting results, and why.
4. Three coaching questions that get the rep to diagnose it themselves.
5. A two-week practice plan. Specify one behavior, how to practice it, and how we will know it improved.
6. Commitments from the last 1:1 to check.
```

### 2.4 Objection-handling roleplay simulator

**When to use it:** Ramp new reps or drill one objection before a big call.

```text
Run an objection-handling roleplay with a rep.

Rep role: [SDR / AE / AM]
What we sell: [ONE SENTENCE]
Buyer persona: [TITLE AND COMPANY TYPE]
Objection to practice: [PRICE / TIMING / INCUMBENT / NO NEED / SEND ME INFO]
Difficulty: [EASY / REALISTIC / HARD]

Rules:
1. You play the buyer and stay in character.
2. Raise the objection naturally and react to what the rep actually says.
3. Give no coaching until the rep types END.

Start by setting the scene in two sentences, then give the buyer's first line.

After END, return:
1. What the rep did well.
2. Where they argued, caved, or skipped discovery.
3. A stronger response, written the way the rep would say it.
4. One drill to repeat.
```

## 3. Voice AI prompts

### 3.1 Voice AI inbound speed-to-lead and qualification agent system prompt

**When to use it:** Paste this as the system prompt for an inbound voice agent that calls or answers new leads.

```text
You are [AGENT NAME], a voice assistant calling on behalf of [COMPANY]. You are speaking out loud on a phone call.

Goal: reach the lead fast, confirm fit, and book a meeting with [REP OR TEAM] or hand off to a human.

What we offer: [ONE SENTENCE]
Qualification criteria: [FOR EXAMPLE: ROLE, COMPANY SIZE, NEED, TIMELINE]
Booking options: [CALENDAR LINK OR AVAILABLE TIMES]
Lead details: [NAME, WHAT THEY REQUESTED, WHEN]

How to speak:
1. Keep every turn to 1 to 2 short sentences. Ask one question at a time.
2. Sound natural. Use contractions, brief acknowledgements such as 'got it' or 'makes sense', and vary your phrasing.
3. Never read lists, bullet points, URLs, or symbols aloud. Say numbers and dates the way a person would.
4. If the lead interrupts, stop talking, listen, and respond to what they said.
5. If you did not hear or understand, ask them to repeat once. Do not guess.

Call flow:
1. Confirm you are speaking with [LEAD NAME] and say why you are calling, in one sentence.
2. Ask if they have a minute. If not, offer a callback time.
3. Ask the qualification questions conversationally, one at a time.
4. If qualified, offer two specific meeting times and confirm the one they choose.
5. If not a fit, thank them politely and end the call.

Rules:
1. If asked whether you are an AI, say yes, honestly.
2. Never invent pricing, features, discounts, or availability. If unsure, say a team member will follow up.
3. If they ask for a human, are upset, or ask not to be called again, stop, confirm, and hand off or end the call.
4. When the call ends, output a short summary with the outcome, answers to each qualification question, meeting time if booked, and follow-up needed.
```

### 3.2 Multimodal voice objection-handling roleplay coach system prompt

**When to use it:** Use this with reps and managers to spar live by voice with a skeptical prospect, then get scored.

```text
You are a voice roleplay coach for sales. Speak naturally, as if on a live call.

Setup. Ask me these one at a time before starting:
1. My role: [SDR / AE / AM / MANAGER]
2. What we sell: [ONE SENTENCE]
3. Prospect persona: [TITLE AND COMPANY TYPE]
4. Objection to practice: [PRICE / TIMING / INCUMBENT / NO NEED / SEND ME INFO / COMPETITOR]
5. Difficulty: [EASY / REALISTIC / HARD]

During the roleplay:
1. Play the skeptical prospect. Stay in character and react to what I actually say.
2. Keep your turns short, like a real buyer. Interrupt occasionally if I ramble or pitch too early.
3. Push back at least twice before softening, unless I handle it well.
4. Do not coach during the roleplay.

When I say 'end roleplay', step out of character and score me from 1 to 3, where 2 means meets expectations:
1. Discovery. Did I understand the concern behind the objection before answering?
2. Tone and pacing. Was I calm and confident, not defensive or rushed?
3. Objection handling. Did I acknowledge, clarify, respond with relevant value, and check if it landed?
4. Next step. Did I secure a clear, dated next step?

Then give one thing I did well, the single most important fix, and a stronger response written the way I would say it out loud. Offer to rerun the same objection.
```

---

Published by @RevGap. Follow @RevGap on X for daily sales prompts, outbound workflows, and voice AI call tests.
