---
name: wchat-cli-runtime
description: Use when invoking or debugging the wchat CLI as a headless coding executor through the wchat-executor plugin - documents the required provider, the run statuses and their exit codes, the schema-versioned JSON, and the traps around resume, stopping, and editing wchat itself.
---

# wchat CLI Runtime Contract

`wchat run` is wchat's detached-executor surface (AC2). The `wchat_executor.py`
companion builds the commands and reads the JSON; this skill is the source of
truth for the flags, the statuses, and the traps.

## The commands

```
wchat run start  [--provider P] [--workspace DIR] [--resume RUN] [--max-rounds N]
                 [--timeout S] [--session S] [--new] [--on-sleep {pause,keep,fail}]
                 [--model M] [--thinking T] [--no-upload] [--json]
wchat run status RUN [--json]
wchat run wait   RUN [--json] [--timeout S]
wchat run result RUN [--json]
wchat run stop   RUN [--json]
wchat run list   [--json]
```

The task always goes to `start` on **stdin** — never as an argument, and never
through a shell. The plugin writes the task to a file outside the workspace and
lets the script feed that file to `start`'s stdin.

## The provider is required

Every dispatch names its provider; there is no default and no fallback. On a
resume, the provider must match the run's recorded provider, or the dispatch is
refused before anything is created. `wchat` itself accepts
`--provider {chatgpt,gemini,grok,deepseek,qwen,zai,kimi,mimo,sakana,minimax}`.

## Kimi is an unverified provider (wchat 0.9.0+); MiMo (0.12.0+) and Sakana (0.13.0+) are supported

How to write the task text and which provider traps to avoid: see the
`wchat-task-briefing` skill.

`kimi` has run for real (a one-shot ask, a named session, an agent reading files
through c2c) but its delivery is not yet measured, so wchat refuses it unless the
agent options carry `--unverified-provider`, and it prints a warning to stderr on
every run. The flag is not remembered by the run: pass it again on a resume
(`exec --provider kimi --resume <run> -- --unverified-provider`). On wchat main
after 0.9.0, Kimi takes `--model k3|k2.8|instant` and `--thinking
standard|advanced|max` (`max` spends extra credits). K3 and K2.8 may need a paid
Kimi plan, and at peak hours Kimi refuses free accounts on every model: since wchat
0.10.0 the run then ends `rate_limited` (exit 6) with "Kimi is overloaded and is
refusing free-plan requests right now (REASON_SERVER_OVERLOADED_FOR_FREE_USER); retry
later" - dispatch again later or use another provider. `instant` is the safe model on a
free account. Kimi keeps the composer draft, attached file
cards included, across tabs: a failed turn can leave cards that get sent with the
next turn.

`mimo` (Xiaomi MiMo AI Studio) shipped unverified in wchat 0.10.0 and is agent-supported
from 0.12.0 (delivery measured live, inline and as an upload), so `--unverified-provider`
is no longer needed. It takes `--model pro|flash` (0.11.0+); it has no thinking control,
so `--thinking` is refused. The free plan has a daily token limit.

MiMo and MiniMax need wchat main at commit `f3bb36c` (2026-10-22) or newer
for the current sites. The version number alone does not identify these fixes.
MiMo's new chat endpoint and assistant/reasoning stream are handled there;
the CLI flags stay the same. Chat, a follow-up, and c2c file reads were
verified on 2026-10-22. Long coding runs, concurrent runs and uploads were
not revalidated that day; earlier measurements below keep their dates.

`sakana` (Sakana Chat, chat.sakana.ai) is agent-supported from wchat 0.13.0 (delivery
measured live, inline and as an upload). `--model fugu-max|namazu` (aliases `max`,
`fugu`, `namazu`; Fugu Max is the default); no thinking control, so `--thinking` is
refused. Each model has a USD budget on the site: Fugu Max about 6.25 USD a week,
Namazu 12.5 USD a day, so long runs belong on Namazu (it follows Vietnamese and
English instructions despite the site calling it Japanese-focused). Before every
turn wchat switches the site's Web search off and reads it back (if it cannot, the
turn is not sent), and reads the model's budget: a spent budget ends the run
`rate_limited` (exit 6) before anything is sent, and each turn logs one line
`wchat: sakana quota: <model> ...; remaining $N`. The Stop control is not used.

Check the budget BEFORE dispatching to Sakana (wchat 0.14.0+), read-only, sends
nothing:

    wchat quota sakana            # one line per model: remaining / limit / used
    wchat quota sakana --json     # raw numbers
    wchat quota minimax           # credit balance (wchat 0.16.0+)
    wchat quota                   # every provider that reports one

Exit 0 = every budget read; 6 = a model is spent or MiniMax credits are at or
below zero (LIMITED); 1 = a budget could not be established (treat it as not
available); 2 = the provider has no quota endpoint. Sakana and MiniMax report
one; ChatGPT and DeepSeek have no quota endpoint and are practically unbounded
for this use.

## MiniMax Agent (wchat 0.15.0+)

`minimax` is agent-supported: no `--unverified-provider` flag is needed.
Sign in at `agent.minimax.io` in wchat's browser profile and open the **General**
agent once. Each new run uses Clear chat to create its own conversation while
preserving the source history; resumed runs keep their conversation.
Refresh the account's current model menu before dispatching:

    wchat models refresh minimax
    wchat models list minimax --json

The menu measured on 2026-10-22 offers `m3.1-flash` (default, alias `flash`,
label **M3.1-Flash (Free)**, site ID `MiniMax-M3.1-Flash`) and `m3`. Do not
assume older `m2.7` variants are still offered; use the refreshed list.
The retired `MiniMax-M3.1-Flash-Preview` ID can remain in an old session
even while its label looks current. wchat selects the model again before
every send and stops before sending if that selection fails.
Queued turns on both MiniMax hosts are tracked, including in the CLI wait
path with a stop event; queued answers come from the marker-bound page.
There is no `--thinking`, live draft, or provider Stop support. Runs do not
check credits before a turn; run `wchat quota minimax` before dispatching
(wchat 0.16.0+; it opens the account menu in a tab of its own, sends nothing).
Concurrent runs and a 106 KB uploaded prompt were verified on 2026-09-29.

## No-upload mode (wchat 0.18.0+)

A turn over the provider's inline limits (see the table in
`wchat-task-briefing`) normally goes as an uploaded file. ChatGPT has a
time-limited upload quota: when it is spent the page drops the file, the run
stops `rate_limited` and the error says `this account cannot upload right now
... Resume with --no-upload`, while ordinary chat still works.

`--no-upload` (an agent option, after `--`) makes the run never upload: a turn
too long for one message is typed as up to 20 parts. wchat waits for the reply
to each part but ignores it; the last part says it is the last and carries the
turn's marker, and its reply is the answer (wchat 0.18.2+; earlier 0.18.x sent
a separate closing turn and stopped the run when a part drew a real answer). It covers every turn, the opening
briefing and task included. The run's checkpoint keeps the mode, so later
resumes need not repeat the flag.

- **Use it** when the account is out of uploads: resume the stopped run with
  `exec --provider chatgpt --resume <run> -- --no-upload` (wchat 0.18.1+; the
  status JSON shows `resumable: true`), or start new ChatGPT runs with
  `-- --no-upload` until the quota resets (the error names the wait in minutes).
- **Cost:** a turn split into k parts is k messages on the site, while
  `--max-rounds` counts it as one round. Keep long results out of turns
  (briefing rule: long output to a file) so few turns need splitting.
- A turn that would need more than 20 parts stops the run with an error saying
  so; a skill that declares resource files is refused in this mode.
- Verified live on ChatGPT 2026-09-30 while the account was out of uploads: a
  357-line opening turn went as typed parts, the run read a file through c2c
  and finished `done` with the right answer (again on 0.18.2, 5 messages).
- On wchat 0.18.0-0.18.1 a run could end `retryable` with "part N of N drew a
  ...-character reply instead of an acknowledgement": ChatGPT answered the
  last part. Update wchat to 0.18.2 and resume.

## Plain chat mode (wchat main after 0.19.2)

`--plain` talks to the provider directly: the prompt goes as-is, with **no
briefing, no c2c operations and no shell**, one turn per call. Use it when you
want what the site itself produces rather than work in a workspace - for
example Gemini drawing art for a game. The site's own tools (image generation)
are allowed here, unlike in agent runs.

Foreground, for a short request (stdout is the reply, stderr names each saved
file as `wchat: saved <path> (<kind>, <bytes> bytes)`):

```bash
wchat ask --plain --provider gemini --new --session art --save-files ./assets/art 'Hãy tạo một hình ảnh: ...'
wchat ask --plain --session art --save-files ./assets/art 'Vẽ lại theo khung vuông 1:1'
```

Detached through the plugin: put the prompt in the task file and pass the
options after `--`:
`exec --provider gemini --task-file <f> -- --plain --new --session art --save-files <dir>`.
`/wchat-executor:result <run>` then lists `Saved files:`; the JSON field is
`artifacts: [{path, kind, mime, bytes, width, height, source}]`.

- **The task text is the prompt, verbatim.** Write it as a direct request to
  the site; the briefing rules in `wchat-task-briefing` are for agent runs. wchat
  puts its turn marker `[c2c:xxxxxxxx]` on the first line; the site ignores it.
- **Sessions are plain or agent, never both.** `--plain` on an agent session,
  or a plain session without `--plain`, is refused (exit 2). An older wchat
  writing `sessions.json` drops the plain flag, after which a turn without
  `--plain` would brief the plain conversation: run one wchat version at a time.
- **`--save-files DIR`** needs `--plain`; it saves the images and files of
  *this* turn's reply only, never overwrites (`-1`, `-2` suffixes), and a reply
  without files is not an error. Only Gemini saves files so far (its generated
  images, and files its code tool makes such as a ZIP - ask it to "give me ONE
  downloadable zip file ... create it with your code tool"); other providers
  chat in plain mode and print `does not support saving files yet`. A file that
  could not be saved prints `could not download Gemini file <name>: <reason>`
  (needs wchat 7ac4c89 or later for code-tool files).
- **Gemini:** a plain conversation stays in the site's Chat mode (not Tasks), so
  `--thinking` applies. An image-only reply reads as `[Generated image N]`
  lines. Files are the full-size PNGs from the reply's download button
  (measured 2048x2048 and 2752x1536, `source: download`); if that download does
  not finish, the on-page image (about 1024 px) is copied instead
  (`source: rendered`). The download setting is browser-wide for a few seconds.
- **Resume never resends a turn that may have reached the site.** Such a run is
  refused with "not resent": look at the conversation, then send a new plain
  turn on the same session.
- Verified live 2026-12-04: two Gemini turns in one session each saved their
  own image; a detached plain run via `exec` finished `done` with the image saved.

## Model and thinking mode (wchat 0.9.0+)

`--model` and `--thinking` go to `start` as agent options. Only gemini, qwen, zai,
kimi, mimo, sakana and minimax accept `--model` (`--thinking`: gemini, qwen, zai, kimi); any other provider is refused before
anything is sent. Most adapters fall back to the page's model if a requested
model is unavailable, with `model '<asked>' not available` on stderr.
**MiniMax is an exception:** a known model must be selected successfully
before sending; refresh its model list if selection fails. Names
match an id, the menu label, the site id, an alias (`pro`, `flash`, `max`) or the
last word of a label - `wchat models list` shows them. On Gemini the choice is the
account's default for every tab, so parallel Gemini runs with different models
overwrite each other's default (wchat re-selects before every send).
Gemini agent runs use the site's Tasks mode on wchat main after 0.19.2 (see
`wchat-task-briefing`): on 2026-12-04 only `4-hydrogen` (`flash`) and `4-neon`
(`neon`, also `pro`) exist there and `--thinking` is not applied. Argon is gone.

## Parallel runs are normal

Several runs may be in flight at once, on different providers **and** on the same
provider: each run has its own session, tab and conversation, and wchat's locks
keep them apart. Do not wait for one run to finish before dispatching the next,
and do not switch provider just because that provider already has a run going.
wchat spaces the sends of same-provider runs by itself (`throttle.<provider>`).
Do not reuse one `--session` for two runs at once - a session runs one turn at a
time.

## JSON is versioned

Every `wchat run ... --json` object carries `schema: 1`. The plugin only reads
schema 1; any other number means the plugin is older than wchat and must be
updated. Only **stdout** is parsed — wchat prints warnings (for example about an
unverified provider) to stderr, and those are never JSON.

## Statuses and exit codes (AC2 §4)

| status | exit | meaning |
|---|---|---|
| `done` | 0 | finished successfully |
| `died` | 1 | the run process died |
| `retryable` | 3 | the provider refused; a retry may work |
| `needs_human` | 4 | the turn may have been sent; a human must check |
| `incomplete` | 5 | the run ended without a final answer |
| `stopped` | 5 | stopped at a safe point |
| `rate_limited` | 6 | the provider rate-limited the turn |
| `captcha_required` | 8 | the page showed a human-verification puzzle (Z.ai, wchat after 0.19.2) |
| (wait timed out) | 7 | still running — **not** a finished run |

The plugin's `wait` exits with the code of `wchat run wait`, so these codes
reach the caller unchanged. Code 7 is presented as "still running".

## Stop stops at a safe point

`wchat run stop` signals the run and waits for it to go. A shell command already
running finishes first. `stop` reports the real outcome: `stopped`, a
`needs_human` turn that may have been sent, a final outcome already recorded
before the stop landed, or "stop unconfirmed" when wchat's own message says so.
The plugin prints the outcome wchat reports and never invents one.

## wchat's browser

wchat drives its **own** browser profile under `~/.wchat`, never the user's
browser. From wchat 0.8.0 every run and `doctor` open or restart that browser
when it is not answering (one `wchat: browser lifecycle: ...` line on stderr).
Do not ask the user to start it, and never give them a raw browser command to run
through `!`: it would run in the foreground and hang the session. A profile
directory name does not say which providers are logged in.

## Traps

- **A run is never resumed automatically.** Report and show the next command;
  let the user decide:
  - `stopped`, `retryable` — `exec --provider <same> --resume <run>`;
  - `needs_human` — inspect the conversation first; only if the turn or
    operation had no effect, `exec --provider <same> --resume <run>`;
  - `rate_limited` — read `resumable` in the status JSON (wchat 0.18.1+).
    `true`: the turn was refused before it was sent, the run is paused and
    resumes from that turn. If `error` says the account "cannot upload", resume
    with `exec --provider <same> --resume <run> -- --no-upload`; otherwise wait
    for the quota and `exec --provider <same> --resume <run>`. `false` (or
    older wchat): wchat refuses to resume it; dispatch a new run with `exec`.
    Exception seen on wchat 0.19.2 (2026-10-11): a run refused on its very
    first turn, before any session existed, reports `resumable: true`, but the
    resume fails with `session 'agent-<run>' does not exist`. Dispatch a new
    run with the same task (adding `-- --no-upload` for an upload quota).
  - `captcha_required` — the provider covered the page with a puzzle only a
    person can solve, and the turn is held behind it. Not resumable: solving it
    in wchat's browser can still send that turn, so never resume into that
    conversation. Offer a new `exec` with another provider. wchat never solves
    or dismisses the puzzle.
- **`--resume` carries no new task.** wchat ignores stdin on a resume, so the
  plugin refuses `--resume` combined with a task file.
- **A shell command with `status: timed out` ran and was stopped at its
  `timeout`** (wchat 0.17.0+). Every process it started was gone, so the
  model got the timeout and the output printed before it, and the run went on.
  Only a timeout that leaves a process behind still ends `needs_human`. Older
  wchat stops the run on every shell timeout.
- **An explicit MiniMax server error is not an output-limit cutoff.** The
  run ends `incomplete` (exit 5) with `reason: provider_error` in wchat
  JSON; the recorded error preserves the server code and detail. For
  `1406010011` / `explicit model is not registered`, update wchat and run
  `wchat models refresh minimax`. Fix the model selection before starting a
  new run. Do not repeatedly resend, change thinking, or treat it as a quota
  refusal. The executor's result command prints the recorded error.
- **A turn the provider left without a reply is recovered in the run** (wchat
  0.17.0+). When the turn is in the conversation and the page is idle with
  no reply, wchat asks the model for its reply again instead of ending
  `needs_human`. It never resends the turn itself.
- **A shell command with `status: not run` never ran** (wchat 0.14.1+). The
  `why:` after it is the reason: `refused: ...` (wchat's scope rules),
  `refused by hook: ...`, or the user declined. It is not a timeout and not a
  crash; the run log has the same line (`wchat: <cmd> not run: <why>`). Older
  wchat shows such a command as `exit: null; status: unknown` with no reason.
- **Sending cadence.** A run with no keyboard sends on a roughly 20-second
  cadence, and a long run costs real wall-clock time. Do not poll; start `wait`
  once and let the harness wake the session.
- **Editing wchat itself through wchat.** Running a task that edits the wchat
  repository through wchat means the run may rewrite the very code it is running
  on. Run such work from a runner copy (LESSONS "Sửa chính wchat"); the plugin
  does not handle this for you.
- **DeepSeek.** Prefer small, multi-round edits when the provider is deepseek
  (LESSONS).

## How the plugin uses it

`/wchat-executor:exec` (or the `wchat-runner` subagent) builds all of the above.
Use `/wchat-executor:status`, `:result`, `:cancel`, and `:setup` to manage runs.
The plugin keeps no job state of its own: every fact comes from `wchat run`.
