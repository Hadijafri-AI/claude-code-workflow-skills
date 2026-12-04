---
name: dispatch
description: Use before you send work to a sub-agent (a builder, a researcher, a reviewer). Writes one six-section brief file per agent and sends a short prompt that points at it, so the agent gets full context and returns proof, not claims.
---

# Dispatch

A sub-agent knows only what you give it. A vague prompt gets a vague result, and the agent's mistakes come back in the same confident voice as its findings. This skill makes every hand-off the same shape: one brief file per agent, six sections, a fixed return format.

## 1. Pick the agent

- Take the cheapest agent and model that can do the job. If you go one level up, say why.
- Run agents in parallel only when they touch different files. Cap it at about four.
- A fix round may reuse the same agent while its context is small and recent. Otherwise brief a fresh agent and give it the old patch and log paths.

## 2. Write the brief file

Path: `.scratch/<feature>/briefs/<NN>-<slug>.md`, where `<NN>` is the next free number.

```markdown
# Brief <NN>: <one-line task>

You are a fresh <agent> for one slice of <plan or ticket>. This file is your whole context. Read the paths, not summaries.

## 1. Context
## 2. Task
## 3. Done-definition
## 4. Verification
## 5. Return
## 6. Forbidden
```

What each section holds:

1. **Context.** File paths and exact sections or line ranges. Never "read the whole spec".
2. **Task.** The outcome, scoped by files. One end-to-end task, not a step recipe. Say what is not the agent's job.
3. **Done-definition.** The observable end state, one line per exit criterion.
4. **Verification.** Each check as one command that prints its exit code: `<command>; echo EXIT=$?`. Long suites run once, by you, on the final bytes.
5. **Return.** The evidence bundle:
   - every command as run, with its exit code and the decisive output lines verbatim;
   - every path touched;
   - a diff summary;
   - for each negative claim ("not found", "no caller"): the search command, its paths and exit code;
   - deviations and open questions.
6. **Forbidden.** The allowed files as an explicit list; everything else is out. No git writes. End with: "A hook deny is a stop: report the deny text and never send the same action through another tool."

A reviewer brief is a holdout: give it the spec, the diff and the proof output, never the builder's reasoning or done claims.

Done when: all six sections are filled and every path the brief names exists.

## 3. Send

Write a label line above the call, so the log shows what ran where:

```text
-> [model/effort] <agent>: <task in a few words>
```

Send a two-line prompt. A file is easier to check and re-read than a long inline prompt:

```text
Your brief is `<absolute path>`. Read it first; it is your whole task.
Return the evidence bundle as the brief's Return section says.
```

An agent with no file-read tool cannot open the brief: paste the brief text into the prompt, and keep the file as the record.

## 4. Judge the return

A done claim without its evidence bundle goes back with the gap named. Re-run at least one of the agent's verification commands yourself before you report the result.
