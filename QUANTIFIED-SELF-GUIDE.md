# Quantified Self Agentic Team Guide

A reference architecture for building a multi-agent team that aggregates your complete digital footprint — health, time, tasks, knowledge, finances, habits — into a unified system for living more intentional, accomplished days.

This guide curates skills from the [Awesome OpenClaw Skills](README.md) list into a coherent team structure. Every skill listed here is already published in the [official OpenClaw skills repo](https://github.com/openclaw/skills/tree/main/skills).

---

## Table of Contents

- [Philosophy](#philosophy)
- [Team Architecture Overview](#team-architecture-overview)
- [Agent 1: The Collector](#agent-1-the-collector)
- [Agent 2: The Librarian](#agent-2-the-librarian)
- [Agent 3: The Analyst](#agent-3-the-analyst)
- [Agent 4: The Coach](#agent-4-the-coach)
- [Agent 5: The Orchestrator](#agent-5-the-orchestrator)
- [Recommended Stacks](#recommended-stacks)
- [Daily Workflow](#daily-workflow)
- [What's Missing](#whats-missing)

---

## Philosophy

The quantified self fails when it stays quantified. Numbers in silos — steps in Fitbit, tasks in Todoist, hours in Toggl, notes in Obsidian — produce dashboards, not wisdom. The goal isn't more data. It's better days that compound into a life well spent.

This architecture treats personal data as a **feedback loop**, not a scoreboard:

1. **Collect** everything, automatically, from every silo
2. **Remember** it in a unified, queryable memory
3. **Analyze** it for patterns you can't see yourself
4. **Coach** you through each day with those insights
5. **Orchestrate** the whole system so it runs without friction

Five agents. Five roles. One team.

---

## Team Architecture Overview

```
┌─────────────────────────────────────────────────────┐
│                  THE ORCHESTRATOR                     │
│         Coordinates all agents, manages state         │
│     agent-task-manager · piv · mission-control        │
└──────────┬──────────┬──────────┬──────────┬──────────┘
           │          │          │          │
     ┌─────▼────┐ ┌──▼───┐ ┌───▼───┐ ┌───▼────┐
     │COLLECTOR │ │LIBRA-│ │ANALYST│ │ COACH  │
     │          │ │RIAN  │ │       │ │        │
     │ Health   │ │      │ │Trends │ │Morning │
     │ Time     │ │Memory│ │Scores │ │Evening │
     │ Tasks    │ │Notes │ │Alerts │ │Habits  │
     │ Money    │ │Index │ │Report │ │Plans   │
     │ Calendar │ │PKM   │ │       │ │        │
     └──────────┘ └──────┘ └───────┘ └────────┘
```

---

## Agent 1: The Collector

**Role:** Pull data from every silo in your digital life. This agent runs on a schedule (or on demand) and normalizes raw data from wearables, apps, and services into a format the other agents can consume.

**Principle:** Collect wide, store local. Every data stream you add makes the Analyst smarter.

### Health & Biometrics

| Skill | What It Pulls |
|-------|---------------|
| [fitbit](https://github.com/openclaw/skills/tree/main/skills/mjrussell/fitbit/SKILL.md) | Sleep, heart rate, activity, SpO2 |
| [garmer](https://github.com/openclaw/skills/tree/main/skills/garrza/garmer/SKILL.md) | Garmin Connect activities, health data |
| [oura-analytics](https://github.com/openclaw/skills/tree/main/skills/kesslerio/oura-analytics/SKILL.md) | Oura Ring sleep, readiness, activity |
| [withings-health](https://github.com/openclaw/skills/tree/main/skills/hisxo/withings-health/SKILL.md) | Weight, body composition from Withings API |
| [dexcom](https://github.com/openclaw/skills/tree/main/skills/chris-clem/dexcom/SKILL.md) | Blood glucose via Dexcom G7/G6 |
| [calorie-counter](https://github.com/openclaw/skills/tree/main/skills/cnqso/calorie-counter/SKILL.md) | Daily calorie/protein intake, weight log |
| [diet-tracker](https://github.com/openclaw/skills/tree/main/skills/yonghaozhao722/diet-tracker/SKILL.md) | Daily diet and nutrition calculations |
| [fasting-tracker](https://github.com/openclaw/skills/tree/main/skills/jhillin8/fasting-tracker/SKILL.md) | Intermittent fasting windows, autophagy milestones |
| [personal-genomics](https://github.com/openclaw/skills/tree/main/skills/wkyleg/personal-genomics/SKILL.md) | Comprehensive local DNA analysis |
| [longevity-bio-dashboard](https://github.com/openclaw/skills/tree/main/skills/kunoiiv/longevity-bio-dashboard/SKILL.md) | NMN/senolytics stacks, fasting/plasma data |

### Time & Attention

| Skill | What It Pulls |
|-------|---------------|
| [toggl](https://github.com/openclaw/skills/tree/main/skills/clvrobj/toggl/SKILL.md) | Time entries from Toggl |
| [deepwork-tracker](https://github.com/openclaw/skills/tree/main/skills/adunne09/deepwork-tracker/SKILL.md) | Deep work sessions (start/stop/status), summaries |
| [timesheet](https://github.com/openclaw/skills/tree/main/skills/florianrauscha/timesheet/SKILL.md) | Time tracking via timesheet.io CLI |
| [pomodoro](https://github.com/openclaw/skills/tree/main/skills/snail3d/pomodoro/SKILL.md) | Pomodoro sessions with task tracking |

### Tasks & Projects

| Skill | What It Pulls |
|-------|---------------|
| [todoist](https://github.com/openclaw/skills/tree/main/skills/mjrussell/todoist/SKILL.md) | Tasks and projects from Todoist |
| [linear](https://github.com/openclaw/skills/tree/main/skills/manuelhettich/linear/SKILL.md) | Linear issues and projects |
| [omnifocus](https://github.com/openclaw/skills/tree/main/skills/coyote-git/omnifocus-automation/SKILL.md) | OmniFocus tasks, projects, folders (macOS) |
| [pndr](https://github.com/openclaw/skills/tree/main/skills/dgershman/pndr/SKILL.md) | Ideas, tasks, journal, habits, package tracking |

### Calendar & Commitments

| Skill | What It Pulls |
|-------|---------------|
| [google-calendar](https://github.com/openclaw/skills/tree/main/skills/adrianmiller99/google-calendar/SKILL.md) | Google Calendar events |
| [apple-calendar](https://github.com/openclaw/skills/tree/main/skills/tyler6204/apple-calendar/SKILL.md) | Apple Calendar.app events (macOS) |
| [caldav-calendar](https://github.com/openclaw/skills/tree/main/skills/asleep123/caldav-calendar/SKILL.md) | CalDAV calendars (iCloud, Google, Fastmail, Nextcloud) |
| [apple-reminders](https://github.com/openclaw/skills/tree/main/skills/steipete/apple-reminders/SKILL.md) | Apple Reminders (macOS) |
| [remind-me](https://github.com/openclaw/skills/tree/main/skills/julianengel/remind-me/SKILL.md) | Natural language reminders |

### Finances

| Skill | What It Pulls |
|-------|---------------|
| [actual-budget](https://github.com/openclaw/skills/tree/main/skills/thisisjeron/actual-budget/SKILL.md) | Personal finances via Actual Budget API |
| [expense-tracker-pro](https://github.com/openclaw/skills/tree/main/skills/jhillin8/expense-tracker-pro/SKILL.md) | Expenses via natural language, spending summaries, budgets |
| [pocketsmith-skill](https://github.com/openclaw/skills/tree/main/skills/lextoumbourou/pocketsmith-skill/SKILL.md) | PocketSmith transactions, categories, financial data |
| [copilot-money](https://github.com/openclaw/skills/tree/main/skills/jayhickey/copilot-money/SKILL.md) | Accounts, transactions, net worth from Copilot Money |

### Multi-Service Aggregators

| Skill | What It Pulls |
|-------|---------------|
| [gogcli](https://github.com/openclaw/skills/tree/main/skills/luccast/gogcli/SKILL.md) | Google Workspace: Gmail, Calendar, Drive, Sheets, Docs |
| [mogcli](https://github.com/openclaw/skills/tree/main/skills/visionik/mogcli/SKILL.md) | Microsoft 365: Mail, Calendar, Drive, Contacts |
| [danube](https://github.com/openclaw/skills/tree/main/skills/preston-thiele/danube/SKILL.md) | 100+ API integrations (Gmail, GitHub, Notion, etc.) via MCP |

### Quick Start

Pick one from each category that matches your actual tools. A minimal Collector looks like:

```bash
# Health (pick your wearable)
npx clawhub@latest install fitbit

# Time
npx clawhub@latest install toggl

# Tasks (pick your task manager)
npx clawhub@latest install todoist

# Calendar
npx clawhub@latest install google-calendar

# Finances
npx clawhub@latest install actual-budget

# Catch-all for everything else
npx clawhub@latest install danube
```

---

## Agent 2: The Librarian

**Role:** Index, store, and retrieve everything the Collector gathers — plus your own notes, highlights, and knowledge. This is the team's long-term memory and knowledge graph.

**Principle:** Nothing gets lost. Everything is findable.

### Memory Systems

These give the agent team persistent memory across sessions and context windows.

| Skill | Approach |
|-------|----------|
| [triple-memory](https://github.com/openclaw/skills/tree/main/skills/ktpriyatham/triple-memory/SKILL.md) | LanceDB + Git-Notes + file-based (three-tier) |
| [cognitive-memory](https://github.com/openclaw/skills/tree/main/skills/icemilo414/cognitive-memory/SKILL.md) | Human-like encoding, consolidation, multi-store |
| [elite-longterm-memory](https://github.com/openclaw/skills/tree/main/skills/nextfrontierbuilds/elite-longterm-memory/SKILL.md) | Full-featured agent memory system |
| [smart-memory](https://github.com/openclaw/skills/tree/main/skills/bluepointdigital/smart-memory/SKILL.md) | Dual retrieval: fast vector + deep semantic |
| [chromadb-memory](https://github.com/openclaw/skills/tree/main/skills/msensintaffar/chromadb-memory/SKILL.md) | ChromaDB with local Ollama embeddings |
| [lancedb-memory](https://github.com/openclaw/skills/tree/main/skills/pntrivedy/lancedb-memory/SKILL.md) | LanceDB for long-term memory |
| [memory-curator](https://github.com/openclaw/skills/tree/main/skills/themiloway/memory-curator/SKILL.md) | Distill verbose logs into compact, indexed digests |
| [memory-pipeline](https://github.com/openclaw/skills/tree/main/skills/joe-rlo/memory-pipeline/SKILL.md) | Complete agent memory + performance system |
| [vestige](https://github.com/openclaw/skills/tree/main/skills/belkouche/vestige/SKILL.md) | Cognitive memory using FSRS-6 spaced repetition |
| [context-anchor](https://github.com/openclaw/skills/tree/main/skills/boscoeuk/context-anchor/SKILL.md) | Recover from context compaction by scanning memory files |

### Knowledge Bases & PKM

Your notes, highlights, and accumulated knowledge.

| Skill | System |
|-------|--------|
| [obsidian](https://github.com/openclaw/skills/tree/main/skills/steipete/obsidian/SKILL.md) | Obsidian vaults (plain Markdown) |
| [notion](https://github.com/openclaw/skills/tree/main/skills/steipete/notion/SKILL.md) | Notion pages, databases, blocks |
| [zettelkasten](https://github.com/openclaw/skills/tree/main/skills/rainy-cogmet/zettelkasten/SKILL.md) | Zettelkasten note-taking with AI insights |
| [para-pkm](https://github.com/openclaw/skills/tree/main/skills/killerapp/para-pkm/SKILL.md) | PARA methodology (Projects, Areas, Resources, Archive) |
| [notebook](https://github.com/openclaw/skills/tree/main/skills/thesethrose/notebook/SKILL.md) | Local-first personal knowledge base |
| [anki-connect](https://github.com/openclaw/skills/tree/main/skills/gyroninja/anki-connect/SKILL.md) | Anki flashcard decks via AnkiConnect API |

### Search & Retrieval

| Skill | Method |
|-------|--------|
| [qmd](https://github.com/openclaw/skills/tree/main/skills/steipete/qmd/SKILL.md) | Local search/indexing (BM25 + vectors + rerank) |
| [gno](https://github.com/openclaw/skills/tree/main/skills/gmickel/gno/SKILL.md) | Search local documents, files, notes |

### Recommended Stack

You need exactly one memory system, one PKM tool, and one search tool:

```bash
# Memory (pick one — triple-memory is the most complete)
npx clawhub@latest install triple-memory

# PKM (pick your existing tool)
npx clawhub@latest install obsidian

# Search
npx clawhub@latest install qmd

# Digest compression
npx clawhub@latest install memory-curator

# Safety net for context loss
npx clawhub@latest install context-anchor
```

---

## Agent 3: The Analyst

**Role:** Find patterns across all data streams that you can't see yourself. Generate weekly/monthly reports. Surface anomalies and correlations (e.g., "your deep work hours drop 40% in weeks where you skip morning exercise").

**Principle:** Insight, not information. Every analysis should end with a recommendation.

### Core Analytics

| Skill | What It Does |
|-------|--------------|
| [personal-analytics](https://github.com/openclaw/skills/tree/main/skills/robbyczgw-cla/personal-analytics/SKILL.md) | Analyze conversation patterns, track productivity, surface self-knowledge |
| [data-analyst](https://github.com/openclaw/skills/tree/main/skills/oyi77/data-analyst/SKILL.md) | Data visualization, report generation, SQL queries, spreadsheet automation |
| [csv-pipeline](https://github.com/openclaw/skills/tree/main/skills/gitgoodordietrying/csv-pipeline/SKILL.md) | Process, transform, analyze CSV and JSON data files |
| [duckdb-en](https://github.com/openclaw/skills/tree/main/skills/camelsprout/duckdb-cli-ai-skills/SKILL.md) | SQL analysis and data processing via DuckDB CLI |
| [daily-report](https://github.com/openclaw/skills/tree/main/skills/visualdeptcreative/daily-report/SKILL.md) | Track progress, report metrics, manage memory |
| [ops-dashboard](https://github.com/openclaw/skills/tree/main/skills/crimsondevil333333/ops-dashboard/SKILL.md) | Gather operational signals (disk usage, git status, commits) |
| [longevity-bio-dashboard](https://github.com/openclaw/skills/tree/main/skills/kunoiiv/longevity-bio-dashboard/SKILL.md) | Longevity tracking: supplements, fasting, biomarker trends |

### What to Analyze

The Analyst should run these cross-domain queries regularly:

- **Sleep vs. Productivity** — Correlate Fitbit/Oura sleep scores with Toggl deep work hours
- **Exercise vs. Mood** — Track whether workout days produce better journal sentiment
- **Calendar Density vs. Output** — Find your meeting-to-maker ratio sweet spot
- **Spending vs. Goals** — Flag expenses that don't align with stated priorities
- **Habit Streaks vs. Outcomes** — Which habits actually move the needle?
- **Time Allocation vs. Values** — Does where your time goes match what you say matters?

### Recommended Stack

```bash
npx clawhub@latest install personal-analytics
npx clawhub@latest install duckdb-en
npx clawhub@latest install csv-pipeline
npx clawhub@latest install daily-report
```

---

## Agent 4: The Coach

**Role:** Turn data and insights into action. Run your morning briefing, plan your day, track your habits, prompt your evening review, and close the loop so tomorrow is better than today.

**Principle:** The best day is the one you designed on purpose.

### Morning Activation

| Skill | What It Does |
|-------|--------------|
| [daily-briefing](https://github.com/openclaw/skills/tree/main/skills/antgly/daily-briefing/SKILL.md) | Weather, calendar, reminders — warm and compact |
| [morning-briefing](https://github.com/openclaw/skills/tree/main/skills/lucas-riverbi/morning-briefing/SKILL.md) | Daily morning briefing |
| [plan-my-day](https://github.com/openclaw/skills/tree/main/skills/itsflow/plan-my-day/SKILL.md) | Energy-optimized, time-blocked daily plan |
| [morning-routine](https://github.com/openclaw/skills/tree/main/skills/jhillin8/morning-routine/SKILL.md) | Morning habit checklists with timing and streaks |
| [reader-deep-dive](https://github.com/openclaw/skills/tree/main/skills/sameerbajaj/reader-deep-dive/SKILL.md) | Connect recent reading to long-term archive |
| [adhd-daily-planner](https://github.com/openclaw/skills/tree/main/skills/mikecourt/adhd-daily-planner/SKILL.md) | Time-blind friendly planning, executive function support |

### Throughout the Day

| Skill | What It Does |
|-------|--------------|
| [habit-flow-skill](https://github.com/openclaw/skills/tree/main/skills/tralves/habit-flow-skill/SKILL.md) | Atomic habit tracker with natural language logging, streaks |
| [habit-tracker](https://github.com/openclaw/skills/tree/main/skills/jhillin8/habit-tracker/SKILL.md) | Habit streaks, reminders, progress visualization |
| [build-discipline](https://github.com/openclaw/skills/tree/main/skills/jhillin8/build-discipline/SKILL.md) | Habit stacking, streak tracking, accountability |
| [remind-me](https://github.com/openclaw/skills/tree/main/skills/julianengel/remind-me/SKILL.md) | Natural language reminders |

### Evening Reflection

| Skill | What It Does |
|-------|--------------|
| [daily-review-ritual](https://github.com/openclaw/skills/tree/main/skills/itsflow/daily-review-ritual/SKILL.md) | End-of-day review: progress, insights, tomorrow's plan |
| [daily-review](https://github.com/openclaw/skills/tree/main/skills/henrino3/daily-review/SKILL.md) | Performance review with communication tracking |
| [self-reflection](https://github.com/openclaw/skills/tree/main/skills/hopyky/self-reflection/SKILL.md) | Structured reflection and memory |
| [reflect-learn](https://github.com/openclaw/skills/tree/main/skills/stevengonsalvez/reflect-learn/SKILL.md) | Self-improvement through conversation analysis |
| [gratitude-journal](https://github.com/openclaw/skills/tree/main/skills/jhillin8/gratitude-journal/SKILL.md) | Daily gratitude entries, streaks, reflection prompts |
| [night-routine](https://github.com/openclaw/skills/tree/main/skills/jhillin8/night-routine/SKILL.md) | Wind-down habits, sleep prep, next-day planning |
| [daily-digest](https://github.com/openclaw/skills/tree/main/skills/pmaeter/daily-digest/SKILL.md) | Generate a daily digest from memory and interactions |

### Recommended Stack

```bash
# Morning
npx clawhub@latest install daily-briefing
npx clawhub@latest install plan-my-day

# Day
npx clawhub@latest install habit-flow-skill

# Evening
npx clawhub@latest install daily-review-ritual
npx clawhub@latest install gratitude-journal
npx clawhub@latest install night-routine
```

---

## Agent 5: The Orchestrator

**Role:** Keep the other four agents synchronized. Manage workflows, delegate tasks, preserve state across sessions, and ensure the whole system runs without you having to manually trigger each piece.

**Principle:** The system should run itself. You show up and it meets you where you are.

### Workflow & Task Orchestration

| Skill | What It Does |
|-------|--------------|
| [agent-task-manager](https://github.com/openclaw/skills/tree/main/skills/dobbybud/agent-task-manager/SKILL.md) | Orchestrate multi-step, stateful agent workflows |
| [taskmaster](https://github.com/openclaw/skills/tree/main/skills/jlwrow/taskmaster/SKILL.md) | Project manager and task delegation system |
| [task-decomposer](https://github.com/openclaw/skills/tree/main/skills/10e9928a/task-decomposer/SKILL.md) | Decompose complex requests into executable subtasks |
| [plan-executor](https://github.com/openclaw/skills/tree/main/skills/vishnubedi3/plan-executor/SKILL.md) | Execute frozen, validated plans with zero changes |
| [piv](https://github.com/openclaw/skills/tree/main/skills/smokealot420/piv/SKILL.md) | Plan/Implement/Validate loop for systematic execution |
| [mission-control](https://github.com/openclaw/skills/tree/main/skills/rdsthomas/mission-control/SKILL.md) | Kanban-style task management dashboard |

### State & Session Management

| Skill | What It Does |
|-------|--------------|
| [session-wrap-up](https://github.com/openclaw/skills/tree/main/skills/branexp/session-wrap-up/SKILL.md) | Wrap up sessions before starting new ones |
| [clawdbot-sync](https://github.com/openclaw/skills/tree/main/skills/udiedrichsen/clawdbot-sync/SKILL.md) | Sync memory, preferences, skills between instances |
| [context-anchor](https://github.com/openclaw/skills/tree/main/skills/boscoeuk/context-anchor/SKILL.md) | Recover from context compaction |

### Recommended Stack

```bash
npx clawhub@latest install agent-task-manager
npx clawhub@latest install piv
npx clawhub@latest install session-wrap-up
npx clawhub@latest install mission-control
```

---

## Recommended Stacks

### Minimal (10 skills)

For someone starting out. One skill per function, maximum coverage with minimum setup.

```bash
npx clawhub@latest install fitbit              # Health
npx clawhub@latest install toggl               # Time
npx clawhub@latest install todoist             # Tasks
npx clawhub@latest install google-calendar     # Calendar
npx clawhub@latest install triple-memory       # Memory
npx clawhub@latest install obsidian            # PKM
npx clawhub@latest install personal-analytics  # Analysis
npx clawhub@latest install plan-my-day         # Morning
npx clawhub@latest install daily-review-ritual # Evening
npx clawhub@latest install agent-task-manager  # Orchestration
```

### Full Stack (20 skills)

For someone serious about the quantified self. Covers all data streams with redundancy for critical functions.

```bash
# Collector
npx clawhub@latest install fitbit
npx clawhub@latest install toggl
npx clawhub@latest install todoist
npx clawhub@latest install google-calendar
npx clawhub@latest install actual-budget
npx clawhub@latest install calorie-counter
npx clawhub@latest install danube

# Librarian
npx clawhub@latest install triple-memory
npx clawhub@latest install obsidian
npx clawhub@latest install qmd
npx clawhub@latest install memory-curator

# Analyst
npx clawhub@latest install personal-analytics
npx clawhub@latest install duckdb-en
npx clawhub@latest install daily-report

# Coach
npx clawhub@latest install daily-briefing
npx clawhub@latest install plan-my-day
npx clawhub@latest install habit-flow-skill
npx clawhub@latest install daily-review-ritual
npx clawhub@latest install gratitude-journal

# Orchestrator
npx clawhub@latest install agent-task-manager
```

### Apple Ecosystem Variant

Replace Google/cross-platform tools with Apple-native equivalents:

```bash
npx clawhub@latest install apple-calendar     # instead of google-calendar
npx clawhub@latest install apple-reminders    # instead of remind-me
npx clawhub@latest install omnifocus          # instead of todoist
```

---

## Daily Workflow

Here's how the five agents work together across a typical day:

### 06:30 — Morning Activation

```
Orchestrator triggers → Collector pulls overnight data
                      → Librarian indexes new data
                      → Analyst runs overnight correlations
                      → Coach generates morning briefing
```

**You see:** A briefing with sleep score, today's calendar, top 3 priorities based on deadlines and energy prediction, habit checklist, and one insight from the Analyst ("You've had 3 consecutive nights of <6h sleep — your deep work output dropped 35% in similar stretches").

### Throughout the Day

```
Coach prompts → Habit check-ins at natural breakpoints
             → Pomodoro/deep work session tracking
             → Remind-me for time-sensitive items
Collector → Passively logs time entries, completed tasks, expenses
```

### 21:00 — Evening Reflection

```
Orchestrator triggers → Collector finalizes today's data
                      → Coach runs evening review ritual
                      → Librarian compresses today into a digest
                      → Analyst updates running trends
```

**You see:** A review prompt asking what went well, what didn't, and what to change. Gratitude journal entry. Tomorrow's preliminary plan. Session wrap-up to preserve state for morning.

### Weekly (Sunday evening)

```
Analyst generates → Week-in-review report
                  → Habit completion rates
                  → Time allocation vs. stated goals
                  → Health trend summary
                  → Spending vs. budget
Coach surfaces   → One thing to start, stop, and continue
```

---

## What's Missing

The biggest gap in the current ecosystem: **a unified data model and aggregation layer**.

Today, each skill stores data in its own format. The Fitbit skill doesn't know about your Toggl data. The Analyst has to manually pull from each source and normalize before it can correlate. What's needed:

1. **A personal data schema** — a standard way to represent health readings, time entries, task completions, financial transactions, and knowledge artifacts so they can be queried together
2. **A time-series personal data lake** — a local-first store (DuckDB, SQLite, or similar) where all Collector data lands in a normalized format
3. **Cross-stream correlation engine** — automated detection of patterns across domains (sleep → productivity, exercise → mood, spending → stress)

Until these exist as skills, the Analyst agent must be prompted to do this work manually — pulling from each Collector skill's output, normalizing, and running queries via `duckdb-en` or `csv-pipeline`. It works, but it's the bottleneck.

If you're building skills for this ecosystem, this is the highest-leverage gap to fill.

---

## Further Reading

- [Awesome OpenClaw Skills](README.md) — The full curated list of 3,009 skills
- [Contributing Guide](CONTRIBUTING.md) — How to add skills to the list
- [OpenClaw Skills Repo](https://github.com/openclaw/skills/tree/main/skills) — Official skill registry
