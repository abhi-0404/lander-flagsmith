# Lander walkthrough

A guided tour of the code for whoever presents Lander. After about two hours with this document and the repo you
should be able to explain any part of it and answer the questions judges are likely to ask. Read the
[README](../README.md) first; this file assumes you know what Lander does.

## 1. The idea in four sentences

Teams start A/B tests in Flagsmith and then never finish them: nobody reads the result, ends the experiment, ships
the winner and deletes the losing code. Lander is a command-line agent that does that last mile. Plain code (not a
model) decides whether a result can be trusted; a human approves an exact, hashed plan; Lander opens a pull request
that removes the losing branch and only then completes the experiment. Everything is journaled and the flag can be
rolled back.

The one line to remember: **"Other agents start experiments. Lander finishes the ones you already have, and refuses
the ones you should not trust."**

## 2. Get it running (15 minutes)

```
pnpm install
pnpm test                                   # 222 tests, all should pass
pnpm lander scan --fixtures fixtures/demo   # offline verdict table, no keys
pnpm lander land checkout_cta --env staging --fixtures fixtures/demo --dry-run   # plan, code diff, brief
```

Read the dry-run output top to bottom once: verdict, plan with its hash, the code diff, then the decision brief. Every
part of the code below produces one piece of that output.

For a live run you need the self-hosted Flagsmith from the FlagScope repo (`stack/`), with `LANDER_ENV_FILE` pointing at
an env file for it. See [demo-script.md](demo-script.md) for the exact steps.

## 3. How one `land` flows through the code

```
cli.ts ──> land.ts runLand()
             │
             ├─ 1. evidence    flagsmith/adapter.ts   FlagsmithAdapter.collect(): experiment, results, exposures
             │                 flagsmith/cli.ts       every call is `flagsmith api <path> ...` (execFile, no shell)
             │
             ├─ 2. verdict     verdict/engine.ts      computeVerdict(): rules in order, first match wins
             │                 verdict/srm.ts         srmCheck(): chi-square on exposure counts
             │                 refuse unless SHIP (exit 2)
             │
             ├─ 3. plan        plan/builder.ts        experiment step, flag before-state, code edits
             │                 repo/edits.ts          computeCodeEdits(): the codemod
             │                 plan/hash.ts           planHash(): SHA-256 of canonical JSON
             │                 plan/store.ts          saved to .lander/plans/<id>/
             │
             ├─ 4. approval    plan/approve.ts        approve(): typed hash prefix, real terminal only
             │
             └─ 5. apply       executor/apply.ts      applyPlan(): re-check everything, then
                                 executor/codeChange.ts   branch, edits, tests, push, draft PR
                                 POST .../experiments/<id>/complete/   (the irreversible step, last)
                               executor/journal.ts    every step appended to a hash chain
```

`rollback` is `runRollback()` in `land.ts` plus `executor/rollback.ts`: find the `apply_started` entry in the journal,
read the live flag and print it ("current now"), check the flag was not edited since (`checkRollbackState`), only then
ask for approval, and restore value, enabled state and weights with `flagsmith flag update`. `executeRollback` reads
and checks the flag a second time right before it writes. Section 4 explains why there are two checks.

## 4. Code tour, in reading order

Read these in this order. Each one has the one or two things worth being able to explain.

### `src/verdict/engine.ts` and `src/verdict/srm.ts` (the brain, about 630 lines)

- `computeVerdict()` is pure: no I/O, no model. Same input, same verdict. That is why it can be tested hard
  (`src/verdict/engine.test.ts`) and why the LLM cannot talk it into shipping.
- The rule order is in [verdict-rules.md](verdict-rules.md). Know rules 4 (collecting), 5 (SRM), 7 (guardrail harm)
  and 8 (ship) by heart.
- **Fail closed** is the theme: a winner needs both Flagsmith's chance to beat control of 95% or more **and** an
  interval on the good side of zero. If the two disagree, nothing ships. A metric whose direction (up or down is good)
  cannot be read refuses.
- `srm.ts` computes the chi-square test itself, including its own incomplete gamma function (no stats dependency),
  because Flagsmith's `srm_p_value` came back empty on the version we tested.

### `src/flagsmith/` (talking to Flagsmith)

- `cli.ts` wraps the Flagsmith CLI with `execFile` (never a shell), validates flag keys (no leading `-` or `.`, so a
  key cannot become a CLI option) and masks the environment key in any error text.
- `adapter.ts`: `FlagsmithAdapter` reads experiments, results and exposures through `flagsmith api`. A 429 never
  throws; it becomes a "throttled" outcome.
- `refreshThrottle.ts`: Flagsmith allows one results refresh per experiment per 5 minutes; this remembers when.
- `schemas.ts`: zod schemas for every response, deliberately loose (unknown fields pass) but strict on the fields the
  verdict needs.
- `fixtureTransport.ts`: the same adapter over recorded JSON, which is how the offline demo and most tests work.

### `src/plan/` (the plan and the approval)

- `builder.ts` assembles the plan: which experiment to complete with which multivariate option, the flag's state
  before, and the code edits. Then `hash.ts` hashes it. The plan id is the first 12 hex characters of the hash.
- `approve.ts`: approval means typing the first 8 characters of the hash. It refuses without a real terminal and in
  CI (`runningInCI`), so a script or a model cannot approve. Protected environments also need their name typed.
- `brief.ts` writes the decision brief (numbers table, reasons, what landing does). It is deterministic.
  `agent/explain.ts` can rewrite it in plain words with Claude (`--explain`), but that text is commentary only and is
  not part of the hash.

### `src/executor/apply.ts` (the safety core, read slowly)

`applyPlan()` is where the plan is turned into writes. Before any write it:

1. reloads the plan from disk and recomputes the hash (an edited plan no longer matches the approval);
2. checks the plan has not expired (30 minutes by default) and was made with the same environment key;
3. recomputes the verdict live and refuses if the decision, winner or option id changed;
4. reads the flag and refuses if it changed since the plan was made (`DriftDetected`);
5. journals the approval.

Then the order matters: the **code stage first** (`codeChange.ts`: branch, edits, the app's own `pnpm test`, commit,
push, draft PR), then the flag is re-read once more (tests can take minutes), then `apply_started` with the
before-state is journaled, then the one irreversible call: complete the experiment. If the code stage fails,
Flagsmith has not been touched (`CodeStageStopped`, exit 3).

### `src/repo/edits.ts` (the codemod, about 690 lines)

- No model writes code. It recognises one pattern: `const v = useVariant(FLAG_KEYS.x); if (v === "key") { ... return }
  return ...`. It keeps the winning branch, deletes the others and the flag read, then cleans up unused imports, the
  flag key constant, tests of deleted branches, and components only the deleted branch used.
- Anything it does not recognise throws `CodemodError` and the run stops: it never guesses.
- Each edit is an exact string replacement recorded with the file's SHA-256 before and after. `verifyEdits()` checks
  all of that again at apply time, and `repo/fsGuard.ts` keeps every path inside the repo.

**The scanner (the part to understand before you present).** To delete the losing branch the codemod must find where
a `{ ... }` block ends. Counting braces is not enough: a `}` inside a string, a comment or a regex such as `/}/` must
not count, or the block would "end" in the wrong place and the wrong code would be cut. So `matchClose()` walks the
text and, at every character, asks `skipNonCode()` whether a string, template, regex or comment starts here. If yes it
jumps over the whole thing; only brackets in real code are counted. The pieces:

- `startsRegex()` decides whether a `/` begins a regex or is a division sign. The rule is the usual one: look at the
  last meaningful thing before the `/` (skipping spaces and comments). After a name, a number, `)` or `]` it is a
  division (`a / b`). After an operator or after a keyword such as `return`, `typeof` or `case` it is a regex. A word
  after a dot (`obj.return / 2`) is a property name, so a division. A `/` right after `<` or right before `>` is a JSX
  tag (`</b>`, `<br />`), never a regex.
- `skipRegex()` then reads the regex: an escaped character is skipped, a `[...]` class may contain `/`, flags
  (`g`, `i`) are consumed, and a regex never spans two lines. As a last check, the character after the closing `/`
  must look like what follows a real regex (a dot, comma, semicolon, bracket, operator, a comment or the end of the
  line). If not, it was not a regex (it was text such as `</b>` in JSX) and the `/` is treated as plain text.
- `skipTemplate()` handles backtick strings. The text inside `${ ... }` is real code, so it is scanned as code, with
  strings, regexes and further templates nested inside. An unterminated template is treated as plain text.
- Quotes are careful too. A quote with no closing quote on its line is plain text. A quote glued to the end of a word
  (the `don't` in JSX text) is an apostrophe, not a string. The exception is a keyword: `return'}'`, `case'}':`,
  `from'x'` still open a string, so the brace inside it is skipped.
- Fail closed: if the brackets do not balance, `matchClose()` returns -1 and the codemod stops with `CodemodError`.
  The scanner is also used by `endsInReturn()` (does the kept branch always leave the function?).
- Why not a real parser? There is no JavaScript parser in Lander's runtime dependencies; this is a small
  hand-written scanner for one code shape. It is a heuristic, which is why the limits in section 6 exist and why the
  human reviewing the diff is part of the design.

### `src/executor/journal.ts` and `rollback.ts`

- The journal is `.lander/journal.jsonl`. Each entry includes the hash of the previous one, so `lander journal verify`
  detects an edited or deleted line. Environment keys are never written to it (plans store a fingerprint).
- Rollback cannot reopen a completed experiment (Flagsmith has no endpoint for that), so it restores what it can: the
  flag's value, enabled state and variant weights.

**Rollback safety (the part to understand).** Rolling back means overwriting a live flag, so Lander must be sure it
is not overwriting someone else's edit.

- `checkRollbackState()` is the single drift check. It compares the live flag with what the journal recorded and
  returns one of four answers: `ok`, `drift`, `unverified` or `nothing_to_restore`.
- The journal records the flag before the apply (`apply_started`) and, when the apply finished, after it
  (`apply_done`). For a finished apply the live flag must equal that after-state. Anything else is `drift`: someone
  edited it, so Lander refuses and writes nothing.
- An **orphan** is an `apply_started` with no `apply_done`: the apply crashed or was stopped halfway, so there is no
  recorded after-state to compare with. Lander then cannot tell "the failed apply changed this flag" from "a person
  edited it". If the flag already equals the before-state there is nothing to restore and it refuses. Otherwise it
  prints a WARNING and demands two things: the usual typed hash prefix, then the human must **type the flag name**.
  The `rollback_started` journal entry is marked `unverifiedAccepted: true`.
- `runRollback()` in `land.ts` reads the live flag and prints "current now" **before** the approval prompt, so the
  human approves what is really there, and a drift refusal happens before any prompt. If that read fails, a real
  rollback stops; a dry run just says it could not read.
- The check runs again inside `executeRollback()` right before the write. For an orphan, `acceptUnverified` is not a
  yes/no flag: it is the exact flag state the human was shown. If the live state is different at write time, it
  refuses with "changed again after you confirmed". This closed a gap found in review: with a plain yes/no, an edit
  made between the prompt and the write would have been overwritten without the human ever seeing it.
- Dry runs never need a key to be present (they note it) and any error text is passed through `redactKey`, so the
  environment key cannot leak into the output.

### Tests worth knowing about

- `test/land.test.ts`: the whole land, apply and rollback flow against a fake Flagsmith (`test/fakePort.ts`),
  including the "reviewer hardening" cases (replayed plan, broken journal, CI approval) and the orphan rollback cases
  (current state shown before the prompt, typed flag name, wrong confirmation, a stale confirmation, nothing to
  restore, dry run).
- `test/codeflow.test.ts`: the real git flow in throwaway repos under the OS temp folder, with push and `gh` stubbed.
- `test/codemod.test.ts`: every codemod scenario on the real demo shop files, plus a block named "brace matching
  understands regex literals, templates and strings" that feeds the scanner the tricky cases: regex with braces,
  `/` in a character class, `a / b / c`, regex after `return`, `(` and comments, nested templates, JSX text.

## 5. Questions judges are likely to ask

**Where is the AI?** Claude writes the optional plain-language brief (`--explain`). It decides nothing and has no
tools. That is a deliberate design choice: the riskiest part of an agent that changes production is letting a model
both judge and write. Lander keeps judgement in tested code and writes behind a human approval.

**Why not let the model decide or write the code change?** A verdict has to be reproducible and auditable, and a
code change that ships must be exact. The codemod is deterministic and refuses what it does not understand; the
`CodeEditProvider` seam in `repo/edits.ts` is where a model-proposed edit could plug in later, under the same hash
and approval.

**What is a sample ratio mismatch and why refuse?** If an experiment was meant to split 50/50 and it is 61/39, users
were not assigned the way the test assumes (a tracking bug, a redirect, a bot filter). The comparison is no longer
fair, so any "winner" is suspect. Lander tests the split with chi-square and refuses below p = 0.001.

**What stops someone approving a plan they did not see?** The approval code is the plan's own hash prefix, typed in a
real terminal. Change one byte of the plan and the code changes. Piped input and CI are refused.

**What if something changes between approval and apply?** The verdict and the flag are re-read just before the
write. A changed result or an edited flag stops the apply.

**Why open the PR before completing the experiment?** Completing is the only step Flagsmith cannot undo. Doing the
reversible work first means a failure (tests fail, push rejected) leaves Flagsmith exactly as it was.

**What if someone edits the flag while Lander is rolling back?** There are two checks. The first runs before the
prompt: Lander reads the live flag, prints it, and refuses if it is not the state the apply left. The second runs
inside `executeRollback`, just before the write. If the flag changed in between, nothing is written. The hard case is
an orphan (an apply that never finished, so there is no after-state to compare with). There the human must type the
flag name, and that confirmation is tied to the exact state they were shown: if the flag moves again afterwards,
Lander says "changed again after you confirmed" and refuses. The honest remaining gap is the instant between the last
read and the write call; Flagsmith has no "write only if unchanged" call, so no client can close it completely.

**How does the codemod avoid breaking code it does not understand?** Four layers. It only accepts one code pattern and
throws `CodemodError` on anything else. Its brace scanner skips strings, templates, regexes and comments, and an
unbalanced result is also a `CodemodError`. Every edit is an exact string replacement bound to the file's SHA-256, so
a file that changed since planning is refused. Finally the human sees the full diff before approving, the app's own
tests run before the PR is opened, and the PR is a draft. Be candid that the scanner is a heuristic (section 6).

**Why does the scanner need to know about regexes at all?** Because a `}` inside a regex or string is not a block end.
Take `if (v === "b") { return x.replace(/}/g, "") }`. Counting braces naively would close the block early and the
codemod would delete the wrong lines. Telling a regex `/` from a division `/` is the classic hard part of reading
JavaScript without a full parser, so the code uses the standard rule (what came just before the slash) and rejects
anything that does not look like a real regex.

**What is an "orphan" apply and why is rolling it back different?** Apply writes `apply_started` (with the flag's
before-state) just before the irreversible step and `apply_done` after. A crash in between leaves `apply_started`
alone. The flag might be changed or untouched, and we cannot know whether a later difference is from the failed apply or
a person. So Lander shows the live state, warns, and needs the flag name typed. If the flag already equals the
before-state it says there is nothing to roll back.

**Could a dry run leak the Flagsmith key?** No. The environment key is never written to the journal (plans store a
fingerprint), CLI errors are masked, and the rollback dry run also passes its own error text through `redactKey`. A dry
run with no key configured just says it could not read the flag instead of crashing.

**Does it use the Flagsmith MCP server?** No. It uses the Flagsmith CLI (`flag get`, `flag update`) and the Admin API
through `flagsmith api`. Do not claim MCP. (The early plan mentioned it; it was not built.)

**Has it run against a real Flagsmith?** Yes, a self-hosted Flagsmith 2.295.2: 8,131 simulated exposures, a refused
SRM experiment, a completed winner rolled out to 100%, a rollback, and a verified journal. Four bugs found in that
run were fixed with tests. It has not run against Flagsmith Cloud, and the PR step has not yet been run against real
GitHub (check [HANDOFF.md](HANDOFF.md) for whether that has changed).

**How is this different from other entries?** Most agents create experiments from a prompt; flag sweepers remove
flags by on/off state. Lander works on experiments that already exist and picks the surviving branch from the result,
after checking the result can be trusted. See the comparison table in the README.

## 6. Honest limits (say these before a judge finds them)

- Not run on Flagsmith Cloud; field names come from the self-hosted API, which is the same API.
- v2 feature versioning environments are not detected; rollback assumes a non-versioned environment.
- `retire` checks the gates but does not archive the flag.
- The codemod handles one code pattern; anything else stops the run.
- The codemod's brace scanner is a heuristic, not a parser. Known cases it can get wrong (none appear in the demo shop):
  - a regex right after `)` (`if (x) /}/.test(s)`) is read as a division;
  - a regex followed by `+` or another operator outside its allowed list is rejected as "not a regex";
  - a `//` inside a regex earlier on the same line (`/\/\//`) can make a later division look like a regex start;
  - `http://` in JSX text is read as the start of a line comment;
  - a stray `/` in JSX text after an operator-like character (for example `50% / {x}</p>`) can look like a regex start;
  - a wrong brace match does not always end in a `CodemodError`. The net is the human reading the diff and the demo
    shop's own tests, so say "the scanner never decides alone".
- Rollback cannot see the instant between its last check and the write (Flagsmith offers no compare-and-set), and for an
  unfinished apply it cannot tell a failed apply's change from a hand edit, which is why it asks for the flag name.
- Not done yet: `apply` takes the repo path from the current `.env`, not from the plan (the plan has no repo path field,
  and adding one changes the hashed plan); `--ttl` has no upper cap; the plan hash is integrity, not a signature.
- The plan hash proves integrity, not authorship: anyone who can write `.lander/` can write a plan. That is why the
  verdict and flag are re-checked live before every write.

## 7. Where to look for more

- [HANDOFF.md](HANDOFF.md): the build log, phase by phase, with every decision and the live run.
- [verdict-rules.md](verdict-rules.md): the full rule table.
- [cli-facts.md](cli-facts.md): the real Flagsmith CLI syntax Lander relies on.
- [demo-script.md](demo-script.md): the video.
