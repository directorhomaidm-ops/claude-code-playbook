---
name: claude-code-playbook
description: >-
  Fifteen working techniques for getting reliable, cheaper results out of Claude
  Code: prompt evals, self-check loops, having Claude write the prompt,
  diagnose-before-fix, context clean-up, turning an MCP workflow into a lean
  skill, scoped parallel agents, fan-out/fan-in research, handoff notes,
  CLAUDE.md audit, backup tool, learning from mistakes. Use when the user asks
  to test or stabilise a prompt, write a prompt for a big task, list problems
  before fixing, free up context, hand a long session over, audit CLAUDE.md, or
  names this playbook or a technique by number. Also in Arabic: اختبر البرومبت،
  اكتب لي برومبت لمهمة كبيرة، شخّص قبل الإصلاح، نظّف السياق، ملاحظة تسليم، راجع CLAUDE.md.
  Not for writing image, video or music generation prompts.
argument-hint: "[technique number or name] [task]"
---

# Claude Code playbook

Source: Nick Saraev, "I spent $31,141 and 1000+ hrs on Claude Code to Learn
This" (25 Sep 2026), https://www.youtube.com/watch?v=45K3zHckCnQ. These are one
practitioner's habits, restated as procedures. Lines marked **Check** correct or
limit what the video says. A few unmarked steps are practical additions too:
stop rules, a separate checking agent, testing after a merge, verifying key facts.

## How to use this

- With a number or name in the request, run that technique on the task given.
- With a task only, pick the one or two techniques that fit, say which in one
  line, and run them. Stacking many of them on a small task costs more than it
  saves.
- With nothing, show the table and ask which one.
- The user's own instructions and the project's rules win over anything here.

| # | Technique | Reach for it when | Video |
|---|---|---|---|
| 1 | Evals | A prompt will be reused | 0:29 |
| 2 | Self-check loop | Output can be compared to something | 3:19 |
| 3 | Code is the context | Notes and specs drift from the code | 4:38 |
| 4 | Claude writes the prompt | The task is large or vague | 6:38 |
| 5 | Watch the context | Answers degrade or the session is long | 8:11 |
| 6 | Loosen the leash | Instructions have become a list of steps | 10:11 |
| 7 | Diagnose first | "It's broken, fix it" | 11:54 |
| 8 | MCP to lean skill | A connector workflow is proven and repeated | 13:01 |
| 9 | Scoped parallel work | Several independent changes | 14:56 |
| 10 | Handoff note | Moving to a fresh session | 16:50 |
| 11 | Side question | A question while work is running | 17:52 |
| 12 | Fan out, fan in | Wide research before one decision | 19:01 |
| 13 | CLAUDE.md audit | Stale or bloated instructions | 20:53 |
| 14 | Backup tool | Work must survive an outage | 22:17 |
| 15 | Learn from mistakes | The same error came up twice | 23:52 |

## Reliability

### 1. Evals: don't trust the first output
The same prompt gives different results each run, so one good result proves little.
1. Agree on what "worked" means as a yes/no test, before running anything.
2. Run the prompt about 10 times on realistic inputs, each in a fresh context.
3. Score each run and record the rate (for example 7/10).
4. Change one thing, rerun on the same inputs, and keep the change only if it
   scores clearly better (see Check).

State the expected number of runs before starting, since this multiplies cost.
**Check:** the video keeps 8/10 over 7/10, but that gap is within chance. With 10
runs each, a gap under about five is weak evidence: use more runs or harder
cases, or say plainly that the choice is a judgement call.

### 2. Self-check loop
Give the work something to be compared with, then revise against it: tests, a
screenshot, a reference example, a page-speed report, a checklist. Draft, check,
fix, check again. Stop when the check passes or two rounds bring no gain, and
report what still fails. A check made by a separate agent that did not do the
work catches more than rereading your own.

### 7. Diagnose before fixing
1. List every problem found, each with its evidence and location. Change nothing.
2. Let the user strike out what is not a problem for them.
3. Fix only what is left.

This avoids "fixing" things that were deliberate. Skip the pause when the user
has already named the exact bug.

### 15. Learn from mistakes
After a repeated error or a slow task, ask: "How could this have been done
faster, with fewer tokens?" Turn the answer into one positive instruction: write
what to do ("batch the file reads"), not only what to avoid ("don't retry the
old API"), because a ban alone gives no way forward. The user can
type `/insights` for a report on recent local sessions, which helps to spot
repeats. Show the user the proposed line before adding it to a file that applies
to every session.

## Prompts

### 4. Claude writes the prompt
For a big task, don't start on it. First ask, in one round: who is it for, what
does great look like, is there an example, what are the limits. Then write a
self-contained prompt, show it, and run it in a fresh session so that the
drafting talk stays out. Skip this for quick, well-understood asks.

### 6. Loosen the leash
Brief like a contractor, not a trainee: the goal, why it matters, a definition
of done ("finished when A, B and C are true"), the hard limits, and leave to ask
when something critical is unclear. Drop step-by-step instructions and piles of
"never" written for older models. Keep steps where order truly matters
(releases, migrations, anything irreversible) and keep every safety limit.

## Context

### 3. Let the code be the context
Separate notes, specs and logs go stale while the code moves on, and then
mislead. Put the reasoning beside the code it explains, as short comments on
*why*, and read the code first. When a note and the code disagree, the code
describes what happens; tell the user about the mismatch. CLAUDE.md is the
exception: it holds preferences and lessons, not a description of the code.
**Check:** the video calls skills outdated here, then recommends custom skills
in technique 8. The useful reading: don't keep a second description of the code
in a skill; do keep repeatable procedures there.

### 5. Watch what fills the context window
Longer sessions cost more per request and answer worse.
1. Look at `/context` to see what takes the space.
2. Turn off connectors, plugins and skills that this work doesn't use. Suggest
   the list; the user decides what goes.
3. Suggest `/compact focus on <what matters>` before a long new stretch, rather
   than waiting for the automatic one, and `/clear` or a new session for
   unrelated work. These are for the user to type.

**Check:** connector tool definitions are now deferred by default, so an idle
connector costs its tool names and instructions, not its full definitions. The
skill listing has its own budget, 1% of the window by default: with too many
skills installed, descriptions get cut and the right skill is found less often.

### 10. Handoff note
When a session is long or has collected contradicting instructions, write:
**Done**, **Decisions made** (with reasons), **Decisions waiting for the user**,
**Next**, **Open problems**, plus the exact file paths. Let the user correct it, then start a fresh session from it. If
a handoff skill is installed, use that. Never put credentials in the note.

### 11. Side questions
`/btw <question>` gets an answer while Claude is still working, and stays out of
the conversation history. It is for the user to type, so suggest it when they
ask "what does this mean?" mid-task. **Check:** it has no tool access, so it
answers only from what the session already holds.

### 13. CLAUDE.md audit
1. Read the whole file and mark each line: still true, stale, or duplicated by
   the code.
2. Keep a short map of what is where, working preferences, what Claude may do
   without asking, and lessons learned. Look hardest at figures and dates:
   outdated numbers quietly skew decisions.
3. Show the proposed cuts and edit after the user agrees.

Repeat after each model update. With no file yet, `/init` drafts one; with an
existing file it suggests improvements instead of overwriting.

## Scale

### 8. From MCP to a lean skill
Prototype with the connector, since it takes minutes. Once the workflow is
proven and repeated, write a small skill that holds just the calls it needs.
Keep credentials out of the skill, and get the user's go-ahead before turning
the connector off. **Check:** connector definitions now load on demand, so the
context saving is smaller than the video says. The gain that remains is a
narrower, more predictable procedure. A one-off job doesn't need a skill.

### 9. Scoped tasks in parallel
1. Split the work into pieces that share no files and need no result from each
   other. If two pieces touch one file, they are one piece.
2. Give each agent its scope, its files, and its definition of done.
3. Merge in one step, then test the whole, since pieces that pass alone can
   still clash.

Faster, at the price of more tokens and a somewhat higher error rate.

### 12. Fan out, fan in
1. Send cheap, small-model agents to search widely, each on a different angle:
   standard approaches, recent ones, failures, uncommon ideas.
2. Ask for short findings with sources, not page dumps.
3. Combine them into one brief, and let the strongest model decide from it.
   Set the cheap model in the agent's frontmatter (`model: haiku`) or per call.

Verify the few facts that the decision rests on; cheap scouts make mistakes.

### 14. Keep a backup tool ready
Have a second coding agent (the video uses Codex) installed and signed in before an outage, sharing the
same instructions. Many other tools read `AGENTS.md`. Claude Code reads it too,
but by default only when there is no `CLAUDE.md` or `CLAUDE.local.md` in the
folder or above it (v2.1.277 or later). To share one file, keep the common rules
in `AGENTS.md` and put `@AGENTS.md` at the top of `CLAUDE.md`. The video's symlink
also works if nothing in the file is specific to Claude. For a switch mid-task,
write a handoff note (10).
