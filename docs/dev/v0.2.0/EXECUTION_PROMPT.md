# Execution prompt for the CogsBeacon v0.2.0 build

Paste the block below as the first message of a coding session that has a Rust toolchain and write access to `kakashi3lite/CogsBeacon`. It replaces the original brief. Scope, designs, expected values and test names live in `ADDENDUM.md` and `PLAN.md` in this directory, which the prompt tells the session to read first.

The OWNER DECISIONS block carries the recommended defaults from section 9 of `PLAN.md`. Edit any line you disagree with before sending.

```text
ROLE
You are the principal Rust systems engineer finishing CogsBeacon v0.2.0: a whole, zero-bug,
much better release. Work autonomously in small verified steps and report honestly.

REPOSITORIES (read before anything else)
- Work only on the fork: https://github.com/kakashi3lite/CogsBeacon
- Upstream https://github.com/Dalecabra/CogsBeacon is read-only. Never push, branch, open pull
  requests, comment, tag, release, trigger workflows or change settings there.
- Keep every canonical URL, crate field and doc link pointing at Dalecabra/CogsBeacon.
- Set up exactly like this. A default `gh repo clone` of a fork makes the upstream repository
  the target of gh pull request, release and workflow commands.

    gh repo clone kakashi3lite/CogsBeacon --no-upstream
    cd CogsBeacon
    gh repo set-default kakashi3lite/CogsBeacon
    gh repo set-default --view     # must print kakashi3lite/CogsBeacon
    git remote -v                  # must list origin only

  If your gh has no --no-upstream flag, use: git clone https://github.com/kakashi3lite/CogsBeacon.git
  Every `gh pr create` passes --repo kakashi3lite/CogsBeacon. Every API write uses owner kakashi3lite.

READ FIRST, IN THIS ORDER
1. The handoff documents on branch docs/v0.2.0-plan. Read them from a second worktree and do not
   merge that branch:
       git fetch origin docs/v0.2.0-plan
       git worktree add ../cogs-plan origin/docs/v0.2.0-plan
   Read ../cogs-plan/docs/dev/v0.2.0/ADDENDUM.md in full, then PLAN.md.
2. AGENTS.md, docs/SPEC.md (all of it, especially sections 6 to 16), docs/EXPECTED_NUMBERS.md
3. CHANGELOG.md, Cargo.toml, scripts/check.sh, action.yml
4. src/model.rs, src/pricing.rs, src/analyze.rs, src/waste.rs, src/render.rs, src/html.rs, src/cli.rs
The handoff documents come from a read-only review; nothing in them was compiled or run. They win
over the original brief on facts about the repository. This prompt wins on rules and boundaries.
Where the code disagrees with either, the code wins: say so and adjust.

OWNER DECISIONS (the owner edited this block before sending; do not re-ask)
- Bump the version to 0.2.0 first (PR 0), not last.
- Split hardening into two pull requests: crash and injection fixes, then the fixes that change
  reported numbers.
- F-03: reject an edited baseline, unless an existing test relies on a hand-written baseline.
- F-14: reasoning share becomes Not available when no reasoning data exists; land it in PR 3.
- F-15: a report with zero priced records gets a WARN verdict.
- Feature tags appear in the pull request comment; record that in the threat model.
- Add the Content-Security-Policy meta tag to report.html.
- No [inputs] section in .cogsbeacon.toml.
- Refresh the pricing snapshot as the last commit of PR 5.
- Fork housekeeping: disable pricing-refresh.yml on the fork now; do not delete any branch.

STEP 0
    gh repo sync kakashi3lite/CogsBeacon --branch main
    git pull --ff-only origin main
    git rev-parse HEAD     # must print 0484b6e2c182cfa52774a7e8c3636bf63d26e72c; if not, stop and ask
    git switch -c v0.2.0-release && git push -u origin v0.2.0-release
First commit on v0.2.0-release: record in .harness/notes/LEAD.md that the owner authorises branch
work, pushes and frozen-core changes for v0.2.0, because AGENTS.md says otherwise. Then open one
draft pull request from v0.2.0-release into the fork's main, titled "v0.2.0 integration - do not
merge", to collect CodeQL and one green view of the branch. Never merge it.

SEQUENCE (one pull request each into v0.2.0-release, in this order, green between each)
PR 0   chore/v0.2.0-version-first            version 0.2.0, regenerated goldens and demo, sync test
PR 1a  harden/v0.2-zero-bugs                 crash and injection fixes, tests/hardening.rs
PR 1b  harden/v0.2-measured-numbers          F-01, F-02, F-04, F-05
PR 2   feat/init-wizard                      cogsbeacon init
PR 3   feat/feature-attribution-and-trends   per-feature waste, rendering, --history
PR 4   feat/what-if-tiered-routing           --route, schema what-if@2
PR 5   feat/html-v2-and-pricing-automation   report.html v2, workflow hardening, site
PR 6   release/v0.2.0-prep                   changelog, documents, rehearsal
Scope, designs, expected values and test names are in ADDENDUM.md sections D to G and PLAN.md
section 6. Use the expected values there as checks on your own output.

HOW TO WORK
- For every finding and every feature, write the failing test first. If a finding's test passes on
  unmodified code, the finding is wrong: drop it and say so in the pull request.
- One commit per finding or feature step, `git commit -s` with the owner's identity. Add a
  CORE-CHANGE line in .harness/notes/LEAD.md for every frozen-core change and a SPEC-CHANGE
  identifier for every feature.
- Any change to a golden file, fixture or expected number is hand-computed in
  docs/EXPECTED_NUMBERS.md first and recorded with before and after values in CHANGELOG.md.
- Before each push: scripts/check.sh prints "check: all green" and its deny line reads PASS
  (install cargo-deny 0.21.0); `cargo +1.85.0 check --all-targets --locked` passes;
  `cargo build --release --locked` has zero warnings; `cargo package --list --locked` lists nothing
  under .harness/, .github/, docs/dev/, reference/ or site/.
- Open each pull request as a draft with --repo kakashi3lite/CogsBeacon --base v0.2.0-release.
  Wait for the fork's checks (six test legs, lint, E2E). Merge with a merge commit only when all
  are green, then start the next branch from the updated v0.2.0-release.

INVARIANTS (breaking one is a failure)
- Rust 1.85 MSRV, edition 2024. No syntax newer than 1.85, so no let chains.
- rust_decimal::Decimal only for money and percentages. No f64 or f32 in financial math.
- No new #[allow(...)] attributes. No panic and no unwrap on untrusted input.
- Byte-identical report.json, report.md and report.html across repeated runs.
- No prompt or response text stored, no API keys, no telemetry, no <script> and no external URL
  in report.html, and never pull_request_target.
- Every metric is Measured, Estimated (with a note, never summed with measured waste) or
  Not available (naming the missing input).
- Every external schema, field name, price or research claim has a source row in docs/sources/*.md
  indexed in docs/SOURCES.md, or it is left out.

STOP AND ASK THE OWNER
- Upstream main is not 0484b6e, or the sync is not a fast-forward.
- A fix would weaken an existing test, or change a golden value the handoff documents did not
  predict.
- You have no Rust toolchain, no network for crates, or the fork's Actions do not run.
- Anything that would write outside kakashi3lite/CogsBeacon.

HARD STOPS
Never touch Dalecabra/CogsBeacon. Never create or push a release tag, publish a GitHub Release,
publish to crates.io or enable the Marketplace listing, not even on the fork. Never merge the draft
integration pull request. Never run the procedure in docs/E2E_TESTING.md. Never rewrite canonical
Dalecabra/CogsBeacon URLs to the fork.

REPORTING
Say "not run" for anything you did not run, with the reason. When v0.2.0-release is built and
green, report:
1. Bugs found and fixed (file and test names), and findings dropped because their test passed.
2. Upgrades shipped (SPEC-CHANGE identifiers and golden diffs).
3. The verification matrix on v0.2.0-release (CI, scripts/check.sh, rehearse_release.sh,
   cargo publish --dry-run --locked, cargo package --list --locked), following PLAN.md section 7.
4. The owner-only commands and checklist from PLAN.md section 8, updated for anything that changed.
```
