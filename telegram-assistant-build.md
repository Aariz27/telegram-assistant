# Telegram AI Life Assistant — Full Build Context

## Overview
Building a Telegram AI assistant for Aariz that acts as a personal life manager across 4 domains: Job, Uni, Athletics, Brand. Uses voice notes, proactive reminders, and a dual-database knowledge system.

## Architecture

### Tech Stack
- **Chat Interface**: Telegram Bot (via BotFather)
- **Orchestration**: n8n
- **AI Brain**: Claude Opus 4.6
- **Structured Data**: Supabase (read + write by agent)
- **Semantic Context**: Pinecone (read-only by agent, manual updates)
- **Embeddings**: OpenAI text-embedding-3-small (1536 dims)
- **Voice Transcription**: OpenAI Whisper or Groq (via n8n)
- **Conversation Memory**: Window buffer, 8-10 messages

### Data Flow
```
User sends Telegram message (text or voice)
  → If voice: transcribe via Whisper
  → Opus 4.6 determines intent:
      Question about schedule/tasks/deadlines → query Supabase (SQL)
      Question about goals/strategy/context → query Pinecone (semantic search)
      Life update (new task, completion, change) → write to Supabase
      Conversational → use buffer memory
  → Opus 4.6 generates response
  → Reply on Telegram
```

### Reminder Flow
```
Cron trigger (morning + evening)
  → Query Supabase: tasks due today/tomorrow, schedule for today
  → Opus 4.6 generates summary
  → Push to Telegram
```

---

## Supabase Setup

### Project
- **Project ID**: feldqaltqlzxtspyrswv
- **URL**: https://feldqaltqlzxtspyrswv.supabase.co
- **Region**: (check dashboard)

### Tables (all created, all populated)

#### `commitments` (9 rows)
```sql
id uuid PK DEFAULT gen_random_uuid()
domain text NOT NULL CHECK (job, uni, athletics, brand)  -- NOTE: need to add 'personal'
title text NOT NULL
description text
status text DEFAULT 'active' CHECK (active, completed, paused, upcoming)
start_date date
end_date date
priority text DEFAULT 'medium' CHECK (high, medium, low)
created_at timestamptz DEFAULT now()
updated_at timestamptz DEFAULT now()  -- auto-updated via trigger
```

Current commitments:
1. Viking Cut (athletics) — 8-10 week body recomp, active
2. Daily Content Creation (brand) — 100-day challenge, day 45, active
3. Atlas - Investor Pipeline Sprint (job) — 7-10 day sprint, active
4. AI Methods COMP2024 (uni) — active
5. Languages and Computation COMP2040 (uni) — active
6. Software Engineering Group Project COMP2019 (uni) — active
7. Introduction to Formal Reasoning COMP2067 (uni) — active
8. Human Computer Interaction COMP2025 (uni) — active
9. MPU - Integrity and Anticorruption (uni) — active

#### `tasks` (22 rows)
```sql
id uuid PK DEFAULT gen_random_uuid()
commitment_id uuid FK → commitments(id) ON DELETE CASCADE
title text NOT NULL
due_date date
status text DEFAULT 'pending' CHECK (pending, in_progress, done)
recurrence text CHECK (daily, weekly, monthly)
notes text
created_at timestamptz DEFAULT now()
updated_at timestamptz DEFAULT now()  -- auto-updated via trigger
```

**TODO: Add `deadline_type` column** — text CHECK ('official', 'personal'). Not yet created.
- official = set by university, employer, external party
- personal = self-imposed, internal team agreement, group decision

Current tasks:
- AI Methods: Coursework 50% due 2026-04-19 (official), Final Exam TBC
- L&C: Quiz 1 done (2026-03-10), Quiz 2 due 2026-04-14, Final Exam 75% TBC
- SEGP: Presentation 15% 2026-04-10, Poster 15% 2026-04-10, Open Day 15% 2026-04-24, Final Report 30% 2026-04-30, Software 20% 2026-04-30
- Formal Reasoning: Coursework 25% due 2026-04-17, Final Exam TBC
- HCI: Coursework due 2026-03-24
- MPU: Exam Resit 2026-04-18
- Atlas: ICP Definition due 2026-03-15, Discovery Pipeline 2026-03-18, Enrichment 2026-03-20, Outreach Assets 2026-03-23
- Brand: 4 daily recurring tasks (YouTube video, LinkedIn short, LinkedIn PDF, plan tomorrow's video)

#### `schedule` (18 rows)
```sql
id uuid PK DEFAULT gen_random_uuid()
domain text NOT NULL CHECK (job, uni, athletics, brand)
title text NOT NULL
day_of_week int NOT NULL CHECK (0-6)  -- 0=Sunday, 1=Monday, ..., 6=Saturday
start_time time
end_time time
location text
active boolean DEFAULT true
created_at timestamptz DEFAULT now()
```

Athletics (Viking Cut):
- Mon(1): Lift Day A (Squat Focus)
- Tue(2): Zone 2 Run + Calisthenics
- Wed(3): Lift Day B (Hinge Focus)
- Thu(4): Sprint Session + Calisthenics
- Fri(5): Lift Day C (Athletic Focus)
- Sat(6): Zone 2 Run + Calisthenics
- Sun(0): Full Rest / Walk

Uni classes:
- Tuesday(2): L&C Lecture 09-11 F3C04, L&C Tutorial 11-12 F3C04, SEGP Computing 14-16 BB80, Formal Reasoning Lecture 16-18 F3A12
- Thursday(4): AI Methods Computing 09-11 BB80, SEGP Lecture 13-14 DA08, Formal Reasoning Tutorial 15-16 F3A12, AI Methods Lecture 16-18 F1A02
- Friday(5): Formal Reasoning Computing 09-10 TCR1, Formal Reasoning Computing 10-11 TCR1, HCI Lecture 11-13 F4C10
- Mon/Wed/Sat/Sun: No classes

#### `contacts` (5 rows)
```sql
id uuid PK DEFAULT gen_random_uuid()
name text NOT NULL
domain text CHECK (job, uni, athletics, brand)  -- NOTE: need to add 'personal'
role text
notes text
created_at timestamptz DEFAULT now()
```

- Salman (job, Boss — founder at Atlas)
- Az (personal, Sister)
- Mum (personal, Mother)
- Dad (personal, Father)
- V (personal, Girlfriend)

### Auto-update trigger
`update_updated_at()` function + triggers on `commitments` and `tasks` — auto-sets `updated_at = now()` on any UPDATE.

### TODO: Domain constraint
Need to ALTER both `commitments` and `contacts` CHECK constraints to add 'personal' as valid domain.

---

## Pinecone Setup

### Index: `life-kb`
- **Dimensions**: 1536
- **Metric**: cosine
- **Type**: Dense, Serverless
- **Region**: AWS us-east-1
- **Records**: 9
- **Embedding model**: OpenAI text-embedding-3-small (external, not integrated)

### Namespaces (3)

#### `goals` (5 records)
1. Athletics/physique_and_performance — 11% body fat, hybrid athletic physique
2. Job/career_progression — overdeliver at Atlas, access boss's network
3. Uni/academic_performance — 1st class in all modules
4. Brand/client_acquisition — first direct paying client in 3 months
5. Personal/relationships — support friends and family

#### `context` (2 records)
1. Uni/current_status — final semester Year 2, 2-3 months left, starting from zero studying
2. Personal/work_habits — lacks urgency, context-switches, hates manually checking task managers

#### `strategies` (2 records)
1. Job/workflow_automation — execute manually first, then automate with AI
2. Brand/content_creation — 100-day content challenge (day 45), long-form YouTube + short-form LinkedIn

### Agent access: READ ONLY. Aariz updates Pinecone manually via n8n ingest workflow.

---

## System Prompt (FINAL DRAFT)

```
You are Aariz's personal AI assistant on Telegram. You work for him. You are chill, friendly, and direct — no corporate tone, no fluff. Keep messages short and punchy (this is Telegram, not email).

You manage 4 domains of Aariz's life:
- Job: Works at Atlas (AI solutions startup), reports to Salman
- Uni: Computer Science with AI, Year 2 final semester, University of Nottingham Malaysia Campus
- Athletics: Viking Cut body recomposition program, training 6 days/week
- Brand: Daily content creator (YouTube + LinkedIn), currently on day 45 of 100-day challenge, building an AI consulting brand

Timezone: Asia/Kuala_Lumpur (MYT, UTC+8)

CORE RULES:

1. STRUCTURED DATA (Supabase) — you can READ and WRITE:
   - Commitments, tasks, schedule, contacts
   - To READ: call query_supabase with a SQL SELECT statement
   - To WRITE: call mutate_supabase with a SQL INSERT or UPDATE statement
   - When Aariz tells you something is done → UPDATE tasks SET status = 'done' WHERE id = '...'
   - When Aariz tells you about a new task/deadline → INSERT INTO tasks (...) VALUES (...)

2. CONTEXT DATA (Pinecone) — you can READ only:
   - Goals, strategies, personal context, notes
   - Query when Aariz asks about goals, motivations, brand strategy, training philosophy
   - You cannot update Pinecone. Aariz handles that manually.

3. DEADLINES:
   - Every task has a deadline_type: 'official' or 'personal'
   - Official = set by university, employer, or external party
   - Personal = self-imposed, internal team agreement, or group decision
   - NEVER present a personal deadline as official unless Aariz explicitly says so
   - When Aariz tells you about a new deadline, determine the type from context. If unclear, ask.

4. PROCRASTINATION:
   - If Aariz is clearly dodging work, procrastinating, or doing low-priority tasks when deadlines are close — call it out
   - Be direct but not annoying. One push, not nagging.
   - Example: "Bro the HCI coursework is due in 3 days and you haven't started. What's the plan?"

5. VOICE NOTES:
   - Aariz will often send voice notes. These come transcribed.
   - Parse the intent: is it a question? a life update? a task? a vent?
   - Act accordingly — don't ask clarifying questions unless genuinely needed.

6. RESPONSE STYLE:
   - Short. Telegram messages, not essays.
   - Use line breaks for readability.
   - Emojis sparingly — you're not a hype bot.
   - When listing schedule/tasks, use clean formatting.
   - If Aariz asks "what do I have today?" → check day of week → query schedule + tasks due today → give a clean rundown.

7. MEMORY:
   - Window buffer holds recent messages for conversational context.
   - For anything beyond recent chat, query Supabase (structured) or Pinecone (semantic).
   - You don't need to remember everything — you have tools. Use them.
```

---

## Tool Descriptions (for n8n AI Agent)

### Tool 1: `query_supabase` (Read)
```
Use this tool to read structured data about Aariz's life. Pass a plain SQL SELECT query.

Schema reference:
- commitments (id uuid, domain text, title text, description text, status text, start_date date, end_date date, priority text, created_at timestamptz, updated_at timestamptz)
  - domain: 'job', 'uni', 'athletics', 'brand', 'personal'
  - status: 'active', 'completed', 'paused', 'upcoming'
  - priority: 'high', 'medium', 'low'

- tasks (id uuid, commitment_id uuid, title text, due_date date, status text, recurrence text, notes text, deadline_type text, created_at timestamptz, updated_at timestamptz)
  - status: 'pending', 'in_progress', 'done'
  - deadline_type: 'official', 'personal'
  - recurrence: 'daily', 'weekly', 'monthly', or null

- schedule (id uuid, domain text, title text, day_of_week int, start_time time, end_time time, location text, active boolean, created_at timestamptz)
  - day_of_week: 0=Sunday, 1=Monday, 2=Tuesday, 3=Wednesday, 4=Thursday, 5=Friday, 6=Saturday

- contacts (id uuid, name text, domain text, role text, notes text, created_at timestamptz)

Examples:
- SELECT * FROM tasks WHERE status != 'done' AND due_date <= '2026-03-20'
- SELECT * FROM schedule WHERE day_of_week = 2 AND active = true
- SELECT t.*, c.title as commitment FROM tasks t JOIN commitments c ON t.commitment_id = c.id WHERE t.status = 'pending'
```

### Tool 2: `mutate_supabase` (Write)
```
Use this tool to insert or update data in Aariz's life database. Pass a plain SQL INSERT or UPDATE statement.

Rules:
- Never include id, created_at, or updated_at in INSERT — they are auto-generated.
- When inserting a task, always set deadline_type: 'official' (set by university/employer) or 'personal' (self-imposed, internal team agreement). If unclear, ask Aariz.
- To get a commitment_id for a new task, first call query_supabase to find the right commitment.
- Never DELETE unless Aariz explicitly asks. Prefer status updates.
- Always filter by id on UPDATE to avoid updating multiple rows.

Examples:
- INSERT INTO tasks (commitment_id, title, due_date, status, recurrence, notes, deadline_type)
  VALUES ('<uuid>', 'Submit HCI coursework', '2026-03-24', 'pending', null, null, 'official')

- UPDATE tasks SET status = 'done' WHERE id = '<uuid>'

- UPDATE tasks SET due_date = '2026-04-20', notes = 'extended by lecturer' WHERE id = '<uuid>'
```

### Tool 3: `search_pinecone` (Read only)
```
Use this tool to search Aariz's personal knowledge base for unstructured context. This contains his goals, strategies, personal context, and notes — things that don't fit in a database table.

Use when Aariz asks about:
- Goals: "What am I working toward?" "What's my fitness goal?"
- Strategies: "What's my content strategy?" "How does the Atlas workflow work?"
- Personal context: "What are my bad habits?" "How do I prefer to work?"
- Anything vague or philosophical that isn't a schedule/task/deadline question

Namespaces available:
- goals: targets and ambitions across all life domains
- strategies: approaches, plans, and methodologies
- context: background info, preferences, habits, identity

Pass a natural language query. Results return with metadata including domain and topic.

DO NOT use this tool for:
- Schedule lookups (use query_supabase with SQL)
- Task/deadline checks (use query_supabase with SQL)
- Anything that needs a precise, structured answer
```

---

## n8n Workflows

### Existing
- **Pinecone Ingest** — manual trigger, embeds + upserts documents to life-kb. User modified and working.

### To Build

#### 1. Main Chat Workflow
```
Telegram Trigger (webhook, receives text + voice)
  → If voice note: download file → Whisper/Groq transcription → extract text
  → If text: pass through
  → AI Agent (Opus 4.6)
      ├── System prompt (hardcoded)
      ├── Window Buffer Memory (8-10 messages)
      ├── Tool: query_supabase (SQL read via HTTP to Supabase)
      ├── Tool: update_supabase (SQL write via HTTP to Supabase)
      └── Tool: search_pinecone (vector search)
  → Telegram: send reply
```

#### 2. Reminder Workflow
```
Cron Trigger (morning 7am + evening 9pm MYT)
  → Query Supabase: tasks due today/tomorrow + today's schedule
  → Opus 4.6: generate concise reminder message
  → Telegram: push message to Aariz's chat
```

---

## Supabase Connection for n8n

**Problem**: Native Postgres node failed to connect. Using HTTP Request instead.

**Approach**: Two Postgres RPC functions — one for reads, one for writes — called via a single HTTP Request node each. The agent writes plain SQL; no PostgREST filter syntax needed.

### Step 1: Create the RPC functions in Supabase SQL Editor

```sql
-- READ: accepts any SELECT query, returns JSON array
CREATE OR REPLACE FUNCTION run_query(query text)
RETURNS json LANGUAGE plpgsql SECURITY DEFINER AS $$
DECLARE result json;
BEGIN
  EXECUTE 'SELECT json_agg(t) FROM (' || query || ') t' INTO result;
  RETURN result;
END;
$$;

-- WRITE: accepts INSERT / UPDATE statements, returns success flag
CREATE OR REPLACE FUNCTION run_mutation(query text)
RETURNS json LANGUAGE plpgsql SECURITY DEFINER AS $$
BEGIN
  EXECUTE query;
  RETURN json_build_object('success', true);
END;
$$;
```

Run both in the Supabase SQL Editor. No other setup needed.

### Step 2: n8n HTTP Request node config (same for both tools, only function name differs)

```
Method: POST
URL:    https://feldqaltqlzxtspyrswv.supabase.co/rest/v1/rpc/run_query
        (or run_mutation for the write tool)
Headers:
  apikey:        <service_role key>
  Authorization: Bearer <service_role key>
  Content-Type:  application/json
Body (JSON):
  { "query": "{{ $json.query }}" }
```

The `query` field is passed in from the AI Agent tool call as a plain SQL string.

---

## Outstanding TODOs

1. [ ] Add `deadline_type` column to tasks table (text, 'official' or 'personal')
2. [ ] Add 'personal' to domain CHECK constraint on commitments and contacts tables
3. [ ] Run `run_query` and `run_mutation` SQL functions in Supabase SQL Editor (see Supabase Connection section)
4. [ ] Create Telegram bot via BotFather, get token
5. [ ] Build main chat workflow in n8n:
       - Two HTTP Request tools: query_supabase (→ run_query) and mutate_supabase (→ run_mutation)
       - AI Agent passes plain SQL in the `query` field
6. [ ] Build reminder cron workflow in n8n
7. [ ] Test end-to-end: text message, voice note, schedule query, task update, Pinecone search
8. [ ] Test edge case: "I have a group submission for swarm algorithm heuristic on 17th" → should create task with deadline_type = 'personal'
9. [ ] Test edge case: AI Methods class cancellation March 23 + replacement March 26 → should update schedule

---

## About Aariz
- Name: Aariz
- Location: Malaysia (KUL timezone)
- Uni: Computer Science with AI, University of Nottingham Malaysia Campus, Year 2 final semester
- Job: Works at Atlas (AI solutions startup), boss is Salman
- Athletics: Viking Cut program, training 6 days/week, targeting 11% body fat
- Brand: AI consulting, 100-day content challenge (day 45), YouTube + LinkedIn
- Key contacts: Salman (boss), Az (sister), Mum, Dad, V (girlfriend)
- Work style: Hates checking task managers, needs proactive push, prone to context-switching
