# Shelling out to grok

Read this file in full before the first `grok -p` launch of a session, after `SKILL.md`.

```sh
grok --model grok-4.7 --effort high --always-approve --verbatim --disallowed-tools SwitchMode,CreatePlan \
  --background-wait-timeout 86400 --output-format stream-json --cwd <dir> --session-id <uuid> \
  --prompt-file <prompt-file> < /dev/null > <result-file> 2> <log-file>
```

`grok -p` is the name of the mechanism; the launch itself passes `--prompt-file`, which selects the same headless mode.
`<uuid>` is a fresh lowercase UUID on every launch (`uuidgen | tr '[:upper:]' '[:lower:]'`, because macOS prints
uppercase), recorded so the run can be resumed.

This file covers the unified Grok CLI, version 2 (`grok --version` prints `grok 2.x ... [unified]`). Version 1 has not
been checked against it, so treat a 1.x `grok` as not installed. The flag surface comes from `grok --help` and the user
guide the CLI installs at `~/.grok/docs/user-guide/14-headless-mode.md`. The runtime behavior was observed with grok
2.0.31 running `grok-4.7`, except where a bullet says it is documented only; treat it as an observation to re-check when
the CLI changes, not as a stable contract.

- Model: pass the id as `grok models` lists it, without an effort suffix. That command makes no model call and lists
  what the current login can serve, so it is the check for whether `grok -p` can serve a model. "Grok 4.7" is `grok-4.7`
  and "grok 5" is `grok-5`. A request that names only the line ("a grok agent") means the newest plain `grok-<version>`
  id in the listing, not a `-fast` or `-build` variant and not `default`. "Grok 2" in a request about the CLI means this
  unified CLI, not a model.
- Logged out: `grok models` then still exits 0, but prints `You are not authenticated.` or lists only `default`. Report
  that grok needs a login (`grok login`) instead of treating the model as unserved.
- Grok 5 is a valid request even when the listing lacks it, because access is granted per account. On the login this
  file was written with, `grok-5` was not served yet, so its id and effort levels are unconfirmed. Go by the listing: if
  it has Grok 5 under a longer id, use that id, and ask when several match. If it has none, report that this login has
  no access to Grok 5 yet. Never run `grok-4.7` in its place, and do not look for it on another CLI. An unserved id
  exits 1 before any model call, with `Cannot use this model: grok-5. Available models: ...` on stderr. That message's
  list uses other spellings (`grok-4.7-high`, `cursor-grok-4.6-high`); take ids from `grok models` instead.
- Effort: always pass `--effort <level>`. `grok-4.7` and `grok-4.6` take `low`, `medium`, `high`, and `xhigh`;
  `grok-4.5` stops at `high`. A level the model lacks and an invalid word both exit 1 before any model call, with
  `unknown effort level 'max'; use one of: low, medium, high, xhigh`. Report the mismatch to the caller rather than
  substituting a level. The same error gives you the levels of a model not described here. A model with no effort levels
  (`composer-2.5`) instead runs anyway and prints `warning: ... has no effort levels; ignoring --effort` on stderr;
  report that too.
- `grok` also serves models of other families (Claude, GPT, Gemini, GLM, and more, per `grok models`). Use it for those
  only when the user or caller names grok as the harness. A plain alias such as `sonnet` means the newest id of that
  line in the listing (verified with `claude-sonnet-5-6 --effort low`).
- Always pass `--always-approve`, for read-only delegates too. Without it, the first tool call that needs approval is
  refused and ends the turn: the run exits 0 with no answer and no `result` line, and stderr says `permission required:
  ... was not run, as a headless run cannot ask for approval`. Even with the flag, `deny` and `ask` permission rules and
  hooks still apply, including the user's Claude Code ones, and a team admin can disable the mode, which exits 1
  (documented only). Read-only is a prompt-level instruction here.
- Keep `--disallowed-tools SwitchMode,CreatePlan`. Without it, a delegate that writes a plan in grok's plan mode is
  automatically told to build it, even when the prompt says the work is read-only and the plan is the deliverable
  (verified: it created the file it had planned). With the flag, the plan comes back as the answer and nothing is
  written. `--no-plan` did not prevent this.
- Keep `--verbatim`. Without it, a prompt whose first line starts with a slash command's name runs that command
  (`/review ...` started a review). A first line that merely starts with a path was fine either way.
- Use `--prompt-file`, not `-p "$(cat <prompt-file>)"`: a prompt starting with `-` (a markdown bullet, frontmatter)
  fails as a `-p` value with exit 2 (`unexpected argument`), and works from a file. An empty or missing prompt file
  exits 1 at once. A very large prompt (about 300 KB in the test) is not shown to the model whole: grok saves it to a
  file that the delegate has to read, and it may only search it. Point the delegate at large inputs by path instead.
- Keep the explicit `< /dev/null`, per `SKILL.md`. With `--prompt-file`, `grok` was observed to complete while stdin was
  a pipe that never closed, so the redirect is defense in depth rather than a known hang fix.
- Keep `--background-wait-timeout`. By default grok waits 10 minutes after the last turn for background commands and
  subagents the delegate started, then stops them and exits 1 with no result (verified with a 5-second limit: `the wait
  for background work ran out after 5s and exit stopped 1 background task`). The flag is missing from `--help` but
  documented and accepted. The value is in seconds; a day leaves the deadline to the caller. The cost is that a process
  the delegate never stops (a dev server, a watcher) holds the run open and its answer back; see Monitoring and killing.
  Have the prompt tell the delegate to stop what it started in the background before it answers.
- `--cwd <dir>` sets the working directory and must exist. grok has a native `--worktree`, but a delegate that needs its
  own tree should get one the caller created, with `--cwd` pointed at it, matching the other harnesses.
- grok loads the user's Claude Code instructions, skills, hooks, and permission rules as well as its own (`grok inspect`
  lists them). A delegate therefore often announces a skill load before it starts on the task.
- A delegate that asks a question does not hang: its question tool returns without an answer, and the run usually ends
  with the question as its final message and exit 0. Catch that by content.

## Reading the result

The template uses `stream-json` because the other formats do not isolate the final message. Plain output, the `result`
field of `json`, and the `result` field of the last `stream-json` line all hold every piece of assistant text from the
run, so interim remarks are joined to the answer (`"result":"Starting.FINAL"`). In the stream, text is split into a new
`assistant` event at each tool call, so the final message is the last of those, and it counts only when the stream also
ends in a successful `result`:

```sh
jq -rs 'if any(.[]; .type == "result" and .is_error == false)
  then [.[] | select(.type == "assistant")] | last | .message.content[] | select(.type == "text") | .text
  else error("no successful result event") end' <result-file>
```

- A stream with no `result` line did not finish, whatever the exit code: startup failures, kills, and background work
  cut off exit nonzero, but a refused permission exits 0. The reason is on stderr. Partial work and the session survive,
  so a run that got past startup can be resumed.
- An exit of 0 with a `result` is necessary but not sufficient: a declined task ends that way, and so does an answer cut
  off at the token limit (documented only).
- When background work finishes after the delegate has answered, grok gives the model another turn and appends that
  reply to the same final message with nothing in between (``REPORT: all fine`/usr/bin/sleep 20` finished with exit
  code 0.``). A marker the caller expects on the last line can therefore end up mid-line; search the message for it. The
  artifact file `SKILL.md` asks for is not affected.
- The first event, `{"type":"system","subtype":"init",...}`, carries `session_id`, `cwd`, and `model`. Check `model`
  against the one you asked for.
- `usage` on the `result` line covers that launch or resume only, so add the turns up for a run's total. `inputTokens`
  excludes cache reads, which are in `cacheReadTokens`.

## Resuming

Per the resume contract in `SKILL.md`, resume with the same flags, `--resume <uuid>` in place of `--session-id`, and
fresh result and log files. grok stores the UUID in lowercase. `--resume` accepts either case, but `grok export` does
not find an uppercase one.

```sh
grok --model <model> --effort <level> --always-approve --verbatim --disallowed-tools SwitchMode,CreatePlan \
  --background-wait-timeout 86400 --output-format stream-json --cwd <dir> --resume <uuid> \
  --prompt-file <resume-prompt-file> < /dev/null > <resume-result-file> 2> <resume-log-file>
```

- Verified with a planted codeword over several turns, and after a launch that was ended by SIGTERM, by SIGKILL, or by
  the background wait running out. The final message is read the same way as on the launch.
- Pass the model and effort again. A different `--model` takes effect on the resume without a warning, and while a
  resume without `--model` kept the launch model, nothing in the output reports the effort.
- `--session-id` only creates: it must be a UUID, and reusing one exits 1 with `Session ID <uuid> is already in use`. An
  unknown `--resume` id exits 1 with `No session found with ID`, so unlike some harnesses a missing session does not
  silently start a fresh one.
- A run killed before its `init` event has no session yet, so there is nothing to resume. Launch it again; the same UUID
  is still free.
- A session can be open in one process at a time. A resume while another run of it is alive exits 1 with `is open in
  another grok process (pid ...)`. Wait for or kill that run; do not add the `--fork-session` the message suggests,
  which continues a copy under a new id.
- The session keeps its launch directory. A resume with a different `--cwd` still ran in the original one, and once that
  directory is deleted the session cannot be resumed at all (`This session's folder no longer exists, so nothing ran`,
  exit 1). Keep the launch tree until the delegate is finished.

## Monitoring and killing

- The stream grows while the delegate works: `thinking` events, `assistant` messages, and a `tool_call` event when each
  tool starts and completes. Compare it across monitoring checks. A subagent's own work is left out (documented only),
  so a long subagent call looks quiet.
- Finished but held open: grok writes the last `assistant` event only when the run exits, so while it waits for leftover
  background work the stream stands still and the answer is not in it. The signature is a stream that has not grown for
  a full monitoring interval, with every `tool_call` completed, while a tool command still runs below grok's own `sh`
  and `node` processes. If that command is not work the delegate is waiting for, SIGTERM the run and recover the answer
  with `grok export <uuid>`, which prints the session as Markdown without a model call, or by resuming and asking for
  it. A long stretch of reasoning can look the same, so if the last `## Assistant` section of the export is an interim
  remark rather than an answer, the run was cut off mid-work: resume it. Do this before reporting a run that hit its
  deadline as inconclusive.
- Startup is slow. The `init` event took tens of seconds on a busy machine, while stderr repeated `grok: still waiting
  for Grok's background service to start (20s)` with the number counting up. That is normal at first. If there is still
  no `init` event after about three minutes, treat the run as a failed startup: kill it, read stderr, and report it to
  the caller. That threshold is a judgment call; no such hang has been observed.
- Killing a run: record the `grok` pid at launch. Tool commands run as its descendants but in their own session and
  process group (`grok` -> `sh` -> `node` -> `bash` -> the command), so a process-group kill would miss them. List the
  descendants first (`pgrep -P <pid>`, recursively), then send SIGTERM to the `grok` pid alone, which lets it stop its
  own children and save the session. That took the whole chain down in about 6 seconds with exit 143, including a
  command detached with `setsid`. Allow it more than 10 seconds, then SIGKILL it and any listed process that is still
  alive; SIGKILL to `grok` also took an ordinary child down. Never `pkill -f grok`: the pattern matches unrelated grok
  sessions and the shell that launched the run.
