# Lander: submission text

Toggle Wars: The Flagsmith Experimentation Hackathon (WeMakeDevs). Paste each section into the matching field of the
submission form. Source facts: `README.md`, `docs/HANDOFF.md`, `docs/WALKTHROUGH.md`, `docs/verdict-rules.md`,
`docs/demo-script.md`, and the companion demo app `lander-demo-shop` (`README.md`, `docs/HANDOFF.md`).

## Form fields

The official rules (hackathon brief, fetched 2026-11-25) name three required items: a public GitHub repo, a README with
setup steps and how Flagsmith is used, and a short demo video. They do not list the form's other fields, so the standard
set below is used.

| Field | Answer |
|---|---|
| Project name | Lander |
| Tagline (one line) | Other agents start experiments. Lander finishes the ones you already have, and refuses the ones you should not trust. |
| Track | AI Agents and Feature Flags |
| Repository | <REPO_URL> (the companion demo app `lander-demo-shop` is a second repo: <DEMO_SHOP_REPO_URL>) |
| Demo video | <VIDEO_URL> |
| Live app | <LIVE_URL> (Lander is a command-line tool; there is no hosted app, so this may be left empty) |
| Team size | Rules allow 1-4; fill in on the form |

## Description (about 250 words)

Running an A/B test in Flagsmith is easy. Finishing one is where teams stall: someone has to read the numbers, decide
whether they can be trusted, end the experiment, roll out the winner, delete the losing branch from the code and retire
the flag. Usually nobody does, and the experiment flag lives on for months.

Lander is a command-line agent for that last mile. `lander scan` reads every experiment in a Flagsmith environment and
gives each one a verdict: ship, keep running, collecting, do not trust, or guardrail harm. For a real winner,
`lander land` builds a plan (complete the experiment, roll out the winner, and an exact code diff), shows a decision
brief, and waits for a person to type the first 8 characters of the plan's hash in a real terminal. Only then does it
open a draft pull request that removes the losing branch and, last, complete the experiment in Flagsmith. Every write is
journaled in a hash chain and the flag change can be undone with `lander rollback`.

The judgement is plain tested code, not a model: a sample ratio mismatch, a guardrail that gets worse, or results Lander
cannot read all stop a ship. The code change is a deterministic codemod that refuses any pattern it does not recognise.
The only model call is optional: `--explain` has Claude rewrite the finished brief in plain words, with no tools, and
nothing it writes is part of the plan.

## What problem it solves and for whom

Teams that already run Flagsmith experiments and let finished ones linger: undecided results, a winner that never ships,
dead branches that stay in the code and flags that are never retired. Lander is for the developer or engineering lead who
owns those experiments and wants the last mile done safely, with a human approving an exact change.

## How Flagsmith is used

- **Flagsmith CLI** (`flagsmith flag get`, `flagsmith flag update`): reads the flag before and after a landing and performs
  the rollback write.
- **Flagsmith Admin API through `flagsmith api`**: lists experiments, reads results and exposures, asks Flagsmith to
  refresh results (throttled to once per 5 minutes per experiment), completes the experiment with the winning
  multivariate option (which rolls the winner out), and lists flags that have no experiment so they are left alone.
- **Experimentation results** are the input to every verdict: chance to beat control, the interval, per-arm exposures and
  conversions, guardrail metrics and metric direction.
- **Node SDK** `@flagsmith/nodejs` 9.5.0 in the traffic simulator that creates demo exposures and conversions.
- **Flags in the demo app** `lander-demo-shop` (Flagsmith React SDK): `checkout_cta`, `pricing_banner`, `signup_steps`
  (multivariate, with experiments) and `maintenance_mode` (a kill switch with no experiment, which Lander must leave
  alone).
- Flagsmith's MCP server is NOT used. Claude (`@anthropic-ai/sdk`) is used only for the optional `--explain` brief.

## What is technically hard

- **Refusing bad data correctly.** Verdict rules run in a fixed order, first match wins. Lander computes a chi-square
  sample ratio test itself (own incomplete gamma, no stats dependency) because Flagsmith's `srm_p_value` came back empty
  on the version tested. It fails closed: a winner needs at least 95% chance to beat control and an interval on the good
  side of zero, a metric whose direction cannot be read refuses, and a winner that does not map to a multivariate option
  refuses.
- **Doing the irreversible step last.** Flagsmith cannot reopen a completed experiment, so Lander does branch, edits, the
  app's own tests, push and draft PR first, then re-reads the verdict and flag, then calls `complete`. If the code stage
  fails, Flagsmith is untouched.
- **A codemod that cuts the right braces.** Deleting the losing branch needs a scanner that skips strings, templates,
  comments and regex literals, and stops rather than guesses when brackets do not balance. Each edit carries file hashes
  before and after, inside the plan hash.
- **Safe rollback.** It refuses if the flag was edited since the landing, and an unfinished apply needs the flag name
  typed and tied to the exact state shown.

## What is honest about limits

- Not yet run against Flagsmith Cloud. Experiments there are in beta; field names come from a self-hosted Flagsmith
  2.295.2 with the same API.
- The code stage (push and `gh pr create`) has passed its tests against throwaway git repos with `git push`, `fetch` and
  `gh` stubbed. It had not been run against real GitHub as of the last handoff entry.
- No time-saved figure is claimed: a manual landing has not been timed.
- The codemod handles one pattern (`if (variant === "...") return`). Anything else stops the run (`--no-code` lands only
  the flag). Its brace scanner is a heuristic, not a parser; the human reviewing the diff and the app's tests are the net.
- Environments with v2 feature versioning are not detected. `retire` checks the gates but does not archive the flag.
- The plan hash proves integrity, not authorship; that is why the verdict and the flag are re-checked live before every
  write.
- The offline demo uses synthetic fixtures and is labelled a replay that can never be applied.

## Results: real and simulated, kept apart

### Real

- 222 unit and integration tests pass (`pnpm test`): verdict engine, SRM, plan hashing and approval, apply and rollback
  against a fake Flagsmith, the codemod, and the code stage against throwaway git repos. The README still says 201, which
  is out of date.
- One live end-to-end run against a self-hosted Flagsmith 2.295.2: `scan` refused the SRM experiment, `land` completed
  the winning experiment (experiment 11) and Flagsmith rolled the winner out to 100%, `rollback` restored the flag, and
  `journal verify` passed with 8 journal entries and the environment key absent. The run found four bugs, all fixed with
  regression tests. The traffic in this run was generated by Lander's own simulator (8,131 simulated exposures), so the
  experiment results themselves are simulated, but the Flagsmith calls and state changes were real.

### Simulated or synthetic

- Traffic: 8,131 exposures from the deterministic simulator. Live scan results on it: `checkout_cta` SHIP (100%, +46.3%),
  `pricing_banner` SHIP (98.8%), `signup_steps` DO NOT TRUST (99.0% chance to win, refused for a 63.2/36.8 split,
  p = 7.3e-39).
- Offline fixture replay (`fixtures/demo`, synthetic): five experiments, including `signup_steps` at 94.3% refused for a
  61/39 split (p = 3.5e-12) and `search_ranking` winning its primary metric while hurting a guardrail.

## Judging criteria

| Criterion | How Lander meets it |
|---|---|
| Use of Flagsmith: is it core? do flags and experiments do real work? | Lander has no purpose without Flagsmith: every verdict is computed from Flagsmith experiment results and exposures, and a landing ends in the real `complete` call that rolls the winner out, with flag state read and restored through the CLI. |
| Impact: real problem? would a developer or team use it? | Finishing experiments is the step teams skip, and it leaves dead branches and stale flags in the code. Lander does the whole sequence behind one typed approval and refuses untrustworthy results. Real-world demand and time saved are not measured. |
| Creativity: new idea or a familiar idea taken somewhere new? | Most agents create experiments; Lander finishes them and refuses to ship broken ones. The model is kept out of the decision and out of the write path on purpose, and approval is the hash of the exact plan. |
| Demo video: problem, what was built, how Flagsmith fits | A 2:30 shot list is in `docs/demo-script.md`: the dashboard with running experiments, the scan table, the refused `signup_steps` row, `land` with the plan and diff, the typed approval, the pull request, the rollout, then rollback. Not recorded yet: <VIDEO_URL>. |

### Track 2 judging points (AI Agents and Feature Flags)

| Point | Evidence |
|---|---|
| Flagsmith CLI, API or MCP server | CLI (`flag get`, `flag update`) and the Admin API through `flagsmith api`. MCP is not used. |
| Saves real time | One command replaces reading results, ending the test, rolling out, finding and deleting the losing code, running tests and opening a PR. No measured number yet. |
| A human approves changes | Typed first 8 characters of the plan hash, real terminal only (piped input and CI are refused), environment name also typed for protected environments, checks repeated just before the write. |
| Clear output | A verdict table with reasons, a hashed plan, a code diff, a decision brief and a journal. |

## Business lens

Who needs it: teams that run several Flagsmith experiments and carry stale ones, typically engineering leads and platform
owners. Would anyone pay or adopt: adoption as an open-source command-line tool is plausible, since it removes a chore
and adds a safety check; no willingness-to-pay evidence has been collected and no time-saved number exists. Does it scale:
technically, work is per experiment through the Flagsmith API and CLI, and Flagsmith allows one results refresh per
experiment per 5 minutes. Cost: the model is optional and only rewrites a finished brief, so the cost per landing is
near zero. Operations: it needs the Flagsmith CLI, `git` and `gh`, depends on a Beta Experimentation API whose field
names may change, and the codemod covers one code pattern, so wider use means more patterns or an accepted model-proposed
edit path (a seam exists, `CodeEditProvider`, but is unused). A human stays in the loop on every write, which suits
cautious teams and limits how far it can be automated.
