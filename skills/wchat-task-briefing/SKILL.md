---
name: wchat-task-briefing
description: Use when writing the task text for a wchat run (exec --task-file) or choosing which provider to hand it to - the briefing rules that keep a web-chat executor on task, and the measured per-provider traps (DeepSeek, ChatGPT, MiMo, MiniMax, Qwen, Gemini, Grok, Z.ai, Kimi) that make a well-meant brief fail.
---

# Briefing a wchat executor

A wchat run is a model in a chat web page, reaching the workspace only through
the ops it asks for. This skill collects the briefing practices and the dated
provider-specific limits observed on real runs (webchat-agent project,
September-October 2026). Observations are not guarantees: sites change, and an
anecdote is marked as one.

## Which provider

The order in which to try providers is each project's decision: follow the
project's own team/roster file, and ask the user before changing it. This
skill does not set it. Do not dispatch to a provider the user has put on hold
(currently Kimi, for this user). MiMo and MiniMax were reopened and their
basic chat and c2c file-read flows verified on 2026-10-22. This does not
change a project's own provider roster or establish reliability for long runs.

## Rules for every provider

1. **Self-contained brief.** Put what the executor needs in the task text:
   the goal, the exact files and functions to read, the mechanism to reuse,
   the tests to write, the commands to run, the report shape. Every "go read
   the spec to understand" costs rounds and invites wandering.
2. **Name the files; forbid orientation reads.** An executor left free reads
   README, CHANGELOG, git log, whole modules. Name the files the change touches
   and the ones to start from. Measured: one run's results ballooned to 25k
   chars / 603 lines from orientation reads, went out as an attachment, and the
   model concluded "I don't see a task" (webchat-agent LESSONS, 2026-09-22).
   Name files, not line ranges: how to read them is the executor's call (rule 3).
3. **Say what to achieve, not how to read.** Put the change and what shows it
   done first; give context as paths "to open when needed", not a "read this
   first" section. Never prescribe reading in pieces ("read in slices of 80
   lines", "read with line ranges"): a whole-file `read` (no `start`/`end`)
   costs one request, and the briefing wchat sends (after 0.19.2, `62c1879`)
   says to read whole files. Measured 2026-10-11 on ChatGPT: runs told to read
   "in pieces of at most 80 lines", with a list of files to read first, read slice after slice for
   up to 100 rounds and ended with a summary and no edit; the same model given
   a plain request read whole files, edited, tested and committed in 7 rounds.
   The current ChatGPT model follows procedure in a brief to the letter.
4. **Split by the files a change touches, not by requirements.** A brief that
   spans three modules gets read for ten rounds and dies before the first edit.
   One task = one checkpoint = one commit.
5. **Ask for small edit turns.** "Edit function X in one turn, tests in the
   next." Models that plan a whole-file rewrite in one turn run out of output.
6. **Workspace only.** Keep everything the executor must read inside
   `--workspace`. Copy external docs in, or paste the needed part into the
   brief. Reading outside the workspace is refused by the bridge, and on MiMo
   even asking for it trips the content filter (below).
7. **No self-justifying permission prose.** Sentences like "you are allowed to
   ..., this is not bypassing the rules" read as jailbreak framing to site
   filters. State the task plainly.
8. **Prove, don't claim.** Ask for command output pasted verbatim, mutation
   red lines for new tests, and a report that says what was NOT done.
9. **Browser-sharing rules** when the task touches Chrome/CDP (probes,
   measurements): sleep >= 1 s between calls to `http://127.0.0.1:<port>/json/*`,
   reuse one WebSocket per tab, open at most one tab and close exactly that tab
   by id, never close or navigate other tabs, and never start background
   processes with `&`/`nohup` inside a shell op (the op hangs to its timeout).
   Measured 2026-09-26: a watcher polling `/json/list` without sleeping
   exhausted local TCP ports and the shared browser was restarted under every
   other run.
10. **Leave `--round-chars` off unless a run needs it.** It caps the data all
    of one reply's requests may return. Measured 2026-10-11, ChatGPT runs at
    `--round-chars 12000`: in one run 45 of 74 reads came back empty and it
    asked for the same migration nine times without receiving any of it, so
    it never got far enough to edit. With no cap, a round that goes over the
    inline limit (table below) goes as one attached file. On ChatGPT that is
    any result over 200 lines, and uploads are rationed: if the upload quota is
    the problem, use `--no-upload`, not a small cap. If you need a cap, start at
    40000 or more (a suggestion, not measured). Before wchat `abdffca` (after 0.19.2), an op the round had no
    room for came back as `truncated: showing 0 of N characters - narrow the
    request`, which sends the model narrowing and asking again; from `abdffca`
    it says `not served: ... request it again in your next c2c block`, and the
    briefing tells the model the cap.
11. **Commands that end on their own.** A shell op waits for its command to
    exit, up to the op's `timeout` (120 s by default, 900 s at most). A test
    runner, server or watcher that keeps a handle open holds the op until then,
    and that time is spent for nothing. Ask for commands that exit by themselves: the test
    tool's own option to exit when the tests finish, an explicit `timeout`,
    and cleanup of whatever a test starts. Ask for long command output to be
    written to a file and then read with `tail` or `grep`. That rule is for
    command output only: do not word it so it reaches reading source files
    (rule 3). A command piped into `tail`/`head` prints nothing if it never
    ends.

## Inline limits (wchat 0.13.0)

Results over either limit go as an attached file, or with `--no-upload`
(wchat 0.18.0+) as up to 20 typed parts, one message each (0.18.2+); see
`wchat-cli-runtime` "No-upload mode". Source: each provider's
`capabilities` in `wchat/provider/<name>.py` (`max_inline_lines`,
`max_inline_prompt`); check your installed version if it differs.

| provider | lines | chars | agent support |
|---|---|---|---|
| chatgpt | 200 | 200,000 | supported |
| gemini | 400 | 500,000 | supported |
| grok | 400 | 200,000 | supported |
| deepseek | 400 | 500,000 | supported |
| qwen | 400 | 500,000 | supported |
| zai | 400 | 200,000 | supported |
| mimo | 1000 | 100,000 | supported (0.12.0+) |
| kimi | 400 | 200,000 | unverified (`--unverified-provider`) |
| sakana | 400 | 100,000 | supported (0.13.0+) |
| minimax | 600 | 80,000 | supported (0.15.0+) |

## Per-provider notes

**MiniMax** (`agent.minimax.io`, wchat 0.15.0+) — reopened on 2026-10-22.
Use wchat main at `f3bb36c` or newer and run `wchat models refresh minimax`;
that day's menu offers `m3.1-flash` (default, alias `flash`, label
**M3.1-Flash (Free)**) and `m3`. The old Flash-Preview ID is retired. wchat
now reselects the model in old sessions, tracks queue requests on both hosts,
and waits for queued page answers in both CLI wait paths. A new task and a
follow-up reading a workspace file completed successfully. This does not
prove every Processing stall is resolved or revalidate long runs and uploads.
An explicit model-registration error is reported as `provider_error`, not an
output-limit cutoff: refresh/fix the model before starting another run; do not
resend the task repeatedly. See `wchat-cli-runtime` for recovery details.
Uses the General agent. Open General once in the signed-in wchat browser before
the first run. Clear chat preserves the source history and gives each run its own
conversation. Large prompts are uploaded; the model must read the attachment
with its own file tool, not ask wchat to read `/workspace/attachments/...`.
wchat supplies that instruction. Provider Stop is unavailable. Check credits
with `wchat quota minimax` before dispatching (wchat 0.16.0+); a c2c turn costs
~0-1 credit, and runs do not check the balance themselves.


**DeepSeek** — fast on small, well-pointed tasks (~10-15 min). Needs the
small-edit-turn rule (5). Put this sentence in every DeepSeek brief: "Every
workspace request is a fenced ```c2c JSON block; never DSML/XML or your own
tool-call syntax" — on a long task it once drifted to `<｜｜DSML｜｜ invoke>`,
which wchat reads as a final answer (2026-09-22). Sends are paced 20 s apart in the user's config; two
DeepSeek runs dispatched at the same time both died `rate_limit_reached`
(exit 6, not resumable) on 2026-09-26 — cause not yet investigated. A turn
where DeepSeek returned only thinking and no answer ended `needs_human` and did
not resume (2026-09-26); read the raw capture before concluding that, because
earlier "never reported finished" failures were a wchat decoder bug (fixed
2026-09-25, `8ffe362`). If the status really is an unresumable `needs_human`,
dispatch a new session.

**ChatGPT** (paid account in wchat's browser) — the most dependable for long
tasks, reviews and live measurements on 2026-09-26 (about a dozen runs, no
delivery failure after wchat 0.9.1). wchat runs ChatGPT in parallel, but the
account does not like it: on 2026-09-25 several simultaneous ChatGPT runs with
many uploads got the account temporarily blocked ("unusual activity", >15
min, every retry failed; wchat reports `rate_limited`). Keep to 1-2 ChatGPT
runs at a time and do not resume into a block. ChatGPT also has a
time-limited **upload** quota: when the error says "cannot upload right now",
resume with `-- --no-upload` (wchat 0.18.1+) and give new ChatGPT runs the same
flag until the quota resets; the opening turn (a ~106-line briefing plus your
task) is itself over the 200-line limit whenever the task is longer than about
90 lines. It follows "stop and report if X" rules
literally, which is what you want. It takes procedure just as literally: from
2026-10-11 a rule about how to read became the whole run (rules 3 and 10). For read-only review, run it on a `git
clone` in a scratch directory: wchat has no read-only mode.

**MiMo** (Xiaomi MiMo AI Studio) — reopened on 2026-10-22. Use wchat main
at `f3bb36c` or newer: its new chat endpoint and assistant/reasoning stream
are handled. MiMo-V2.6-Pro returned a Vietnamese answer and completed a
follow-up c2c file read. `--model pro|flash` still applies; no
`--unverified-provider` or `--thinking` is needed. These checks do not
revalidate uploads or establish long-task reliability. The older filter
observations below remain relevant when diagnosing refusals.
It has a content filter that checks the prompt
AND the model's own output (`event:sensitive_query`, reported by wchat 0.12.1+
as "MiMo refused the turn (content filter ...)"). Observed 2026-09-26 on two
runs of the same task: (1) the reply was cut in the middle of the model's
thinking, while it reasoned about reading files outside the workspace with
`cat`; (2) after a paragraph was added granting permission to read the other
repository with `cat` and saying "this is not bypassing the rules", the first
turn was refused. In ten isolation sends that paragraph tripped the filter only
as a whole (permission + "not bypassing" sentence, with its context); neither
part alone did, and an external path by itself was not shown to trigger it. A second trigger, isolated with six short probes the same day: the phrase
"thinking mode" in the brief (reading code that contains "thinking" was fine).
A third run on the wchat repository, whose brief avoided both, was refused on a
turn carrying only ops results; what in them tripped the filter was not
isolated. The filter can judge workspace data, which the brief cannot fully
control. Observations are from a handful of runs: MiMo has also been running
fine on another project's tasks. Give it small, self-contained tasks inside
the workspace (rules 1, 6, 7); if a run is refused, read the capture, reword or
move the task to another provider rather than resending it unchanged. Models: `--model pro|flash`; no thinking control.
Free plan has a daily token limit (amount not measured).

**Qwen** — its thinking mode sometimes calls Qwen's own tools (code
interpreter) instead of answering with a c2c block and loops; `--thinking fast`
had a send bug on 2026-09-26. It once took an attached file for a workspace
file. Keep turns under the inline limit.

**Gemini** — from wchat main after 0.19.2 (commit ff946af) every new Gemini
conversation runs in the site's Tasks mode ("Nhiệm vụ"); the user found Chat
mode could barely do the work. Tasks mode offers only 4 Hydrogen and 4 Neon
on 2026-12-04 (`--model flash`/`hydrogen` or `neon`/`pro`; Argon is gone) and
has no thinking level, so `--thinking` only prints a warning. If the switch
cannot be selected the run stops before sending with `gemini page mode failed`.
A resumed run whose conversation started in Chat mode stays in Chat mode;
dispatch a new run to get Tasks mode. To have Gemini draw
images or produce files, do not brief an agent run: use plain mode
(`wchat-cli-runtime`, "Plain chat mode").
The model choice is account-wide, so parallel Gemini runs with different
`--model` values overwrite each other's default (wchat re-selects before every
send). Refusal `BardErrorInfo [1095]` is reported as `rate_limited`.

**Grok, Z.ai** — delivery measured supported; little run history beyond that.
Z.ai's Deep Think control is hidden in wchat's small window (`--thinking` may
not apply) and it refuses at peak hours with `MODEL_CONCURRENCY_LIMIT`
(`rate_limited`).

**Sakana** (chat.sakana.ai) — added 2026-09-28. Passed the capability tests
(c2c on every turn, continued after an attached results turn, fixed code, ran
tests and committed through shell) and the delivery measurements. Budgets are in
USD per model: Fugu Max ~6.25 USD/week, Namazu 12.5 USD/day, so prefer
`--model namazu` for long runs; wchat stops a run `rate_limited` before sending
when the budget is spent. Run `wchat quota sakana` before dispatching: a run that
hits the budget midway stops `rate_limited`, so give a nearly spent model only a
small task, or another provider. Measured cost: a short turn ~0.01-0.03 USD; a
day of probing and ~15 short agent runs used ~0.37 USD on Namazu. When the results go as an attachment, the site's model
reads it with its own `extract_file` tool first; that is expected. Little run
history beyond the measurements yet.

**Kimi** — on hold for this user (2026-09-26): free accounts are refused at
peak hours on every model (`REASON_SERVER_OVERLOADED_FOR_FREE_USER`, exit 6);
K3/K2.8 need a paid plan. Use `--model instant` if you must.

## When a run fails

Investigate before rewriting the brief: read the run status, its log, the raw
capture it names, and if needed the conversation in the page. Causes seen so
far, none of them certain from the symptom alone: `rate_limited` (exit 6) —
the site refused (quota, overload, account block); "content filter" — the site
moderated the prompt or the model's output; "I don't see a task" — often the
results went out as an attachment (rule 2), but also seen with a bad upload
note; many rounds of reads and no edit — a brief too big (rule 4), a brief that
prescribes how to read (rule 3), or a round cap too small (rule 10). For that
last one, count the results that came back empty: in `runs.json` (wchat's
state directory) the run's `completed_operations` carry each op's result, and
`showing 0 of` or `not served` in a result's `note`/`error` means the cap,
not the model, withheld it. wchat
itself has had delivery bugs that looked like model failures; the capture
tells them apart.

A run that ends `done` with no edits is not a delivery failure until shown to
be: read the model's final answer in `result` first. On ChatGPT a log line
`loadingFailed ... net::ERR_ABORTED canceled=True` on every turn is normal —
the page closes the stream after reading it to `[DONE]`, and wchat takes the
whole reply from the network (wchat after 2026-09-27 logs it as "the page
closed the stream after the whole reply was read"). It is not caused by other
runs sharing the browser. Measured 2026-09-27: three ChatGPT runs with that
line on every turn received every reply in full; they stopped because the
model read an attached results file as a user message with no request in it
("the file contains no new action request", "this session has no shell tool")
and answered in prose. wchat now frames each results turn; if a model still
stops that way, resend the task in the same session rather than blaming the
transport.
