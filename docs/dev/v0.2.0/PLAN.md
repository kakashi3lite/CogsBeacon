# CogsBeacon v0.2.0: Research Findings and Execution Plan

Read-only review of `Dalecabra/CogsBeacon` at `main` `0484b6e`, 28 December 2026. This is the Markdown copy of the Word document of the same name. Companion files in this directory: `ADDENDUM.md` (the corrections, expected values and decisions in a form meant for the build session) and `EXECUTION_PROMPT.md` (the prompt that starts the build).

## Contents

1. Executive summary
2. Evidence levels and limits
3. Corrections to the brief
4. Findings
5. Operating rules for the fork build
6. Execution plan
7. Verification matrix
8. Owner-only release checklist
9. Decisions for the owner
10. Sources

# 1. Executive summary

This document is the research and planning half of the v0.2.0 brief. I read the source, tests, fixtures, workflows and documentation at the pinned upstream commit, compared the fork with the upstream repository, recomputed fixture values with an independent script, and checked the external facts the plan depends on. Nothing in either repository was changed. No Rust toolchain was available, so nothing was compiled or run. Each code finding is therefore marked either reproduced (recomputed from the repository's own fixtures) or read in source (traced by hand, with the input that should trigger it).

The brief needs correcting in eight places before it is executed. Both Dependabot bumps are already on upstream `main`. The pricing refresh workflow already exists and has opened two upstream pull requests that never ran a check. `summary.by_feature` already exists in `report.json`. One `allow` attribute exists in `src`. crates.io trusted publishing cannot perform a first publish. Pushes to the integration branch trigger no CI. A default GitHub CLI clone of a fork points pull requests, releases and workflow runs at the upstream repository, which is what the boundary forbids. And the fork's own copy of the scheduled pricing workflow is running and leaving orphan branches.

The review produced 26 findings, 8 of them high severity. Five touch the product's central claim. Cost per successful outcome can be understated by the share of untraced eval cases and still be labelled Measured (F-01). It prints 0.000000 when no eval trace joins a usage record (F-02). An edited baseline report is accepted and later passes `verify` (F-03). `what-if` books records that lose their price as savings (F-04). The OpenTelemetry adapter hashes model output and event timestamps into its input hashes, which blinds retry and cache detection for those spans (F-05, reproduced against all three fixture hashes). Beyond those, a crafted report file crashes `cogsbeacon share` (F-06) and the FOCUS export writes cells that spreadsheets run as formulas (F-07).

The plan keeps the brief's phases and puts one step in front of them: bump the version to 0.2.0 first. The version string is hashed into every report, so a late bump would rewrite every digest the earlier pull requests recorded. Independent expected values are supplied so the build session can check itself: the basic golden digest after the version bump, a per-feature table that sums to the existing ledger, and two routing simulations on the basic fixture.

Three release steps stay with the owner and differ from the brief. The first crates.io publish needs an API token. The upstream pull request is also the only real cross-fork end-to-end test. And the two open pricing pull requests have to be merged or closed.

# 2. Evidence levels and limits

| Level | Meaning | Applies to |
|---|---|---|
| Reproduced | Recomputed from the repository's fixtures with an independent script, matching the committed value | The golden report digest and config digest, the three OTel fixture hashes, per-feature totals, the routing simulations, colour contrast ratios |
| Read in source | Mechanism traced in the code at `0484b6e`, with a trigger input; not executed | Every finding not marked reproduced |
| Verified externally | Checked against the official documentation listed in section 10 | Toolchain, crate, GitHub, crates.io, Cloudflare and OWASP facts |
| Not verified | Could not be checked from here | The live site, which would not load; eight test files, `deny.toml`, `install.sh` and the importer source, which were not read; `data/pricing.json` and the pricing skip log, which were read in part |

The eight unread test files are `adapter_anthropic_usage.rs`, `adapter_bedrock.rs`, `adapter_jsonl.rs`, `adapter_langfuse.rs`, `adapter_litellm.rs`, `adapter_openai_usage.rs`, `eval_promptfoo.rs` and `pricing.rs` under `tests/`. One working rule follows from these limits: for every finding, write the failing test first. If the test passes on unmodified code, the finding is wrong, and the pull request should say so and drop it.

# 3. Corrections to the brief

Each row is a place where the repository at `0484b6e`, or an external rule, differs from what the brief says or assumes.

| Brief says or assumes | What the repository or the rule says | Effect on the plan |
|---|---|---|
| Two Dependabot branches (`sha2` 0.11.0, `toml` 1.2.3) are waiting; adopt them if they keep MSRV 1.85 | Both versions are already on upstream `main`: `Cargo.toml` has `sha2 = "0.11"` and `toml = "1.2"`, and the lock file pins 0.11.0 and 1.2.3. Upstream pull requests 1 and 2 were closed unmerged. The two branches survive only on the fork. | Nothing to adopt. Delete the two stale fork branches. Hold `sha2` at 0.11.0, because 0.11.1 raised its MSRV to 1.88, with a Dependabot ignore rule. |
| Add the pricing refresh workflow | It exists: Mondays at 04:23 UTC plus manual dispatch. It opened upstream pull requests 11 (21 December) and 12 (28 December). Both are open and neither has a check run. | PR 5 hardens the existing workflow (section 6.7). |
| The bundled snapshot is the latest: 2,292 models, fetched 16 December | Upstream pull request 12 carries `genai-prices-03d7d85569f9`, 2,384 models, fetched 28 December. | Decide which snapshot ships (section 9). |
| Add a `by_feature` breakdown to `report.json` | `summary.by_feature` already exists with cost, requests and share per tag and a `(untagged)` bucket. Per-feature waste and all rendering are missing. | PR 3 extends the existing rows. |
| Zero `allow` attributes | `src/doctor.rs` has `#[allow(clippy::too_many_arguments)]` on `run_doctor`, and `tests/common/mod.rs` has `#![allow(dead_code)]`. | Try removing the first. State the invariant as no new `allow` attributes. |
| The crates.io trusted publisher is an owner UI step | crates.io offers trusted publishing only for a crate that is already published; the first version needs an API token. `cogsbeacon` is not on crates.io yet. | The first publish is manual (section 8), and `docs/RELEASING.md` needs that step. |
| Every phase pull request is green in CI | CI and E2E run on pull requests. A push to `v0.2.0-release` runs nothing, and CodeQL runs only on pull requests into `main`. | Keep one draft pull request from `v0.2.0-release` into the fork's `main` (section 5.4). |
| All branches, commits and pull requests happen only on the fork | `gh repo clone` on a fork adds the parent as `upstream` and makes it the default repository for pull requests, releases, issues and Actions. | Clone with `--no-upstream` and set the default explicitly (section 5.1). |
| The fork is idle until the build starts | The fork holds two `pricing-refresh-*` branches and no pull request: its copy of the scheduled workflow has run twice. | Disable that workflow on the fork and delete the branches (section 5.1). |
| Follow `AGENTS.md` | It says to work on `main` and not to push, and it freezes most of `src/`, the goldens, three documents, `scripts/check.sh` and `Cargo.toml` behind `CORE-CHANGE` notes. | Record an owner override first (section 5.3). |
| `--route` is grounded in arXiv:2612.07500 | The paper's routing types rely on predicting answer quality per query. A static rule on a tag or a token count predicts nothing. | Present `--route` as a user-specified policy (section 6.6). |
| The E2E fork-PR test passes before tagging | `docs/E2E_TESTING.md` opens a pull request on the upstream repository. | Only a fork-internal run is possible inside the boundary. The upstream release pull request is the cross-fork test. |
| Demo, sample comment and site stay in sync | `site/demo.html` and `docs/sample-comment.md` match the demo outputs in size today, and no test I read enforces it. | Add a sync test in PR 0. |
| Live site links work | `README.md` links previews under `/site/...` in four places. Cloudflare Pages serves the output directory at the root, so the pages live at `/` and `/demo`. | Probably broken. Confirm in a browser and fix in PR 5. |
| The release rehearsal proves `site/` is not packaged | `Cargo.toml` excludes `site/` and `reference/`, but `scripts/rehearse_release.sh` only checks `.harness/`, `.github/` and `docs/dev/`. | Extend the script in PR 6. |

# 4. Findings

Findings are ordered by severity, and evidence follows the levels in section 2. High means a wrong number under a trusted label, a crash on a crafted file, or output that can act on the reader's machine or review.

## 4.1 Register

| ID | Severity | Location | Problem | Evidence |
|---|---|---|---|---|
| F-01 | High | `src/analyze.rs`, `outcomes` | With partial trace coverage, the cost of traced cases is divided by all passing cases, and the result can still be labelled Measured. | Read in source |
| F-02 | High | `src/analyze.rs`, `outcomes` | When no eval trace matches a usage record, cost per success is 0.000000 Estimated instead of Not available. | Read in source |
| F-03 | High | `src/analyze.rs`, `build`; `src/verify.rs` | A baseline's stated digest is trusted without being recomputed, so an edited baseline is accepted and later passes `verify`. | Read in source |
| F-04 | High | `src/analyze.rs`, `build_what_if`, `remap_usage` | Records that lose their price under the target model drop out of the projected total and count as savings. | Read in source; numbers computed on the fixture |
| F-05 | High | `src/adapters/otel.rs`, `content_hashes` | Input and prefix hashes include model output and event timestamps, so identical prompts never match and retry and cache findings read zero. | Reproduced |
| F-06 | High | `src/share.rs`, `render_markdown`, `render_text` | Slicing the stated digest at byte 12 panics on a non-ASCII value, and the text format never shows whether integrity verified. | Read in source |
| F-07 | High | `src/focus.rs` | ProviderName, SkuId and RegionId can begin with `=`, `+`, `-` or `@`, which spreadsheets run as formulas. | Read in source |
| F-08 | High, to measure | Pricing importer; Bedrock adapter | Upstream matchers of type regex, contains and ends-with are dropped on import, and Bedrock records say provider `bedrock` where the snapshot says `aws`. Real model ids may come back unpriced. | Read in notes and source; coverage not measured |
| F-09 | Medium | `src/adapters/base.rs`, `parse_ts`; `analyze::window`; `waste::retry` | Timestamps across the whole i64 range are accepted, and subtracting two of them overflows: a panic in test builds, silent wraparound in release. | Read in source |
| F-10 | Medium | `base.rs`, `model.rs`, `analyze::summary` | Token counts are added with unchecked u64 arithmetic, and `to_int` turns `1e30` into `u64::MAX`. | Read in source |
| F-11 | Medium | `src/analyze.rs`, `src/compare.rs` | `provider_reported_cost` and eval `cost` are summed with operators that panic on Decimal overflow. | Read in source; crate behaviour verified |
| F-12 | Medium | `src/render.rs`, `esc`; `src/share.rs`, `escape_md` | Bare `https://` and `www.` text in a model name becomes a link on GitHub; `&` is not escaped; `share` uses a second escaper whose backslash before `@` does not stop mentions. | Read in source; GitHub rules verified |
| F-13 | Medium | `src/compare.rs` | Base and head are compared without checking that they used the same pricing snapshot, config and tool version. | Read in source |
| F-14 | Medium | `analyze::summary`; `src/adapters/otel.rs` | Reasoning cost share is 0.000000 Estimated when no input reports reasoning tokens, and the OTel adapter ignores the reasoning-token attribute. | Read in source |
| F-15 | Medium | `src/inputs.rs`, `src/waste.rs`, adapters | An empty file fails detection with a generic message; a zero-record report can pass; the ledger note blames aggregate billing data; two adapters skip unrecognised lines silently. | Read in source |
| F-16 | Medium | `src/verify.rs` | A report built by another tool version fails as FAIL recompute, with no explanation. | Read in source |
| F-17 | Low | `src/waste.rs` | `retry_window_seconds * 1_000_000` overflows for very large config values. | Read in source |
| F-18 | Low | `analyze::window`, `waste::p95`, `base.rs` | f64 is used to derive window days and the p95 index. | Read in source |
| F-19 | Low | Renderers; `share --format text` | Control and bidirectional-override characters pass through to the terminal, Markdown and HTML. | Read in source |
| F-20 | Low | `src/render.rs`, `money`, `pct`, `pts` | Values from 0.99995 up to 1 print with four decimals as 1.0000, and tiny negatives print as -0.0% and -0.00 pts. | Read in source |
| F-21 | Low | `src/render.rs`, `details` | The three parts of a model key are indexed without a length check. | Read in source |
| F-22 | Low | `src/pricing.rs`, `load_pricebook_bytes` | The length of a `match_prefixes` entry is checked before trimming, so a blank prefix matches every model. | Read in source |
| F-23 | Low | `src/inputs.rs` | Inputs are read up to three times, and hashed in a separate read from parsing. | Read in source |
| F-24 | Low, design | `analyze::window` | Days are the ceiling of span over 24 hours, so 24 hours and one second counts as two days and halves the run rate. | Read in source |
| F-25 | Low | `src/doctor.rs`, `tests/common/mod.rs` | Two `allow` attributes exist. | Read in source |
| F-26 | Low | `tests/share.rs`, `tests/focus.rs`, `tests/doctor.rs` | Tests write to fixed names in the system temp directory. | Read in source |

## 4.2 High-severity findings in detail

### F-01 Cost per success is understated under partial trace coverage

In trace-join mode `outcomes` sums the cost of every priced record whose `trace_id` appears in the eval file, then divides by the count of all passing cases. Cases without a `trace_id` add to the denominator and nothing to the numerator. The label is downgraded only for unmatched traces or unpriced records; untraced cases just add a note. Ten passing cases, of which five carry trace ids costing 1.00 USD in total, are reported as 0.10 USD Measured, while the like-for-like value is 0.20 USD.

The fix is to divide by the passing cases whose trace matched at least one usage record, and to label the value Measured only when every case is traced, every trace matched and no joined record is unpriced. Otherwise it is Estimated, with the coverage in the note. The basic golden is unaffected, because its three cases are all traced and matched. Test: `trace_join_partial_coverage_is_like_for_like`.

### F-02 Cost per success prints zero when nothing joins

If the eval file carries trace ids and none of them appears in the usage log, typically because the trace id is not propagated to the LLM client, the joined cost is zero and the value becomes zero divided by the passing count: `0.000000`, labelled Estimated. The headline shows a cost of zero, a baseline comparison shows minus 100 percent, and the cost-per-success gate passes.

The value should be Not available with a note naming the missing join, and `doctor` should report join coverage before the first report is built. Test: `trace_join_zero_matches_is_not_available`.

### F-03 An edited baseline is trusted

`build` copies `integrity.report_sha256` from the baseline file into `provenance.baseline` and never calls `report_hash` on the baseline. `verify` compares that stated value with the stated value of the baseline it is given. Edit any number in a baseline, leave the integrity block alone, and `report --baseline` accepts it; `verify` with the same file then reports that the recomputed report is identical. `compare` loads both reports with no schema or integrity check at all.

Use one checked loader for every report that is read back as data (`--baseline`, `compare`, and later `--history`): it checks the schema and recomputes the digest, a mismatch is an input error, and `verify` says that the baseline was edited. Before choosing rejection, confirm that no existing test feeds a hand-written baseline without a valid integrity block. If one does, keep accepting such a file and mark the comparison Estimated with a note. Test: `edited_baseline_is_rejected_everywhere`.

### F-04 what-if counts unpriced records as savings

`build_what_if` prices the original and the remapped records separately and subtracts the two totals. A record that has no price after the remap is simply absent from the projected total, so its whole cost is booked as a saving. The command exits 0, and the one-line text output does not mention unpriced records.

Two routes lead there. The first is a target that lacks a rate the record needs. On the repository's own fixture, `--map acme-large=acme-small` with `tests/fixtures/pricing_test.json` loses record 10, which has cache-write tokens that `acme-small` has no rate for. By my calculation today's code returns 0.104400 to 0.009625, a change of -0.094775 (-90.780651%); over the records priced on both sides it is 0.090750 to 0.009625, a change of -0.081125 (-89.393939%). The second route is a target named without a provider. `remap_usage` keeps the record's own provider, and the price lookup searches only that provider when the price book knows it. Mapping a model of one provider to a bare model name of another therefore makes every remapped record unpriced and reports their full cost as savings.

Compute the delta over records priced on both sides, list the excluded records with their reason, resolve a bare target to its provider when exactly one provider prices it, and mark the monthly and margin figures Not available whenever the two populations differ. An existing test, `what_if_unpriced_target_reports_unpriced_and_preserves_privacy`, requires exit code 0 and a non-zero `unpriced_records` for an unknown target, so keep both. Tests: `what_if_compares_like_for_like` and `what_if_resolves_or_reports_target_provider`.

### F-05 OTel input hashes include output and timestamps

`content_hashes` builds the input hash and the prefix hash from every text-bearing attribute it finds, in sorted key order. That set includes `gen_ai.output.messages` and `gen_ai.completion`, which are model output, and whole span events including `timeUnixNano`. I reproduced all three hashes in `tests/fixtures/adapters/otel/expected.jsonl` with an independent script (`6510c2cd4d32dfcfe549b8d3ad729a1b`, `ce896dc4ca01230ed4e462ef1aa9bd08` and `27de0aa6aabe61303b5464429acd3d78`) and then varied the inputs. The same prompt with and without a completion hashes differently. The same event one second later hashes differently. The same long system prompt followed by different user messages yields different prefix hashes, because input messages sort before system instructions.

Retry detection by hash chain and the cache opportunity both depend on these hashes. For OTel spans that carry content they find nothing, and the ledger shows zero rather than Not available. Hash input-side attributes only, in the order system instructions, input messages, prompt, and leave out outputs and event timestamps. The three expected records in the OTel fixture change; record the before and after in the changelog. Test: `otel_hashes_ignore_outputs_and_event_times`.

### F-06 share crashes on a crafted report file

Both renderers take `&hash[..hash.len().min(12)]` on `integrity.report_sha256`, which `extract_share_summary` passes through as written in the file. A value in which byte offset 12 falls inside a multi-byte character panics, and the release profile sets `panic = "abort"`. This file is enough:

```json
{"schema":"cogsbeacon/report@1","integrity":{"report_sha256":"aééééééé"}}
```

Running `cogsbeacon share` on it should abort instead of returning exit code 2. The same value is printed unescaped inside a Markdown code span, so a backtick in it breaks out of the span. The text format prints the short digest and never says whether the integrity check passed, although the Markdown format does. Take the first 12 characters, as `render.rs` and `verify.rs` already do; accept only 64 lowercase hexadecimal characters and print "unverified" otherwise; and show the integrity status in every format. Test: `share_survives_hostile_report_digest`.

### F-07 The FOCUS export writes formula cells

The `csv` crate quotes delimiters and quotes, which keeps the file well formed, but it does not neutralise cells that start with a formula trigger. ProviderName, SkuId (which starts with the provider) and RegionId are copied from the usage log. A provider value that begins with an equals sign or an at sign is evaluated when the export is opened in a spreadsheet. OWASP lists `=`, `+`, `-`, `@`, tab and carriage return as triggers and recommends prefixing a single quote.

Prefix a single quote when a cell starts with a trigger, and document it in SPEC section 15.3 so that FOCUS consumers know. Test: `focus_neutralises_formula_cells`.

### F-08 Real model ids may be unpriced

The importer notes say that only `equals` matchers (as aliases) and `starts_with` matchers (as prefixes) are carried over from the upstream price data, and that `regex`, `contains` and `ends_with` matchers are skipped. The skip log counts 411 of them in the bundled snapshot. Those matcher types are how the upstream data expresses dated model ids and cloud inference-profile ids, which is what production logs contain. Separately, the Bedrock adapter emits provider `bedrock` while the snapshot files those prices under `aws`. The lookup then falls back to a search by model name, and a model priced under more than one provider comes back as priced under several providers.

I did not measure coverage, so this is a hypothesis with a clear test. Assemble a corpus of real model ids from provider documentation, each with a source row, run it through the price book and report the priced share. If coverage is poor, add sourced provider aliases and a safe subset of the skipped matchers. An unpriced first report is the fastest way to lose a new user, which is why this ranks high before it is confirmed. Test: `real_world_model_ids_are_priced`.

## 4.3 Fixes and tests for the remaining findings

All tests go into `tests/hardening.rs` unless noted.

| ID | Fix | Test |
|---|---|---|
| F-09 | Reject timestamps outside years 0001 to 9999 at parse, with a file and line message, and use checked subtraction afterwards. | `timestamps_out_of_range_rejected` |
| F-10 | Checked adds in the adapters and the `Record` helpers, one validation pass in `inputs::load_usage`, checked folds in `summary`, and `overflow-checks = true` in the release profile as a backstop. | `token_totals_never_wrap` |
| F-11 | `checked_add`, `checked_mul` and `checked_div` on every value that comes from a file. Overflow becomes Not available with a note, or an input error. | `decimal_extremes_do_not_panic` |
| F-12 | One escaper for all Markdown output: escape `&`, break `://` and `www.`, keep the zero-width space after `@`, and build code spans with a fence longer than any backtick run in the content. | `markdown_payloads_stay_inert` |
| F-13 | Add a note and downgrade the comparison to Estimated only when snapshot, config digest or tool version differ. | `compare_flags_incomparable_reports` |
| F-14 | Report Not available when no reasoning tokens were reported, and read the reasoning attribute in the OTel adapter. This changes the basic golden (section 9). | `reasoning_share_needs_data` |
| F-15 | Name the empty file in the error; give a report with zero priced records a WARN verdict and a Not available headline; correct the ledger note; count skipped lines. | `empty_inputs_never_pass_silently` |
| F-16 | Compare `tool.version` before recomputing, and say which version built the report. | `verify_explains_version_mismatch` |
| F-17 | Use `saturating_mul`, or validate the config range. | `config_extremes_are_safe` |
| F-18 | Integer arithmetic: ceiling division on unsigned microseconds, and the integer form of the same p95 ceiling. | `window_days_boundaries`, plus the existing goldens |
| F-19 | Replace C0 and C1 control characters and bidirectional overrides in every renderer. | `control_and_bidi_chars_neutralised` |
| F-20 | Choose the decimal places after rounding, and take the sign from the rounded value. | `money_and_pct_boundaries` |
| F-21 | Defensive access, as `html.rs` already does. | `render_tolerates_short_model_key` |
| F-22 | Trim before the length check. | `blank_match_prefix_is_rejected` |
| F-23 | Hash the same bytes that are parsed, through a hashing reader around one file handle. | Unit test on the reader |
| F-24 | No change in v0.2.0. Use cost per success as the primary trend series. | None |
| F-25 | Remove the attribute in `doctor.rs` if clippy stays green. | The clippy gate |
| F-26 | Use `common::tmpdir()`. | The existing tests |

## 4.4 Audited without a finding

I found no division by zero. Every Decimal division I traced checks its divisor first: the shared `pct` helper, cost per success, the per-1k and per-1M figures, the cache hit ratio, the run rate and the finance ratios. `verify.rs` slices a digest only after proving it equal to a computed one, and `render.rs` takes characters rather than bytes for the footer digest. Unsafe code is forbidden by a crate-level lint. These are worth one line in the pull request so reviewers know they were looked at.

# 5. Operating rules for the fork build

## 5.1 Keeping every write on the fork

The GitHub CLI manual says that when `gh repo clone` is run on a fork, the parent is added as a remote named `upstream` and is set as the default repository, and that the default repository is what gh uses for creating pull requests, issues and releases and for working with Actions. A default clone of the fork therefore sends `gh pr create`, `gh release create` and `gh workflow run` to `Dalecabra/CogsBeacon`. Use this setup instead:

```sh
gh repo clone kakashi3lite/CogsBeacon --no-upstream
cd CogsBeacon
gh repo set-default kakashi3lite/CogsBeacon
gh repo set-default --view   # must print kakashi3lite/CogsBeacon
git remote -v                # must list origin only

# Step 0: fast-forward the fork's main from its parent
gh repo sync kakashi3lite/CogsBeacon --branch main
git pull --ff-only origin main
git rev-parse HEAD           # must print 0484b6e2c182cfa52774a7e8c3636bf63d26e72c

git switch -c v0.2.0-release
git push -u origin v0.2.0-release
```

The sync is a clean fast-forward: the fork's `main` is at `54ef298`, which is an ancestor of `0484b6e`. If upstream `main` has moved past `0484b6e` by the time this runs, the check on `git rev-parse` fails; stop there and ask the owner which commit is the base. Every pull request command then names the fork explicitly:

```sh
gh pr create --repo kakashi3lite/CogsBeacon --base v0.2.0-release \
  --head harden/v0.2-zero-bugs --draft
```

If the build session uses API tools instead of the CLI, the same rule applies in another form: every write call carries `kakashi3lite` as the owner.

Two housekeeping actions on the fork remove noise before work starts. They are the owner's call, because they delete branches and change a fork setting:

```sh
gh workflow disable pricing-refresh.yml --repo kakashi3lite/CogsBeacon
git push origin --delete dependabot/cargo/sha2-0.11.0 \
  dependabot/cargo/toml-1.2.3spec-1.1.0 \
  pricing-refresh-52224854447 pricing-refresh-50728592309
```

The fork holds two `pricing-refresh-*` branches and no pull request, which means its copy of the scheduled workflow ran twice, pushed a branch each time and did not open a pull request. I could not read the run logs, so I cannot say why the last step failed. The workflow calls `gh pr create` without naming a repository, so until it is guarded (section 6.7) the safest state for the fork is disabled.

Commits are signed off with `git commit -s`. The sign-off should carry the owner's name and email, since the owner is the person certifying the contribution; set `user.name` and `user.email` in the clone before the first commit.

## 5.2 Traps in the local gate

`scripts/check.sh` has five behaviours that are easy to trip over.

1. The `safety` check fails on the substrings `std::net`, `reqwest`, `ureq`, `hyper`, `TcpStream`, `SystemTime`, `Instant::now` and `rand::` anywhere under `src`. The word hyperlink in a comment or a string is enough to fail it.
2. The same check fails on the upper-case word `VERIFY` anywhere under `src`. A constant such as `VERIFY_TAB` fails; the tab label Verify passes.
3. The `budgets` check allows at most 220 lines that are neither blank nor comment-only in each adapter and eval reader file other than `mod.rs`, `base.rs` and `jsonl.rs`. `litellm.rs` is close to the limit, so adapter fixes have to stay small or move helpers into `base.rs`.
4. The `pins` check scans `action.yml`, `.github/workflows` and `examples/workflows` only. Workflow files written by `init` are outside it, so a Rust test has to apply the same two rules to the generated files.
5. `cargo deny` is skipped, not failed, when `cargo-deny` is not installed. Install 0.21.0, the version CI uses, or the local gate is weaker than the brief requires.

The script also runs on the active toolchain, which `rust-toolchain.toml` sets to stable. MSRV is only checked by the CI legs on 1.85.0, and let chains, stabilised in 1.88, compile on stable without a warning. Add `cargo +1.85.0 check --all-targets --locked` to the local routine.

## 5.3 Frozen core and the agent rules

`AGENTS.md` tells agents to work on `main`, not to push, and to treat most of `src/`, the shared test helpers, the goldens, `docs/SPEC.md`, `docs/API.md`, `docs/EXPECTED_NUMBERS.md`, `scripts/check.sh`, the `Makefile` and `Cargo.toml` as frozen core. A change to frozen core needs a `CORE-CHANGE` entry in `.harness/notes/LEAD.md`, and a specification change needs a `SPEC-CHANGE` entry. The brief overrides the first two rules, so the first commit on the integration branch should record that override in `.harness/notes/LEAD.md` in the owner's name. After that, every fix that touches frozen core gets its own `CORE-CHANGE` line. Existing specification changes use identifiers such as Y2 (what-if), Y3 (FOCUS) and Y4 (share); take the next free identifiers from the notes rather than inventing a scheme. `docs/SPEC.md` still calls itself v0.1 (LOCKED), and its section 16 says adaptive routing is intentionally not built; both lines change in this release.

Frozen tests call a set of public functions whose signatures should not move: `analyze::build` with its six arguments, `html::render_html` and `html::esc_html`, `render::render`, `render::esc`, `render::LIMIT` and `render::MARKER`, `jsonutil::dec` and `jsonutil::pretty`, `config::Config` and `config::Gates` (built with struct update syntax, so new fields need defaults), `inputs::load_usage` and `inputs::load_evals`, `pricing::PriceBook` and `pricing::load_pricebook`, and `cli::execute`. New behaviour goes into new entry points, for example a `build_with` function that takes an options struct, with the old function kept as a thin wrapper.

## 5.4 Getting full CI evidence inside the fork

`ci.yml` runs on pushes to `main` and on every pull request: six test legs (Ubuntu, macOS and Windows, each on stable and on 1.85.0) and a lint job with cargo-deny 0.21.0, zizmor 1.33.1 and actionlint 1.7.12. `e2e.yml` runs on every pull request, and `cogsbeacon-comment.yml` follows it through `workflow_run`, using the workflow file on the fork's default branch. `codeql.yml` runs only on pull requests into `main`. Pushing to `v0.2.0-release` runs nothing.

Each phase pull request into `v0.2.0-release` therefore gets CI and E2E. To get the CodeQL run, and a single place that shows the whole branch green, open one draft pull request from `v0.2.0-release` into the fork's `main`, titled so that nobody merges it, and leave it open until the owner opens the upstream pull request. The fork's `main` stays a clean mirror because that draft is never merged.

The procedure in `docs/E2E_TESTING.md` opens a pull request on the upstream repository from a fork. That is outside the boundary, so the build session cannot re-verify the cross-fork path. It is exercised when the owner opens the upstream pull request, which is itself a fork pull request.

# 6. Execution plan

## 6.1 Sequence

| PR | Branch | Scope | Effect on committed expectations |
|---|---|---|---|
| 0 | `chore/v0.2.0-version-first` | Version 0.2.0, regenerated goldens and demo, sync test, Dependabot ignore | Version string and digests only |
| 1 | `harden/v0.2-zero-bugs` | Findings F-01 to F-26 and `tests/hardening.rs` | Basic golden unchanged; the OTel adapter fixture changes (F-05) |
| 2 | `feat/init-wizard` | `cogsbeacon init` | None |
| 3 | `feat/feature-attribution-and-trends` | Per-feature waste, rendering, `--history` | Basic golden and demo change (new fields) |
| 4 | `feat/what-if-tiered-routing` | `--route` and the `what-if@2` schema | None for report goldens |
| 5 | `feat/html-v2-and-pricing-automation` | `report.html` v2, workflow hardening, site | HTML goldens and demo change |
| 6 | `release/v0.2.0-prep` | Changelog, documents, rehearsal | None |

## 6.2 PR 0: version first

`tool.version` is part of the report body, so it is covered by `report_sha256`, and the version also appears in the Markdown and HTML footers. The brief bumps the version in the last phase, which would change every golden file, every demo artifact and every digest that pull requests 1 to 5 had recorded in the changelog. Bumping first makes the digests recorded along the way final.

This pull request changes `Cargo.toml` and `Cargo.lock` to 0.2.0 and regenerates `tests/golden/basic`, the base and head demo outputs under `examples/demo`, `docs/sample-comment.md` and `site/demo.html`. The diff should contain the version string and the digests and nothing else. An independent check is available. I reproduced the committed basic golden digest, `2f9df9274b68ce8fa3a0cfdd0d9e7e9ab1019f470f2f0fd5125ffbb7c3fe074e`, by hashing the canonical JSON. With only `tool.version` changed to 0.2.0, the digest becomes `d7d2fd73c9edcfb2e94fdf4c29a02bc28323d453131768a6a502bad43b614424`. If the regenerated golden shows a different value, something other than the version changed.

Three small additions ride along. A sync test asserts that `site/demo.html` equals `examples/demo/head/report.html` and that `docs/sample-comment.md` equals `examples/demo/head/report.md`, so the showcase can no longer drift. A Dependabot ignore rule holds `sha2` below 0.11.1. And the `allow` attribute on `run_doctor` is removed if clippy stays green without it.

## 6.3 PR 1: hardening

Order the work by consequence: crashes first (F-06, F-09, F-10, F-11, F-17, F-21), then numbers that are wrong under a Measured label (F-01, F-02, F-04, F-05), then trust in stored reports (F-03, F-13, F-16), then output injection (F-07, F-12, F-19), then the rest. Use one commit per finding, test first, with the `CORE-CHANGE` line in the same commit.

I recommend splitting the pull request in two. The crash and injection fixes change no expected output and can be reviewed quickly. F-01, F-02, F-04 and F-05 change reported numbers for some inputs and deserve their own review, with before and after values in the changelog. As far as I can tell from the fixtures, the basic golden stays byte-identical through all of it, provided no new JSON field is added on the default path. The three expected records of the OTel adapter fixture are the only committed expectations that must change.

The existing `tests/adversarial.rs` exercises the usage adapters only. The eval readers, `--baseline`, `--config`, `--pricing`, `--billing`, and the report files read by `share`, `compare` and `verify` have no adversarial coverage. The new `tests/hardening.rs` closes that with the matrix below. It needs no new dependency: a small seeded generator in the test file is enough, and `catch_unwind` around `cli::execute` turns any panic into a test failure with the offending input attached.

| Area | Inputs | Assertions |
|---|---|---|
| Malformed input | Every fixture truncated at every byte offset; invalid UTF-8 at the start, middle and end (lone continuation byte, overlong form, surrogate half, cut multi-byte sequence, byte order mark, NUL); empty, whitespace-only and CRLF files; a one-megabyte line; deeply nested JSON | No panic; the exit code is 0, 1, 2 or 3; errors name the file and line and never echo content |
| Numeric edges | Token counts of 0, `u64::MAX`, one above it, negative, fractional, `1e30` and numeric strings; costs at the Decimal maximum, at scale 28 and negative; timestamps one step inside and outside years 0001 and 9999 | No panic and no wraparound; either an input error or a correct total |
| Every input surface | The cases above against each of the 7 usage adapters and 2 eval readers, `--billing`, `--baseline`, `--config`, `--pricing`, and the report argument of `share`, `compare` and `verify` | As above |
| Injection | HTML tag, attribute breakout, Markdown link and image, bare URL, `www.` link, mention, issue reference, table pipe, backticks, comment terminator, closing `details` tag, control and bidi characters, formula prefix and a 10,000-character string, placed in model, provider, service tier, feature tag, error type, region and file name | `report.md` keeps the tag and table skeleton of a benign run, has the marker once at the top and no `://` or `www.` outside the fixed footer. `report.html` stays within a tag and attribute allowlist, with no script, no event attribute and no URL in any attribute or style. `share` and FOCUS outputs are inert |
| Privacy | Marker strings in prompt, response, case id and trace id fields | The markers are absent from every output and every error message |
| Determinism | The same run twice; `--usage` arguments in a different order; records shuffled within a file where all timestamps are distinct | Byte-identical outputs for the first two; an identical report apart from the input file digest for the third |
| Scale | One million synthetic records streamed to a temporary file, marked `#[ignore]` and run in release mode on one Linux leg | Completes within the documented budget, with peak memory read from `/proc/self/status` |
| Mutation smoke | 500 seeded byte flips, insertions and deletions per fixture | No panic. When a report is produced, its digest recomputes, measured waste does not exceed cost, and every label is one of the three allowed values |

Two details keep the suite honest. Shuffle invariance only holds when timestamps are distinct, because records are ordered by timestamp, then file digest, then line; with ties, the line order is part of the result. And the HTML check should inspect attributes and styles structurally instead of searching the whole file for a URL scheme, because an escaped payload is allowed to appear as text. The documented memory budget is inconsistent today (1.0 GB in `docs/PERFORMANCE.md`, 1.5 GB in the release checklist); pick one before the scale test encodes it.

## 6.4 PR 2: cogsbeacon init

The command is `cogsbeacon init` with `--non-interactive`, `--usage`, `--evals`, `--out-dir` and `--force` from the brief, and I suggest `--workflows` and `--action-ref` in addition. Existing commands call their output flag `--out`, so define `--out-dir` here as the directory that receives the scaffold, defaulting to the current directory, to avoid two meanings.

Detection walks the target directory in sorted order, skips `.git`, `target`, `node_modules` and `.cogsbeacon`, stops at a fixed depth, reads only the head of each candidate file and runs the existing adapter and eval detectors. It prints the path, the detected format and the record count, never content.

The generated `.cogsbeacon.toml` lists every setting commented out, with its default and a one-line explanation. That gives a precise invariant to test: the generated file must produce the same config digest as no file at all. By my calculation that digest is `003e125ff3f147af7edf4a91781581807fe1647c7d99b618534ac6eaabb46a4b` today. Assert it against `Config::default().sha256()` rather than the literal, because the value moves if a setting is added. The config format has no place for input paths, so detected paths go into the generated workflow and into the next-step command that `init` prints. Adding an `[inputs]` section would change what `verify` has to check and is better left out of this release.

Workflow scaffolding should reuse the files in `examples/workflows` through `include_str!`, so there is one source of truth that the `pins` check already covers. The action reference in the generated file must be a full commit SHA. A commit cannot contain its own SHA, so the binary cannot know the SHA of the release it belongs to. Take it from `--action-ref`, accept only 40 hexadecimal characters, and refuse to write workflows without it, printing the `git ls-remote` command that finds the SHA for a tag. Paths written into YAML are restricted to letters, digits, dot, underscore, hyphen and slash, and any value containing a workflow expression opener is rejected, because file names found by detection are not trusted text.

Nothing is overwritten without `--force`, and all targets are checked before the first write, so a refusal leaves no partial scaffold. The end-to-end test (init, doctor, report, verify in a fresh directory) has to run the built binary as a child process with its own working directory. The default config is looked up relative to the current directory, and changing the directory inside the test process would race with other tests. A separate test applies the two `pins` rules to the generated workflows.

## 6.5 PR 3: feature attribution and trend

`summary.by_feature` rows already carry `key`, `effective_cost`, `requests` and `share_pct`. Add `measured_waste`, `measured_waste_pct` (of that feature's cost) and the single largest estimated opportunity with its low and high bounds. Do not publish a per-feature sum of estimated categories: the categories overlap, and the evidence contract already forbids adding estimates to measured waste. A feature made only of aggregate records gets Not available in the waste columns. Keep the bucket name `(untagged)`; it is in the committed golden.

Attribution follows the record: each ledger item assigns its cost to the feature tag of the record that incurred it. This needs `waste::ledger` to return per-record amounts, which is a frozen-core change. The invariant to test is that the per-feature columns sum to the ledger totals. On the basic fixture the expected values are:

| Feature | Cost | Share % | Priced requests | Measured waste | Measured % of feature cost | Largest estimated opportunity |
|---|---:|---:|---:|---:|---:|---|
| support | 0.079650 | 76.293103 | 5 | 0.000000 | 0.000000 | Cache, 0.018450 to 0.036000 |
| extract | 0.013500 | 12.931034 | 1 | 0.013500 | 100.000000 | None |
| chat | 0.009000 | 8.620690 | 2 | 0.003000 | 33.333333 | None |
| search | 0.002250 | 2.155172 | 2 | 0.000000 | 0.000000 | Retry, 0.001125 |
| (untagged) | 0.000000 | 0.000000 | 1 | 0.000000 | Not available | None |
| Total | 0.104400 | 100.000000 | 11 | 0.016500 | 15.804598 | |

The measured column sums to 0.016500, which is the committed `waste.measured_total`, and 15.804598 is the committed value of the `max_waste_pct` gate. The cache opportunity sits entirely in `support`. The retry item (0.004125, of which 0.003000 is measured) splits into its measured part in `chat` and its estimated part in `search`. Put this table into `docs/EXPECTED_NUMBERS.md` before writing code.

In `report.md` the breakdown goes into its own collapsed `details` block: feature, cost, share, requests, measured waste and largest estimated opportunity, capped at ten rows plus one row for the rest. Feature tags have never appeared in the pull request comment before. They are metadata rather than content, but they can reveal internal product names to everyone who can read the pull request, so the change belongs in the threat model and the changelog.

For the trend, `--history` should accept several files and be repeatable. Each history file goes through the same checked loader as a baseline (schema plus recomputed digest), the set is sorted by window end and then by digest, and it is reduced to two series: cost per successful outcome and monthly run rate, with the current run last. The trend is stored in `report.json` together with the history digests under `provenance`, so `verify` can recompute it when given the same `--history` files. Without the flag no trend key is written, and the output is byte-identical to a run without the feature. If the points differ in pricing snapshot, config digest or tool version, the trend is labelled Estimated with a note. Because window days are a ceiling (F-24), the run-rate series can jump when a window crosses a day boundary, so make cost per success the primary series.

The sparkline is an inline SVG polyline whose coordinates are computed in Decimal and printed with one decimal place, which makes it deterministic. With width 240, height 40 and padding 4, two points at 0.0510 and 0.0540 give `4.0,36.0 236.0,4.0` and a change of +5.882353%. Define the degenerate cases up front: one point draws a dot, equal values draw a flat line at mid height, and the series is capped at the latest 30 points.

## 6.6 PR 4: routing simulator

A rule is `--route "<condition>=<target>"`. Split on the last equals sign, because `input_tokens<=2000=acme-small` contains one inside the comparison. The conditions are `feature:<tag>`, an exact match in which `feature:(untagged)` selects records without a tag, and `input_tokens<=<N>`, where input tokens are the record's total input: uncached plus cache read plus cache write. The target is `model` or `provider/model`.

Rules are evaluated in command-line order and the first match wins; `--map` then applies to records that no rule matched. `--map` stops being mandatory, and at least one of the two is required. Only request-level records are routed; aggregate records are excluded and counted. The target is checked against the price book before any record is touched. A bare model priced by exactly one provider resolves to that provider, a model priced by several is an input error asking for `provider/model`, and an unknown target under `--route` is an input error. The comparison is like for like, as in F-04: records priced on both sides form the population, and everything left out is listed with its reason. Report matched requests separately from requests whose model actually changed, since a rule can match records that already use the target.

A new schema, `cogsbeacon/what-if@2`, carries baseline cost, simulated cost, the delta in dollars and percent, a per-rule block with matched and changed request counts and shares, the exclusions, the label Estimated and the caveats. `--format json` and `--format markdown` are added, and `--json` stays as an alias. The caveats should say plainly that quality equivalence is not assumed and must be validated with evals, that token counts are carried over although tokenizers differ between models, that cache behaviour is carried over, and that the pass rate is assumed unchanged.

Expected values on the basic fixture with `tests/fixtures/pricing_test.json`. Record 11 is unpriced in the baseline and is left out of both sides under both rules. Under the first rule record 10 is left out as well, because the target has no cache-write rate.

| Rule | Matched requests | Baseline | Simulated | Delta |
|---|---|---:|---:|---|
| `feature:support=acme-small` | 5 of 12 (41.666667%); all 5 change model | 0.090750 | 0.030250 | -0.060500 (-66.666667%) |
| `input_tokens<=2000=acme-small` | 6 of 12 (50.000000%); 4 change model | 0.104400 | 0.0961875 | -0.0082125 (-7.866379%) |

In the second rule the exact values 0.0961875 and -0.0082125 print as 0.096188 and -0.008212 at six decimals if `dval` rounds half to even. Record 12 shows why the target provider has to be resolved. It belongs to provider `globex`; if the record keeps that provider, as `remap_usage` does today, `acme-small` is not found and the record becomes unpriced, while resolved to `acme` it costs 0.0000375.

On the source: as I read the abstract of arXiv:2612.07500 (Lai, Bian, Jiang and Ye, 4 December 2026), the paper separates three kinds of cost-aware routing, and each relies on predicting answer quality for a query. A static rule on a feature tag or an input size predicts nothing. Call `--route` a user-specified static policy that the paper motivates, add a source row that claims no more than that, and reword SPEC sections 15.2 and 16 accordingly.

## 6.7 PR 5: report.html v2, pricing workflow and site

### Theme

Declare `color-scheme: light dark` and move the palette into custom properties that a `prefers-color-scheme: dark` block overrides. Colour the SVG bars through CSS classes rather than `fill` attributes: a CSS `fill` takes precedence over the attribute, so the dark block can restyle them. The current light palette already clears 6.37:1 for all text. This dark palette clears 6.99:1 for all text and 3.74:1 for the bars against their track:

| Role | Dark value | Contrast |
|---|---|---:|
| Body text on page background | `#e5e7eb` on `#0b1220` | 15.12:1 |
| Muted text on card background | `#9ca3af` on `#111827` | 6.99:1 |
| Measured pill | `#dbeafe` on `#1e3a8a` | 8.49:1 |
| Estimated pill | `#f3e8ff` on `#581c87` | 9.22:1 |
| Not available pill | `#cbd5e1` on `#1f2937` | 9.89:1 |
| Pass, warn and fail badges | `#dcfce7` on `#14532d`, `#fef3c7` on `#78350f`, `#fee2e2` on `#7f1d1d` | 8.15:1 to 8.30:1 |
| Measured and estimated bars on track `#334155` | `#f87171` and `#60a5fa` | 3.74:1 and 4.07:1 |

### Tabs and the verify box

Four radio inputs with labels (Overview and waste, Models and features, Gates and assumptions, Verify) and sibling selectors on `:checked` give tabs without script. Leave them as a radio group for assistive technology: the ARIA tab pattern expects scripted keyboard behaviour that a static file cannot provide. Without CSS, and in print, all four panels must be visible in order.

The verify box is a `pre` block with `user-select: all`, holding a command the tool actually accepts. `verify` takes the report as a positional argument, followed by the same input flags as `report`:

```text
cogsbeacon verify report.json --usage jsonl=usage.jsonl --evals jsonl=evals.jsonl
```

Below it, print the full report digest and the SHA-256 of every input. Input names recorded in the report come from the command line, so print a name only if it consists of letters, digits, dot, underscore and hyphen, and a neutral placeholder otherwise; escape everything. Add `--baseline`, `--billing` and `--config` only when the report used them. The config case matters because `verify` picks up `.cogsbeacon.toml` from the current directory when no `--config` is given, so show the flag whenever the recorded config digest differs from the default one.

### Tests

A small tokenizer in the test file checks the generated HTML: tags and attributes within an allowlist, no `script` element, no event attribute, no URL scheme in any attribute value or in the style block, every input string escaped, and identical bytes across two runs. Inline SVG in HTML needs no `xmlns` attribute, and leaving it out keeps the benign golden free of any URL-shaped text. A Content-Security-Policy meta tag with `default-src 'none'; style-src 'unsafe-inline'` would add a second barrier for the case where an escaping bug slips through. It is cheap, and I recommend it.

### Pricing workflow

The existing `pricing-refresh.yml` needs six changes.

1. Guard the job so that it runs only in `Dalecabra/CogsBeacon` or on a manual dispatch. Forks then stop running it on schedule, and a manual run stays possible.
2. Pass `--repo "$GITHUB_REPOSITORY"` to `gh pr create`.
3. Run `scripts/check.sh` after the import, put its result in the pull request body, and open the pull request as a draft when it is red.
4. Regenerate the demo artifacts so the sync test stays green.
5. Close the previous bot pull request as superseded when a new one is opened, instead of letting them pile up.
6. Say in the body that checks will not start on their own. GitHub documents that pull requests created with the workflow token leave their workflow runs waiting for approval, which is the likely reason upstream pull requests 11 and 12 show no check runs.

Creating pull requests from a workflow also depends on the repository setting that allows Actions to create pull requests, which is off by default.

### Site

Regenerate `site/demo.html` from the demo report and fix the points noted in section 3: the `/site/` preview links in the README, a quick start on `site/index.html` that installs with `cargo install --git` and then uses example paths that exist only in a clone, and the snapshot id, model count and date that are typed by hand in the README and the site and go stale with every refresh.

## 6.8 PR 6: release preparation

With the version already bumped, this pull request is about consistency. Search for every remaining `0.1.0`: `.claude-plugin/marketplace.json` (two places), `README.md`, `SKILL.md`, `docs/RELEASING.md`, `docs/AUTO_BASELINE.md` and the comments in the example workflows. Finalise `CHANGELOG.md` under the 0.2.0 heading with each `SPEC-CHANGE` and the before and after digests. Bring the documents that have drifted back in line: `docs/SPEC.md` still says v0.1 (LOCKED); `docs/THREAT_MODEL.md` still cites stale rates for 238 of 2,293 models, which an earlier fix resolved; and `docs/API.md` shows `Record` fields as `String` where the code uses `Arc<str>`.

`docs/RELEASING.md` needs two real changes. Its v0.1.0 section becomes a version-neutral procedure. And its instruction to add the crates.io trusted publisher before the first release cannot be followed, because crates.io only offers trusted publishing for a crate that already exists; document the one-time token publish from section 8.

`scripts/rehearse_release.sh` checks the package list for `.harness/`, `.github/` and `docs/dev/` only, while `Cargo.toml` also excludes `reference/` and `site/`. Extend the check to all five, so the script proves what the brief requires. Then run the rehearsal, `scripts/check.sh`, `cargo deny check`, `cargo package --list --locked` and `cargo publish --dry-run --locked`. The dry run needs to reach the registry index; if the build session is offline, report it as not run rather than green.

# 7. Verification matrix

| Check | Command or place | Pass condition |
|---|---|---|
| Local gate | `scripts/check.sh` | Prints `check: all green`, and the `deny` line reads PASS rather than SKIP |
| MSRV | `cargo +1.85.0 check --all-targets --locked` and `cargo +1.85.0 test --locked` | No error on 1.85.0 |
| Supply chain | `cargo deny check` with cargo-deny 0.21.0 | No advisory, licence, ban or source failure |
| Release build | `cargo build --release --locked` | Zero warnings |
| Package contents | `cargo package --list --locked` | No path under `.harness/`, `.github/`, `docs/dev/`, `reference/` or `site/` |
| Publish rehearsal | `cargo publish --dry-run --locked` | Packages and verifies; reported as not run if the registry is unreachable |
| Release rehearsal | `scripts/rehearse_release.sh` | Ends with its PASS line |
| Determinism | Two `report` runs on the demo inputs, compared byte for byte | Identical `report.json`, `report.md` and `report.html` |
| Scale | The ignored scale test, in release mode, on one Linux leg | Within the documented time and memory budget |
| CI on the fork | Checks on each phase pull request and on the draft integration pull request | Six test legs, lint, E2E with its sticky comment, and CodeQL all green |

The brief's final report maps onto this document. Its first item is the register in section 4 with the tests named in sections 4.2 and 4.3. Its second item comes from the changelog entries of PRs 2 to 5. Its third item is this matrix, and its fourth is section 8.

# 8. Owner-only release checklist

These steps touch the upstream repository, a registry or a dashboard, so they are the owner's. Commands assume a clone of `Dalecabra/CogsBeacon`.

1. Settle the two open pricing pull requests, 11 and 12. Close them as superseded if the release branch carries a newer snapshot. Otherwise approve the workflows on 12, merge it, and have the fork synced again before the release pull request is opened.
2. Open the release pull request and wait for the six test legs, lint, E2E with its sticky comment, and CodeQL. This run is the cross-fork end-to-end test. Branch protection asks for a CODEOWNERS review and the author of a pull request cannot approve it, so line up the reviewer, or the bypass used for earlier merges.

   ```sh
   gh pr create --repo Dalecabra/CogsBeacon --base main \
     --head kakashi3lite:v0.2.0-release \
     --title "CogsBeacon v0.2.0" --body-file release-notes.md
   ```

3. Merge with a merge commit, if the repository allows it, so the signed-off commits stay intact. Then tag from the merged `main`.

   ```sh
   git switch main && git pull --ff-only origin main
   git tag -a v0.2.0 -m "CogsBeacon v0.2.0"
   git push origin v0.2.0
   ```

4. Watch the Release workflow: the guard that requires the tag to equal `v` plus the `Cargo.toml` version, five builds with smoke tests, attestations, and a draft GitHub Release with five archives and five checksums.
5. Review the draft, tick "Publish this Action to the GitHub Marketplace", choose a category and publish. The Marketplace needs the Developer Agreement accepted and two-factor authentication on the account. If immutable releases are enabled, the assets and the tag are locked from this point.
6. Publish the crate by hand, once. The `publish-crate` job uses trusted publishing, which crates.io does not offer for a crate's first version, so reject that deployment for this release. Use a short-lived token limited to publishing new crates. Afterwards add the trusted publisher in the crate's settings on crates.io (repository `Dalecabra/CogsBeacon`, workflow `release.yml`, environment `release`) and revoke the token. From 0.2.1 on, the workflow job publishes on approval.

   ```sh
   git checkout v0.2.0
   cargo publish --dry-run --locked
   cargo login
   cargo publish --locked
   cargo info cogsbeacon@0.2.0
   ```

7. Confirm the site. Cloudflare Pages deploys `site/` from `main`. Open https://cogsbeacon.dalecabra.com/ and https://cogsbeacon.dalecabra.com/demo and compare the digest in the demo footer with `examples/demo/head/report.json`.
8. Clean up: decide the fate of the v0.1.0 draft release, sync the fork's `main` again, close the fork's draft integration pull request and delete the merged branches.

# 9. Decisions for the owner

| Decision | Options | Recommendation |
|---|---|---|
| When to bump the version | In PR 0, or last as in the brief | In PR 0. Digests recorded along the way stay final. |
| One hardening pull request or two | One; or crash and injection fixes first, then the fixes that change numbers | Two. The second changes reported values for some inputs. |
| Reasoning share with no reasoning data (F-14) | Keep 0.000000 Estimated, or report Not available | Not available, landed in PR 3, where the golden changes anyway. |
| Verdict for a report with zero priced records (F-15) | PASS as today, or WARN | WARN. |
| Edited or unverifiable baseline (F-03) | Reject, or accept and label Estimated | Reject, unless an existing test relies on a hand-written baseline. |
| Feature tags in the pull request comment | Always, or behind a config switch | Always, documented in the threat model. Add a switch only on request. |
| An `[inputs]` section in `.cogsbeacon.toml` | Add it, or leave paths in the workflow | Leave it out of 0.2.0. |
| Content-Security-Policy meta tag in `report.html` | Add it, or not | Add it. |
| Pricing snapshot for the release | Ship the 16 December snapshot; merge upstream pull request 12 first; or refresh inside PR 5 | Refresh inside PR 5 as its last commit, then close pull requests 11 and 12 as superseded. The bundled snapshot starts raising staleness warnings at the end of January. |
| The v0.1.0 draft release and tag | Delete the draft, or keep both | Delete the draft after 0.2.0 is published, and keep the tag. |
| Identity on signed-off commits | The owner's name and email, or another | The owner's. |
| Fork housekeeping | Disable the scheduled workflow and delete four stale branches, or leave them | Do both before work starts. |

# 10. Sources

Repository facts come from `Dalecabra/CogsBeacon` at commit `0484b6e2c182cfa52774a7e8c3636bf63d26e72c` and from the branch, pull request, tag and release lists of both repositories as they stood on 28 December 2026. External facts come from the following pages.

- GitHub CLI manual, `gh repo clone`: a fork's parent becomes the `upstream` remote and the default repository. https://cli.github.com/manual/gh_repo_clone
- GitHub CLI manual, `gh repo set-default`: what the default repository is used for. https://cli.github.com/manual/gh_repo_set-default
- Rust 1.88.0 release notes: let chains are stable from 1.88, in the 2024 edition. https://blog.rust-lang.org/2025/06/26/Rust-1.88.0/
- The Cargo Book, dependency resolution: the resolver prefers versions compatible with the declared Rust version. https://doc.rust-lang.org/cargo/reference/resolver.html
- rust_decimal source, `src/arithmetic_impls.rs` in the paupino/rust-decimal repository: the arithmetic operators panic on overflow.
- sha2 changelog in the RustCrypto/hashes repository: 0.11.0 supports Rust 1.85, and 0.11.1 raised the minimum to 1.88.
- GitHub Flavored Markdown specification, autolinks extension: bare `www.` and `http(s)://` text becomes a link. https://github.github.com/gfm/#autolinks-extension-
- github/markup issue 1168, comment by GitHub staff: a backslash does not stop a mention.
- GitHub Docs, GITHUB_TOKEN: runs triggered by pull requests that the token creates wait for approval. https://docs.github.com/en/actions/concepts/security/github_token
- GitHub Docs, publishing actions in GitHub Marketplace: requirements and the release checkbox. https://docs.github.com/en/actions/how-tos/create-and-publish-actions/publish-in-github-marketplace
- crates.io, Trusted Publishing: the crate must already be published, and the first publish needs an API token. https://crates.io/docs/trusted-publishing
- OWASP, CSV Injection: trigger characters and the single-quote mitigation. https://owasp.org/www-community/attacks/CSV_Injection
- Cloudflare Pages, serving pages: the output directory is the site root, and `.html` pages are served without the extension. https://developers.cloudflare.com/pages/configuration/serving-pages/
- MDN Web Docs: `prefers-color-scheme`, `color-scheme`, `user-select`, and the precedence of the CSS `fill` property over the SVG attribute.
- arXiv:2612.07500, "Three Types of Cost-Aware LLM Routing", Lai, Bian, Jiang and Ye, 4 December 2026 (abstract).
