# Addendum to the CogsBeacon v0.2.0 brief

Read this together with the brief. Where the two disagree, this addendum wins. The full reasoning, the verification matrix, the owner-only checklist and the sources are in `PLAN.md` in this directory.

Basis: a read-only review of `Dalecabra/CogsBeacon` at `main` `0484b6e2c182cfa52774a7e8c3636bf63d26e72c` on 2026-12-28, plus the branch, pull request, tag and release lists of both repositories on that day. Nothing was compiled or run during the review. Each finding is either **reproduced** (recomputed from the repo's own fixtures with an independent script) or **read in source** (traced by hand). Rule for every finding: write the failing test first; if it passes on unmodified code, the finding is wrong, so drop it and say so in the pull request.

## A. Boundary and setup

`gh repo clone` on a fork adds the parent as `upstream` and makes it the default repository for pull requests, releases, issues and Actions. A default clone would send `gh pr create`, `gh release create` and `gh workflow run` to the upstream repository. Set up like this instead:

```sh
gh repo clone kakashi3lite/CogsBeacon --no-upstream
cd CogsBeacon
gh repo set-default kakashi3lite/CogsBeacon
gh repo set-default --view   # must print kakashi3lite/CogsBeacon
git remote -v                # must list origin only

# Step 0: fast-forward the fork's main from its parent (the fork is the destination)
gh repo sync kakashi3lite/CogsBeacon --branch main
git pull --ff-only origin main
git rev-parse HEAD           # must print 0484b6e2c182cfa52774a7e8c3636bf63d26e72c

git switch -c v0.2.0-release
git push -u origin v0.2.0-release
```

- The fork's `main` is at `54ef298`, an ancestor of `0484b6e`, so the sync is a fast-forward. If `git rev-parse HEAD` prints anything else, stop and ask the owner which commit is the base.
- Every pull request command names the fork: `gh pr create --repo kakashi3lite/CogsBeacon --base v0.2.0-release --head <branch>`. Every API write uses owner `kakashi3lite`. Never write to `Dalecabra/CogsBeacon` in any form.
- Pushes to `v0.2.0-release` trigger no CI. Pull requests into it get `ci.yml` (six test legs plus lint) and `e2e.yml`. `codeql.yml` runs only on pull requests into `main`. Open one draft pull request from `v0.2.0-release` into the fork's `main`, titled so nobody merges it, to get CodeQL and one place that shows the whole branch green. Never merge it.
- Do not run the procedure in `docs/E2E_TESTING.md`: it opens a pull request on the upstream repository. Report the cross-fork end-to-end test as owner-only; it happens when the owner opens the upstream pull request.
- `AGENTS.md` says to work on `main`, not to push, and freezes most of `src/`, `tests/common/`, the goldens, `docs/SPEC.md`, `docs/API.md`, `docs/EXPECTED_NUMBERS.md`, `scripts/check.sh`, the `Makefile` and `Cargo.toml`. First commit on the integration branch: record the owner's override in `.harness/notes/LEAD.md`. After that, one `CORE-CHANGE` line per frozen-core change, and a `SPEC-CHANGE` identifier per feature (existing ones include Y2, Y3 and Y4; take the next free identifiers from the notes).
- Keep these public signatures, because frozen tests call them: `analyze::build` (six arguments), `html::render_html`, `html::esc_html`, `render::render`, `render::esc`, `render::LIMIT`, `render::MARKER`, `jsonutil::dec`, `jsonutil::pretty`, `config::Config`, `config::Gates` (struct update syntax, so new fields need defaults), `inputs::load_usage`, `inputs::load_evals`, `pricing::PriceBook`, `pricing::load_pricebook`, `cli::execute`. Add new entry points instead of changing these.
- Sign off commits with `git commit -s` using the owner's name and the email the owner's commits carry. Ask if they are not configured.
- This directory lives on the branch `docs/v0.2.0-plan`, which is handoff material. Read it from there; do not merge it into the integration branch unless the owner asks.
- Ask the owner before doing this housekeeping on the fork: `gh workflow disable pricing-refresh.yml --repo kakashi3lite/CogsBeacon`, and delete the stale fork branches `dependabot/cargo/sha2-0.11.0`, `dependabot/cargo/toml-1.2.3spec-1.1.0`, `pricing-refresh-52224854447` and `pricing-refresh-50728592309`. The fork's copy of the scheduled workflow has already run twice and left those two `pricing-refresh-*` branches without a pull request.

## B. Corrections to the brief

1. **Dependabot bumps: nothing to adopt.** Upstream `main` already has `sha2 = "0.11"` and `toml = "1.2"`, with the lock at 0.11.0 and 1.2.3. Keep `sha2` at 0.11.0 (0.11.1 raised its MSRV to 1.88) and add a Dependabot ignore rule for `sha2` 0.11.1 and later.
2. **`pricing-refresh.yml` already exists** (Mondays 04:23 UTC plus manual dispatch). It opened upstream pull requests 11 and 12, both open, neither with a check run. PR 5 hardens the existing workflow; it does not add one.
3. **A newer snapshot exists**: upstream pull request 12 carries `genai-prices-03d7d85569f9` (2,384 models, fetched 2026-12-28). Recommended: refresh the snapshot as the last commit of PR 5. Ask the owner.
4. **`summary.by_feature` already exists** with `key`, `effective_cost`, `requests`, `share_pct` and a `(untagged)` bucket. PR 3 extends those rows; it does not add a second structure.
5. **There are two `allow` attributes today**: `#[allow(clippy::too_many_arguments)]` on `run_doctor` in `src/doctor.rs`, and `#![allow(dead_code)]` in `tests/common/mod.rs`. Try removing the first. The invariant is "no new `allow` attributes".
6. **crates.io trusted publishing cannot do a first publish**; the first version needs an API token, and `cogsbeacon` is not on crates.io. Never publish. Document the one-time token publish in `docs/RELEASING.md`.
7. **`--route` is not an implementation of arXiv:2612.07500.** The paper's routing types rely on predicting answer quality per query. Call `--route` a user-specified static policy that the paper motivates, add a source row that claims no more, and reword SPEC sections 15.2 and 16.
8. **`cargo publish --dry-run --locked` needs the registry index.** If the session is offline, report it as not run, not as green.
9. **Smaller drift to fix along the way**: `README.md` links previews under `/site/...` in four places although Cloudflare Pages serves the output directory at the root (`/` and `/demo`); `scripts/rehearse_release.sh` checks the package list for `.harness/`, `.github/` and `docs/dev/` only, while `Cargo.toml` also excludes `reference/` and `site/`; `docs/SPEC.md` still says v0.1 (LOCKED); `docs/THREAT_MODEL.md` cites stale rates for 238 of 2,293 models; `docs/API.md` shows `Record` fields as `String` where the code uses `Arc<str>`; the memory budget is 1.0 GB in `docs/PERFORMANCE.md` and 1.5 GB in the release checklist.

## C. Traps in `scripts/check.sh`

- `safety` fails on the substrings `std::net`, `reqwest`, `ureq`, `hyper`, `TcpStream`, `SystemTime`, `Instant::now` and `rand::` anywhere under `src`. The word "hyperlink" is enough.
- `safety` also fails on upper-case `VERIFY` anywhere under `src`. A tab labelled "Verify" passes; a constant named `VERIFY_TAB` fails.
- `budgets`: at most 220 lines that are neither blank nor comment-only in each file under `src/adapters/` and `src/evals/`, except `mod.rs`, `base.rs` and `jsonl.rs`. `litellm.rs` is near the limit.
- `pins` scans `action.yml`, `.github/workflows` and `examples/workflows` only. Workflows written by `init` need a Rust test that applies the same two rules.
- `cargo deny` is skipped, not failed, when `cargo-deny` is missing. Install 0.21.0 (the CI version).
- The script runs on the active toolchain (stable). Add `cargo +1.85.0 check --all-targets --locked` to the local routine; let chains compile on stable without a warning.

## D. Sequence

| PR | Branch | Scope | Committed expectations |
|---|---|---|---|
| 0 | `chore/v0.2.0-version-first` | Version 0.2.0, regenerated goldens and demo, demo sync test, Dependabot ignore | Version string and digests only |
| 1 | `harden/v0.2-zero-bugs` | Findings F-01 to F-26, `tests/hardening.rs` | Basic golden unchanged; OTel adapter fixture changes (F-05) |
| 2 | `feat/init-wizard` | `cogsbeacon init` | None |
| 3 | `feat/feature-attribution-and-trends` | Per-feature waste, rendering, `--history` | Basic golden and demo change |
| 4 | `feat/what-if-tiered-routing` | `--route`, schema `what-if@2` | None for report goldens |
| 5 | `feat/html-v2-and-pricing-automation` | `report.html` v2, workflow hardening, site | HTML goldens and demo change |
| 6 | `release/v0.2.0-prep` | Changelog, documents, rehearsal | None |

Why the version goes first: `tool.version` is inside the hashed report body and in the Markdown and HTML footers, so a late bump would rewrite every digest recorded by PRs 1 to 5. Check for PR 0: the committed basic golden digest is `2f9df9274b68ce8fa3a0cfdd0d9e7e9ab1019f470f2f0fd5125ffbb7c3fe074e` (reproduced); with only `tool.version` changed to 0.2.0 it becomes `d7d2fd73c9edcfb2e94fdf4c29a02bc28323d453131768a6a502bad43b614424`. Any other value means something besides the version changed. Recommended: split PR 1 into crash and injection fixes (no expected output changes) and the fixes that change reported numbers (F-01, F-02, F-04, F-05).

## E. Findings for PR 1

Tests go into `tests/hardening.rs` unless noted. Order: crashes, then wrong numbers under a Measured label, then trust in stored reports, then output injection, then the rest.

High severity:

- **F-01** `src/analyze.rs` `outcomes` (read in source). In trace-join mode the cost of traced cases is divided by all passing cases, including cases with no `trace_id`, and the label can stay Measured. Fix: divide by passing cases whose trace matched a usage record; Measured only when every case is traced, every trace matched and nothing joined is unpriced; otherwise Estimated with coverage in the note. Basic golden unaffected. Test `trace_join_partial_coverage_is_like_for_like`.
- **F-02** `outcomes` (read in source). If no eval trace matches a usage record, the value is `0.000000` Estimated. Fix: Not available with a note naming the missing join; add a join-coverage check to `doctor`. Test `trace_join_zero_matches_is_not_available`.
- **F-03** `build` and `src/verify.rs` (read in source). The baseline's stated `integrity.report_sha256` is copied and compared without recomputing `report_hash`, so an edited baseline is accepted and later passes `verify`; `compare` checks nothing. Fix: one checked loader (schema plus recomputed digest) for `--baseline`, `compare` and `--history`; mismatch is an input error. First confirm no existing test feeds a hand-written baseline without valid integrity; if one does, accept it and label the comparison Estimated. Test `edited_baseline_is_rejected_everywhere`.
- **F-04** `build_what_if`, `remap_usage` (read in source; numbers computed). Records that become unpriced under the target drop out of the projected total and count as savings; a bare target model keeps the record's own provider. On `tests/fixtures/usage_basic.jsonl` with `tests/fixtures/pricing_test.json`, `--map acme-large=acme-small` should give 0.104400 to 0.009625 (-0.094775, -90.780651%) today; like for like it is 0.090750 to 0.009625 (-0.081125, -89.393939%), because record 10 has cache-write tokens the target has no rate for. Fix: delta over records priced on both sides, exclusions listed by reason, bare target resolved when exactly one provider prices it, monthly and margin figures Not available when the populations differ. Keep exit code 0 and a non-zero `unpriced_records` for an unknown `--map` target (existing test `what_if_unpriced_target_reports_unpriced_and_preserves_privacy`). Tests `what_if_compares_like_for_like`, `what_if_resolves_or_reports_target_provider`.
- **F-05** `src/adapters/otel.rs` `content_hashes` (reproduced: all three hashes in `tests/fixtures/adapters/otel/expected.jsonl`). Input and prefix hashes include `gen_ai.output.messages`, `gen_ai.completion` and whole span events with `timeUnixNano`, in sorted key order, so identical prompts never match and retry and cache findings read zero. Fix: hash input-side attributes only, in the order system instructions, input messages, prompt. The three expected records change; record before and after in the changelog. Test `otel_hashes_ignore_outputs_and_event_times`.
- **F-06** `src/share.rs` `render_markdown`, `render_text` (read in source). `&hash[..hash.len().min(12)]` on the stated digest panics when byte offset 12 is inside a multi-byte character; the release profile sets `panic = "abort"`. Trigger file: `{"schema":"cogsbeacon/report@1","integrity":{"report_sha256":"aééééééé"}}`. The value is also printed unescaped inside a code span, and the text format never shows the integrity status. Fix: first 12 characters, accept only 64 lowercase hex, print "unverified" otherwise, show integrity status in every format. Test `share_survives_hostile_report_digest`.
- **F-07** `src/focus.rs` (read in source). ProviderName, SkuId and RegionId can start with `=`, `+`, `-`, `@`, tab or carriage return, which spreadsheets run as formulas. Fix: prefix a single quote on such cells and document it in SPEC 15.3. Test `focus_neutralises_formula_cells`.
- **F-08** pricing importer and Bedrock adapter (hypothesis; coverage not measured). `regex`, `contains` and `ends_with` matchers are dropped on import, and Bedrock records use provider `bedrock` where the snapshot uses `aws`. Measure first: a corpus of real model ids from provider documentation, each with a source row, and the priced share. Test `real_world_model_ids_are_priced`.

Medium and low severity:

- **F-09** `parse_ts`, `analyze::window`, `waste::retry`: full i64 timestamp range accepted, subtraction overflows. Reject timestamps outside years 0001 to 9999 with file and line; checked subtraction. Test `timestamps_out_of_range_rejected`.
- **F-10** unchecked u64 token arithmetic; `to_int` turns `1e30` into `u64::MAX`. Checked adds, one validation pass in `inputs::load_usage`, checked folds in `summary`, `overflow-checks = true` in the release profile as a backstop. Test `token_totals_never_wrap`.
- **F-11** Decimal operators panic on overflow for `provider_reported_cost`, eval `cost` and values read by `compare`. Use `checked_*`; overflow becomes Not available or an input error. Test `decimal_extremes_do_not_panic`.
- **F-12** `render::esc` leaves bare `https://` and `www.` (GitHub links them) and does not escape `&`; `share::escape_md` is a second escaper whose backslash before `@` does not stop mentions. One escaper; break `://` and `www.`; escape `&`; keep the zero-width space after `@`. Test `markdown_payloads_stay_inert`.
- **F-13** `compare` never checks that base and head share pricing snapshot, config digest and tool version. Add a note and downgrade to Estimated only when they differ. Test `compare_flags_incomparable_reports`.
- **F-14** reasoning cost share is `0.000000` Estimated with no reasoning data; the OTel adapter ignores the reasoning-token attribute. Not available instead (changes the basic golden: ask the owner, land in PR 3). Test `reasoning_share_needs_data`.
- **F-15** empty input: generic detection error, a zero-record report can pass, the ledger note blames aggregate billing data, two adapters skip unrecognised lines silently. Name the empty file; WARN and Not available for zero priced records; fix the note; count skipped lines. Test `empty_inputs_never_pass_silently`.
- **F-16** `verify` on a report from another tool version fails as FAIL recompute with no hint. Compare `tool.version` first and say so. Test `verify_explains_version_mismatch`.
- **F-17** `retry_window_seconds * 1_000_000` overflows. `saturating_mul` or validate. Test `config_extremes_are_safe`.
- **F-18** f64 in window days and the p95 index. Integer arithmetic (ceiling division on unsigned microseconds). Test `window_days_boundaries`.
- **F-19** control and bidi-override characters reach the terminal, Markdown and HTML. Replace them in every renderer. Test `control_and_bidi_chars_neutralised`.
- **F-20** `money` prints 1.0000 for values from 0.99995 up to 1; `pct` and `pts` print -0.0% and -0.00 pts. Choose places after rounding; sign from the rounded value. Test `money_and_pct_boundaries`.
- **F-21** `render.rs` `details` indexes `key[0..2]` unchecked. Defensive access. Test `render_tolerates_short_model_key`.
- **F-22** `match_prefixes` length is checked before trimming. Trim first. Test `blank_match_prefix_is_rejected`.
- **F-23** inputs are read up to three times and hashed separately from parsing. Hash the bytes that are parsed. Unit test on the reader.
- **F-24** window days are a ceiling, so 24 h and 1 s counts as two days. No change now; make cost per success the primary trend series.
- **F-25** the two `allow` attributes in B.5.
- **F-26** `tests/share.rs`, `tests/focus.rs`, `tests/doctor.rs` write fixed names in the temp directory. Use `common::tmpdir()`.

Audited with no finding: every Decimal division traced checks its divisor; `verify.rs` slices only digests already proven equal to a computed one.

`tests/hardening.rs` coverage: truncation at every byte offset; invalid UTF-8 at start, middle and end; empty, whitespace-only and CRLF files; a one-megabyte line; deep nesting; token counts 0, `u64::MAX`, one above, negative, fractional, `1e30`, numeric strings; costs at the Decimal maximum, scale 28 and negative; timestamps at the year 0001 and 9999 edges. Run these against all 7 usage adapters, both eval readers, `--billing`, `--baseline`, `--config`, `--pricing`, and the report argument of `share`, `compare` and `verify`. Injection payloads in model, provider, service tier, feature tag, error type, region and file name, checked structurally in `report.md`, `report.html`, `share` and FOCUS output. Privacy markers in prompt, response, case id and trace id never appear anywhere. Determinism: same run twice, `--usage` order swapped, records shuffled only where timestamps are distinct (ordering is timestamp, file digest, line). Scale: one million records, `#[ignore]`, release mode, one Linux leg. Mutation smoke: 500 seeded mutations per fixture under `catch_unwind`. No new dependency: use a small seeded generator in the test file.

## F. Expected values on the basic fixture

Per feature (PR 3). Put this into `docs/EXPECTED_NUMBERS.md` before coding.

| Feature | Cost | Share % | Priced requests | Measured waste | Measured % of feature cost | Largest estimated opportunity |
|---|---:|---:|---:|---:|---:|---|
| support | 0.079650 | 76.293103 | 5 | 0.000000 | 0.000000 | Cache, 0.018450 to 0.036000 |
| extract | 0.013500 | 12.931034 | 1 | 0.013500 | 100.000000 | None |
| chat | 0.009000 | 8.620690 | 2 | 0.003000 | 33.333333 | None |
| search | 0.002250 | 2.155172 | 2 | 0.000000 | 0.000000 | Retry, 0.001125 |
| (untagged) | 0.000000 | 0.000000 | 1 | 0.000000 | Not available | None |
| Total | 0.104400 | 100.000000 | 11 | 0.016500 | 15.804598 | |

Routing (PR 4), with `tests/fixtures/pricing_test.json`. Record 11 is unpriced in the baseline and is left out of both sides under both rules.

| Rule | Matched requests | Baseline | Simulated | Delta |
|---|---|---:|---:|---|
| `feature:support=acme-small` | 5 of 12 (41.666667%); all 5 change model; record 10 also left out (no cache-write rate under the target) | 0.090750 | 0.030250 | -0.060500 (-66.666667%) |
| `input_tokens<=2000=acme-small` | 6 of 12 (50.000000%); 4 change model | 0.104400 | 0.0961875 | -0.0082125 (-7.866379%) |

Record 12 (provider `globex`) costs 0.0000375 under the target only if the target provider is resolved to `acme`.

Other fixed points: the default config digest is `003e125ff3f147af7edf4a91781581807fe1647c7d99b618534ac6eaabb46a4b` by my calculation (assert against `Config::default().sha256()`, not the literal). Sparkline with width 240, height 40, padding 4 and two points 0.0510 and 0.0540: `4.0,36.0 236.0,4.0`, change +5.882353%.

## G. Design decisions for PRs 2 to 5

**PR 2, `cogsbeacon init`.** `--out-dir` means the directory that receives the scaffold (existing commands use `--out` for report output). Detection walks in sorted order, skips `.git`, `target`, `node_modules` and `.cogsbeacon`, has a depth limit, reads only the head of each file, and prints path, format and record count, never content. The generated `.cogsbeacon.toml` has every setting commented out and must hash to the default config digest. No `[inputs]` section: detected paths go into the generated workflow and the printed next step. Workflows come from `examples/workflows/*.yml` through `include_str!`; the action reference must be a 40-character commit SHA taken from `--action-ref`, and without it `init` refuses to write workflows. Paths written into YAML are limited to letters, digits, dot, underscore, hyphen and slash; reject any value containing a workflow expression opener. Check all targets before the first write; overwrite only with `--force`. Run the end-to-end test (init, doctor, report, verify) as a child process with its own working directory, because the default config is looked up relative to the current directory.

**PR 3, features and trend.** Add `measured_waste`, `measured_waste_pct` and the single largest estimated opportunity (with bounds) to each `by_feature` row. Never publish a per-feature sum of estimated categories. Invariant: per-feature columns sum to the ledger totals. Render the breakdown in its own collapsed `details` block, top ten plus one row for the rest. Feature tags appear in pull request comments for the first time: note it in the threat model and changelog. `--history` is repeatable; each file goes through the checked loader; sort by window end, then digest; series are cost per success (primary) and monthly run rate; store the trend and the history digests in `report.json` so `verify` can recompute it; with no flag, write no trend key at all. Label the trend Estimated when points differ in snapshot, config digest or tool version. Sparkline coordinates in Decimal with one decimal place; one point draws a dot, equal values a flat line, cap at 30 points.

**PR 4, routing.** Grammar `--route "<condition>=<target>"`, split on the last `=`. Conditions: `feature:<tag>` (exact; `feature:(untagged)` selects untagged records) and `input_tokens<=<N>` (uncached plus cache read plus cache write). First matching rule wins; `--map` applies to records no rule matched; at least one of `--route` and `--map` is required. Route request-level records only; exclude and count aggregate records. Validate the target against the price book up front: one pricing provider resolves, several is an input error, unknown under `--route` is an input error. Like-for-like comparison with exclusions listed. Report matched requests separately from requests whose model changed. Schema `cogsbeacon/what-if@2`; `--format json` and `--format markdown`; keep `--json` as an alias. Caveats: quality equivalence must be validated with evals; token counts, cache behaviour and pass rate are carried over unchanged.

**PR 5, `report.html` v2.** `color-scheme: light dark` plus a `prefers-color-scheme: dark` block over custom properties; colour SVG bars through CSS classes. Dark palette (all text at least 6.99:1): page `#0b1220`, card `#111827`, text `#e5e7eb`, muted `#9ca3af`, track `#334155`, measured bar `#f87171`, estimated bar `#60a5fa`; pills `#dbeafe` on `#1e3a8a`, `#f3e8ff` on `#581c87`, `#cbd5e1` on `#1f2937`; badges `#dcfce7` on `#14532d`, `#fef3c7` on `#78350f`, `#fee2e2` on `#7f1d1d`. Tabs are radio inputs with labels and `:checked` sibling selectors, left as a radio group (no ARIA tab roles); all panels visible without CSS and in print. Verify box: `cogsbeacon verify report.json --usage <adapter>=<name> --evals <reader>=<name>`, with `--baseline`, `--billing` and `--config` only when used (`verify` reads `./.cogsbeacon.toml` when no `--config` is given), the full digest and every input SHA-256; print an input name only if it is letters, digits, dot, underscore and hyphen. HTML test with a small tokenizer in the test file: tag and attribute allowlists, no `script`, no event attribute, no URL scheme in any attribute or style, escaped inputs, identical bytes across runs. No `xmlns` on inline SVG. Recommended: a Content-Security-Policy meta tag with `default-src 'none'; style-src 'unsafe-inline'` (ask the owner).

**PR 5, pricing workflow.** Guard the job to `Dalecabra/CogsBeacon` or manual dispatch; pass `--repo "$GITHUB_REPOSITORY"` to `gh pr create`; run `scripts/check.sh` and put the result in the body (draft when red); regenerate the demo artifacts; close the previous bot pull request as superseded; say in the body that checks wait for approval.

## H. Stop and ask the owner

- The base commit, if upstream `main` is no longer `0484b6e`.
- Version first (recommended) or last.
- One hardening pull request or two (recommended: two).
- F-14: reasoning share Not available (changes the basic golden).
- F-15: WARN for a report with zero priced records.
- F-03: reject an edited baseline, or accept and label Estimated.
- Feature tags in the pull request comment: always, or behind a config switch.
- Content-Security-Policy meta tag in `report.html`.
- Which pricing snapshot ships.
- Fork housekeeping in section A.

## I. Never do, hand to the owner

Any write to `Dalecabra/CogsBeacon`; tags; GitHub Releases; crates.io publishing; the Marketplace checkbox; the cross-fork E2E procedure. The first crates.io publish needs an API token and is the owner's step. The owner-only checklist with exact commands is section 8 of `PLAN.md`.
