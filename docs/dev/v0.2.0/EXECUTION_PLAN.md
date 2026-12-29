# CogsBeacon v0.2.0 execution plan, revision 2

Revision 1 is the plan the build session drafted on 28 December 2026 from `ADDENDUM.md` and `PLAN.md` in this directory. Revision 2 is that plan after it was checked line by line against `Dalecabra/CogsBeacon` at `0484b6e2c182cfa52774a7e8c3636bf63d26e72c`: the source, every test file the changes touch, the workflows, the Makefile and the demo. Nothing was compiled or run for this review.

Order of authority: the owner's prompt on rules and boundaries, then this file, then `ADDENDUM.md`, then `PLAN.md`. Where the code disagrees with any of them, the code wins and the pull request says so. Section 14 lists the lines of the two older files that this one replaces.

Review findings keep their numbers from the handoff (F-01 to F-26). Inside the repository they are written RF-01 to RF-26; section 8 explains why.

## 1. What changed from revision 1

Each row is a place where revision 1 would have failed CI, broken an existing test, produced a wrong artefact, or stopped to ask.

| # | Revision 1 | What the repository says | Now |
|---|---|---|---|
| 1 | The local routine is `scripts/check.sh` plus `cargo +1.85.0 check` and `test`. | `ci.yml` runs `cargo fmt --all -- --check`, `cargo clippy --all-targets --locked -q -- -D warnings` and `cargo test --locked -q` on stable and on 1.85.0, on three systems. Its lint job also runs actionlint 1.7.12, zizmor 1.33.1 and a stricter pin check. `.harness/notes/LEAD.md` records that this project's first CI run failed on 1.85.0 clippy. | Section 6 |
| 2 | `init` writes workflows "substituting only" the action reference. | `examples/workflows/cogsbeacon.yml` has `uses: ./` and the demo paths `examples/demo/usage-head.jsonl` and `examples/demo/evals-head.jsonl`. Copied as is, the generated workflow points at files the user does not have. | Three substitutions (10.3) |
| 3 | PR 4 emits `cogsbeacon/what-if@2`. | `tests/what_if.rs` runs `what-if --map ... --json`, asserts `schema == "cogsbeacon/what-if@1"` and reads `base_effective_cost` and `projected_effective_cost`. | `@2` only when a `--route` is given (10.5) |
| 4 | RF-12: `share` reuses the `render.rs` escaper. | `tests/share.rs` asserts that the output contains `\<script\>` and `\@all`. The shared escaper writes `&lt;script&gt;` and `@` followed by a zero-width space. | Decision D1; the default leaves the test alone (10.1) |
| 5 | The verify box prints "the exact runnable command" with `--baseline`, `--billing`, `--config` and `--history`. | `verify` also takes `--pricing` and prints `FAIL pricing` without it when the report used another price book. `report.json` records file names for usage, evals and billing only. `tests/report.rs` requires the file the CLI writes to equal `render_html(&report)`, so the box can use nothing but the report. | Rules in 10.6 |
| 6 | `report.html` v2 is free to restructure. | Frozen `tests/report.rs` asserts that the basic report's HTML contains `badge-warn`, `Reasoning cost share`, `<svg ` and `<details `, and contains no `<script`, `http://` or `https://`. The demo report's `provenance.pricing.source` is an `https://` URL. | Rules in 10.6 |
| 7 | PR 3 adds keys to `report.json`. | The comment companion rejects a report whose schema is not `cogsbeacon/report@1`, whose Markdown does not start with `<!-- cogsbeacon:v1 -->`, or is longer than 60,000 characters. It runs from the default branch, so the fork runs the old copy. | Schema id, marker and limit do not change (10.4) |
| 8 | "Regenerate goldens and demo." | The golden is written by `make golden`. The demo is two `report` runs, base before head, and the head run exits 1 by design (its `max_delta_monthly_usd` gate fails). `examples/make_demo.rs` writes the inputs only. | One script (section 9) |
| 9 | RF-14 applies "when no reasoning tokens are reported". | `Record.reasoning_tokens` is a `u64` that defaults to 0, so "not reported" and "zero" are the same value, and every adapter's `expected.jsonl` pins that field. | Defined in 10.4 |
| 10 | RF-15 gives a WARN. | `tests/privacy_all.rs` runs each adapter fixture against the fake price book and asserts exit 0. `tests/report.rs` asserts that a missing input says `not found`. | Exit code stays 0 (10.1) |
| 11 | RF-04 keeps `what-if@1` "compatible". | `tests/what_if.rs` asserts `projected < base` on the demo with target `openai/gpt-4o-mini`. If that model is not priced in the bundled snapshot, the test passes today only through the bug. | Pre-check and key meanings (10.2) |
| 12 | RF-08 lands in PR 1b with provider aliases. | `pricing.rs` `lookup_uncached` already falls back from a provider the price book does not know to the single provider that prices the model id. Any change to the importer changes `data/pricing.json` and every demo digest. | Measure in PR 1b; data changes wait for PR 5 (10.2) |
| 13 | The pricing refresh "runs pricing tests". | `tests/pricing_snapshot.rs` pins twenty provider prices as literals, each read from a provider page on a stated date. | Rule in 10.6 |
| 14 | "Next free Y/S identifier." | `S1` to `S7` are used. `F1` to `F6` are existing task ids (`CORE-CHANGE F3`, `SPEC-CHANGE F1`, `docs/sources/F1.md`, `F2.md`, `F6.md`), and `F-01` to `F-26` are the Langfuse source rows in `docs/sources/H2b.md`. | Section 8 |
| 15 | Adapter budgets are not mentioned. | `src/adapters/otel.rs` has about 218 of the 220 lines the `budgets` check allows (my count). RF-05 and RF-14 both edit it. | Sections 3 and 10.2 |
| 16 | RF-25 appears in PR 0 and in PR 1a. | `run_doctor` takes seven parameters; clippy's limit is seven, so the attribute is probably unnecessary. | PR 0 only |
| 17 | Step 0 assumes the token can sync and push. | The sync brings in `4e4e68d`, which changes a workflow file, and PR 5 changes `pricing-refresh.yml`. GitHub refuses workflow-file changes from an OAuth token without the `workflow` scope. | Section 3 |
| 18 | The ignored one-million-record test "runs on a Linux environment". | No such test exists. `make bench` (an example) measures one million records. | Created in PR 1a; not added to CI (10.1) |
| 19 | PR 6: "search all remaining 0.1.0". | `CHANGELOG.md`, `.harness/notes/LEAD.md` and `docs/dev/` are history. `tests/use_release.rs` prints `cogsbeacon 0.1.0` from a stub binary. `Cargo.lock` may change in one line only. | Rules in 10.7 |
| 20 | `--history` is "repeatable". | `verify` takes the report as a positional argument, and the `Common` flags are shared with `doctor` and `what-if`. | Rules in 10.4 |

Everything else in revision 1 stands: the boundary, the separate clone, the base commit check, the draft integration pull request, the order of the pull requests, test first, expected values before goldens, no new dependency, and the owner-only steps.

## 2. Boundary

- Writes go only to `kakashi3lite/CogsBeacon`. Every `gh pr`, `gh workflow` and `gh api` write names `--repo kakashi3lite/CogsBeacon` or that owner.
- `Dalecabra/CogsBeacon` is read-only. `gh repo sync` reads it as `--source`; nothing else refers to it.
- No tags, GitHub Releases, crates.io versions or Marketplace listing, on either repository. The draft integration pull request is never merged. The procedure in `docs/E2E_TESTING.md` is never run: it opens pull requests upstream.
- Canonical URLs, crate fields and documentation links keep pointing at `Dalecabra/CogsBeacon`.
- No branch is deleted. `gh pr merge` is run without `--delete-branch`.
- The existing checkout whose `origin` is `Dalecabra/CogsBeacon` is not touched, including its untracked file.

## 3. Pre-flight

Run once and put the output in the body of PR 0.

```sh
gh auth status                       # account kakashi3lite; token scopes include workflow
git config user.name                 # Swanand Tanavade
git config user.email                # swanandtanavade100@gmail.com
rustup update stable
rustup toolchain install 1.85.0 -c rustfmt -c clippy
cargo deny --version                 # 0.21.0, the CI version
actionlint -version                  # 1.7.12
zizmor --version                     # 1.33.1
```

Stop and ask the owner if any of these holds:

- The token cannot change workflow files. With the usual `gh` login that means the `workflow` scope is missing; adding it (`gh auth refresh -h github.com -s workflow`) opens a browser and is the owner's step.
- The name or email differs. Every upstream commit carries that identity. Do not set a global identity.
- A tool is missing and cannot be installed at the stated version. `scripts/check.sh` prints `SKIP deny` without cargo-deny; a skipped line is not a pass.

Budget headroom, with the same rule `scripts/check.sh` uses. Record it now and again before each push that touches an adapter:

```sh
for f in src/adapters/*.rs src/evals/*.rs; do
  case "$f" in */mod.rs|*/base.rs|*/jsonl.rs) continue;; esac
  printf '%4d %s\n' "$(grep -cvE '^\s*(//.*)?$' "$f")" "$f"
done
```

`otel.rs`, `litellm.rs` and `anthropic_usage.rs` are the closest to 220. Shared helpers go into `src/adapters/base.rs`, which is exempt.

## 4. Step 0

```sh
gh repo clone kakashi3lite/CogsBeacon ../CogsBeacon-v0.2 --no-upstream
cd ../CogsBeacon-v0.2
git remote -v                                   # origin only; if upstream is listed: git remote remove upstream
gh repo set-default kakashi3lite/CogsBeacon
gh repo set-default --view                      # kakashi3lite/CogsBeacon

# The fork is the destination; upstream is only read. Fast-forward only: never --force.
gh repo sync kakashi3lite/CogsBeacon --source Dalecabra/CogsBeacon --branch main
git pull --ff-only origin main
git rev-parse HEAD                              # 0484b6e2c182cfa52774a7e8c3636bf63d26e72c, else stop and ask

gh workflow disable pricing-refresh.yml --repo kakashi3lite/CogsBeacon

git fetch origin docs/v0.2.0-plan
git worktree add --detach ../CogsBeacon-v0.2-plan origin/docs/v0.2.0-plan

git switch -c v0.2.0-release
```

First commit on `v0.2.0-release`: add this section at the top of `.harness/notes/LEAD.md` (the file is newest first), with the date of the commit.

```text
## Owner override for v0.2.0 (<date>)

- The owner (@kakashi3lite) authorises, for the v0.2.0 build on kakashi3lite/CogsBeacon only: work on
  branches instead of main, git push to the fork, and changes to the frozen core listed in AGENTS.md
  section 2. AGENTS.md itself is unchanged.
- Still forbidden: any write to Dalecabra/CogsBeacon, tags, GitHub Releases, crates.io, the Marketplace.
- Each frozen-core change has its own CORE-CHANGE entry above this one. SPEC-CHANGE identifiers S8 to S13.
```

Then:

```sh
git push -u origin v0.2.0-release
gh pr create --repo kakashi3lite/CogsBeacon --base main --head v0.2.0-release --draft \
  --title "v0.2.0 integration - do not merge" \
  --body "Collects CI, E2E and CodeQL for the whole branch. Never merge; the owner opens the upstream pull request."
gh pr checks <integration PR> --repo kakashi3lite/CogsBeacon --watch
```

If no check starts on the integration pull request, stop: Actions are not running on the fork.

## 5. One pull request at a time

```sh
git switch v0.2.0-release && git pull --ff-only origin v0.2.0-release
git switch -c <branch>
# test first, fix, section 6, commit -s; repeat per finding or feature step
git push -u origin <branch>
gh pr create --repo kakashi3lite/CogsBeacon --base v0.2.0-release --head <branch> --draft \
  --title "<title>" --body-file <file>
gh pr checks <n> --repo kakashi3lite/CogsBeacon --watch          # six test legs, lint, E2E
gh api repos/kakashi3lite/CogsBeacon/issues/<n>/comments --jq \
  '[.[] | select(.user.login=="github-actions[bot]" and (.body|startswith("<!-- cogsbeacon:v1 -->")))] | length'   # 1
gh pr ready <n> --repo kakashi3lite/CogsBeacon
gh pr merge <n> --repo kakashi3lite/CogsBeacon --merge            # never --squash, --rebase, --auto or --delete-branch
gh pr checks <integration PR> --repo kakashi3lite/CogsBeacon --watch   # CI, E2E and CodeQL on the new tip
```

- The sticky comment is written by a `workflow_run` companion. It is not a check on the pull request, so read the comment list as shown. It is the default-branch copy of `cogsbeacon-comment.yml` that runs; a change to that file on a branch is not exercised on the fork. Do not change either copy of it in this release.
- If E2E is green and the comment count is 0, read the companion's log: `gh run list --repo kakashi3lite/CogsBeacon --workflow cogsbeacon-comment.yml --limit 3`. A validation failure there (schema, marker, size, head SHA) is a bug in the pull request: fix it. A permissions failure is a repository setting, which is the owner's: report the comment as not verified and continue.
- If CodeQL cannot start or upload on the fork because of a repository setting, report it as not run and continue; upstream runs it on the release pull request. A CodeQL finding is different: fix it.
- Start the next branch only when the integration pull request is green on the merge commit.
- Pull request body: findings fixed with their tests, findings dropped because their test passed on unmodified code, before and after values for every changed expectation, anything UNCONFIRMED, and the gate output.

## 6. The gate

Before every push. This is what CI runs, on both toolchains.

```sh
scripts/check.sh                                   # ends "check: all green"; the deny line reads PASS, not SKIP
cargo +1.85.0 fmt --all -- --check
cargo +1.85.0 clippy --all-targets --locked -q -- -D warnings
cargo +1.85.0 test --locked -q
cargo build --release --locked                     # zero warnings
cargo package --list --locked | grep -E '^(\.harness/|\.github/|docs/dev/|reference/|site/)' && echo FAIL
```

When `action.yml`, `.github/workflows/` or `examples/workflows/` changed, also:

```sh
actionlint .github/workflows/*.yml examples/workflows/*.yml
zizmor .
```

CI's pin check is stricter than the one in `scripts/check.sh`: after `@<40 hex>` a `uses:` line may carry only a comment of the form `# v1.2.3`, or nothing. Local actions (`./`) are exempt.

Traps, in addition to `ADDENDUM.md` section C:

- The `safety` check greps `src` for substrings. `rand::` also matches a path such as `Brand::` or `Operand::`. `hyper` matches "hyperlink". Upper-case `VERIFY` matches any constant that contains it.
- The Windows and macOS legs run every test. New tests must not assume `/` as the separator, the right to create symlinks, or a POSIX shell; mark such tests `#[cfg(unix)]`, as `tests/use_release.rs` does.
- `.gitattributes` keeps bytes as committed only under `tests/fixtures/`, `tests/golden/`, `examples/demo/` and `data/`. A fixture with CRLF or invalid UTF-8 belongs under `tests/fixtures/` or is written to a temporary directory by the test.
- A new module needs a line in `src/lib.rs`, which is frozen: one CORE-CHANGE entry.

## 7. What the existing tests pin

Read this before each pull request. An existing test that would have to change, other than the two reasoning assertions named in 10.4, is a stop-and-ask.

| Test | What it pins | Matters for |
|---|---|---|
| `tests/report.rs` `html_report_offline_escaped_and_deterministic` (frozen) | Basic report HTML contains `badge-warn`, `Reasoning cost share`, `<svg ` and `<details `; no `<script`, `http://` or `https://`; the file written by `report` equals `render_html(&report)` | PR 3, PR 5 |
| `tests/report.rs` `hand_computed_numbers` (frozen) | Cost 0.1044; cost per success 0.012375 by `trace_join`; measured waste 0.0165; 7 days; 1 unpriced record; verdict WARN; reasoning share ESTIMATED 0; first ledger item `cache_opportunity`, 0.01845 to 0.036 | PR 1a, PR 1b; the two reasoning assertions change in PR 3 |
| `tests/report.rs` `reasoning_cost_share_nonzero_and_zero_cost` (frozen) | 600 reasoning tokens give ESTIMATED 50 with a note containing `no separate rate`; the row sits inside `<details>`; a zero-cost run gives NOT_AVAILABLE with a null value | PR 3 |
| `tests/report.rs` `outcomes_methods` (frozen) | No evals: NOT_AVAILABLE. Untraced cases: ESTIMATED, `whole_run`, 0.1044. Eval-reported cost: `eval_reported`, 0.03. No passing case: NOT_AVAILABLE with a null value | PR 1b |
| `tests/report.rs` `verify_passes_detects_edits_and_changed_inputs` (frozen) | Success prints `identical`; an edited report exits 1 and prints `integrity`; changed usage exits 1 and prints `FAIL usage` | PR 1a, PR 3 |
| `tests/report.rs` `safety_no_text_escaped_markup_and_size_limit` (frozen) | No `<script>`; every `](` is preceded by a backslash; no `@team`; 3,000 models stay within `LIMIT` and start with `MARKER` | PR 1a, PR 3 |
| `tests/report.rs` `duplicate_files_are_rejected`, `cli_errors_and_listings` (frozen) | `load_usage(&str)`; `build` with six arguments rejects the same file twice; missing input: exit 2 and `not found`; unknown config key: exit 2 and `unknown key` | PR 1a, PR 2 |
| `tests/report.rs` `comparison_margin_and_gates` (frozen) | `Config` and `Gates` are built with struct update syntax; exit code 3 for the unpriced gate | New fields need defaults |
| `tests/privacy_all.rs` `markdown_injection_is_escaped_in_every_free_text_field` | The exact output of `render::esc` for pipe, angle brackets, backtick, asterisk, underscore, square brackets, hash, at sign and backslash; a hostile feature tag never appears raw in `report.md` | PR 1a, PR 3 |
| `tests/privacy_all.rs`, the two fixture tests | Exit 0 for every adapter fixture with the fake price book, and for all fixtures in one run | PR 1a, PR 1b |
| `tests/adversarial.rs` | Each usage adapter, through the CLI: exit 0 with a report or exit 2, within 10 seconds; negative token counts exit 2 | PR 1a |
| `tests/share.rs` | Demo head report: exit 0 and `integrity_verified == true`. Edited report: exit 0 and the output contains `\[evil\]`, `\<script\>`, `\@all` and `mismatch`. Wrong schema: exit 2 | PR 1a, every demo regeneration |
| `tests/what_if.rs` | `--map` with `--json`: schema `cogsbeacon/what-if@1`, label ESTIMATED, `remapped_records > 0`, `projected_effective_cost < base_effective_cost`, both strings. Bad map: exit 2 and `expected FROM=TO`. Unknown target: exit 0 and `unpriced_records > 0` | PR 1b, PR 4 |
| `tests/focus.rs` | Header equals `FOCUS_HEADERS`; column 0 is `USD`, column 3 is `Usage`, columns 1 and 2 are equal; the sum equals the report total | PR 1a |
| `tests/doctor.rs` | Defaults: exit 0 and status PASS. Bad config path: exit 2, output has `FAIL` and `config`. Check ids `config`, `pricing`, `adapters`, `usage`, `usage_pricing` | PR 0, PR 1b |
| `tests/pricing_snapshot.rs` | Twenty literal provider prices in the bundled snapshot | PR 5 refresh |
| `tests/common/contract.rs` (frozen) | Each adapter's records equal its `expected.jsonl`; `reasoning_tokens <= output_tokens` | PR 1b, PR 3 |
| `tests/use_release.rs` | `scripts/use_release.sh` reports `version=<crate version>`; a stub binary prints `cogsbeacon 0.1.0` | Leave untouched |

Public items that tests or examples call, in addition to the list in `ADDENDUM.md` section A: `pricing::load_pricebook_bytes`, `PriceBook::lookup` (three-part return), `PriceBook::meta`, `ModelPrice::rates_for`, `Rates::write_rate`, `adapters::names`, `adapters::get`, `adapters::detect`, `adapters::base::record_to_value`, `config::load_config`, `focus::FOCUS_HEADERS`, `jsonutil::canonical`, and the fields of `cli::Outcome`. The working rule is simpler than the list: after every change run `cargo check --all-targets`; a compile error in an existing test or example means the public surface moved.

## 8. Identifiers and records

- SPEC-CHANGE identifiers continue the series that `CHANGELOG.md` and `.harness/notes/LEAD.md` already use for this cycle: **S8** PR 1a, **S9** PR 1b, **S10** PR 2, **S11** PR 3, **S12** PR 4, **S13** PR 5. PR 0 and PR 6 change no specification.
- Never use `F` with a number as a repository identifier. Write the review's findings as **RF-01 to RF-26**, the same numbers as F-01 to F-26 in the handoff documents.
- Commit subjects follow the history: `S8: reject an edited baseline (RF-03)`. One commit per finding or feature step, `git commit -s`.
- CORE-CHANGE entries go at the top of `.harness/notes/LEAD.md` in the existing shape: a heading `## CORE-CHANGE S8 / RF-03 (<date>): <title>`, then the failing test or command, the fix in one to three lines with the files, and the result (gate green, golden diff none or stated). Frozen paths are listed in `AGENTS.md` section 2. `src/html.rs`, `src/share.rs`, `src/focus.rs` and `src/doctor.rs` are not on that list.
- Sources: one file per identifier, `docs/sources/S8.md` to `S13.md`, rows `S-S8-01` and so on, each with topic, official URL, access date, a quote of at most two lines and what uses it. Add the file's row to the table in `docs/SOURCES.md`. A fact that cannot be confirmed is written UNCONFIRMED and nothing depends on it.
- `docs/EXPECTED_NUMBERS.md` changes before any golden, fixture or demo file does, and `CHANGELOG.md` records the before and after values and digests.

## 9. Regenerating derived files

PR 0 adds `scripts/regen_derived.sh`, executable. Every later pull request that changes output uses it, and so does the pricing workflow in PR 5.

```sh
#!/usr/bin/env bash
# SPDX-License-Identifier: Apache-2.0
# Regenerate every committed file that is derived from the code: the basic golden, the demo
# reports, the sample comment and the site demo. Afterwards `git status` shows what changed.
set -euo pipefail
cd "$(dirname "$0")/.."

make golden
cargo build --release --locked
bin=target/release/cogsbeacon
demo=examples/demo

report() {  # a gate may fail by design: 0 and 1 are both fine
  local code=0
  "$bin" report "$@" || code=$?
  [ "$code" -le 1 ] || { echo "regen: report exited $code" >&2; exit 1; }
}

report --usage "$demo/usage-base.jsonl" --evals "$demo/evals-base.jsonl" \
  --config "$demo/cogsbeacon.toml" --out "$demo/base"
report --usage "$demo/usage-head.jsonl" --evals "$demo/evals-head.jsonl" \
  --config "$demo/cogsbeacon.toml" --baseline "$demo/base/report.json" --out "$demo/head"
cp "$demo/head/report.md" docs/sample-comment.md
cp "$demo/head/report.html" site/demo.html
"$bin" verify "$demo/head/report.json" --usage "$demo/usage-head.jsonl" --evals "$demo/evals-head.jsonl" \
  --config "$demo/cogsbeacon.toml" --baseline "$demo/base/report.json"
```

- Base before head: the head report stores the base report's digest.
- `cargo run --example make_demo` rewrites the demo inputs. Do not run it unless the inputs are meant to change.
- After running the script, `git status` must list only files this pull request is expected to change (the table at the top of section 10). Anything else is a stop.

## 10. Pull requests

| PR | Branch | Id | Expected changes to committed expectations |
|---|---|---|---|
| 0 | `chore/v0.2.0-version-first` | none | Version string and digests in the golden, the demo, the sample comment and the site demo |
| 1a | `harden/v0.2-zero-bugs` | S8 | None |
| 1b | `harden/v0.2-measured-numbers` | S9 | `tests/fixtures/adapters/otel/expected.jsonl` only |
| 2 | `feat/init-wizard` | S10 | None |
| 3 | `feat/feature-attribution-and-trends` | S11 | Golden, demo, sample comment, site demo; two assertions in `tests/report.rs` |
| 4 | `feat/what-if-tiered-routing` | S12 | None |
| 5 | `feat/html-v2-and-pricing-automation` | S13 | The three `report.html` files and the site demo; then, in the last commit, everything that depends on the price snapshot |
| 6 | `release/v0.2.0-prep` | none | None |

### 10.0 PR 0, version first

1. Set `version = "0.2.0"` in `Cargo.toml`. Run `cargo check` once without `--locked`. `git diff Cargo.lock` must show one changed line, the version of `cogsbeacon`. Never run `cargo update`.
2. Add `scripts/regen_derived.sh` (section 9) and run it.
3. Check the diff. `tests/golden/basic/report.json`: only `tool.version` and `integrity.report_sha256`, and the digest is `d7d2fd73c9edcfb2e94fdf4c29a02bc28323d453131768a6a502bad43b614424`. `examples/demo/base/report.json`: the same two values. `examples/demo/head/report.json`: those two and `provenance.baseline.report_sha256`. The `.md` and `.html` files: the version and the 12-character digest in the footer. Any other change means something besides the version moved: stop.
4. Update places that state the current digests. Find them with `git grep -n -e 2f9df9274b68 -e c877444bcdcd -e 3736f6814362` (golden, demo head, demo base today). `CHANGELOG.md`, `.harness/notes/LEAD.md` and `docs/dev/` keep their history.
5. Add `tests/derived_sync.rs` with two tests. `showcase_copies_match_demo`: `docs/sample-comment.md` equals `examples/demo/head/report.md`, and `site/demo.html` equals `examples/demo/head/report.html`; skip the second comparison when `site/` does not exist, because the published crate excludes it. `demo_reports_reproduce`: run `report` for base and head into a temporary directory with the same arguments as the script and compare all six files byte for byte with the committed ones. From here on a forgotten regeneration fails CI.
6. Add to the cargo block of `.github/dependabot.yml`: `ignore:` with `dependency-name: "sha2"` and `versions: [">=0.11.1"]`. sha2 0.11.1 raised its minimum Rust version to 1.88.
7. Remove `#[allow(clippy::too_many_arguments)]` from `run_doctor`. Keep the removal only if clippy passes on both toolchains; otherwise restore the attribute and say so. No refactor here. `tests/common/mod.rs` keeps its attribute.
8. CORE-CHANGE entries for `Cargo.toml` and `tests/golden/`.

### 10.1 PR 1a, crashes, trust and injection (S8)

Findings: RF-03, RF-06, RF-07, RF-09 to RF-13, RF-15 to RF-23, RF-26. The mechanism of each fix is in `ADDENDUM.md` section E. What follows is only what the existing tests and files add.

- No new key in `report.json` on the default path. A new field such as a skipped-line count is written only when it is non-zero. The golden and the demo stay byte-identical; check with `git diff --stat v0.2.0-release -- tests/golden examples/demo docs/sample-comment.md site/demo.html`, which must be empty.
- RF-03. Add a checked loader next to `verify::load_report`: schema equals `REPORT_SCHEMA`, the stated digest is 64 lowercase hexadecimal characters and equals `analyze::report_hash`. Use it for `report --baseline`, both arguments of `compare`, `verify --baseline` and, later, `--history`. Do not use it for `share` (an edited report must still exit 0 and print `mismatch`) or for the report argument of `verify` (an edited report must still exit 1 and print `FAIL integrity`). `verify` with an edited baseline prints `FAIL baseline` with the reason and exits 1.
- RF-06. A well-formed digest that differs keeps the word `mismatch`; a malformed one prints `unverified`. The text format gains an integrity line.
- RF-07. Prefix a single quote only in ProviderName, SkuId and RegionId. Cost, date and unit columns are never prefixed.
- RF-12, in `render::esc`: write `&` as `&amp;`; insert U+200B after the colon of every `://` and after `www` in every `www.`, case-insensitive; keep every other output exactly as `tests/privacy_all.rs` pins it. `share` follows decision D1. Under the default, `share::escape_md` keeps its backslash style and gains the same `&`, URL and control-character handling, which leaves the three asserted substrings intact; the at sign in `share` output stays a live mention and is recorded as a known limit in the pull request and in `THREAT_MODEL.md`.
- RF-15. Zero priced records gives a WARN verdict and exit 0, never an error exit. The missing-file message keeps the words `not found`.
- RF-16. The version check runs after the integrity check and before the recompute; exit 1.
- RF-19. Replace with U+FFFD: C0 controls, U+007F, C1 controls, U+061C, U+200E, U+200F, U+202A to U+202E, U+2066 to U+2069. Do this before the escaper adds its own U+200B. Needs a source row for the list of bidirectional controls.
- RF-10. `overflow-checks = true` goes into `[profile.release]` in `Cargo.toml`, a frozen file. Run `make bench` before and after and put both results in the pull request.
- RF-26. Only the temporary paths in `tests/share.rs`, `tests/focus.rs` and `tests/doctor.rs` change, to `common::tmpdir()`. No assertion changes.

`tests/hardening.rs`:

- `tests/adversarial.rs` already covers, for the seven usage adapters through the CLI: empty, whitespace-only and half-truncated files, wrong types, negative tokens, a 10 MB line, a byte order mark, mixed time zones, Unicode model names and duplicate spans. Do not copy it and do not edit it. The new file adds what it lacks: the two eval readers, `--billing`, `--baseline`, `--config`, `--pricing`, the report argument of `share`, `compare` and `verify`, truncation at every byte offset, invalid UTF-8, numeric extremes, injection payloads, determinism and the mutation smoke test. The matrix is in `PLAN.md` section 6.3.
- Run the per-offset and mutation loops in process, through the adapter and the library entry points, with `catch_unwind`. One child process per mutation is too slow on the Windows legs. Pass the fake price book so the bundled snapshot is not parsed thousands of times.
- Injection payloads also go into the price book's `snapshot.id`, `source` and `fetched`, and into input file names.
- Scale: one test marked `#[ignore]` and `#[cfg(target_os = "linux")]`, `million_records_stay_within_budget`. It writes one million native records with the generator `examples/bench.rs` uses, runs the report in process, reads peak memory from `VmHWM` in `/proc/self/status`, and compares it with the 1.0 GB budget in `docs/PERFORMANCE.md`. It is not added to CI. If the Linux figure is over budget, report the number; do not change the budget or the test.

### 10.2 PR 1b, findings that change reported numbers (S9)

Golden and demo stay byte-identical here too. The only committed expectation that changes is the OTel fixture.

RF-01 and RF-02, in `analyze::outcomes`:

- Divide by the passing cases whose trace matched at least one usage record.
- MEASURED only when every case has a trace id, every trace matched and no joined record is unpriced. Otherwise ESTIMATED with the coverage in the note.
- No trace matched: NOT_AVAILABLE with a null value and a note that names the missing join.
- The four frozen expectations in `outcomes_methods` and the basic value 0.012375 MEASURED must still hold; the basic fixture and the demo have full coverage.
- `doctor` gains one check, `trace_join`, only when both usage and evals are given: PASS for full coverage, WARN otherwise. The existing check ids stay.

RF-04, in `what-if`:

- Before writing code, run `cogsbeacon pricing show gpt-4o-mini` on unmodified code. It must list an `openai/gpt-4o-mini` entry. If it prints "not in snapshot", the existing test `what_if_remaps_model_deterministically_and_estimates_savings` passes only because unpriced records count as savings: stop and ask.
- `base_effective_cost` and `projected_effective_cost` both become totals over the records priced on both sides, and stay decimal strings. Add `excluded_records` and `exclusions` (reason, records, baseline cost where there is one). `unpriced_records` keeps its meaning. `delta_monthly_cogs` and `gross_margin_pts` become NOT_AVAILABLE with a note when a record priced in the baseline is excluded.
- The schema id stays `cogsbeacon/what-if@1`; the new keys are additions.
- Oracle, `--map acme-large=acme-small` on `tests/fixtures/usage_basic.jsonl` with `tests/fixtures/pricing_test.json`: 0.090750 to 0.009625, a change of -0.081125 (-89.393939%). Excluded: record 10 (no cache-write rate under the target; its baseline cost is 0.013650, and 0.104400 - 0.013650 = 0.090750) and record 11 (unpriced on both sides).

RF-05, in `src/adapters/otel.rs`:

- Hash the input-side attributes only. Build a JSON array of `[key, value]` pairs for the attributes that are present, in this order: `gen_ai.system_instructions`, `gen_ai.input.messages`, `gen_ai.prompt`. Serialise it the way the adapter serialises today (compact, object keys sorted) and pass the text to `text_hashes`. An array is needed because a JSON object would be sorted by key and put the messages before the system instructions. No attribute present: no hashes.
- Span events are no longer hashed. A span whose prompt exists only in events gets no input hash, where before it got one that could never match. Input-side events can be added later, each with a source row and never with their timestamp.
- Oracle for the three fixture records, computed independently with that definition. The legacy prompt span hashes `[["gen_ai.prompt","CB-SECRET-MARKER legacy prompt"]]` to `a400a0a0b2deb561cb2792f0cde59868`, input and prefix alike. The events-only span has no hashes. The messages span becomes `99471cd19ffc958a2434ef0f61138890`, input and prefix alike. Today's three values are `6510c2cd4d32dfcfe549b8d3ad729a1b`, `ce896dc4ca01230ed4e462ef1aa9bd08` and `27de0aa6aabe61303b5464429acd3d78`. If you choose another serialisation, compute your own values independently, before the code, and say so.
- `otel.rs` is at about 218 budgeted lines. This change should make it shorter. Measure before and after.

RF-08:

- Build the corpus of real model ids, each with a source row in `docs/sources/S9.md`, and measure the priced share on unmodified code. The lookup already resolves an unknown provider when exactly one provider prices the model id, so the `bedrock` and `aws` half of the hypothesis may pass as it is. If the test passes, drop that half and say so.
- Code-side fixes that leave `data/pricing.json` alone can land here. A change to the importer that alters `data/pricing.json` waits for the refresh commit at the end of PR 5, so the snapshot and the demo digests change once.
- No regular-expression matching and no new dependency without the owner.

### 10.3 PR 2, `cogsbeacon init` (S10)

Flags as in `ADDENDUM.md` section G. `init` has its own argument struct; it does not use `Common`.

- Interactive mode reads standard input. When standard input is not a terminal, behave as `--non-interactive`, so a CI run can never hang.
- `.cogsbeacon.toml`: every setting commented out; loading it must give `Config::default().sha256()`.
- Workflows are written only with `--workflows`, and only with `--action-ref` holding 40 lowercase hexadecimal characters. Without it, refuse and print:

```text
git ls-remote https://github.com/Dalecabra/CogsBeacon 'refs/tags/v<crate version>^{}' 'refs/tags/v<crate version>'
```

  The hint must say: use the line ending in `^{}` when there is one. For an annotated tag the plain line is the tag object, not the commit.
- The producer is `examples/workflows/cogsbeacon.yml` through `include_str!`, with exactly these edits: the `uses: ./` line becomes `uses: Dalecabra/CogsBeacon@<sha> # v<crate version>`; the `usage:` block lists the detected usage files; the `evals:` block lists the detected eval files, and is removed with its key when none was found; and the two header comment lines that tell the reader to make these edits are dropped. Everything else is byte-identical.
- The companion is `examples/workflows/cogsbeacon-comment.yml`, written byte for byte.
- Paths: convert separators to `/` first, then accept only letters, digits, dot, underscore, hyphen and slash, and reject anything containing `${{`. Paths are relative to the scaffold directory.
- Tests in `tests/init.rs`: detection; refusal leaves no file behind; the config digest; the generated producer equals the template once those edits are reversed; both generated files pass the two pin rules, the one in `scripts/check.sh` and the stricter one in `ci.yml`; neither contains `pull_request_target`; the companion's `workflows:` list contains the producer's `name:`; and the child-process run of init, doctor, report and verify in a fresh directory with `CARGO_BIN_EXE_cogsbeacon`, each command given its own working directory.

### 10.4 PR 3, feature attribution and trend (S11)

Order: `docs/EXPECTED_NUMBERS.md` first, then code, then `scripts/regen_derived.sh`.

`summary.by_feature`:

- The schema id stays `cogsbeacon/report@1`. Rows keep `key`, `effective_cost`, `requests` and `share_pct` and gain `measured_waste`, `measured_waste_pct` (null when the feature's cost is zero) and `largest_estimated`: null, or an object with `id`, `cost`, `low` and `high` holding this feature's own part of the ledger item whose estimated amount is largest for it. It is the feature's part, not the whole item: on the basic fixture `search` carries 0.001125 of the retry item, not 0.004125. Expected values: the table in `ADDENDUM.md` section F.
- Test: the per-feature measured column sums to `waste.measured_total`.
- `report.md`: a second collapsed `details` block after the existing one, inside the part that truncation drops, with ten rows plus one for the rest. Every tag goes through `render::esc`. `report.html` shows the same table.

RF-14:

- NOT_AVAILABLE with a null value when no priced record has `reasoning_tokens > 0`, with a note that says so. The model cannot tell "not reported" from "zero"; changing that would touch `model.rs`, every adapter and seven expected files, and is out of scope.
- The row label `Reasoning cost share` stays in both renderers.
- In `tests/report.rs` `hand_computed_numbers`, exactly two assertions change: the label becomes `NOT_AVAILABLE` and the value is null. `reasoning_cost_share_nonzero_and_zero_cost` must pass unchanged.
- The OTel reasoning attribute is read only after its exact name has a source row. Clamp it to the output tokens. Mind the `otel.rs` budget.

`--history`:

- Add the flag to the argument structs of `report` and `verify` only, not to `Common`. Each `--history` takes exactly one file and may be repeated; a multi-value flag would swallow the positional report of `verify`.
- Every file goes through the checked loader. The same digest passed twice is an input error. A history report with no window end is an input error.
- History points are sorted by window end, then digest; the current run is last. Keep the latest 29 history points plus the current run.
- Written only when the flag is given: `provenance.history`, a list of `{report_sha256}` in series order, and `trend` with `label`, an optional `note`, `points` (each with `report_sha256`, `window_end`, `cost_per_success` and `monthly_run_rate`, the last two a decimal string or null) and `cost_per_success_change_pct` (current against the previous point that has a value, or null). Without the flag neither key exists and the output is byte-identical to today's.
- Label: the weakest label among the points' cost per success; ESTIMATED with a note when the points differ in pricing snapshot, config digest or tool version, or when a history window ends after the current one; NOT_AVAILABLE when fewer than two points have a value.
- `analyze::build` keeps its six arguments. Add an entry point that takes the history, and compute the digest after the trend is in place.
- `verify` checks that the `--history` files match `provenance.history`, recomputes the trend from them, and fails with a named line when they differ.
- The renderers draw from `trend` alone. Sparkline: width 240, height 40, padding 4, coordinates in Decimal with one decimal place, colours through CSS classes, no `xmlns`. Oracle: two points 0.0510 and 0.0540 give `4.0,36.0 236.0,4.0` and +5.882353%. One point draws a dot; equal values draw a flat line at mid height.
- `report.md`: one line under the headline table, inside the part that truncation keeps.
- The demo is built without `--history` unless the owner says yes to decision D4.

### 10.5 PR 4, routing simulator (S12)

Grammar, rule order, target validation and the like-for-like population are as in `ADDENDUM.md` section G. Expected values: the routing table in section F.

- `--map` loses `required = true`; at least one of `--route` and `--map` is required, otherwise exit 2.
- A run with `--map` only keeps emitting `cogsbeacon/what-if@1` with the keys from PR 1b. A run with at least one `--route` emits `cogsbeacon/what-if@2`. `tests/what_if.rs` must pass unchanged.
- `--format` takes `text` (the default, today's single line), `json` or `markdown`. `--json` stays and means `--format json`; `--json` together with another `--format` is exit 2. `--out DIR` keeps writing `what-if.json` and, with `--format markdown`, also `what-if.md`.
- `analyze::build_what_if` keeps its signature. Add an entry point for routes.
- Routing conditions that contain `<` must be quoted in every example and test.
- `docs/SPEC.md` 15.2 and 16 and the source row say: a user-specified static policy that arXiv:2612.07500 motivates, not an implementation of it.

### 10.6 PR 5, `report.html` v2, pricing workflow, site (S13)

`report.html`:

- `html::render_html(&Value)` stays a function of the report alone. Keep the class `badge-warn`, at least one `details` element written with an attribute, an `svg` element written with attributes, and the label `Reasoning cost share`.
- No `http://` or `https://` anywhere in the output for the basic report or the demo report. Never print `provenance.pricing.source`.
- Palette, tabs and the Content-Security-Policy meta tag as in `ADDENDUM.md` section G. Hide the radio inputs with the visually-hidden pattern, not `display: none`, so the arrow keys still move between tabs, and show focus on the label. Write `&` in the tab labels as `&amp;`.
- Verify box. Flags in this order: `--usage`, `--evals`, `--billing`, `--baseline`, `--config`, `--pricing`, `--history`. Usage, evals and billing print `<adapter or reader>=<name>` from `provenance`, in the order stored. A name that is not made of letters, digits, dot, underscore and hyphen prints as `USAGE_FILE_1`, `EVALS_FILE_1` and so on. The report records no name for the other files, so they print as shell-safe placeholders: `--baseline BASELINE_REPORT` when `provenance.baseline` is set; `--config CONFIG_FILE` when `config_sha256` differs from `Config::default().sha256()`; `--pricing PRICING_FILE` when the pricing digest differs from the bundled snapshot's; `--history HISTORY_REPORT_1` and so on, one per recorded digest. Under the box, list every placeholder with the SHA-256 the file must have, and the full report digest. Expose the bundled snapshot's bytes from one place; do not include the file a second time.
- Oracle. Basic fixture: `cogsbeacon verify report.json --usage jsonl=usage_basic.jsonl --evals jsonl=evals_basic.jsonl --config CONFIG_FILE --pricing PRICING_FILE`. Demo head: `cogsbeacon verify report.json --usage jsonl=usage-head.jsonl --evals jsonl=evals-head.jsonl --baseline BASELINE_REPORT --config CONFIG_FILE`.
- `tests/html_contract.rs`: the tokenizer test on three reports, the basic one, the demo head report read from `examples/demo/head/report.json`, and a hostile one. The demo is the case that catches a leaked source URL; the basic fixture's source is plain text.

Pricing workflow, `.github/workflows/pricing-refresh.yml`:

- The six changes in `PLAN.md` section 6.7. The guard is `github.repository == 'Dalecabra/CogsBeacon' || github.event_name == 'workflow_dispatch'`. Values reach the shell through `env:` only. Any new action reuses a SHA already pinned in `ci.yml`.
- After the import and the cross-check the job runs `scripts/regen_derived.sh` and `scripts/check.sh`, and adds the demo, the sample comment and the site demo to the commit alongside the four files it adds today.
- Pushing this file needs the `workflow` scope (section 3). The fork's copy stays disabled.

Site and README: as in `PLAN.md` section 6.7.

Pricing refresh, the last commit of the pull request:

- Needs the network. If the price data cannot be fetched, skip the commit and report it; the release then ships the current snapshot.
- Resolve the commit of `pydantic/genai-prices` first and pass that full SHA to the importer's `--commit` flag, so the run can be repeated: `cargo run --locked --example import_genai_prices -- --commit <sha>`. The workflow passes `HEAD`; if the importer accepts nothing else, run it that way and record the SHA it reports. Then `cargo run --locked --example crosscheck_litellm`, then `scripts/regen_derived.sh`.
- Any importer change from RF-08 lands in this same commit.
- If a spot check in `tests/pricing_snapshot.rs` fails, that is a finding. Change an expected price only after reading the provider's own page in this session and adding a source row with the URL, the date and the quote. If the page cannot be confirmed, drop the refresh commit and report the model and both prices.
- Changelog: snapshot id, model count and fetched date before and after, and the demo digests before and after.

### 10.7 PR 6, release preparation

- Version references. Run `git grep -n -F '0.1.0'` and `git grep -n -F 'v0.1'` and sort every hit into three groups. Current version, update: `.claude-plugin/marketplace.json` (two places), `README.md`, `SKILL.md`, `docs/RELEASING.md`, `docs/AUTO_BASELINE.md`, comments in `examples/workflows/`, the header of `docs/SPEC.md`, and the message in `src/pricing.rs` that says USD is the only currency "in v0.1". History, keep: the `0.1.0` section of `CHANGELOG.md`, `.harness/notes/`, `docs/dev/`. Not ours, keep: other crates in `Cargo.lock`, the stub in `tests/use_release.rs`.
- No snippet may contain a commit SHA for v0.2.0; that commit does not exist until the owner tags. Write `<commit SHA of v0.2.0>` and the `git ls-remote` line from 10.3.
- `CHANGELOG.md`: rename `## Unreleased (v0.2.0-dev)` to `## [0.2.0]` and leave the date to the owner. Do not invent a release date. List S8 to S13 with their before and after values.
- Documents, `docs/RELEASING.md`, `scripts/rehearse_release.sh` and `docs/SOURCES.md`: as in `PLAN.md` section 6.8. `examples/demo/README.md` names the regeneration script and the `report.html` files.
- Then section 11.

## 11. Final verification

On the tip of `v0.2.0-release`, after PR 6 is merged. Say "not run" with the reason for anything that was not run.

| Check | Command or place | Pass |
|---|---|---|
| Gate | Section 6, all of it | As stated there |
| Derived files | `scripts/regen_derived.sh`, then `git status --porcelain` | No output |
| Determinism | The demo reports written twice into two directories | Byte-identical `report.json`, `report.md`, `report.html` |
| Release rehearsal | `scripts/rehearse_release.sh` | Its PASS line, with the package check extended to five paths |
| Publish rehearsal | `cargo publish --dry-run --locked` | Packages and verifies; needs the registry index |
| Scale | `cargo test --release --locked --test hardening -- --ignored`, on Linux | Within the 1.0 GB budget; report the figure |
| Benchmark | `make bench` | Report wall time and peak memory beside the figures in `docs/PERFORMANCE.md` |
| CI on the fork | The integration pull request | Six test legs, lint, E2E with one sticky comment, CodeQL, all green on the final tip |
| Boundary | `gh pr list --repo kakashi3lite/CogsBeacon --state all` and `git tag -l` | Only the pull requests of this plan; no new tag |

## 12. Decisions

Sent with the prompt and treated as the owner's: version first; hardening in two pull requests; reject an edited baseline; reasoning share Not available, in PR 3; WARN for zero priced records; feature tags in the comment; the Content-Security-Policy meta tag; no `[inputs]` section; refresh the price snapshot as the last commit of PR 5; disable the fork's pricing workflow and delete no branch.

New in this revision. The default applies when the owner says nothing.

| | Question | Default | The other option |
|---|---|---|---|
| D1 | May `tests/share.rs` change so that `share` uses the same escaper as `report.md`? | No. `share` keeps its own escaper; at-sign mentions in `share` output stay live and are recorded as a known limit. | Yes: two assertions change, to `&lt;script&gt;` and to the at sign followed by U+200B. This is the stronger fix. |
| D2 | Which schema does `what-if` emit? | `@1` for `--map` alone, `@2` when a `--route` is given. | `@2` always, which means editing `tests/what_if.rs`. |
| D3 | How does the verify box name the config, price book, baseline and history files? | Placeholders with the expected SHA-256. `report.json` gains no key. | Record those base names in `provenance`; every report digest changes once, in PR 5. |
| D4 | Does the site demo show the trend? | No. The demo is built without `--history`. | Yes: the head demo is built with the base report as its one history point, and the script, the demo README and `demo_reports_reproduce` pass the flag. |

Not in this release unless the owner asks: a `history` input on the Action.

Stop and ask, in addition to the list in the prompt: the token cannot change workflow files; `pricing show gpt-4o-mini` finds nothing; a provider spot check fails after the refresh; an adapter cannot be kept within 220 lines without moving code that tests call; an existing test would have to change other than the two assertions in 10.4.

## 13. Owner handoff

The final report follows the prompt: bugs fixed and findings dropped with files and tests; upgrades with S8 to S13 and golden diffs; the table in section 11; and the owner-only checklist in `PLAN.md` section 8, updated for anything that changed. Two additions to that checklist:

- After tagging, the real commit SHA of v0.2.0 can replace the placeholder in the README and site snippets, in a follow-up commit upstream.
- `init` prints a `git ls-remote` hint that only works once the tag exists upstream.

None of the owner-only steps is performed by the build: settling upstream pull requests 11 and 12, opening the upstream pull request, tagging, publishing the GitHub Release and the Marketplace listing, the first crates.io publish by hand, confirming the live site.

## 14. What this file replaces in the older files

- `ADDENDUM.md` section A: "take the next free identifiers from the notes" becomes section 8 here. The housekeeping line about deleting four fork branches is void; no branch is deleted.
- `ADDENDUM.md` section C, last bullet, and `PLAN.md` sections 5.2 and 7, the MSRV row: replaced by section 6 here.
- `ADDENDUM.md` section D and `PLAN.md` section 6.1: PR 1 is split into 1a and 1b; RF-25 is in PR 0; RF-14 is in PR 3.
- `ADDENDUM.md` section E, F-05: the exact serialisation and the oracle values are in 10.2 here. F-08: see 10.2. F-12: "one escaper" depends on decision D1.
- `ADDENDUM.md` section G, PR 2: "the action reference" is one of several edits to the template (10.3). PR 4: `what-if@2` is emitted only with `--route` (10.5). PR 5: the verify box rules are in 10.6, including `--pricing` and the placeholders.
- `PLAN.md` section 6.3, the scale row: the test is not added to a CI leg.
- `PLAN.md` section 3, the two rows that say to delete stale fork branches: void.
